# Helm Microservice Templates

![Helm](https://img.shields.io/badge/helm-3.x-blue)
![Kubernetes](https://img.shields.io/badge/kubernetes-1.24+-326CE5)
![License](https://img.shields.io/badge/license-MIT-blue)

Production-ready Helm chart templates for microservice deployment with enterprise-grade best practices.

## 🚀 Features

### Core Capabilities
- **Multi-Environment Support**: Dev, staging, production configurations
- **Production Hardening**: PDBs, affinities, anti-affinities, pod disruption budgets
- **Health & Monitoring**: Liveness, readiness, startup probes with configurable thresholds
- **Resource Management**: CPU/memory requests/limits, HPA, VPA support
- **Security**: Security contexts, RBAC, network policies, pod security standards
- **Observability**: Logging, metrics, tracing, distributed tracing headers
- **Networking**: Service mesh support, ingress configurations, load balancing
- **Storage**: PVCs, config maps, secrets, init containers
- **CI/CD Ready**: Helm hooks, rollback strategies, blue-green deployments

### Architecture Patterns
- **Sidecar Pattern**: Logging, monitoring, security sidecars
- **Init Container Pattern**: Pre-flight checks, data preparation
- **Multi-Container**: Main app + supporting containers
- **Job/CronJob Support**: Background processing, scheduled tasks

## 📁 Repository Structure

```
helm-microservice-templates/
├── charts/
│   └── microservice/           # Main chart template
│       ├── Chart.yaml          # Chart metadata
│       ├── values.yaml         # Default values
│       ├── templates/          # Kubernetes manifests
│       │   ├── deployment.yaml
│       │   ├── service.yaml
│       │   ├── ingress.yaml
│       │   ├── hpa.yaml
│       │   ├── pdb.yaml
│       │   ├── rbac.yaml
│       │   ├── configmap.yaml
│       │   ├── secret.yaml
│       │   ├── pvc.yaml
│       │   ├── networkpolicy.yaml
│       │ └── _helpers.tpl
│       └── values/             # Environment-specific values
│           ├── dev.yaml
│           ├── staging.yaml
│           └── prod.yaml
├── examples/                    # Usage examples
│   ├── simple/                 # Basic microservice
│   ├── complex/                # Full-featured service
│   └── multi-env/             # Multi-environment setup
└── docs/                       # Documentation
```

## 🚀 Quick Start

### 1. Add the Repository
```bash
helm repo add microservice-templates https://your-helm-repo.com
helm repo update
```

### 2. Deploy a Simple Service
```bash
helm install my-service microservice-templates/microservice \
  --values examples/simple/values.yaml \
  --set image.repository=myapp/api \
  --set image.tag=v1.0.0
```

### 3. Deploy with Production Values
```bash
helm install my-service microservice-templates/microservice \
  --values charts/microservice/values/prod.yaml \
  --set image.repository=myapp/api \
  --set image.tag=v1.0.0 \
  --set replicaCount=3
```

## 🔧 Configuration

### Essential Parameters
```yaml
image:
  repository: myapp/api
  tag: v1.0.0
  pullPolicy: IfNotPresent

replicaCount: 3

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi

healthChecks:
  liveness:
    enabled: true
    path: /health/live
    initialDelaySeconds: 30
  readiness:
    enabled: true
    path: /health/ready
    initialDelaySeconds: 5
  startup:
    enabled: true
    path: /health/startup
    failureThreshold: 30

affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
              - key: app.kubernetes.io/name
                operator: In
                values: [{{ .Release.Name }}]
          topologyKey: kubernetes.io/hostname
```

### Environment-Specific Values
```yaml
# values/dev.yaml
replicaCount: 1
resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 256Mi

# values/prod.yaml
replicaCount: 5
resources:
  requests:
    cpu: 200m
    memory: 256Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

## 🏗️ Production Features

### Pod Disruption Budget
```yaml
pdb:
  enabled: true
  minAvailable: 2
  maxUnavailable: 1
```

### Horizontal Pod Autoscaler
```yaml
hpa:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80
```

### Network Policies
```yaml
networkPolicy:
  enabled: true
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8080
```

### Security Context
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  runAsGroup: 3000
  fsGroup: 2000
  capabilities:
    drop:
      - ALL
```

## 📊 Monitoring & Observability

### Prometheus Metrics
```yaml
metrics:
  enabled: true
  path: /metrics
  port: 9090
  serviceMonitor:
    enabled: true
    interval: 30s
```

### Distributed Tracing
```yaml
tracing:
  enabled: true
  jaeger:
    endpoint: jaeger-collector:14268
  zipkin:
    endpoint: zipkin:9411
```

### Logging
```yaml
logging:
  enabled: true
  level: INFO
  format: json
  sidecar:
    enabled: true
    image: fluent/fluent-bit:1.9
```

## 🔄 Deployment Strategies

### Rolling Update
```yaml
deployment:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
```

### Blue-Green
```yaml
deployment:
  strategy:
    type: BlueGreen
    blueGreen:
      autoPromotion: false
      scaleDownDelaySeconds: 300
```

## 🛡️ Security Features

### RBAC
```yaml
rbac:
  enabled: true
  create: true
  rules:
    - apiGroups: [""]
      resources: ["pods", "services"]
      verbs: ["get", "list", "watch"]
```

### Pod Security Standards
```yaml
podSecurityStandards:
  enabled: true
  level: restricted
  version: v1.24
```

## 📈 Scaling & Performance

### Vertical Pod Autoscaler
```yaml
vpa:
  enabled: true
  mode: Auto
  minAllowed:
    cpu: 100m
    memory: 50Mi
  maxAllowed:
    cpu: 1
    memory: 500Mi
```

### Cluster Autoscaler Integration
```yaml
autoscaling:
  clusterAutoscaler:
    enabled: true
    scaleDownDelayAfterAdd: 10m
    scaleDownUnneeded: 10m
```

## 🔍 Troubleshooting

### Debug Mode
```yaml
debug:
  enabled: true
  logLevel: DEBUG
  sidecar:
    enabled: true
    image: nicolaka/netshoot:latest
```

### Health Check Override
```yaml
healthChecks:
  liveness:
    enabled: true
    path: /health/live
    initialDelaySeconds: 60
    periodSeconds: 10
    timeoutSeconds: 5
    failureThreshold: 3
```

## 📚 Examples

See the `examples/` directory for complete working examples:
- **Simple**: Basic microservice with minimal configuration
- **Complex**: Full-featured service with all production features
- **Multi-Env**: Complete multi-environment setup

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests and documentation
5. Submit a pull request

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Issues**: [GitHub Issues](https://github.com/your-org/helm-microservice-templates/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-org/helm-microservice-templates/discussions)
- **Documentation**: [Wiki](https://github.com/your-org/helm-microservice-templates/wiki) 