# Kubernetes Helm Charts Library ⛵

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.24%2B-326CE5?style=flat&logo=kubernetes)
![Helm](https://img.shields.io/badge/Helm-3.10%2B-0F1689?style=flat&logo=helm)

Production-ready **Helm charts** for deploying microservices, databases, and monitoring stacks on Kubernetes with best practices for scalability, security, and observability.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Directory Structure](#directory-structure)
- [Available Charts](#available-charts)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Values Reference](#values-reference)
- [Best Practices](#best-practices)

## 🎯 Overview

This repository contains **production-grade Helm charts** for:
- **Microservices Deployment** - Web applications with scaling
- **Databases** - PostgreSQL, MySQL, MongoDB
- **Monitoring Stack** - Prometheus, Grafana
- **Message Queues** - RabbitMQ, Kafka
- **Observability** - ELK Stack, Jaeger

## ✨ Features

✅ **Well-Documented** - Extensive comments and README files  
✅ **Production-Ready** - Security, scaling, resource limits  
✅ **High Availability** - Multiple replicas, anti-affinity rules  
✅ **Resource Management** - CPU/memory limits and requests  
✅ **Health Checks** - Readiness and liveness probes  
✅ **Persistent Storage** - StatefulSets for databases  
✅ **Network Policies** - Micro-segmentation  
✅ **RBAC** - Role-based access control  
✅ **GitOps Ready** - Kustomize & ArgoCD compatible  
✅ **Helm 3 Compliant** - Modern Helm best practices  

## 📂 Directory Structure

```
k8s-helm-charts-library/
├── README.md
├── Chart.yaml
├── values.yaml
├── charts/
│   ├── microservice/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   ├── templates/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   ├── configmap.yaml
│   │   │   ├── secrets.yaml
│   │   │   ├── hpa.yaml
│   │   │   └── ingress.yaml
│   │   └── values/
│   │       ├── dev.yaml
│   │       ├── staging.yaml
│   │       └── prod.yaml
│   │
│   ├── postgresql/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       ├── statefulset.yaml
│   │       ├── service.yaml
│   │       ├── configmap.yaml
│   │       └── pvc.yaml
│   │
│   └── monitoring/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── prometheus.yaml
│           ├── grafana.yaml
│           ├── alertmanager.yaml
│           └── service.yaml
│
├── examples/
│   ├── dev-values.yaml
│   ├── staging-values.yaml
│   └── prod-values.yaml
│
└── scripts/
    ├── install.sh
    ├── upgrade.sh
    └── validate.sh
```

## 📦 Available Charts

### 1. Microservice Chart
```bash
helm install myapp ./charts/microservice \
  -f ./charts/microservice/values/prod.yaml \
  -n production
```

### 2. PostgreSQL Chart
```bash
helm install postgres ./charts/postgresql \
  -f ./charts/postgresql/values.yaml \
  -n databases
```

### 3. Monitoring Stack
```bash
helm install monitoring ./charts/monitoring \
  -f ./charts/monitoring/values.yaml \
  -n monitoring
```

## 🚀 Quick Start

### 1. Prerequisites

```bash
# Kubernetes cluster
kubectl version

# Helm installation
helm version

# Add Helm repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### 2. Install Chart

```bash
# Validate chart
helm lint ./charts/microservice

# Dry-run installation
helm install myapp ./charts/microservice --dry-run --debug

# Install release
helm install myapp ./charts/microservice \
  -n production \
  --create-namespace \
  -f values.yaml

# Verify installation
helm list -n production
kubectl get all -n production
```

### 3. Upgrade Release

```bash
helm upgrade myapp ./charts/microservice \
  -n production \
  -f values.yaml \
  --wait
```

### 4. Rollback Release

```bash
# View release history
helm history myapp -n production

# Rollback to previous release
helm rollback myapp 1 -n production
```

## 🔧 Configuration

### Microservice Chart - values.yaml

```yaml
# Deployment Configuration
replicaCount: 3

image:
  repository: myapp
  tag: "1.0.0"
  pullPolicy: IfNotPresent

# Resource Limits
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"

# Horizontal Pod Autoscaling
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
  targetMemoryUtilizationPercentage: 80

# Service Configuration
service:
  type: ClusterIP
  port: 8080
  targetPort: 8080

# Ingress Configuration
ingress:
  enabled: true
  className: "nginx"
  hosts:
    - host: myapp.example.com
      paths:
        - path: /
          pathType: Prefix

# Health Checks
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5

# Pod Disruption Budget
podDisruptionBudget:
  minAvailable: 1

# Network Policy
networkPolicy:
  enabled: true
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress
```

### PostgreSQL Chart - values.yaml

```yaml
# StatefulSet Configuration
replicaCount: 3

image:
  repository: postgres
  tag: "14-alpine"

# Persistent Storage
persistence:
  enabled: true
  size: 10Gi
  storageClassName: "ebs-gp2"

# Resource Configuration
resources:
  requests:
    memory: "512Mi"
    cpu: "250m"
  limits:
    memory: "1Gi"
    cpu: "500m"

# Database Configuration
postgresqlUsername: postgres
postgresqlPassword: changeme
postgresqlDatabase: myapp

# Backup Configuration
backup:
  enabled: true
  schedule: "0 2 * * *"  # 2 AM daily
```

## 📋 Values Reference

### Common Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `replicaCount` | int | `3` | Number of pod replicas |
| `image.repository` | string | `` | Docker image repository |
| `image.tag` | string | `` | Docker image tag |
| `image.pullPolicy` | string | `IfNotPresent` | Image pull policy |
| `resources.requests.memory` | string | `256Mi` | Memory request |
| `resources.limits.memory` | string | `512Mi` | Memory limit |
| `resources.requests.cpu` | string | `250m` | CPU request |
| `resources.limits.cpu` | string | `500m` | CPU limit |

## 🏆 Best Practices

✅ **Use Namespaces** - Organize resources logically  
✅ **Resource Limits** - Set memory and CPU constraints  
✅ **Health Checks** - Configure readiness and liveness probes  
✅ **Pod Disruption Budgets** - Ensure availability during maintenance  
✅ **Network Policies** - Restrict traffic between pods  
✅ **RBAC** - Use role-based access control  
✅ **Persistent Volumes** - Use for stateful applications  
✅ **Monitoring** - Integrate Prometheus metrics  
✅ **Version Management** - Use semantic versioning  
✅ **Documentation** - Include chart README  

## 📚 Advanced Usage

### Using Kustomize with Helm

```bash
# Create kustomization.yaml
cat > kustomization.yaml << EOF
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - helm-values/dev.yaml

patchesStrategicMerge:
  - patches/replicas.yaml

commonLabels:
  environment: dev
EOF

# Apply with Kustomize
kustomize build . | kubectl apply -f -
```

### GitOps with ArgoCD

```yaml
# argocd-application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
spec:
  project: default
  source:
    repoURL: https://github.com/user/helm-charts
    targetRevision: main
    path: charts/microservice
    helm:
      valueFiles:
        - values/prod.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Helm Hooks for Migrations

```yaml
# Database migration job
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "-5"
    "helm.sh/hook-delete-policy": before-hook-creation
spec:
  template:
    spec:
      containers:
      - name: migration
        image: myapp:{{ .Values.image.tag }}
        command: ["./migrate.sh"]
      restartPolicy: Never
```

### Helm Templates Example

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "myapp.fullname" . }}
  labels:
    {{- include "myapp.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "myapp.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "myapp.selectorLabels" . | nindent 8 }}
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        ports:
        - name: http
          containerPort: 8080
        {{- with .Values.livenessProbe }}
        livenessProbe:
          {{- toYaml . | nindent 10 }}
        {{- end }}
        {{- with .Values.readinessProbe }}
        readinessProbe:
          {{- toYaml . | nindent 10 }}
        {{- end }}
        resources:
          {{- toYaml .Values.resources | nindent 10 }}
```

## 🧪 Testing Charts

```bash
# Lint chart for errors
helm lint ./charts/microservice

# Validate templates
helm template myapp ./charts/microservice

# Dry-run and debug
helm install myapp ./charts/microservice --dry-run --debug

# Test with different values
helm install myapp ./charts/microservice \
  -f values-dev.yaml \
  --dry-run --debug
```

## 📊 Chart Metadata

```yaml
# Chart.yaml
apiVersion: v2
name: myapp
description: A Helm chart for Kubernetes microservice deployment
type: application
version: 1.0.0
appVersion: "1.0.0"
keywords:
  - microservice
  - kubernetes
  - helm
maintainers:
  - name: DevOps Team
    email: devops@company.com
```

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Test your changes with `helm lint` and `helm template`
4. Submit pull request

## 📄 License

MIT License

## 👤 Author

**Dinesh Kumar Gudla**  
DevOps Engineer | Kubernetes & Helm Specialist  
📧 [dinesh.kumar2442000@gmail.com](mailto:dinesh.kumar2442000@gmail.com)  
🔗 [LinkedIn](https://www.linkedin.com/in/dineshgudla)  
🐙 [GitHub](https://github.com/DjDinesh1234)

## 📞 Support

For issues, questions, or suggestions:
- Open an [Issue](https://github.com/DjDinesh1234/k8s-helm-charts-library/issues)
- Check [Discussions](https://github.com/DjDinesh1234/k8s-helm-charts-library/discussions)
- Read [Helm Documentation](https://helm.sh/docs/)

---

**Last Updated:** 2026-06-08  
**Status:** ✅ Production Ready
