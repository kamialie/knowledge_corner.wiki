# Contents

+ [Docker](#docker)
+ [Management](#management)

# Docker

+ [docker images](https://www.docker.elastic.co/r/kibana/kibana)

Home directory is `/usr/share/kibana`. Any files in `pipeline` directory will be
read and merged (most likely). Default settings configuration is located at
`config/kibana.yml` file or specify with `path.settings` parameter.

Set `ELASTICSEARCH_HOSTS` environment variable to an IP address of ES host.

# Management

_Spaces_ is a management tool to group selected services under one group.
Top left corner to switch between spaces.

```shell
# Get info about a space
$ curl host_name:port/api/spaces/space/name_of_space
```

# Canvas

_Workpad_ is a workspace where graphical representations are placed. It can be
composed of a single or multiple pages (page can be viewed as a dashboard).
Each page can contain multiple elements, such as charts, shapes, images, and
other supporting elements.

Canvas sources can be ES SQL queries, timelion expressions and raw documents.

# Dev tools

Console accepts queries to ES in the following form, where verb is __GET__,
__PUT__, etc, URL is part after hostname, JSON is the body of request:
```
verb URL
optional JSON
```

F.e.

`PUT /new_index/_mapping`
```json
{
	"properties": {
		"title": {
			"type": "text",
			"analyzer": "autocomplete"
		}
	}
}
```
