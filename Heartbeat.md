Configuration file at `/etc/heartbeat/heartbeat.yml`.

To use Elasticsearch as output set the following value:
```yaml
output.elasticsearch:
  hosts: ["es_host:port"]
```

It is better to have monitors defined separately, so enable automatic reload and
comment out inline configuration (whole `heartbeat.monitors` section).
```yaml
heartbeat.config.monitors:
  reload.enabled: true
```

Simple monitor:

```yaml
- id: elastic-tcp-monitor
  type: tcp
  hosts: ["localhost"]
  ports: [9200, 5601]
  schedule: "@every 10s"
```

+ `id` - unique id in heartbeat instance
+ `name` (optional) - human readable name
+ `type` - one of tcp, udp, http
+ `schedule` - can use keywords like `every` or cron expression

Elasticsearch health example:

```yaml
- id: es-health
  type: http
  urls: ["http://localhost:9200/_cluster/health"]
  schedule: "@every 10s"
  check.request:
    method: GET
  check.response:
    status: 200
	json:
	  - description: check status
	    condition:
		  equals:
		    status: green
```
