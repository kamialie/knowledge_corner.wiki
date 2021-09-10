[Get started](https://prometheus.io/docs/prometheus/latest/getting_started/)

By default Prometheus stores its database in `./data`, set different path with `--storage.tsdb.path` flag. Prometheus default port - 9090.

[Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)

## Installation

```shell
$ kubectl create ns monitor
$ helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
$ helm install prometheus prometheus-community/kube-prometheus-stack -n monitor
```

For clean deletion also delete CRDs:
```shell
$ kubectl delete crd alertmanagerconfigs.monitoring.coreos.com
$ kubectl delete crd alertmanagers.monitoring.coreos.com
$ kubectl delete crd podmonitors.monitoring.coreos.com
$ kubectl delete crd probes.monitoring.coreos.com
$ kubectl delete crd prometheuses.monitoring.coreos.com
$ kubectl delete crd prometheusrules.monitoring.coreos.com
$ kubectl delete crd servicemonitors.monitoring.coreos.com
$ kubectl delete crd thanosrulers.monitoring.coreos.com
```
