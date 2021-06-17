# Contents

+ [Overview](#overview)
+ [Search engine](#search-engine)
	+ [Data analysis](#data-analysis)
	+ [Search](#search)
	+ [Data storage](#data-storage)
	+ [Relevance scoring](#relevance-scoring)
	+ [Routing](#routing)
	+ [Replication](#replication)
+ [Requests](#requests)
	+ [Filters](#filters)
	+ [Queries](#queries)
	+ [Pagination](#pagination)
	+ [Fuzzy matches](#fuzzy-matches)
	+ [Partial matches](#partial-matches)
	+ [Examples](#examples)
		+ [Index](#index)
		+ [Document](#document)
		+ [Cluster](#cluster)
	+ [Quiry Lite](#quiry-lite)
+ [Import data](#import-data)
+ [Configuration](#configuration)
+ [Concepts](#concepts)
+ [Hands-on](#hands-on)

# Overview

Elasticsearch is a Java application. Started off as scalable Lucene engine.
Each _shard_ is an inverted index of documents (self-contained Lucene).

Configuration settings can be found:
+ deb - /etc/default/elasticsearch
+ rpm - /etc/sysconfig/elasticsearch

### Terminology

Document is the thing user is searching for. Could be simple text or any
structured JSON data. Every document has an ID and a type.

| DB		| Elasctic	|
|-----------|-----------|
| Tables	| Indexes	|
| Rows		| Documents	|
| Columns	| Fields	|

| Term				| Meaning	|
|-------------------|-----------|
| Index (noun)		| Similar to database in relational database	|
| Index (verb)		| To store a document in an index (noun), similar to INSERT, except repeating action replaces old document	|
| Inverted index	| Similar to index added by relational database (f.e. B-tree index) Elasticsearch and Lucene use inverted index to improve speed of data retrieval	|

### Mapping

Mapping is a schema definition (ES has reasonable defaults, but sometimes
needs to be customized). It defines how JSON documents will be stored and how
the metadata structure. Mapping can be explicit (fields and types are
predefined) or dynamic (automatically defined by ES).

Mapping has "safety zone" that can automatically cast data to the explicitly
stated type, f.e. string to integer. If ES can't cast mismatching types of
fields, then exception is thrown. `index.mapping.ignore_malformed` index
setting can be set to `true` to ignore these kind of errors. Mismatched fields
are going to be set as ignored. Can't handle JSON object (will still throw
error).

+ field types - string, byte, short, integer, float, long, double, boolean,
date

	```json
	"properties": {
		"user_id": {
			"type": "long"
		}
	}
	```

+ field index - if field should be indexed for full-text search - analyzed / not
analyzed / no

	```json
	"properties": {
		"genre": {
			"index": "not_analyzed"
		}
	}
	```

+ field analyzer - define tokenizer and token filter - standard / whitespace /
simple / english / etc

	```json
	"properties": {
		"description": {
			"analyzer": "english"
		}
	}
	```

Mapping explosion is when there is large or unknown number of inner fields. By
default, ES creates a mapping (type) for each field. Flattened data type is
used to combine object with inner fields into one field with type `flattened`.
Adding new field (f.e. through update) doesn't change the mapping. Limitation
is that inner fields are going to be treaded as keywords (no analyzers or
tokenizers can be applied), thus, can be searched only via direct match. To
search for exact inner fields use dot notation.

Index can be closed and opened (PUT request with `_close` or `_open` suffix) to
allow some mapping changes.

Default mapping maximum number of fields is 1000. Can be changes with
`index.mapping.total_fields.limit` setting.

### Elasticsearch 7

+ concept of document type is deplicated
+ Elasticsearch SQL is _production ready_
+ changes in configuration defaults
+ Lucene 8
+ several X-Pack plugins now included in ES
+ bundled Java runtime
+ cross-cluster replication
+ Index Lifecycle Management (ILM)
+ High-level REST client in Java (HLRC)
+ and more

# Search engine

+ efficient data indexing
+ analyzing data
	
## Data analysis

+ character filtering
+ tokenization
+ token filtering

Understanding patterns, such as URLs, emails, hashtags, currencies, etc.

F.e. `<h1>The quick brown fox jumped over the lazy dog</h1>` would be
reformatted to `[quick] [brown] [fox] [jump] [lazy] [dog]`. Applied steps would
be _HTML char filter_, _standard tokenazer_, _lowercase tokenizer filter_,
_stop-work token filter_ and _snowball token filter_.

### Character filtring

Character filters clean up text before tokenazation, f.e. remove HTML tags or
replace `&` by `and`.

### Tokenization

Splitting text into words (understanding word boundaries) or individual terms.
Simple version is splitting based on white spaces and punctuation.

### Token Filtering

Token filters can change terms (f.e. lowercase of remove plural), remove terms
(f.e. stopwords such as _a_ and _the_) or add terms (f.e. add synonym jump to
leap).

+ stemming
+ casting to lowercase
+ adding synonyms
+ stepwords

Stemming is the process of reducing inflected (or sometimes derived) words into
their stem, base or root form. F.e. conjunctions, plurals, etc. Ways to find
stem:
+ lookup tables
+ suffix-stripping
+ lemmatization

## Search

Type `text` allows partial matching and use of analyzers, while `keyword` type
allows only exact match.

### Examples

+ partial match

	`GET /${index name}/_search`

	```json
	{
		"query": {
			"match": {
				"title": "Star Trek"
			}
		}
	}
	```

## Data storage

### Inverted indexing

Data structure that stands at the core of any search engine, similar to the
physical index of a book.

2 main components:
+ term dictionary - sorted list of items that occur in a give field across a 
set documents
+ postings list - the list of documents that contain the given term

### Parent child relationship

To allow such relationship an index should have appropriate mappings. The
following mapping sets `franchise` as parent and `film` as child.

```json
{
	"mappings": {
		"properties": {
			"film_to_franchise": {
				"type": "join",
				"relations": {"franchise": "film"}
			}
		}
	}
}
```

Each document now has to set corresponding properties. Examples below set
parent and child.

```json
{ "create" : { "_index" : "series", "_id" : "1", "routing" : 1} }
{ "id": "1", "film_to_franchise": {"name": "franchise"}, "title" : "Star Wars" }
{ "create" : { "_index" : "series", "_id" : "260", "routing" : 1} }
{ "id": "260", "film_to_franchise": {"name": "film", "parent": "1"}, "title" : "Star    Wars: Episode IV - A New Hope", "year":"1977" , "genre":["Action", "Adventure", "Sci-Fi"] }
```

Example search query for retrieving all children of specified parent

```json
{
	"query": {
		"has_parent": {
			"parent_type": "franchise",
			"query": {
				"match": {
					"title": "Star Wars"
				}
			}
		}
	}
}
```

Search query to find the parent of specified child

```json
{
	"query": {
		"has_child": {
			"type": "film",
			"query": {
				"match": {
					"title": "the force awakenes"
				}
			}
		}
	}
}
```

## Relevance scoring

[TF/IDF](https://en.wikipedia.org/wiki/Tf-idf/), term frequency - inverse
document frequency, is a numerical statistic that is intended to reflect how
important a word is to a documents in a collection or corpus. Used in
Elasticsearch (prior 5.0).
+ the more often a terms appears in a field (given document), more relevant
(term frequency)
+ the more often a terms appears in inverted index (all documents), less
relevant (inverted document frequency)
+ the longer the field, the less relevant each terms is (field length norm)

[BM25](https://en.wikipedia.org/wiki/Okapi_BM25). Default in Elasticsearch 5.0.

## Routing

All data lives in a primary shard. Any particular document is only located in
one of shards. Routing is the process of determining which shard the document
will reside in. __shard = hash(routing) % number_of_primary_shards__. All
document APIs (get, index, delete, bulk, update) accept a routing parameter.
Also particular field can be set as routing parameter.

This is the reason why number of shards can not be updated dynamically.

## Replication

In a multi-node environment client sends requests to _node1_ (f.e.), which
determines where document belongs (which shard) from it's __id__. It then sends
request to that primary shard (may be located on another node) and the shard
executes the request. On success the primary shard sends the same request to
it's replicas (which may be located on other nodes) and waits for their success
status. At the end the success is reported to the client.

+ sync (default) - the primary shard waits for successful responses from the
replica shards before returning its response
+ async - the primary shard returns success after its own execution; replica
requests are still sent, but result will not be known

# Requests

ES server interacts with the client via REST APIs. Append `?pretty` to any
request to get nicely formatted respond.

```shell
# VERB - HTTP method, GET, POST, PUT, etc
# PROTOCOL - http or https
# HOST - the hostname of any node in the cluster or localhost for a node on
# local machine
# PORT - default 9200, can be set to different
# QUERY_STRING - any optional query-string parameters, f.e. ?pretty will
# pretty print the JSON
# BODY - a JSON-encoded requrest body (if needed)
$ curl -H "Content-Type: applicaiton/json" -X VERB 'PROTOCOL://HOST/PATH/?QUERY_STRING' -d 'BODY'
```

_Filters_ ask a yes/no question of your data; they are fast and cacheble.
_Queries_ return data in terms of relevance. Filters can be combined inside
queries and vice versa.

## Filters

Wrapped in a `"filter": {}` block.

Some filter types:
| Description	| Example	|
|---------------|-----------|
| filter by exact values	| `{"term": {"year": 2014}}`	|
| match if any values in a list match	| `{"terms": {"genre": ["Sci-Fi", "Adventure"]}}`	|
| find numbers or dates in a given ragne	| `{"range": {"year": {"gte": 2010}}}`	|
| find documents where field exists	| `{"exists": {"field": "tags"}}`	|
| find documents where field is missing	| `{"missing": {"field": "tags"}}`	|
| find documents where field is missing	| `{"missing": {"field": "tags"}}`	|

Combine filters with Boolean logic (_must_, _must_not_, _should_, which is
equivalent of _or_).

```json
{
	"query": {
		"bool": {
			"must": {"match": {"genre": "Sci-Fi"}},
			"must_not": {"match": {"title": "trek"}},
			"filter": {"range": {"year": {"gte": 2015, "lt": 2020"}}}
		}
	}
}
```

## Queries

Wrapped in a `"query": {}` block.

Some types of queries:
| Description	| Example	|
|---------------|-----------|
| returns all documents and is a default, usually used with filter	| `{"match_all": {}}`	|
| searches analyzed results, f.e. full text search; multiple terms will be treated independantly, either can hit	| `{"match": {"title": "star"}}`	|
| runs the same query on multiple fields	| `{"multi_match": {"query": "star", "fields": ["title", "synopsis"]}}`	|
| finds all terms in the right order (phrase matching)	| `{"match_phrase": {"title": "star wars"}}`	|
| _slop_ value represents how far terms can be apart from each other, in either direction; f.e. "quick brown fox" is of slop of 1 for "quick fox" query	| `{"match_phrase": {"title": {"query": "star wars", "slop": 1}}}`	|

Boolean works similar to filter, but results are scored by relevance 

## Pagination

Pagination requires _from_ (from 0) and _size_ parameters.
```json
{
	"from": 2,
	"size": 2,
	"query": {...}
}
```

Deep pagination kills performance (ES server still has to get all results to
find out the ones requested). Also enforce upper bound on how many results can
be returned to users.

Skipping _from_ will default to 0, _size_ - all.

## Sorting

+ URL

	`/{index_name}/_search?sort={field_name}`

+ json data

	```json
	{
		"sort": "year"
	}
	```

Sorting numberical fields is straightforward - just specify the name of the
field to the sort parameter. However, a string field used for full-text search
can't be used for sorting (because it is saved as individual terms). One way to
got around is to create a subfield that is not analyzed (keyword). Full copy of
a text will be saved as a whole in this sub field. Since mapping can not be
changed, this is something to consider before importing data.

```json
{
	"mappings": {
		"properties": {
			"title": {
				"type": "text",
				"fields": {
					"raw": {
						"type": "keyword"
					}
				}
			}
		}
	}
}
```

```json
{
	"sort": "title.raw"
}
```

## Fuzzy matches

Levenshtein edit distance (examples are an edit distance of 1)
+ _substitution_ of characters (f.e. interstellar -> intersteller)
+ _insertions_ of characters (f.e. interstellar -> insterstellar)
+ _deletion_ of characters (f.e. interstellar -> interstelar)

```json
{
	"query": {
		"fuzzy": {
			"title": {
				"value": "intresteller", "fuzziness": 2
			}
		}
	}
}
```

There is also an _auto_ setting for fuzziness:
+ 0 for 1-2 character strings
+ 1 for 3-5 character strings
+ 2 for the rest

## Partial matches

Pretty efficient because of inverse index structure.

```json
{
	"query": {
		"prefix": {
			"year": "201"
		}
	}
}
```

```json
{
	"query": {
		"wildcard": {
			"year": "1*"
		}
	}
}
```

It is possible to simulate query-time search as you type using _match_phrase_prefix_ and _slop_:
```json
{
	"query": {
		"match_phrase_prefix": {
			"title": {
				"query": "star", "slop": 10
			}
		}
	}
}
```

## N-grams

star:
+ unigram: [s, t, a, r]
+ bigram: [st, ta, ar]
+ trigram: [sta, tar]
+ 4-gram: [star]

Edge N-gram are built only at the beginning of each term.

First, create a custom analyzer:
`PUT /{index_name}`
```json
{
	"settings": {
		"analysis": {
			"filter": {
				"autocomplete_filter": {
					"type: "edge_ngram",
					"min_gram": 1,
					"max_gram": 20
				}
			},
			"analizer": {
				"autocomplete": {
					"type": "custom",
					"tokenizer": "standard",
					"filter": [
						"lowercase",
						"autocomplete_filter"
					]
				}
			}
		}
	}
}
```

To test new analyzer run the following:
`GET /{index_name}/_analyze`

```json
{
	"analyzer": "autocomplete",
	"test": "Sta"
}
```

Second, set a mapping for an index (before putting data):
`PUT /{index_name}/_mapping`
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

Third, only use ngrams on the index side (query is handled by standard analyzer
in order not to create multiple terms, while it can match multiple words on the
index side that are analyzed by ngram analyzeranalyzed):
`GET /{index}/_search`
```json
{
	"query": {
		"match": {
			"title": {
				"query": "sta",
				"analyzer": "standard"
			}
		}
	}
}
```

## Autocomplete

_search_as_you_type_ data type

## Examples

+ [Document APIs documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs.html)
+ [Search APIs documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search.html)

### Index

+ create an index

	`PUT /${index name}`

+ get mapping of a given index

	`GET /${index name}/_mapping`

+ set a mapping

	`PUT /${index name}/_mapping`

	```json
	{
		"mappings": {
			"properties": {
				"id": {"type": "integer"},
				"year": {"type": "date"},
				"genre": {"type": "keyword"},
				"title": {"type": "text", "analyzer": "english"}
			}
		}
	}
	```

+ bulk upload

	`PUT /_bulk`

	```json
	{ "create" : { "_index" : "movies", "_id" : "135569" } }
	{ "id": "135569", "title" : "Star Trek Beyond", "year":2016 , "genre":["Action",        "Adventure", "Sci-Fi"] }
	{ "create" : { "_index" : "movies", "_id" : "122886" } }
	{ "id": "122886", "title" : "Star Wars: Episode VII - The Force Awakens", "year":2015 , "genre":["Action", "Adventure", "Fantasy", "Sci-Fi", "IMAX"] }
	{ "create" : { "_index" : "movies", "_id" : "109487" } }
	{ "id": "109487", "title" : "Interstellar", "year":2014 , "genre":["Sci-Fi", "IMAX"] }
	{ "create" : { "_index" : "movies", "_id" : "58559" } }
	{ "id": "58559", "title" : "Dark Knight, The", "year":2008 , "genre":["Action",         "Crime", "Drama", "IMAX"] }
	{ "create" : { "_index" : "movies", "_id" : "1924" } }
	{ "id": "1924", "title" : "Plan 9 from Outer Space", "year":1959 , "genre":["Horror",   "Sci-Fi"] }
	```
+ list indices (not a json response)

	`GET /_cat/indices`

+ delete an index

	`DELETE /${index name}`

### Document

+ retrieve a document

	`GET /${index name}/_doc/${document id}`

+ upload a document

	`POST /${index name}/_doc/${document id}`

	`POST /megacorp/_doc/1`
	```json
	{
		"first_name": "John",
		"last_name": "Smith",
		"age": "25",
		"about": "I like to go rock climbing",
		"interests": ["sports", "music"]
	}
	```

	Index operation automatically creates an index, if one was not created
	before.  and also creates a dynamic type mapping for the specific type if
	one has not yet been created. Good for development stage (probably not for
	producation).  Id is autogenerated, if it is not specified. Related setting
	in `conf/elasticsearch.yml`:
	```yaml
	# disable dynamic creation of mapping for unmapped types
	index.mapper.dynamic: false
	# disable index autocreation
	action.auto_create_index: false
	```

	Repeating action actually updates the document (read below).

+ update a document

	ES document is immutable, thus, every document has a `_version` field. When
	updating existing document, a new document is created with incremented
	`_version` field; the old document is marked for deletion. Attempting to
	index whole document actually updates existing document, while example below
	is used for partial update (one or many fields). If partial updates, doesn't
	actually changed any values of the field, the version isn't updated, while
	posting whole document always increments version.

	`POST /${index name}/_doc/${document id}/_update`

	`POST /megacorp/_doc/1/_update`
	```json
	{
		"doc": {
			"title": "Interstellar"
		}
	}
	```

+ delete a document

	`DELETE /${index name}/_doc/${document id}`

+ search

	`GET /${index name}/_search`

	If no body is specified with the request, all documents of the index are
	returned.

	+ simple example

		```json
		{
			"query": {
				"match": {
					"last_name": "Smith"
				}
			}
		}
		```

	+ more complicated example
		```json
		{
			"query": {
				"bool":{
					"must": {
						"match_phrase": {
							"title": "star wars"
						}
					},
					"filter": {
						"range": {
							"year":{
								"gte": 1980
							}
						}
					}
				}
			}
		}
		```
	+ full text
		+ match one of or both words in any order
			```json
			{
				"query": {
					"match": {
						"about": "rock climbing"
					}
				}
			}
			```
		+ match phrase as a whole
			```json
			{
				"query": {
					"match_phrase": {
						"about": "rock climbing"
					}
				}
			}
			```

### Cluster

[Cluster APIs documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/cluster.html)

+ health

	`GET /_cluster/health`

	Status is one of the 3:
	+ green - all primary and replica shards are active
	+ yellow - all primary shards are active, but not all replica shards are
	active
	+ red - not all primary shards are active

+ Add an index; request below will set 3 shards as primary and each one will
have 1 replica that is total of 3 replicas. Replica shards are not assigned on
the same node as primary shards.

	` PUT /blogs`

	```json
	{
		"settings": {
			"number_of_shards": 3,
			"number_of_replicas": 1
		}
	}
	```

	To add a node to an existing cluster set `cluster.name` setting to the same
	value.

+ change settings

	`PUT /blogs/_settings`

	```json
	{
		"number_of_replicas": 2
	}
	```

## Query Lite

A way to run a query without body, embedding information inside URL. However,
all logical operators have to be URL encoded for use in browser. Good for quick
experimenting (curl tests). Formally called _URI Search_.

F.e. to show movies in `movies` index that have `star` in the title:
`/movies/_search?q=title:star`

# Import data

# Configuration

The number of primary shards can not be changed later. `number_of_replicas`
setting is related to each primary shard, thus, the following configuration
results in 6 shards:
```json
{
	"settings": {
		"number_of_shards": 3,
		"number_of_replicas": 1
	}
}
```

Configuration files are located in `ES_HOME/config` directory:
+ _elasticsearch.yml_ - configure various Elasticsearch modules
+ _loggin.yml_ - configure Elasticsearch logging

Configuration settings can also be set by __JAVA OPTS__ (options with __-D__
prefix) or __getops__ as parameters to elasticsearch command (higher priority
than configurations in the above mentioned files):
```shell
$ elasticsearch -Des.network.host=10.0.0.4 --node.name=my-node
```

| Option name	| Description	|
|---------------|---------------|
| cluster.name	| default is elasticsearch; used to identify cluster, f.e. add new nodes	|
| node.name		| can be skippied (will be autogenerated), better to set	|
| node.master, node.data	| default is true for both - eligible to be master or eligible to store data; good idea to separate responsibilities and let one node to be _coordinator_ (master) and the other to store data; neither is good, if intended use is "search load balancer" (fetching results from nodes, aggregating results, etc) |

### Index

Index level setting can be set per index and can be either _static_ (can be
set at index creation time or on closed index) or _dynamic_.

| Option name	| Description	|
|---------------|---------------|
| index.number_of_shards	| default is 5; number of shards (splits) of an index	|
| index.number_of_replicas	| default is 1; number of copies of an index; on a single node the cluster status will always be yellow, as there is no other node to assign replicas to	|
| index.refresh_interval	| default is 1s; how often to perform refresh operations (making recent changes to the index visible to search); -1 is to disable refresh; increasing refresh intervals increases ES overall throughput	|

### Transaction log

Each shard has a transaction log (write ahead log) associated with it. Requests
are buffered to that log based on configurations below and then flushed
(commited) to hard disk whenever any of the conditions is met. 

| Option name	| Description	|
|---------------|---------------|
| index.translog.flush_treshhold_ops	| default is unlimited; after how many operations to perform a flush	|
| index.translog.flush_treshhold_size	| default is 200mb; once translog hits this size perform a flush	|
| index.translog.flush_treshhold_period	| default is 30m; period with no flush happening to force a flush	|
| index.translog.interval	| default is 5s; how often to check if flush is needed, randomized between the interval value and 2x that value	|

### Routing

Could be used when a node needs maintanance - set allocation to `none`, turn off
the node, make changes, start the node, set allocation back to default, `all`.

| Option name	| Description	|
|---------------|---------------|
| index.routing.allocation.enable	| default is `all`, other options are `primaries`, `new_primaries`, `none`; enabled shard allocation for a specific index	|

### Slowlog

Slow log configurations can set time limits to determine if request should be
logged as slow request. This logs are placed into a dedicated log file.

| Option name	| Description	|
|---------------|---------------|
| index.search.slowlog.threshold.query.warn	| default is `10s`	|
| index.search.slowlog.threshold.query.info	| default is `5s`	|
| index.search.slowlog.threshold.query.debug	| default is `2s`	|
| index.search.slowlog.threshold.query.trace	| default is `500ms`	|
| index.search.slowlog.threshold.fetch.warn	| default is `1s`	|
| index.search.slowlog.threshold.fetch.info	| default is `800ms`	|
| index.search.slowlog.threshold.fetch.debug	| default is `500ms`	|
| index.search.slowlog.threshold.fetch.trace	| default is `200ms`	|

### Path to components

| Option name	| Description	|
|---------------|---------------|
| path.conf		| path to directory that contains _elasticsearch.yml_ and _loggin.yml_ files	|
| path.data		| path to directory where to store index data for this node; can optionally specify more than one location (separate by commas), causing data to be stripped across the locations, favouring those with most free space	|
| path.work		| path to temporary files	|
| path.logs		| path to log files	|
| path.plugins		| path to where plugins are stored	|

### Network

By default, Elasticsearch is binded to `0.0.0.0` address and listens on ports
9200-9300 for HTTP traffic and on 9300-9400 for node-to-node communication.
Range is specified as in case the default port is found to be already in use,
Elasticsearch increments by one and tries the next port until free one is
found.

Elasticsearch can make use of two host addresses - `bind_host` is used for
communicating with outside world, while `publish_host` is used by other nodes
for internal communication. F.e. cloud setup can make use of 2 network
interfaces for internal and external communications.

| Option name	| Description	|
|---------------|---------------|
| network.bind_host	| 192.168.0.1	|
| network.publish_host	| 192.168.0.1	|
| network.host	| set both settings above	|
| transport.tcp.port	| bind port, defaults to 9300-9400
| https.port	| 9200	|
| https.enabled	| `false` to disable completely	|


# Concepts

## Concurrency

Each document holds `_seq_no`(sequence number) and `_primary_term`(primary shard
that owns that sequence) fields instead of single `_version` field. On update
request a client can specify the sequence number and primary term fields that
it intends to update. Sequence number is then incremented and any other requests
with the old value are denied. Use `retry_on_conflicts=N` to automatically
retry.

+ manually set fields

	`PUT /${index name}/_doc/{document id}/?if_seq_no=${sequence number}&if_primary_term=${primary term}`

+ set automatic options

	`PUT /${index name}/_doc/{document id}/_update?retry_on_conflicts=5`

# Hands-on

[Data sets for experimenting](https://grouplens.org/datasets/movielens/)

# Questions

+ match phrase with target value "start trek beyond", query "beyond star" and slop of 3 - why does it make a hit?
