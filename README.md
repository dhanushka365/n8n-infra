# N8N Infrastructure - Docker & Kubernetes Setup

This repository contains both Docker Compose and Kubernetes configurations for running n8n workflow automation platform with PostgreSQL database.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Docker Setup](#docker-setup)
- [Kubernetes Setup](#kubernetes-setup)
- [Kubernetes Commands Reference](#kubernetes-commands-reference)
- [Testing with Docker Desktop](#testing-with-docker-desktop)
- [Troubleshooting](#troubleshooting)
- [Configuration](#configuration)

## Prerequisites

### For Docker Setup
- Docker
- Docker Compose

### For Kubernetes Setup
- Docker Desktop with Kubernetes enabled
- kubectl
- (Optional) Helm for package management

## Docker Setup

### Quick Start
1. Create a `.env` file with your configuration:
```bash
# Database Configuration
POSTGRES_DB=n8n
POSTGRES_USER=n8n
POSTGRES_PASSWORD=your_secure_password

# N8N Authentication
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=your_admin_password

# Timezone
GENERIC_TIMEZONE=UTC
```

2. Start the services:
```bash
docker-compose up -d
```

3. Access n8n at: http://localhost:5678

### Docker Commands
```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v

# Restart a specific service
docker-compose restart n8n

# Scale n8n (if needed)
docker-compose up -d --scale n8n=2
```

## Kubernetes Setup

### 1. Enable Kubernetes in Docker Desktop

1. Open Docker Desktop
2. Go to Settings → Kubernetes
3. Check "Enable Kubernetes"
4. Click "Apply & Restart"

### 2. Verify Kubernetes Setup

```bash
# Check if kubectl is working
kubectl version --client

# Check cluster info
kubectl cluster-info

# List nodes
kubectl get nodes

# Check if you're connected to Docker Desktop
kubectl config current-context
```

### 3. Install NGINX Ingress Controller (Optional)

```bash
# Install NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml

# Wait for ingress controller to be ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

### 4. Deploy N8N to Kubernetes

#### Option A: Using Kustomize (Recommended)
```bash
# Deploy everything at once
kubectl apply -k k8s/

# Check deployment status
kubectl get all -n n8n
```

#### Option B: Deploy Individual Components
```bash
# Create namespace
kubectl apply -f k8s/namespace.yaml

# Create config and secrets
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml

# Create persistent volumes
kubectl apply -f k8s/postgres-pvc.yaml
kubectl apply -f k8s/n8n-pvc.yaml

# Deploy PostgreSQL
kubectl apply -f k8s/postgres-deployment.yaml
kubectl apply -f k8s/postgres-service.yaml

# Deploy N8N
kubectl apply -f k8s/n8n-deployment.yaml
kubectl apply -f k8s/n8n-service.yaml

# Deploy Ingress (optional)
kubectl apply -f k8s/n8n-ingress.yaml
```

### 5. Access N8N

#### Option A: Port Forward (Quick Access)
```bash
# Port forward to access n8n
kubectl port-forward -n n8n service/n8n 5678:5678

# Access at: http://localhost:5678
```

#### Option B: Using Ingress
1. Add to your hosts file (`C:\Windows\System32\drivers\etc\hosts` on Windows):
```
127.0.0.1 n8n.local
```

2. Access at: http://n8n.local

## Kubernetes Commands Reference

### Basic Commands

```bash
# Get cluster information
kubectl cluster-info
kubectl version
kubectl config current-context

# List resources
kubectl get nodes
kubectl get namespaces
kubectl get pods --all-namespaces
kubectl get services --all-namespaces
kubectl get deployments --all-namespaces
kubectl get pvc --all-namespaces
```

### Namespace Operations

```bash
# Create namespace
kubectl create namespace n8n

# Switch to namespace
kubectl config set-context --current --namespace=n8n

# List resources in namespace
kubectl get all -n n8n

# Delete namespace (removes everything)
kubectl delete namespace n8n
```

### Pod Operations

```bash
# List pods
kubectl get pods -n n8n

# Get pod details
kubectl describe pod <pod-name> -n n8n

# View pod logs
kubectl logs <pod-name> -n n8n
kubectl logs -f <pod-name> -n n8n  # Follow logs

# Execute commands in pod
kubectl exec -it <pod-name> -n n8n -- /bin/bash

# Delete pod (will be recreated by deployment)
kubectl delete pod <pod-name> -n n8n
```

### Service Operations

```bash
# List services
kubectl get services -n n8n

# Get service details
kubectl describe service n8n -n n8n

# Port forward to service
kubectl port-forward -n n8n service/n8n 5678:5678
kubectl port-forward -n n8n service/postgres 5432:5432
```

### Deployment Operations

```bash
# List deployments
kubectl get deployments -n n8n

# Scale deployment
kubectl scale deployment n8n --replicas=2 -n n8n

# Update deployment (rolling update)
kubectl set image deployment/n8n n8n=n8nio/n8n:latest -n n8n

# Rollback deployment
kubectl rollout undo deployment/n8n -n n8n

# Check rollout status
kubectl rollout status deployment/n8n -n n8n

# View deployment history
kubectl rollout history deployment/n8n -n n8n
```

### ConfigMap and Secret Operations

```bash
# List configmaps and secrets
kubectl get configmaps -n n8n
kubectl get secrets -n n8n

# View configmap
kubectl describe configmap n8n-config -n n8n

# Edit configmap
kubectl edit configmap n8n-config -n n8n

# View secret (base64 encoded)
kubectl get secret n8n-secrets -n n8n -o yaml

# Decode secret value
kubectl get secret n8n-secrets -n n8n -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d
```

### Persistent Volume Operations

```bash
# List PVCs
kubectl get pvc -n n8n

# Describe PVC
kubectl describe pvc postgres-pvc -n n8n

# List PVs
kubectl get pv

# Delete PVC (be careful!)
kubectl delete pvc postgres-pvc -n n8n
```

### Ingress Operations

```bash
# List ingresses
kubectl get ingress -n n8n

# Describe ingress
kubectl describe ingress n8n-ingress -n n8n

# Test ingress
curl -H "Host: n8n.local" http://localhost
```

### Debugging Commands

```bash
# Get events
kubectl get events -n n8n --sort-by='.lastTimestamp'

# Check resource usage
kubectl top pods -n n8n
kubectl top nodes

# Get detailed resource information
kubectl get all -o wide -n n8n

# Check if resources are ready
kubectl get pods -n n8n -o wide
kubectl get services -n n8n -o wide
```

### Cleanup Commands

```bash
# Delete all resources in namespace
kubectl delete all --all -n n8n

# Delete specific resources
kubectl delete deployment n8n -n n8n
kubectl delete service n8n -n n8n
kubectl delete pvc postgres-pvc -n n8n
kubectl delete pvc n8n-pvc -n n8n

# Delete namespace (removes everything)
kubectl delete namespace n8n
```

## Testing with Docker Desktop

### 1. Verify Kubernetes is Running

```bash
# Check if Kubernetes is enabled
kubectl get nodes

# Should show something like:
# NAME             STATUS   ROLES           AGE   VERSION
# docker-desktop   Ready    control-plane   1d    v1.28.2
```

### 2. Test Storage

```bash
# Check if hostpath storage class is available
kubectl get storageclass

# Should show:
# NAME                 PROVISIONER          RECLAIMPOLICY   VOLUMEBINDINGMODE
# hostpath (default)   docker.io/hostpath   Delete          Immediate
```

### 3. Test Network Connectivity

```bash
# Test internal DNS
kubectl run test-pod --image=busybox --rm -it --restart=Never -- nslookup postgres.n8n.svc.cluster.local

# Test port connectivity
kubectl run test-pod --image=busybox --rm -it --restart=Never -- wget -qO- http://n8n.n8n.svc.cluster.local:5678
```

### 4. Performance Testing

```bash
# Check resource usage
kubectl top pods -n n8n

# Monitor logs during load
kubectl logs -f deployment/n8n -n n8n
```

## Troubleshooting

### Common Issues

#### 1. Pods Not Starting
```bash
# Check pod status
kubectl get pods -n n8n

# Check pod events
kubectl describe pod <pod-name> -n n8n

# Check logs
kubectl logs <pod-name> -n n8n
```

#### 2. Database Connection Issues
```bash
# Check if postgres is running
kubectl get pods -n n8n -l app=postgres

# Test database connectivity
kubectl exec -it deployment/n8n -n n8n -- nc -zv postgres 5432
```

#### 3. Storage Issues
```bash
# Check PVC status
kubectl get pvc -n n8n

# Check PV status
kubectl get pv

# Describe PVC for details
kubectl describe pvc postgres-pvc -n n8n
```

#### 4. Network Issues
```bash
# Check services
kubectl get services -n n8n

# Test service connectivity
kubectl run test-pod --image=busybox --rm -it --restart=Never -- wget -qO- http://n8n.n8n.svc.cluster.local:5678
```

### Reset Everything

```bash
# Delete everything and start fresh
kubectl delete namespace n8n

# Wait a moment, then redeploy
kubectl apply -k k8s/
```

## Configuration

### Environment Variables

The following environment variables can be customized in `k8s/configmap.yaml` and `k8s/secret.yaml`:

#### ConfigMap Variables
- `POSTGRES_DB`: Database name
- `POSTGRES_USER`: Database user
- `GENERIC_TIMEZONE`: Timezone for n8n
- `N8N_BASIC_AUTH_ACTIVE`: Enable basic authentication
- `N8N_BASIC_AUTH_USER`: Basic auth username
- `NODE_ENV`: Node.js environment

#### Secret Variables
- `POSTGRES_PASSWORD`: Database password
- `N8N_BASIC_AUTH_PASSWORD`: Basic auth password

### Updating Secrets

```bash
# Update secret values (base64 encoded)
kubectl patch secret n8n-secrets -n n8n -p='{"data":{"POSTGRES_PASSWORD":"'$(echo -n "new_password" | base64)'"}}'

# Or edit directly
kubectl edit secret n8n-secrets -n n8n
```

### Scaling

```bash
# Scale n8n to multiple replicas
kubectl scale deployment n8n --replicas=3 -n n8n

# Scale postgres (not recommended for single instance)
kubectl scale deployment postgres --replicas=1 -n n8n
```

### Resource Limits

Adjust resource limits in the deployment files:
- `k8s/n8n-deployment.yaml`
- `k8s/postgres-deployment.yaml`

## Security Considerations

1. **Change Default Passwords**: Update the secret values in `k8s/secret.yaml`
2. **Use TLS**: Configure TLS certificates for production
3. **Network Policies**: Implement network policies for better security
4. **RBAC**: Set up proper role-based access control
5. **Secrets Management**: Use external secret management systems for production

## Production Recommendations

1. **Use External Database**: Consider using managed PostgreSQL service
2. **Implement Monitoring**: Add Prometheus and Grafana for monitoring
3. **Backup Strategy**: Implement regular backups of persistent volumes
4. **High Availability**: Use multiple replicas and proper load balancing
5. **Security**: Implement proper authentication and authorization

## Support

For issues and questions:
- Check the [n8n documentation](https://docs.n8n.io/)
- Review Kubernetes logs and events
- Test with Docker Compose first to isolate issues
