# Contents

+ [Architecture](#architecture)
+ [Server](#server)
	+ [Installation](#installation)
    + [Configuration](#configuration)
+ [Metrics](#metrics)
	+ [Labels](#labels)
+ [Recording rules](#recording-rules)
+ [PromQL](#promql)
+ [Templating](#templating)
+ [References](#references)

# Architecture

Prometheus is a single binary (process), but makes up 6 different components:
+ scheduler (fetches metrics)
+ time-series database (TSBD)
+ HTTP API
+ web UI
+ alerting system

Prometheus uses a pull model - applications expose metrics and Prometheus
fetches them.

All metrics are stored in time series database - everything is recorded with a
timestamp.

Client libraries for all major languages and more provide _free_ runtime
metrics. These libraries also provide an easy way to record any custom metrics.

Exporters handle exposing metrics data so that Prometheus instance can fetch
them. Prometheus project provides a node exporter, which exposes system level
metrics.

## Node Exporter

Runs a process on host, which provides the HTTP endpoint that returns all the
current metric values (`/metrics`).

Useful metrics:
+ `node_disk_io_time_seconds_total`
+ `node_cpu_seconds_total`
+ `node_filesystem_avail_bytes`
+ `node_uname_info` - exposes useful information in the labels, machine name,
  OS, etc.

# Server

Important startup logs:
+ `TSDB started` (time series database).
+ `Loading configuration file=path/to/file.yaml`
+ `Server is ready to receive web requests.`

By default Prometheus stores its database in `./data` local directory. To set
different path use `--storage.tsdb.path` option.

Default port is `9090`. Exposes its own metrics at `/metrics` path in
Prometheus format.

Start up options:
+ `--config.file=path/to/config.yaml`
+ `--web.enable-lifecycle` - gives http endpoint to call to force Prometheus to
  reload config file; reload configuration with the following endpoint
  ```shell
  $ curl -X POST http://host:9090/-/reload
  ```

Modest Prometheus server can store about 1M time series, increasing CPU and
memory can allow about 10M time series. Requirements above those imply running
multiple Prometheus servers.

## UI

`Status -> Configuration` - active configuration.

+ `/service_discovery` - fetched services and labels

## Installation

[Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)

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

## Configuration

All configurations for Prometheus are located at `prometheus.yaml`, all alert
rules for Alertmanager are located at `prometheus.rules`. Configuration files
are generally mounted to Prometheus container in `/etc/prometheus`.

In general configuration file defines targets, scraping interval (default is 1
minute), and metric updates (what to do if anything with scraped metrics).

`job` is a config for collecting metrics from a collection of endpoints.

[Docs](#https://prometheus.io/docs/prometheus/latest/configuration/configuration/)

Common fields:
+ `scrape_interval` (default 1m)
+ `scrape_timeout` (default 10s) - time to wait a scrape to complete
  successfully
+ `metrics_path` (default `/metrics`)
+ `scheme` (default `http`)
+ `job_name` is added as a label to fetched metrics

Simple example with static targets.
```yaml
global:
  scrape_interval: 30s

scrape_configs:
  - job_name: 'linux'
    static_configs:
	  - targets: ['host_one:9100']

  - job_name: 'windows'
    scrape_timeout: 10s
	metrics_path: /metrics
	scheme: http
    static_configs:
	  - targets: ['host_two:9100']
```

Check configuration file with `promtool` (comes with Prometheus):
```shell
$ promtool check config configuration.yaml
$ promtool check rules rules.yaml
```

Prometheus can reload configuration without restarting using a hang-up signal.
```yaml
# Kubernetes deployment always has PID as 1, since it's the process that
# container starts with
$ ps aux | grep prometheus
$ kill -SIGHUP <pid>
```

### Targets

HTTP endpoints on other systems (that provide metrics) are referred as targets
in Prometheus. The act of collecting these metrics is called scraping.

Information about targets is metadata. Prometheus considers all target metadata
as not sensitive, thus, no secrets should be stored there.

Jobs can override global settings, but `scrape_interval` generally isn't
changed, otherwise metrics will have different ages.

Targets can be specified statically inside Prometheus configuration (would
require server restart to apply changes) or through service discovery.

Static configuration is only useful for testing, demo, or small environments:
```yaml
scrape_configs:
- job_name: 'prometheus'
  static_configs:
    - targets: ['localhost:9090']
```

Service discovery methods:
+ [File based](#file-based)
+ [Kubernetes SD](#kubernetes-sd)

#### File based

Targets are specified in a separate file (yaml or json). Prometheus monitors
the specified file for changes using file system events and automatically
updates targets.

- `prometheus.yaml`:
    ```yaml
    ...
    scrape_configs:
      - job_name: file-based-target
        file_sd_configs:
          - files:
            - targets.yaml # relative to prometheus.yaml
    ```
- `targets.yaml`
```yaml
- labels:
    job: file-based-target
  targets:
    - host_one:9090
```

---

#### Kubernetes SD

[Kubernetes service discovery roles](https://github.com/prometheus/prometheus/blob/main/documentation/examples/prometheus-kubernetes.yml).

| Role      | Description   |
|:---------:|---------------|
| Node      | Identifies target per node and Uses kubelet port by default. Node address is one the following (in the order of precedence) - internal IP, external IP, legacy host IP, hostname. Also includes labels and annotations. `cAdvisor` metrics are not scraped by default. Those are available at `/metrics/cadvisor`, and a separate job with explicit path needs to be configured.   |
| Service   | Identifies target for every service port on every service. Generally used for _closed box monitoring_, which is closer to user experience. Includes annotations, service name, type and protocol.   |
| Pod       | Identifies target per pod, per container, per pod. Empty target is created if no port is declared for container. Among other metadata ready state, phase, and unique ID are available.  |
| Endpoints | Identifies targets for each port on each endpoint of a service. Metadata attached depends on the type of endpoint - endpoint list, service, pod. |
| Ingress   | Identifies targets for each path specified on the ingress. Another role for _closed box monitoring_. Metadata includes ingress scheme and path among others.  |

Service discovery phase automatically uses certificate and credentials file,
while scraping phase doesn't. Therefore, it should be explicitly set in job
config.
```yaml
scrape_configs:
  - job_name: example
    scheme: https
    tls_config:
      ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    authorization:
      credentials_file: /var/run/secrets/kubernetes.io/serviceaccount/token
```

[Kubernetes service discovery examples](https://github.com/prometheus/prometheus/blob/main/documentation/examples/prometheus-kubernetes.yml).

### Service discovery

Service discovery (SD) is automatic detection of services and hosts. [Service
discover option](https://github.com/prometheus/prometheus/tree/main/discovery).
Aim of SD is to dump all possible targets. Filtering can be used to	discover
desired targets (also for performance issues).


DNS

SRV (service locator record)
```yaml
dsn_sd_configs:
  - names:
    - metrics.web
    type: SRV
```
```
# name         TTL  port  target
metrics.web    300  9132  box1.web
metrics.web    300  9132  box2.web
metrics.web    300  9132  box3.web
```

A record (doesn't specify port, thus all targets must listen on the same port)
```yaml
dsn_sd_configs:
  - names:
    - metrics.web
    type: A
	port: 8080
```
```
# name       address
metric1.web  172.17.143.1
metric2.web  172.17.143.2
```

# Metrics

Best practice is to use standard base units, like bytes and seconds. More
usable values can be projected via queries.

### Metric types

`Counter` always increases. Typical metrics are number of http requests or cpu
time. Together with timestamps and Prometheus functions, like __offset__,
trends can be formed.

`Gauge` is a snapshot of changing value, e.g. currently serving http requests
or size of memory allocated.

`Summary` is used for recording an average size, e.g. time taken for a
calculation. Expressed via `count` (number of events) and `sum` (total size)
metrics (suffixes).
```
calculation_seconds_count 3
calculation_seconds_sum 150
```

`Histogram` records data in buckets - each buckets contains metrics with the
corresponding value. Example below splits calculations based on how much time
it took. Histograms are cumulative - all data is contained inside bucket with
less than 60 seconds. This also tells that there has been only 1 calculation
over 20 seconds. Default bucket with `+Inf` label includes all values.
```
calculation_seconds_bucket{le="1"} 0
calculation_seconds_bucket{le="5"} 3
calculation_seconds_bucket{le="10"} 6
calculation_seconds_bucket{le="20"} 9
calculation_seconds_bucket{le="60"} 10

# Default total
# calculation_seconds_bucket{le="+Inf"}
```

---

### Useful metrics

+ `up` - value of `1` means Prometheus was able to reach it, `0` otherwise
+ `scrape_duration_seconds`
+ `scrape_samples_scraped` - number of metrics
+ `prometheus_config_last_reload_success_timestamp_seconds` - Unix timestamp
  when configuration was last reloaded

## Labels

Label can be used to track more granular metrics, e.g. successful and failed
requests, and request paths. Prometheus query functions can include or exclude
labels. Thus, a given metric provides both an aggregated data and drilled down
view based on which labels are used in a query.
```
http_request_total{code="200", path="/"} 800
http_request_total{code="500", path="/p1"} 1200
```

Prometheus also automatically adds some labels (which can be configured), e.g.
hostname, region, OS, etc. _job_ and _instance_ labels are always added: _job_
label helps to distinguish same metrics of different services. _instance_ label
identifies multiple particular host of a service is running on multiple targets.

### Static labels

Static labels are set in `static_configs` or file discovery section of
Prometheus configuration.

```yaml
- job_name: 'name'
  static_configs:
    - targets: ['host_one:9100']
	  labels:
	    os: linux
		runtime: vm
```

---

### Target labels

Use case: copy service labels, filter targets based on labels.


_Target relabelling_ most often used for scraping. Common cases are dropping
targets, combining targets and sharding targets between multiple Prometheus
servers.

Hidden labels (start with `__`) are set by service discovery, only
present during target scraping, and aren't delivered to Prometheus, but can
be used during relabelling phase. Every scrape target has the following scrape
control labels (each service discovery mechanism provides also provider specific
metadata, all start with `__meta`):
| Label         | Description   |
|:-------------:|---------------|
| Address       | Scrape address in `host:port` format. Will be used for instance label, if latter is not modified explicitly.  |
| Scheme        | HTTP (default) or HTTPS - what is used to scrape metrics. |
| Metrics path  | URI path to be queried, default is `/metrics`    |
| Param         | Param collection of tags that contains HTTP query parameters to be used on metrics path while scraping.  |

Custom temporary labels can also be created. `__tmp_*` prefix is guaranteed not
to clash with Prometheus labels.

action - replace, keep, drop, hashmod
source_labels - list of label names to concatenate, can also be matches against
regex after.
separator - separate concatenated fields in source_labels, default is `;`
target_label - name of the label to overwrite or replace
regex - regex used to pull information from the source_labels
modulus - modulus to take when hashing source labels, can be set to number of
Prometheus server, if sharding is desired
replacement - string to be written to the target label during replace action.
Capture groups defined in regex are available via dollar sign and integer.

Examples:
```yaml
# Add arbitrary label
action: replace
replacement: bar
target_label: foo

# Change path to scrape, based on label existing
action: replace
source_labels: [__meta_kubernetes_service_labelpresent_cool_service]
regex: true
replacement: /cool-metrics
target_label: __metrics_path__

# Drop targets
action: drop
source_labels: [__meta_kubereetes_service_labelpresent_boring_service]
regex: true

# Create a URL from values in source labels
source_labels: [__meta_kubernetes_ingress_scheme,__address__,__meta_kubernetes_ingress_path]
regex: (.+);(.+);(.+)
replacement: ${1}://${2}${3}
target_label: a_custom_url

# Shard scraping targets between Prometheus servers
- action: hashmod
  source_labels: [__address__]
  modulus: 5
  target_label: __tmp_hashmod
# On each server specify different regex value to keep portion of all targets
- action: keep
  source_labels: [__tmp_hashmod]
  regex: 3

# Map all matching metadata labels into new fields (permanenent)
action: labelmap
regex: __meta_kubernetes_node_annotation_(.+)
replacement: 'k8s_node_annotation_$1'

# Drop or keep labels on the scrape target
action: labeldrop
regex: foo_.*

action: labelkeep
regex: bar_.*
```



. Most useful with service discovery, since it provides temporary labels
(they , which aren't delivered to Prometheus. However, temporary
labels can be copied to permanent ones.

Each time `runtime` metric is met and its value is _container_, it is changed
to _docker_.
```yaml
- job_name: 'name'
  file_sd_configs:
    - files:
	    - 'linux.json'
  relabel_configs:
    - source_labels: [runtime]
	  regex: container
	  target_label: runtime
	  replacement: docker
```

---

### Metric labels

Use case: edit/drop labels, drop metrics.

_Metric relabelling_ is similar to _target relabelling_, but it doesn't have
access to discovery labels, as it happens later in the process. Useful for
applying consistency - if same metrics have different labels, they can be
modified for easy querying. Can be used to edit or drop labels or even drop
entire metrics.

`Go` metrics are removed, while Windows `volume` label is modified and copied
as `device`.
```yaml
- job_name: 'name'
  file_sd_configs:
    - files:
	    - 'linux.json'
  metric_relabel_configs:
    - source_labels: [__name__]
	  regex: 'go_.*'
	  action: drop
    - source_labels: [__name__, volume]
	  regex: 'windows_logical_disk_free_bytes;(.*)'
	  replacement: '${1}'
	  target_label: device
```

To drop a label use `action: replace` and `replacement: ""`.

# Recording rules

Recording rules take PromQL expression, compute the result and save new time
series.

Each rule group contains individual rules that are executed in the defined
order and share same time period between evaluations. Name of the rule should
be a valid time series name.
```yaml
groups:
  - name: sample
    rules:
      - record: job:http_inprogress_requests:sum
        expr: sum by (job) (http_inprogress_requests)
```

[Best practices for recording rule names](https://prometheus.io/docs/practices/rules/).
Naming should follow the `level:metric:operation` template:
+ level - aggregation level or label (node, path, etc)
+ metric - metric name (requests, latency, etc)
+ operation - all operations applied on a metric, with most recent appearing
  first


Avoid averaging an average, first find sums separately (common query for
summary metrics!):
```
sum without (path,host) (
  rate(requests_duration_sum[5m])
)
/
sum without (path,host) (
  rate(requests_duration_count[5m])
)
```

[Rate then sum](https://www.robustperception.io/rate-then-sum-never-sum-then-rate/).
```
rate(counter_a[5m]) + rate(counter_b[5m])
```

# Alerting rules

Alerting rules define alert condition based on data returned from a PromQL
expression.

[What to alert on](https://prometheus.io/docs/practices/alerting/). Monitor the
monitoring as well, ensure Prometheus is running and collecting metrics. Use a
test alert at a given interval or a _red button_ that can ensure that an alert
can travel through the whole system.

```yaml
groups:
  - name: sample
    rules:
      - alert: HighRequestLatency
        expr: job:request_latency_seconds:mean5m{job="myjob"} > 0.5
        for: 10m
        labels:
          severity: page
        annotataion:
          summary: High request latency
```

Alert states:
+ inactive - expression doesn't return data
+ pending - expressions returns data for less than time specified in `for`
+ firing - expressions returns data for more than time specified in `for`

`ALERT_FOR_STATE` metric shows a time series of UNIX time stamp of when alert
expression began returning data and either sent it to pending or firing state,
if `for` parameter isn't used. Can be useful for tweaking alerts, if they don't
seem to be responsive enough.

# PromQL

Typical expressions:
+ sum() over gauges
+ rate() over counters
+ sum() / sum() over summaries
+ histogram_quantile() for histograms

An expression that returns a single result is called an instant vector, in
other words a response is a single value for each time series. Queries that
include a range, e.g. start and end, return a ranged vector.

General form.
```
operator(function(metric_name{selector}[range]))
```

Queries are called expressions and the simplest form is just the name of
metric - returns most resent entries (equivalent to _SELECT TOP_ in SQL) with
sample values and labels.
```
metric_name
```

Expression can be filtered using a selector, which works on labels (similar to
_WHERE_ in SQL). Specify one or multiple labels and values. Regular expression
can be used in the value field - specify `~` after equal sign and pass a regex.
```
metric_name{label_one="i1"}
```
```
metric_name{label_two="batch, label_one=~"i.*"}
```

Specify range of results with brackets and time parameter. Ranges and selectors
can also be combined.
```
metric_name[3m]
```
```
metric_name {label_one="i1"} [3m]
```

## Operators

Operators include simple arithmetic, e.g. adding or dividing, and aggregation
operators e.g. min, max, sum, average.
```
sum(metric_name)
```

Exclude labels in aggregation using `without` clause. The default sum operator
actually includes all labels in the implicit without clause.
```
sum without(label_one) (metric_name)
```

Rate calculates the change over time over 5 minute window. Specifying 5 minute
range would result in a rate of change in a second.
```
rate(metric_name[5m])
```

Useful query on histograms is to calculate the percentile.
```
histogram_quantile(0.90, sum without(code, job, method, os, runtime) (rate(http_request_duration_seconds_bucket{code="200}[5m]
```

## Function

Compute a difference between first and last value in a range (here current
value vs value from 1 hour ago):

Functions manipulate raw data. F.e. `delta` computes the difference between
first and last value in a given range. Returns a result for each series with a
unique label combination. Use `avg` to compute aggregation across all labels.
```
delta(metric_name[1h])

avg(delta(metric_name[1h]))
```

## API

`host:port/api/v1/query?query=metric_name`

# Templating

Prometheus build upon Go's templating syntax. Templating can be used for
defining rules to add dynamic annotations.
[Template reference](https://prometheus.io/docs/prometheus/latest/configuration/template_reference/).

Can be used to create generic rules.
```yaml
groups:
  - name: alerts
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 5m
        labels:
          severity: page
        annotation:
          summary: "The instance {{ $labels.instance }} has been down for more than 5 minutes"
```

```
type sample struct {
  Labels map[string]string
  Value float64
}
```


# Alerting

[Overview homepage](https://prometheus.io/docs/alerting/latest/overview/).

Avoid 2 extremes: ignoring alerts and information overload.

Alert attributes:
+ actionable - clear action to resolve a problem
+ threshold - wait for multiple in a row or minimum number within a time period
  to filter out false positives and random occurrences.

Alertmanager can:
+ deduplicate
+ group
+ silence
+ inhibit

Sample rule for alerting:
```yaml
# rules.yaml
groups:
  - name: example
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: Instance is down
```

Alertmanager configuration in Prometheus:
```yaml
# prometheus.yaml
alerting:
  alertmanager:
    - static_configs:
       - targets:
           - localhost:9093

rules_files:
  - rules.yaml
```

Check configuration file with `amtool` (comes with Alertmanager):
```shell
$ amtool check-config rules.yaml
```

## Customize alerts

### Routing

Default route should always be set up, in case routing rules do not match
anything.

Routing rules can match alert labels to direct it to specific receiver. Routes
can also be nested to combine multiple conditions and be able to easily manage
them.
```yaml
# rules.yaml
route:
  receiver: 'email' # default
  routes:
    - match:
        service: app1
      receiver: 'dev-team-1'
      routes:
        - match:
            severity: 'critical'
          receiver: 'pager'
```

### Grouping

Alertmanager comes with a default grouping, where all alerts for a single
receiver are consolidated into a single message where each alert is listed
(single email as opposed to multiple email per alert). To turn off default
grouping set `route.group_by` to `['...']`.

Alerts can be grouped by labels (a list) that are set on them. In this case all
firing alerts with the same label will be consolidated into a single message.
```yaml
# rules.yaml
route:
  group_by:
    - 'service'
...
```

### Throttling and repetition

Alertmanager uses the following settings that determine timing of
notifications:
- `group_wait` - how long buffer alerts in the same group before sending
  initial notification
- `group_interval` - how long before new notification is sent to group that has
  already been notified
- `repeat_interval` - how long before re-sending notification for the same alert;

```yaml
# rules.yaml
# Default values below
route:
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
```

### Filtering alerts

In case network is down, apps running in it would also be down, which would
trigger 2 sets of alerts, while only root cause alert is desirable. This can be
achieved with _inhibit rules_. Configuration includes _source_ and _target_
labels to match. When _source_ or upstream alert is active, it would inhibit the
_target_ or downstream alert. Similarly alerts with a mix of different and
similar labels can be inhibited, similar labels are specified in `equal`
setting, e.g. warning alerts are inhibited if critical alerts are firing for the
same _service_.
```yaml
- inhibit_rules:
  - source_match:
      service: 'network' #
    target_match:
      service: 'servers'
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['service']
```

Alerts can also be silenced for arbitrary period of time, also ahead of time,
e.g. for a planned maintenance window. This would stop delivering them to
receivers and remove them from dashboard. Default is 2h. This is done via
dashboard.

## Receivers

Receivers are destination communication systems for alerts; are not actively
added by a core team, as there is a simple interface to integrate new tools.
[Receiver configuration page](https://prometheus.io/docs/alerting/latest/configuration/#receiver).
Generic _webhook_ receiver can be used to integrate easily with any tool;
utilizes configurable URL where all required information can be passed in.


Email sample configuration (place in `rules.yaml`):
```yaml
# rules.yaml
route:
  receiver: 'email'

receivers:
  - name: 'email'
    email_configs:
      - to: example@example.com
        from: alerts@mail.com
        smarthost: smtp-relay.provider.com
        auth_username: user@example.com
        auth_identity: user@example.com
        auth_password: SecretPassword
```

## Notification template

Prometheus alerting rule can utilize Go templating to insert dynamic data. Read
more on [Notification template reference](https://prometheus.io/docs/alerting/latest/notifications/).
The value is evaluated and shown on Alertmanager.
```yaml
- alert: NetworkDown
  expr: 1
  labels:
    service: network
  annotations:
    summary: Network is down
    info: 'Current value is {{ $value }}' # References the value of the expression
```

Some receivers come with default templates to determine content of format of
notifications. These can be overwritten by exposed custom settings of a
receiver.

Custom templates can also be defined and referenced:
```yaml
# /path/alertmanager/templates/custom.tmpl
{{ define "custom.title" }}Custom title for notification{{ end }}
```

```yaml
# alertmanager.yaml
receivers:
  - name: 'custom-email'
    email_configs:
      - text: '{{ template 'custom.title' . }}'
templates:
- '/path/alertmanager/templates/custom.tmpl'
```

# References

Prometheus:
+ [Get started](https://prometheus.io/docs/prometheus/latest/getting_started/)
