# k-security Helm Chart

Helm chart for deploying the `k-security` Kubernetes controller (Kubebuilder operator).

This chart deploys:
- `k-security` controller `Deployment`
- Service account and RBAC resources
- `SecurityScanResult` CRD (`security.k-security.io/v1alpha1`)
- Optional metrics `Service` and `ServiceMonitor`
- Optional network policy for metrics ingress
- Optional init container and log-collector sidecar

## Prerequisites

- Kubernetes `>= 1.24`
- Helm `>= 3.9`
- Cluster permissions to install CRDs and RBAC resources
- Prometheus Operator (only if using `metrics.serviceMonitor.enabled=true`)

## Install

```bash
helm install k-security . -n k-security --create-namespace
```

## Upgrade

```bash
helm upgrade k-security . -n k-security
```

## Uninstall

```bash
helm uninstall k-security -n k-security
```

## Common Configuration

Set values with `-f values.yaml` or `--set key=value`.

### Image

```yaml
image:
  repository: ravijkyada/k-security
  tag: latestv13
  pullPolicy: IfNotPresent
```

### Logging and Scan Output

Controller logging is configured via a generated ConfigMap:
- `logging.level`: `info`, `debug`, `error`
- `logging.showScanSummary`: include scan-complete summaries
- `logging.showCleanResources`: log clean resources explicitly

### Trusted Namespaces

Namespaces listed in `scanning.trustedNamespaces` are skipped during evaluation.

```yaml
scanning:
  trustedNamespaces:
    - kube-system
    - monitoring
```

### Metrics

```yaml
metrics:
  enabled: true
  port: 8443
  service:
    type: ClusterIP
  serviceMonitor:
    enabled: false
    insecureSkipVerify: true
```

When enabled, the chart creates a metrics `Service`.  
If `metrics.serviceMonitor.enabled=true`, it also creates a `ServiceMonitor`.

### Metrics NetworkPolicy

To allow metrics scraping only from namespaces labeled `metrics: enabled`:

```yaml
networkPolicy:
  allowMetricsTraffic: true
```

### Init Container

The optional init container runs pre-flight checks:

```yaml
initContainer:
  enabled: true
```

### Log Collector Sidecar

The optional sidecar tails `/var/log/k-security/manager.log` from a shared volume:

```yaml
logCollector:
  enabled: true
```

## Key Values

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `replicaCount` | int | `1` | Number of controller replicas |
| `image.repository` | string | `ravijkyada/k-security` | Controller image repository |
| `image.tag` | string | `latestv13` | Controller image tag |
| `serviceAccount.create` | bool | `true` | Create service account |
| `args.leaderElect` | bool | `true` | Enable leader election |
| `args.healthProbeBindAddress` | string | `:8081` | Health probe bind address |
| `initContainer.enabled` | bool | `true` | Enable init container checks |
| `logCollector.enabled` | bool | `true` | Enable log collector sidecar |
| `scanning.trustedNamespaces` | list | `["kube-system","monitoring"]` | Namespaces to skip |
| `logging.level` | string | `info` | Controller log level |
| `logging.showScanSummary` | bool | `false` | Log scan summary lines |
| `logging.showCleanResources` | bool | `false` | Log clean resource messages |
| `metrics.enabled` | bool | `true` | Expose metrics endpoint/service |
| `metrics.port` | int | `8443` | Metrics port |
| `metrics.serviceMonitor.enabled` | bool | `false` | Create ServiceMonitor |
| `networkPolicy.allowMetricsTraffic` | bool | `false` | Create metrics ingress policy |

## CRD

This chart installs the `SecurityScanResult` CRD:
- Group: `security.k-security.io`
- Version: `v1alpha1`
- Kind: `SecurityScanResult`

Quick check:

```bash
kubectl get crd securityscanresults.security.k-security.io
kubectl get securityscanresults -A
```

## Notes

- If you disable service account creation (`serviceAccount.create=false`), set `serviceAccount.name`.
- `metrics.serviceMonitor.insecureSkipVerify=true` is convenient for non-production setups; use proper TLS validation in production.
