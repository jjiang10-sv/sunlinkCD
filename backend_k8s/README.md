# Kubernetes Deployment Guide

This directory contains Kubernetes manifests for deploying the GHL OAuth Service.

## 📋 Prerequisites

- Kubernetes cluster (v1.19+)
- `kubectl` configured to access your cluster
- Docker image built and pushed to your registry
- Valid TLS certificate (for production)

## 🗂️ Manifest Files

| File | Description |
|------|-------------|
| `namespace.yaml` | Creates the `sunlink` namespace |
| `secret.yaml` | Stores sensitive credentials (API keys, secrets) |
| `configmap.yaml` | Non-sensitive configuration values |
| `deployment.yaml` | Application deployment with 2 replicas |
| `service.yaml` | ClusterIP service exposing port 80 |
| `ingress.yaml` | Ingress for external HTTPS access |

## 🔧 Configuration Required

### 1. Update Secret Values

Edit `secret.yaml` and replace all `REPLACE_WITH_YOUR_*` placeholders:

```bash
# Required secrets:
- CRM_CLIENT_ID
- CRM_CLIENT_SECRET
- CRM_SHARED_SECRET
- GHL_WEBHOOK_SECRET
- SUPABASE_URL
- SUPABASE_SERVICE_ROLE_KEY
- EMBED_JWT_PRIVATE_KEY_PEM
- OAUTH_EMBED_JWT_PUBLIC_KEY
- CONNECT_SERVICE_API_KEY
- ENCRYPTION_KEY
- OAUTH_PASSPHRASE
```

### 2. Update ConfigMap Values

Edit `configmap.yaml` and update:

```yaml
CRM_REDIRECT_URI: "https://your-domain.com/oauth/callback"
APP_RETURN_URL: "https://your-domain.com"
SPA_BASE_URL: "https://your-spa-domain.com"
CRM_SCOPES: "contacts.readonly contacts.write locations.readonly"  # adjust as needed
CORS_ALLOW_ORIGINS: "*"  # restrict in production
```

### 3. Update Deployment Image

Edit `deployment.yaml` line 23:

```yaml
image: your-registry/ghl-oauth:v1.0.0  # Replace with your actual image
```

### 4. Update Ingress Domain

Edit `ingress.yaml` and replace:

```yaml
spec:
  tls:
  - hosts:
    - your-domain.com  # Your actual domain
    secretName: ghl-oauth-tls  # Your TLS secret name
  rules:
  - host: your-domain.com  # Your actual domain
```

## 🚀 Deployment Steps

### Step 1: Create Namespace

```bash
kubectl apply -f k8s/namespace.yaml
```

### Step 2: Create Secrets

```bash
kubectl apply -f k8s/secret.yaml
```

### Step 3: Create ConfigMap

```bash
kubectl apply -f k8s/configmap.yaml
```

### Step 4: Deploy Application

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

### Step 5: Create Ingress (Optional)

If you need external access:

```bash
kubectl apply -f k8s/ingress.yaml
```

### Or Apply All at Once

```bash
kubectl apply -f k8s/
```

## 🔍 Verification

### Check Pod Status

```bash
kubectl get pods -n sunlink
kubectl logs -n sunlink -l app=ghl-oauth
```

### Check Service

```bash
kubectl get svc -n sunlink
```

### Check Ingress

```bash
kubectl get ingress -n sunlink
kubectl describe ingress ghl-oauth -n sunlink
```

### Test Health Endpoint

```bash
# Port forward to test locally
kubectl port-forward -n sunlink svc/ghl-oauth 8080:80

# Test health endpoint
curl http://localhost:8080/health
```

## 🔄 Updates and Rollbacks

### Update Deployment

```bash
# After building new image
kubectl set image deployment/ghl-oauth ghl-oauth=your-registry/ghl-oauth:v1.1.0 -n sunlink

# Check rollout status
kubectl rollout status deployment/ghl-oauth -n sunlink
```

### Rollback

```bash
kubectl rollout undo deployment/ghl-oauth -n sunlink
```

## 📊 Monitoring

### View Logs

```bash
# All pods
kubectl logs -n sunlink -l app=ghl-oauth --tail=100 -f

# Specific pod
kubectl logs -n sunlink <pod-name> -f
```

### Exec into Pod

```bash
kubectl exec -it -n sunlink <pod-name> -- /bin/sh
```

## 🧹 Cleanup

```bash
# Delete all resources
kubectl delete -f k8s/

# Or delete namespace (removes everything)
kubectl delete namespace sunlink
```

## 🔐 Security Notes

- **Never commit secrets**: The `secret.yaml` file should have placeholder values in version control
- **Use external secret management**: Consider using tools like Sealed Secrets, External Secrets Operator, or cloud provider secret managers
- **Restrict CORS**: Update `CORS_ALLOW_ORIGINS` to specific domains in production
- **Enable TLS**: Always use HTTPS in production
- **Network policies**: Consider adding NetworkPolicy resources to restrict traffic

## 📝 Customization

### Scaling

```bash
# Scale to 3 replicas
kubectl scale deployment/ghl-oauth --replicas=3 -n sunlink
```

### Resource Adjustments

Edit `deployment.yaml` and adjust:

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

---

For issues or questions, refer to the application logs and Kubernetes events.
