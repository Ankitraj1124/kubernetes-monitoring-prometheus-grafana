# Kubernetes Monitoring with Prometheus and Grafana

A hands-on Kubernetes monitoring project using Kind, Helm, Prometheus and Grafana.

## Architecture

- **Kind:** Runs a local multi-node Kubernetes cluster inside Docker.
- **Voting Application:** Sample distributed application deployed to Kubernetes.
- **Helm:** Installs and manages the monitoring stack.
- **Prometheus:** Collects and stores metrics from Kubernetes components.
- **Grafana:** Visualizes metrics through dashboards.
- **Alertmanager:** Handles alert notifications.

## Project Structure

```text
kubernetes-monitoring-prometheus-grafana/
├── kubernetes/
│   └── voting-app/
├── monitoring/
├── docs/
├── README.md
└── .gitignore
```

## Prerequisites

- Ubuntu Linux
- Docker
- kubectl
- Kind
- Helm
- Git

## Kubernetes Cluster

The lab uses a three-node Kind cluster:

- 1 control-plane node
- 2 worker nodes

## Deploy the Voting Application

Clone the sample application:

```bash
git clone https://github.com/dockersamples/example-voting-app.git
```

Apply the Kubernetes manifests:

```bash
kubectl apply -f kubernetes/voting-app/
```

Verify:

```bash
kubectl get pods
kubectl get services
```

## Install Monitoring Stack

Add the Prometheus Community Helm repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Create the monitoring namespace:

```bash
kubectl create namespace monitoring
```

Install kube-prometheus-stack:

```bash
helm install kind-prometheus prometheus-community/kube-prometheus-stack -n monitoring
```

Verify the monitoring components:

```bash
kubectl get pods -n monitoring
kubectl get services -n monitoring
```

## Access Grafana and Prometheus

Use Kubernetes port forwarding:

```bash
kubectl port-forward -n monitoring svc/kind-prometheus-grafana 3000:80
```

```bash
kubectl port-forward -n monitoring svc/kind-prometheus-kube-prome-prometheus 9090:9090
```

Access locally:

- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090
- Prometheus Targets: http://localhost:9090/targets

For remote EC2 access, use an SSH local tunnel. Do not expose monitoring ports publicly.

## Initial PromQL Query

Check the health of Prometheus scrape targets:

```promql
up
```

- `1`: Target is healthy.
- `0`: Target scrape failed.

## Monitoring Notes

The lab successfully collected metrics from kubelet, node-exporter, kube-state-metrics, Prometheus, Grafana and Alertmanager.

The kube-controller-manager and kube-etcd targets were unreachable in this Kind environment and reported connection refused.

## Important

This repository contains the Kubernetes manifests and project documentation. The sample voting application's source code is maintained in its original upstream repository.

The Grafana dashboard configuration is not included in this initial version.

## Cleanup

Remove the monitoring stack:

```bash
helm uninstall kind-prometheus -n monitoring
```

Delete the monitoring namespace:

```bash
kubectl delete namespace monitoring
```

Delete the Kind cluster:

```bash
kind delete cluster --name observability
```

Terminate the EC2 instance when the lab is no longer needed.
