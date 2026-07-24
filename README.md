# cert-manager-lab

Laboratorio de [cert-manager](https://cert-manager.io/) en un cluster local de Kubernetes (OrbStack): emisión automática de certificados TLS con Let's Encrypt vía challenge DNS-01 (Cloudflare), sirviendo una app que solo vive en el cluster local, expuesta con **Gateway API** (no Ingress — ver nota abajo).

## Prerrequisitos

- Cluster de Kubernetes local vía [OrbStack](https://orbstack.dev/)
- [Helm](https://helm.sh/docs/intro/install/) >= 3.x
- Dominio propio administrado en Cloudflare (en este lab: `tudominio`)
- Token de API de Cloudflare con permiso `Zone / DNS / Edit`, restringido a la zona del dominio

## Despliegue

### 1. Instalar las CRDs de Gateway API

```bash
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.1/standard-install.yaml
```

### 2. Instalar NGINX Gateway Fabric

```bash
kubectl create namespace nginx-gateway
helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
  --namespace nginx-gateway
kubectl wait --timeout=5m -n nginx-gateway deployment/ngf-nginx-gateway-fabric --for=condition=Available
```

El chart crea automáticamente un `GatewayClass` llamado `nginx`, que es el que referenciamos en `demo/gateway.yaml`.

### 3. Instalar cert-manager (con soporte Gateway API)

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set crds.enabled=true \
  --set config.gatewayAPI.enabled=true \
  --set extraArgs="{--dns01-recursive-nameservers-only,--dns01-recursive-nameservers=8.8.8.8:53\,1.1.1.1:53}"
```

> **Nota OrbStack:** el resolver DNS interno del cluster no resuelve dominios externos de forma recursiva, así que el self-check de propagación del challenge DNS-01 falla con `SERVFAIL: Could not determine the zone`. El flag `--dns01-recursive-nameservers` de arriba le dice a cert-manager que use DNS público (`8.8.8.8`, `1.1.1.1`) en vez del resolver del cluster. Si ya instalaste cert-manager sin este flag, aplícalo con `helm upgrade cert-manager jetstack/cert-manager -n cert-manager --reuse-values --set extraArgs=...` (mismo valor).

Verificar que los pods estén `Running`:

```bash
kubectl get pods -n cert-manager
```

### 4. Cargar el token de Cloudflare como Secret

El token **no se commitea** — se crea directo en el cluster:

```bash
kubectl create secret generic cloudflare-api-token-secret \
  --namespace cert-manager \
  --from-literal=api-token=<TU_TOKEN_DE_CLOUDFLARE>
```

### 5. Crear los ClusterIssuer

Editar el campo `email` en ambos archivos antes de aplicar.

```bash
kubectl apply -f cluster-issuers/letsencrypt-staging.yaml
kubectl apply -f cluster-issuers/letsencrypt-prod.yaml
```

### 6. Desplegar la app de demo (podinfo) + Gateway + HTTPRoute

El `Gateway` en `demo/gateway.yaml` apunta primero a `letsencrypt-staging` para no gastar el rate limit de Let's Encrypt mientras se prueba el flujo.

```bash
kubectl apply -f demo/deployment.yaml
kubectl apply -f demo/service.yaml
kubectl apply -f demo/gateway.yaml
kubectl apply -f demo/httproute.yaml
```

Verificar el estado del certificado:

```bash
kubectl get certificate
kubectl describe certificate cert-manager-lab-tls
```

### 7. Apuntar el dominio al cluster local

NGINX Gateway Fabric crea **dos Services distintos**: el del control-plane (`ngf-nginx-gateway-fabric`, en el namespace `nginx-gateway`, con mTLS interno entre sus propios componentes — no sirve tráfico de aplicación) y uno de data-plane **por cada `Gateway`** que crees, en el namespace de ese `Gateway` (en este caso `default`). El que necesitamos es el segundo:

```bash
kubectl get svc -n default -l gateway.networking.k8s.io/gateway-name=cert-manager-lab
```

Va a tener un nombre parecido a `cert-manager-lab-nginx`. Usa su IP (no la del `ngf-nginx-gateway-fabric` del namespace `nginx-gateway` — esa es la del control-plane y va a rechazar la conexión pidiendo un certificado de cliente que no tienes: `ERR_BAD_SSL_CLIENT_AUTH_CERT`).

```bash
echo "<IP_DEL_SERVICIO> cert-manager-lab.tudominio" | sudo tee -a /etc/hosts
```

En este punto el navegador va a marcar el certificado de staging como no confiable (es esperado).

### 8. Pasar a producción

Una vez confirmado que el `Certificate` quedó `Ready: True` con el issuer de staging, cambiar la anotación en `demo/gateway.yaml`:

```yaml
cert-manager.io/cluster-issuer: letsencrypt-prod
```

Y volver a aplicar:

```bash
kubectl apply -f demo/gateway.yaml
kubectl get certificate
```

Ahora `https://cert-manager-lab.tudominio` debería cargar con un certificado real, válido y confiado por el navegador.

## Limpieza

```bash
kubectl delete -f demo/
kubectl delete -f cluster-issuers/
helm uninstall cert-manager -n cert-manager
helm uninstall ngf -n nginx-gateway
kubectl delete secret cloudflare-api-token-secret -n cert-manager
sudo sed -i '' '/cert-manager-lab.tudominio/d' /etc/hosts
```

## Referencias

- [cert-manager — DNS01 Cloudflare](https://cert-manager.io/docs/configuration/acme/dns01/cloudflare/)
- [cert-manager — Securing Gateway resources](https://cert-manager.io/docs/usage/gateway/)
- [Let's Encrypt — Rate Limits](https://letsencrypt.org/docs/rate-limits/)
- [Kubernetes blog — Ingress NGINX retirement statement](https://www.kubernetes.io/blog/2026/01/29/ingress-nginx-statement/)
- [NGINX Gateway Fabric — Get Started](https://docs.nginx.com/nginx-gateway-fabric/get-started/)
