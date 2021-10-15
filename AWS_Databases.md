# Content

+ [RDS](#relational-database-service)
	+ [Aurora](#aurora)
+ [DynamoDB](#dynamo-database)
+ [Redshift](#redshift)
+ [Database Migration Service](#database-migration-service)
+ [ElastiCache](#elasticache)
	+ [Redis](#redis)
	+ [Memcached](#memcached)
+ [Other services](#other-services)

EC2 installation can be used if client needs control over environment or if
particular solution isn't certified in AWS yet or if other tools are being
used.

# Relational Database Service

Supports MySQL, PostgreSQL, MariaDB, Oracle Database, Microsoft SQL Server, and
`Aurora`.

Managed service features:
+ automated provisioning, OS patching
+ continuous backups
+ monitoring dashboards
+ read replicas
+ multi-AZ setup
+ scaling capability both vertical and horizontal
+ storage options - general purpose or IOPS SSD

Storage Auto Scaling - automatically increases storage dynamically. Maximum
storage threshold must be set. Scaling is triggered when:
+ free storage is less than 10%
+ low storage lasts at least 5 minutes
+ 6 hours passed since last modification

### Replication

`RDS` can have up to 5 read replicas in the same AZ, different AZ or different
region. No network costs, if replica is within the same region. Replication is
__ASYNC__, which provides eventual read consistency. Application must update
connection string to leverage read replicas. Can be used for additional
reporting or analytical application that makes just read requests.

---

### Multi-AZ

Used for disaster recovery. Application is provided with one DNS name that
supports automatic failover. __SYNC__ replication is used with a standby
database in a different AZ (both writes must happen for a request to be
successful). Read replica can be set up as multi-AZ for disaster recovery.

Multi-AZ can be enabled afterwards and does not require no downtime - primary
database creates a snapshot, which is then restored in the new standby
database, after which databases get in sync.

---

### Backup

Automatically enabled:
+ daily full backup (during maintenance window)
+ transaction logs (every 5 minutes)

Retention is 7 days by default, but can be set up to 35 days.

Backup can be triggered manually by user (database snapshot), in which can
retention can be set to any value.

---

### Security

Encryption at rest can be set for both master and read replicas using `KMS` -
must be defined at launch time. If master is not encrypted, read replicas can
not be encrypted. Transparent Data Encryption (TDE) is available for Oracle and
SQL Server.

Snapshot's encryption setting is the same as the database's. However,
unencrypted snapshot can be copied over to encrypted snapshot. To encrypt a
database, restore new database from the encrypted snapshot, migrate application
to new instance and delete old one.

Encryption in transit is done via SSL. To enforce SSL:
+ PostgreSQL - set `rds.force_ssl` to 1 in `RDS` Console (parameter group)
+ MySQL - run the following command
	```sql
	GRANT USAGE ON *.* TO 'mysqluser'@'%' REQUIRE SSL;
	```

`Security Groups` are used to control traffic in/out of database.

`IAM` authentication allows user credentials to be managed through `IAM` users
and roles. Works with PostgreSQL and MySQL. Authentication token (lifetime of
15 minutes) obtained from `RDS` is used instead of password to access database.

---

### Pricing

Pricing points:
+ instance type and size
+ storage size
+ data transfer out between AZs and regions
+ backup storage

Payment options:
+ on-demand
+ reserved instances - 1 or 3 year term (up to 69% saving)

## Aurora

`Aurora` - most managed relational database option (compatible with MySQL and
PostgreSQL). Provides data replication (6 locations across 3 AZs), up to 15
read replicas (one master node taking write requests), continuous backup to
`S3`, point-in-time recovery (from a specific period).  Generally faster and
cheaper (at scale, initially more expensive for about 20% than RDS) than MySQL
and PostreSQL. Storage automatically grows in increments of 10GB up to 128TB.

Provides writer DNS endpoint (that points to the master) and reader endpoint
(connection load balancing).

Read replicas can have an auto-scaling.

Read replicas can have instances of different types. Custom endpoint can be
created to only connect to a subset of replicas. Reader endpoint is generally
not used after defining custom endpoints.

Serverless option includes automated instantiation and auto-scaling based on
actual usage. Good for infrequent, intermittent or unpredictable workloads.

Multi-master feature allows every node to do R/W operation (immediate failover
for write node). Client is provided with multiple connections, so than another
one can be used in case of failure.

Global Aurora provides up to 5 secondary (read-only) regions (up to 16 read
replicas per region), while only primary region is able to serve write
requests. Replication lag is less than 1 second. In case of failure another
region can be promoted to primary.

Integrated with ML services: `SageMakes` and `Comprehend`. Enables adding
ML-based predictions via SQL queries.

Backtrack feature - restore data at any point of time without using backups.

# Dynamo Database

Non-relational, NoSQL database.

Serverless, automatically scalable.

Distinctive features:
+ flexible structure
+ less complex queries
+ low latency

Supported features
+ transactions
+ global tables
+ encryption
+ evolving schema
+ integrations with Lambda

Configuration choices:
+ partition key - used to to store data on different nodes (affects
  performance); the goal is to choose keys that would evenly distribute all
  data
+ secondary indexes
+ capacity modes
	+ default (provisioned) - specify anticipated amounts of write/reads and
	  pay monthly amount no matter if actual numbers are the same; autoscaling
	+ on-demand - pay on operations

### Pricing

__On-demand__ model charges for data reads and writes at the end of a month.

__Provisioned capacity__ model allows clients to purchase read and write
capacity beforehand. If application uses all available stock, AWS throttles
further requests, until more capacity is purchased. __Reserved capacity__ is
available as 1 or 3 year term commitment.
+ write capacity unit (WCU) - 1KB per second
+ read capacity unit (RCU) - 4KB strongly consistent read per second; amount
	to purchase depends on desired level of consistency (from less to more):
	eventual, strong, transactional

Global secondary indexes need their own capacity units. Global tables also need
additional capacity units.

Storage is charged at a GB per month basis.

# Redshift

Data warehousing service.

Can be used for data analytics (historical analysis as opposed to operational
analysis). Collect data from many sources and understand relationships and
trends in the data.

`Redshift Spectrum` - enable querying of exabytes of data in `S3`.

Provides large scale analytics and queries across warehouse or data lake in `S3`.
Can scale up to petabytes.

Available node types (can be changes afterwards):
+ dense compute
+ dense storage (more economical)

# Database Migration Service

Homogeneous migration (databases of the same type). Source can be on-prem, `EC2`,
or `RDS`, target can be `EC2` or `RDS`.

Heterogeneous migration (different type) first uses `Schema Conversion Tool` to
convert source schema and code, then migrates the data.

Can also be used for development and test database migrations (copy production
data for testing), database consolidation (many dbs into one), continuous
database replication.

# ElastiCache

Caching layer for databases - Memcached or Redis flavor.

Patterns:
+ lazy loading - all read data is cached, can become stale
+ write through - add or update data when it is written to database
+ session store - store temporary data with TTL

Uses cases:
+ stateless application - save user session data
+ reduce read intensive load from database - check cache first, if data is
  there (cache hit), retrieve it, if not (cache miss), retrieve from database
  and save in cache

## Redis

Features:
+ multi-AZ with auto-failover
+ read replicas
+ data durability using AOF persistence
+ backup and restore
+ SSL

`Sorted sets` - guarantees uniqueness and element ordering; each time new
element is added is it ranked in real time. Applications can avoid implementing
ordering logic and use Redis's feature.

`Auth` - enable password/token authentication.

## Memcached

Features:
+ multi-node architecture with sharing of data
+ multi-threaded

Provides SASL-based authentication..

# Other services

Database solutions:
+ [DocumentDB](#documentdb)
+ [Neptune](#neptune)
+ [QLDB](#quantum-ledger-database)
+ [Managed Blockchain](#managed-blockchain)
+ [SimpleDB](#simpledb)

Database acceleration solutions:
+ [DAX](#dynamodb-accelerator)

### DocumentDB

MongoDB compatible NoSQL database.

Good for content management, catalogs, or user profiles

---

### Neptune

Graph database.

Good for social networking and recommendation engines

---

### Quantum Ledger database

Immutable ledger.

Generally used for supply chain, banking, financial records.

---

### Managed BlockChain

---

### SimpleDB

NoSQL database.

Generally used for smaller workloads. Provides flexible queries, as it is
automatically indexes all item attributes.

Limitation com compared to `DynamoDB`:
+ storage up to 10 GB
+ limited request capacity
+ managing partitioning for additional space is on customer

---

### DynamoDB Accelerator

DynamoDB native caching layer.
