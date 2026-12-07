# Project 4: Deploy Prometheus & Grafana on K8s using Terraform & Helm

## a) Infrastructure Components
Kubernetes cluster (Docker Desktop), monitoring namespace, Prometheus server for metrics collection, Prometheus Alertmanager, kube-state-metrics, node-exporter, and Grafana for visualization.

## b) Deployment Steps
1. Started Kubernetes cluster (Docker Desktop)
2. Added Helm repos: prometheus-community and grafana
3. Created monitoring namespace
4. Deployed kube-prometheus-stack via Helm (includes Prometheus + Grafana)
5. Patched Grafana secret and set admin password to prom-operator
6. Restarted Grafana deployment
7. Port-forwarded Grafana to localhost:3000 and Prometheus to localhost:9090
8. Verified pods with kubectl get pods and accessed UIs

## c) How Terraform and Helm Work Together
Terraform's Helm provider manages Helm charts as Infrastructure-as-Code. Terraform maintains state file, versioning and reproducibility, while Helm handles the actual package deployment of Prometheus and Grafana charts inside Kubernetes.

## d) Benefits
Real-time cluster monitoring, CPU/Memory metrics collection, alerting on failures, beautiful Grafana dashboards, fully open-source, scalable and production-ready monitoring solution.

## Screenshots Attached
- Running Kubernetes pods (kubectl get pods)
- Prometheus UI (localhost:9090)
- Grafana Dashboard (localhost:3000)
- GitHub Repository Link

## Credentials
Grafana Login: admin / prom-operator
