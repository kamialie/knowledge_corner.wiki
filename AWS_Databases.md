# Content

+ [RDS](#relational-database-service)
+ [Dynamo Database](#dynamo-database)
+ [Redshift](#redshift)
+ [Database Migration Service](#database-migration-service)
+ [Other services](#other services)

EC2 installation can be used if client needs control over environment or if
particular solution isn't certified in AWS yet or if other tools are being
used.

# Relational Database Service

Default choice in most cases. Supports complex queries. Provides consistent
transactions.

Some supported databases provide:
+ multi-AZ
+ read replicas
+ encryption
+ automatic backups and snapshots

Configuration choices:
+ instance type
+ storage type
+ network setup

`RDBMS` (Relational Database Management System)

AWS supports MySQL, PostgreSQL, MariaDB, Oracle Database, Miscrosoft SQL Server,
and Aurora.

`RDS` - database service that offers automated patching, backups, redundancy,
failover, and disaster recovery. Launches into VPC and supports deployments
across multiple AZs. Provides general purpose SSD and IOPS SSD options for
volume.

`Aurora` - most managed relational database option (compatible with MySQL and
PostgreSQL); offers data replication (6 locations), up to 15 read replicas,
continuous backup to `S3`, point-in-time recovery (from a specific period).

# Dynamo Database

`DynamoDB` is a non-relational, NoSQL database; serverless, automatically
scalable.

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

# Redshift

Data warehousing service that can be used for data analytics (historical
analysis as opposed to operational analysis). Can collect data from many
sources and understand relationships and trends in the data.

`Redshift Spectrum` - enable querying of exabytes of data in `S3`.

Provides large scale analytics and queries across warehouse or data lake in S3.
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

# Other services

Database solutions:
+ DocumentDB
+ Neptune
+ QLDB
+ Managed Blockchain
+ SimpleDB

Database accelaration solutions:
+ ElastiCache
+ DAX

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

### ElastiCache

Caching layer for databases - Memcached or Redis flavor.

---

### DynamoDB Accelerator

DynamoDB native caching layer.
