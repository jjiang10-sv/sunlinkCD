# Kubernetes Deployment Guide

This directory contains Kubernetes manifests for deploying the Sunlink Bright Dashboard application.

## Prerequisites

- Kubernetes cluster (1.19+)
- `kubectl` configured to access your cluster
- Docker registry access (Docker Hub, GCR, ECR, etc.)
- Nginx Ingress Controller installed in your cluster
- (Optional) cert-manager for automatic TLS certificate management

## Quick Start

### 1. Build and Push Docker Image

```bash
# Build the image
docker build -t your-registry/sunlink-bright-dashboard:latest .

# Push to your registry
docker push your-registry/sunlink-bright-dashboard:latest
```

### 2. Configure Secrets

```bash
# Create secret file from template
cp k8s/secret.yaml.example k8s/secret.yaml

# Edit secret.yaml and replace all placeholder values with base64-encoded credentials
# To encode: echo -n "your-value" | base64
vim k8s/secret.yaml

# IMPORTANT: Never commit secret.yaml to git!
```

Required secrets:
- **Supabase**: URL, Publishable Key, Service Role Key
- **OAuth Service**: API Key, Connect Service URL and API Key  
- **GHL**: API Key, Webhook Secret
- **Vite Environment Variables**: Supabase URL and Key

### 3. Update Configuration

Edit the following files with your values:

**`k8s/deployment.yaml`**:
```yaml
image: your-registry/sunlink-bright-dashboard:latest  # Line 28
```

**`k8s/configmap.yaml`**:
```yaml
OAUTH_MESH_URL: "http://your-oauth-service:8080"  # Update if different
```

**`k8s/ingress.yaml`**:
```yaml
host: dashboard.sunlink.ai  # Lines 30 and 33 - Update with your domain
```

### 4. Deploy to Kubernetes

```bash
# Apply all manifests
kubectl apply -f k8s/

# Or apply individually in order:
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/ingress.yaml
```

### 5. Verify Deployment

```bash
# Check namespace
kubectl get namespaces | grep sunlink

# Check all resources
kubectl get all -n sunlink

# Check pod status
kubectl get pods -n sunlink

# Check deployment
kubectl describe deployment sunlink-dashboard -n sunlink

# View logs
kubectl logs -n sunlink -l app=sunlink-dashboard --tail=100 -f
```

### 6. Access the Application

Once deployed and ingress is configured:

```bash
# Get ingress details
kubectl get ingress -n sunlink

# Access via your configured domain
https://dashboard.sunlink.ai
```

## Architecture

```
┌─────────────────┐
│   Ingress       │ (TLS termination, routing)
│  (Port 80/443)  │
└────────┬────────┘
         │
┌────────▼────────┐
│    Service      │ (ClusterIP, Port 80)
│  sunlink-dash   │
└────────┬────────┘
         │
┌────────▼────────┐
│   Deployment    │ (3 replicas)
│  sunlink-dash   │
│   (Port 8080)   │
└────────┬────────┘
         │
┌────────▼────────┐
│  ConfigMap +    │ (Environment variables)
│    Secret       │
└─────────────────┘
```

## Resource Configuration

### Deployment
- **Replicas**: 3 (for high availability)
- **Update Strategy**: RollingUpdate (max surge: 1, max unavailable: 0)
- **Resource Requests**: 256Mi RAM, 250m CPU
- **Resource Limits**: 512Mi RAM, 500m CPU

### Health Checks
- **Liveness Probe**: HTTP GET `/` on port 8080 (30s initial delay)
- **Readiness Probe**: HTTP GET `/` on port 8080 (10s initial delay)

## Configuration Files

| File | Purpose |
|------|---------|
| `namespace.yaml` | Creates `sunlink` namespace |
| `configmap.yaml` | Non-sensitive configuration (PORT, URLs) |
| `secret.yaml.example` | Template for sensitive credentials |
| `deployment.yaml` | Application deployment with 3 replicas |
| `service.yaml` | ClusterIP service exposing pods |
| `ingress.yaml` | Ingress for external access with TLS |

## Common Operations

### Update Application

```bash
# Build new image with tag
docker build -t your-registry/sunlink-bright-dashboard:v1.2.3 .
docker push your-registry/sunlink-bright-dashboard:v1.2.3

# Update deployment
kubectl set image deployment/sunlink-dashboard \
  dashboard=your-registry/sunlink-bright-dashboard:v1.2.3 \
  -n sunlink

# Watch rollout
kubectl rollout status deployment/sunlink-dashboard -n sunlink
```

### Scale Deployment

```bash
# Scale to 5 replicas
kubectl scale deployment sunlink-dashboard --replicas=5 -n sunlink
```

### Update Configuration

```bash
# Edit ConfigMap
kubectl edit configmap sunlink-dashboard-config -n sunlink

# Restart pods to pick up changes
kubectl rollout restart deployment/sunlink-dashboard -n sunlink
```

### Update Secrets

```bash
# Edit secret.yaml with new base64-encoded values
vim k8s/secret.yaml

# Apply changes
kubectl apply -f k8s/secret.yaml

# Restart pods
kubectl rollout restart deployment/sunlink-dashboard -n sunlink
```

### View Logs

```bash
# All pods
kubectl logs -n sunlink -l app=sunlink-dashboard --tail=100 -f

# Specific pod
kubectl logs -n sunlink <pod-name> --tail=100 -f

# Previous instance (if crashed)
kubectl logs -n sunlink <pod-name> --previous
```

## Troubleshooting

### Pods not starting

```bash
# Check pod status
kubectl get pods -n sunlink

# Describe pod for events
kubectl describe pod <pod-name> -n sunlink

# Check logs
kubectl logs <pod-name> -n sunlink
```

Common issues:
- **ImagePullBackOff**: Check registry credentials and image name
- **CrashLoopBackOff**: Check logs for application errors
- **Pending**: Check resource availability on nodes

### Service not accessible

```bash
# Check service endpoints
kubectl get endpoints -n sunlink

# Test service internally
kubectl run test-pod --rm -i --tty --image=busybox -n sunlink -- /bin/sh
wget -O- http://sunlink-dashboard:80
```

### Ingress not working

```bash
# Check ingress status
kubectl describe ingress sunlink-dashboard -n sunlink

# Verify ingress controller is running
kubectl get pods -n ingress-nginx

# Check ingress controller logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
```

Common issues:
- DNS not pointing to ingress IP
- TLS certificate not ready (check cert-manager logs if used)
- Incorrect host configuration

### Environment variables not loading

```bash
# Verify ConfigMap
kubectl get configmap sunlink-dashboard-config -n sunlink -o yaml

# Verify Secret
kubectl get secret sunlink-dashboard-secrets -n sunlink -o yaml

# Check pod environment
kubectl exec -n sunlink <pod-name> -- env | grep SUPABASE
```

## Security Notes

1. **Never commit `secret.yaml`** - Add to `.gitignore`
2. **Rotate secrets regularly** - Update base64 values in secret.yaml
3. **Use RBAC** - Limit access to namespace and secrets
4. **Enable network policies** - Restrict pod-to-pod communication
5. **Use TLS** - Always enable HTTPS via ingress
6. **Scan images** - Run security scans on Docker images before deployment

## Monitoring

Consider adding:
- **Prometheus** for metrics collection
- **Grafana** for visualization
- **Loki** for log aggregation
- Horizontal Pod Autoscaler (HPA) based on CPU/memory

Example HPA:
```bash
kubectl autoscale deployment sunlink-dashboard \
  --cpu-percent=70 \
  --min=3 \
  --max=10 \
  -n sunlink
```

## Cleanup

To remove all resources:

```bash
# Delete all resources in namespace
kubectl delete namespace sunlink

# Or delete individually
kubectl delete -f k8s/
```

## Support

For issues or questions:
- Email: hello@sunlink.ai
- Check application logs: `kubectl logs -n sunlink -l app=sunlink-dashboard`
