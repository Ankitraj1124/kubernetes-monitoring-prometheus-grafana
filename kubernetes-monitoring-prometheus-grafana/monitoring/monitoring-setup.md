# Prometheus and Grafana Monitoring Setup

## 1. Monitoring Stack

Installed using the Prometheus Community Helm chart:

- Helm chart: `kube-prometheus-stack`
- Release name: `kind-prometheus`
- Namespace: `monitoring`

## 2. Installation

Add the Helm repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Create the namespace:

```bash
kubectl create namespace monitoring
```

Install the stack:

```bash
helm install kind-prometheus prometheus-community/kube-prometheus-stack -n monitoring
```

## 3. Verify Components

```bash
kubectl get pods -n monitoring
kubectl get services -n monitoring
```

The stack includes:

- Prometheus
- Grafana
- Alertmanager
- Prometheus Operator
- Node Exporter
- Kube State Metrics

## 4. Service Access

Monitoring services use ClusterIP. They are not directly exposed to the public internet.

| Service | Internal service port |
|---|---:|
| Grafana | 80 |
| Prometheus | 9090 |
| Alertmanager | 9093 |
| Node Exporter | 9100 |
| Kube State Metrics | 8080 |

## 5. Port Forwarding

Grafana:

```bash
kubectl port-forward -n monitoring svc/kind-prometheus-grafana 3000:80
```

Prometheus:

```bash
kubectl port-forward -n monitoring svc/kind-prometheus-kube-prome-prometheus 9090:9090
```

## 6. Remote Access Through SSH

From the local Windows PowerShell terminal:

```powershell
ssh -i "$HOME\Downloads\grafana-key1.pem" -L 3000:localhost:3000 -L 9090:localhost:9090 ubuntu@YOUR_EC2_PUBLIC_IP
```

Replace `YOUR_EC2_PUBLIC_IP` with the EC2 public IP.

Open:

- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090

The SSH tunnel provides access without opening Grafana or Prometheus ports in the EC2 security group.

## 7. Grafana Credentials

The Grafana admin username and password are stored in a Kubernetes Secret.

Retrieve the username:

```bash
kubectl get secret -n monitoring kind-prometheus-grafana -o jsonpath="{.data.admin-user}" | base64 -d
```

Retrieve the password:

```bash
kubectl get secret -n monitoring kind-prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 -d
```

Never commit the retrieved credentials to GitHub.

## 8. Prometheus Target Verification

Open:

```text
http://localhost:9090/targets
```

The following targets were verified as UP:

- Kubelet
- Node Exporter
- Kube State Metrics
- Prometheus
- Grafana
- Alertmanager

The kube-controller-manager and kube-etcd targets reported connection refused in this Kind environment.

## 9. Initial PromQL Query

```promql
up
```

Returns the health status of monitored targets:

- `1` = UP
- `0` = DOWN

## 10. Security Notes

- Keep monitoring services internal using ClusterIP.
- Access remote services through SSH tunnelling.
- Restrict SSH access to trusted IP addresses.
- Never commit private keys, passwords or Kubernetes secrets.
