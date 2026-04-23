# AWS EKS Integration Guide

How agents understand and work with EKS deployments.

---

## EKS Architecture Overview

```
┌───────────────────────────────────────────────────┐
│                    AWS Account                      │
│  ┌─────────────────────────────────────────────┐  │
│  │                    VPC                            │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌───────────┐  │  │
│  │  │ EKS Cluster │  │     RDS     │  │ ElastiCache │  │  │
│  │  │             │  │  (Postgres) │  │   (Redis)   │  │  │
│  │  │ ┌─────────┐ │  └─────────────┘  └───────────┘  │  │
│  │  │ │ Nodes │ │                                   │  │
│  │  │ │ (EC2) │ │  ┌─────────────┐  ┌───────────┐  │  │
│  │  │ └─────────┘ │  │ OpenSearch  │  │    S3     │  │  │
│  │  └─────────────┘  └─────────────┘  └───────────┘  │  │
│  └─────────────────────────────────────────────┘  │
│           │                                            │
│           ▼                                            │
│  ┌─────────────┐                                       │
│  │     ALB     │ ← CloudFront                          │
│  └─────────────┘                                       │
└───────────────────────────────────────────────────┘
```

## Deployment Model

### GitOps Flow (Recommended)

```
Agent commits code
        ↓
CI builds + pushes image to ECR
        ↓
CI updates Kubernetes manifests (image tag)
        ↓
ArgoCD detects manifest change
        ↓
ArgoCD syncs to EKS cluster
        ↓
Kubernetes rolls out new pods
```

**Agents should NOT**:
- Run `kubectl apply` directly against production
- Modify running pods
- SSH into nodes

**Agents SHOULD**:
- Commit manifest changes to Git
- Monitor ArgoCD sync status
- Watch deployment rollout status

## Understanding Kubernetes Resources

### Key Resources

```yaml
# Deployment - manages pods
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-service
  template:
    spec:
      containers:
      - name: api
        image: 123456789.dkr.ecr.us-east-1.amazonaws.com/api:v1.2.3
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

### Rollout Status

```bash
# Check deployment status
kubectl rollout status deployment/api-service -n production

# View rollout history
kubectl rollout history deployment/api-service -n production

# Watch pods
kubectl get pods -n production -l app=api-service -w
```

### Health Checks

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 3
```

- **Liveness**: Is the container alive? Failure = restart
- **Readiness**: Can it receive traffic? Failure = remove from LB

## Debugging EKS Issues

### Pod Not Starting

```bash
# Check pod status
kubectl describe pod <pod-name> -n production

# Common issues:
# - ImagePullBackOff: Can't pull image (auth? tag exists?)
# - CrashLoopBackOff: Container crashing (check logs)
# - Pending: No resources (check node capacity)
```

### Pod Crashing

```bash
# View logs from current container
kubectl logs <pod-name> -n production

# View logs from previous crashed container
kubectl logs <pod-name> -n production --previous

# Stream logs
kubectl logs -f <pod-name> -n production
```

### Network Issues

```bash
# Check service endpoints
kubectl get endpoints <service-name> -n production

# Check ingress
kubectl describe ingress <ingress-name> -n production

# Test connectivity from inside cluster
kubectl run debug --rm -it --image=busybox -- sh
> wget -qO- http://service-name.production.svc.cluster.local/health
```

## AWS Services Integration

### RDS (PostgreSQL)

**Agents NEVER**:
- Modify RDS instances directly
- Run DDL in production without approval

**Agents CAN**:
- Query CloudWatch for RDS metrics
- Check connection pool status
- Prepare migration scripts (for human review)

### OpenSearch

**Monitoring**:
- Check cluster health (green/yellow/red)
- Monitor indexing lag
- Watch for storage pressure

### S3

**Safe operations**:
- Read objects
- Write new objects
- List buckets/objects

**Require approval**:
- Delete objects
- Modify bucket policies
- Change lifecycle rules

### CloudWatch

See [cloudwatch.md](cloudwatch.md) for metrics interpretation.

## Common Patterns

### Scaling

```yaml
# Horizontal Pod Autoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### Secrets Management

```yaml
# External Secrets Operator pulls from AWS Secrets Manager
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: api-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: api-secrets
  data:
  - secretKey: DATABASE_URL
    remoteRef:
      key: production/api/database
```

### Config Maps

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  LOG_LEVEL: "info"
  CACHE_TTL: "300"
```

## Emergency Procedures

### If Deployment Is Broken

1. **Check ArgoCD** - Is sync in progress?
2. **Check rollout** - Is it stuck?
3. **Stabilize**: Restore previous ArgoCD sync state to stop the bleeding
4. **Resolve**: Diagnose root cause and ship a forward fix

### If Pods Keep Crashing

1. Check logs for root cause
2. Check if related to new deployment
3. Consider: can feature flag disable problematic code?
4. If not, prepare fix and redeploy

### If Cluster Issues

1. **Escalate immediately** - This is infrastructure
2. Check AWS Health Dashboard
3. Check node status
4. Do NOT attempt fixes without platform team
