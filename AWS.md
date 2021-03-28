+ [Overview of AWS](https://d1.awsstatic.com/whitepapers/aws-overview.pdf)
+ [Infrastructure map](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/)
+ [Tools to build on AWS](https://aws.amazon.com/tools/)

5 pillars of well-architected framework:
+ operational excellence - bringing business value, continuously improving
processes and procedures (f.e. automating deployment, operations as code, small
frequent reversible changes)
+ security - data integrity check, encryption (in transit, at rest), automating
best practices
+ reliability - recovery planning (EC2 failure, DynamoDB disruption), dynamic
scaling
+ performance efficiency - using compute resources efficiently to meet system
requirements and maintain efficiency as demand and technology evolve (f.e. using
right EC2 type, using serverless)
+ cost optimization - adopting consumption models, using managed services

`Well-Architected Tool` - framework to evaluate 5 pillars.

[Six advantages of cloud computing](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)

# Contents

+ [Compute](#compute)
	+ [EC2](#ec2)
	+ [Elastic Beanstalk](#elastic-beanstalk)
+ [Networking](#networking)
	+ [Elastic Load Balancing](#elastic-load-balancing)
	+ [Virtual Private Cloud](#virtual-private-Cloud)
	+ [CloudFrount](#cloudfront)
	+ [Route 53](#route-53)
+ [Storage](#storage)
	+ [Elastic Block Store](#elastic-block-store)
	+ [Elastic File System](#elastic-file-system)
	+ [Simple Storage Service](#simple-storage-service)
+ [Databases](#databases)
	+ [Relational Database Service](#relational-database-service)
	+ [Dynamo Database](#dynamo-database)
	+ [Redshift](#redshift)
	+ [Database Migration Service](#database-migration-service)
+ [Data](#data)
+ [Security](#security)
	+ [IAM](#iam)
+ [Monitoring](#monitoring)
	+ [CloudWatch](#cloudwatch)
	+ [CloudTrail](#cloudtrail)
+ [Management](#management)
	+ [CloudFormation](#cloudformation)
	+ [Config](#config)
	+ [Systems manager](#systems-manager)
	+ [Control tower](#control-tower)
+ [App integration](#app-integration)
	+ [SQS and SNS](#sqs-and-sns)
+ [Serverless](#serverless)
+ [Pricing and support](#pricing-and-support)
+ [Development](#development)
+ [Other](#other)
	+ [Migration](#migration)
	+ [Snow](#snow)
	+ [Disaster recovery](#disaster-recovery)
+ [CLI](#cli)
+ [Learning and certification](#learning-and-certification)

# Compute

[Compute services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/compute-services.html)

`LightSail` - preconfigured OSs, web apps, and development stacks. Popular
choices are Wordpress, Windows OS, Ubuntu, Node.js.

## EC2

`EC2` (Elastic Compute Cloud) - virtual machine manager.

`AMI` (Amazon Machine Image) - OS image that serves as a base to vm instance.
The basic and free of charge is Amazon Linux AMI(outdated).

[Instance types](https://aws.amazon.com/ec2/instance-types/):
+ general purpose
+ compute optimized
+ memory optimized
+ accelerated computing (f.e. GPU, good for machine learning)
+ storage optimized

2 kinds of `EC2` root device type (storage):
1. Instance store - hard disk on host (lost if vm is shut down)
2. `EBS` - network drive

`EC2` pricing models
| Option		| Description	|
|:--------------|---------------|
| on demand		| pay as you go, no payment for stopped or terminated instances	|
| savings plan	| reduced costs by committing to a consistent amount of compute usage of 1 or 3 year term; applied automatically, regardless of instance family, type, size, tenancy, region; also applies to `Fargate` and ` Lambda`	|
| reserved instances	| standard, convertible (1 or 3 year term) or scheduled (1 year term); requires management and applies to specific instance (do not require a consistent amount of compute usage); include 3 options - all upfront, partial upfront and no upfront	|
| spot instance	| bid if available (spare servers), may terminate with 2 minute notice	|
| dedicated host| physical servers for clients to use	|

Reserved instances vs savings plan comparison:
+ [cloudhealthtech](https://www.cloudhealthtech.com/blog/reserved-instances-vs-aws-saving-plans)
+ [gorillastack](https://www.gorillastack.com/blog/cost-optimization/aws-savings-plans-reserved-instances/)

`EC2` tenancy:
+ dedicated
	+ dedicated instance - your EC2 stay on host that is only used by you
	(physical host may change)
	+ dedicated host - you get physical host
+ multi-tenant

`Elastic IP` - static IP that can be attached to any vm (don't pay if attached
to a running instance??)

Termination protection - toggle in `Actions->Instance settings->Change
 Termination Protection` that disables the confirmation button on termination
command (extra layer, bla-bla).

Metadata is accessible inside an instance in the following url(can also append
individual tag to access the value):
```shell
$ curl http://169.254.169.254/latest/meta-data/
```

To enable access to other aws resources attach roles with corresponding
permissions (`Actions->Instance settings->Attach/Replace IAM Role`)

### Auto scaling group

Defines min, max, and desired number of instances. Performs health checks on
each instance. Exists within one or more AZs in a single region. Works with
on-demand and spot instances. Launch template defines instance configuration.

Auto scaling types:
+ dynamic - respond to changing demand
+ predictive - scheduled spin up of the right number of instances

### CloudWatch agent

`CloudWatch` provides some default metrics for monitoring `EC2`, but setting up
an agent on an instance adds more metrics.

+ [quick start](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/QuickStartEC2Instance.html)
+ [installation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent-on-EC2-Instance.html)
+ [configuration](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create-cloudwatch-agent-configuration-file-wizard.html)

```shell
# Start the agent
$ sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s
```

## Elastic Beanstalk

Platform for scaling and deploying web apps and services; given code and
configuration settings the service deploys the resources necessary to perform:
capacity adjustment, load balancing, automatic scaling, app health monitoring
(free); `EC2` customization is available.

# Networking

`AWS Outposts` - Amazon installs fully operational mini region inside customer's
building.

`API Gateway` - fully managed API management service; provides monitoring and
metrics on API calls; supports both `VPC` and on-premise private applications.

`Global Accelerator` - networking service that sends your user's traffic
through AWS's global network infrastructure, improving network performance by
60%. Utilizes `Edge locations` and uses IP based resolution instead of DNS.
Overall similar to `CloudFront`, thus, uses cases are:
+ non-HTTP protocol
+ static IP is required
+ instance failover (best fail-tolerance)

## Elastic Load Balancing

Operates on a regional level.

Provides:
+ spread load
+ expose single point of access
+ handle failures (healthcheck)
+ ssl termination (talks https to clients and http to backend)
+ enforce stickiness cookies
+ separate public from private traffic

types:
+ Classic LB (2009, v1)
+ Application LB (2016, v2)
+ Network LB (2017, v2)

Application LB (layer 7) allows to load balance multiple HTTP applications across
machines (target groups) or multiple applications on the same  machine
(containers). Load balancing can be done based on route or hostname in URL.
Great for micro-services and container-based application. ALB supports HTTP/S and
websocket protocols. Applications don't see real IP of the client, it is rather
inserted as a `X-Forwarded-For` header.

Network LB (layer 4) forwards TCP traffic, support for elastic IP, highest
performance.

Load balancers (any type) have a static host name (do not resolve underlying IP).
LB 503 error indicates capacity issue or no registered targets. At connection
error check security groups.

Integrates with `EC2`, `ECS` and `Lambda`.

---

## Virtual Private Cloud

[Virtual Private Cloud](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

AWS default `VPC`s has /16 (65536 hosts) subnet mask. Default subnets have /20
(4096 hosts) mask. `VPC` can span multiple availability zones, but subnet is
always mapped to a single one. Subnets are required to launch resources on the
VPC. One `VPC` can have multiple and different type of gateways.

Classless Inter-Domain Routing (CIDR) is simply an IP range based on masks.

For public networking Internet Gateway must be present in the VPC. Custom `VPC`
doesn't come with internet gateway, thus, needs to be created by the user. Route
table should point to the internet gateway. IGW requirements:
+ internet gateway must be attached to VPC
+ instances must have either public or elastic IP
+ subnet route table must point to the internet gateway
+ network access control and security groups rules must be configured to allow
in/out traffic

Every subnet must be associated with a route table (only one); route table can
have multiple subnets associated with it. Every subnet must be associated with
an `ACL` (only one), if not, it is associated with default `ACL`. `ACL` can have
multiple subnets associated with it.

`Virtual private gateway` - is used to establish VPN connection with resources
inside VPC.

`VPC peering` is enabling resources from one VPC to communicate with another VPC.
Possible between accounts too. Must not have overlapping IP ranges and must be
located in the same region.

`Direct Connect` - private dedicated fiber connection from customer data
center to AWS (physical connection).

`VPN` - creates an encrypted tunnel into `VPC`. Can be used to connect data
center or individual machines.
+ site-to-site - provide customer side and AWS side gateway addresses.
+ client

---

### NAT

NAT device is used to provide internet access to resources in private subnet
(but prevent internet from initiating access).
+ NAT gateway (recommended)
+ NAT instance (runs as an instance in your subnet)

NAT gateway must be launched in public subnet (to have internet access) and have
an elastic IP (can be selected at launch time). Then update route table of
private subnet to direct traffic to NAT gateway.

---

### Security group and ACL

[Security group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
allows all outbound and denies all inbound traffic by default. Works at the
instance level; one instance can belong to multiple security groups. Rules are
only permissive. `SG` are stateful (response traffic for outbound request is
always allowed, regardless of inbound rules). Good practice to maintain separate
security group for SSH access. `time out` response most likely means it is a
`SG` issue, while `connection refused` means it is an application issue. Other
`SG`s can be referenced as a source when setting a `SG` - that means instances
that have that `SG` attached are authorized to access newly created `SG`.

[Network ACL](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
(Access Control List) - optional security for VPC that acts as a
firewall for one or more subnets. Sits between subnet and route table. Default
`ACL` allows both inbound and outbound traffic, while custom `ACL` by default
denies both inbound and outbound traffic. Non-matching traffic is denied by
explicit deny rule. `Star` (asterisk) rule means if traffic doesn't match any
other rule, it is denied; this rule can not be removed. `ACL` is a list of
numbered rules, which are applied from lowest to highest (recommended increment
is 100, so that there is space for other rules to add later); when lower number
rule is matching, it is immediately applied, regardless of higher numbered
rules. `ACL` is stateless - responses for outbound traffic are subject to
inbound rules.

It is recommended to use `SG`s for white-listing traffic and `ACL`s for
blacklisting traffic.

`Elastic IP` has associated costs, if it is not attached to a resource.

## CloudFront

Content Delivery Network (CDN) service. Caches data closer to customers (in
`Edge location` facilities). Edge locations also run `Route 53` (DNS service).

## Route 53

Functions:
+ domain registration
+ domain name system
+ health check for wep app
+ auto naming of service discovery

---

# Storage

`EC2` instance with `instance store volumes` loses all data when it is stopped
or terminated (as `instance store volumes` are physically attached to the host
of the VM).

Kerberos is a network authentication protocol that uses secret-key cryptography
to provide authentication of credentials sent over the network.

`Storage gateway` - connects on-premises storage with AWS storage solutions
(on premises VM that acts as a gate between AWS and corporate users)
+ file based - files are stored as objects in `S3` (one-to-one representation),
asynchronously updated; local latency, local cache
+ volume based - operates with blocks of files, acting as virtual hard disk
(`EBS` snapshots)
	+ stored volume - complete copy on premises, sending incremental backups to
	  AWS
	+ cached volume - recently accessed data on-premises, complete copy on AWS
+ tape based - Glacier family; enables tape backup processes to store to cloud
on virtual tapes

`DataSync` - automated data transfer service; uses agent deployed as a VM in
local network. Integrates with `S3`, `EFS`, `FSx for Windows File Server`. Uses
AWS custom protocol and optimizations. Charges per GB transferred.

## Elastic Block Store

[EBS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volumes.html)
are virtual hard drives (block-level storage volumes) that can be attached
to `EC2`. Objects are stored in small blocks, thus, changes are applied only to
a changed block, and no full re-upload is needed, as in object storage. Multiple
`EBS`s can be attached to one instance. `EBS` volume is an AZ level resource,
thus, `EC2` must be in the same AZ to be able to attach to it. Does not
automatically scale. Automatically replicated within its AZ. Can scale to
support petabytes of data.

AWS allows to take incremental
[snapshots](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html)
of the `EBS` volumes that serve as a backup, if `EBS` gets corrupted.

Volume types:
+ general purpose SSD
+ provisioned OIPS SSD - high performance, low latency apps
+ throughput optimized HDD - frequently accessed data
+ cold HDD - less frequently accessed data

## Elastic File System

[How it works](https://docs.aws.amazon.com/efs/latest/ug/how-it-works.html)

Fully managed NFS file system, designed for Linux workloads (regional resource).
Multiple instances can access (read/write) `EFS` at the same time. Automatically
scales up or down. Provides configurable lifecycle data rules.

Storage classes:
+ standard
+ infrequent access

Can be accessed through `Direct Connect` as well.

`FSx` - fully managed native Windows file system.

## Simple Storage Service

`S3` is an object storage. Each object consists of data and metadata (can add
custom metadata at the time object is stored). Also each object has a unique key
that identifies it within a bucket. By default all `S3` are private. 

Bucket (`S3`) policy can be used to fine grand access to objects inside.

Use cases:
+ infrastructure hosting video, photo, music
+ data backup and storage for other services (`EBS` snapshots, `AMI` templates);
`EBS` snapshots are saved to `S3` by default
+ host web site static content
+ app installers that clients can download

`S3` only offers eventual consistency for overwrite PUTS (updated) and DELETES.

S3 bucket is available in a single region, chosen at the time of creation. The
name must be unique throughout Amazon.

`S3 Transfer Acceleration` enables fast, easy and secure file transfers over
long distances. Uses `CloudFront` - first, data arrives to edge location, then
uses optimized network path to reach `S3`. Additional charges apply. Only bucket
owner can enable transfer acceleration on the bucket; the name of the bucket
must be DNS compliant and do not contain periods. As soon as it is enabled,
clients can use accelerate endpoint - `<bucker_name>.s3-accelerate.amazonaws.com`.

Data in transit is automatically encrypted (SSL/TLS).

Data at rest encryption:
+ server-side - by AWS to encrypt data before saving it in S3; default
encryption can be set on a bucket, Amazon S3-managed keys (SSE-S3) or AWS
KMS-managed (SSE-KMS) keys can be used to encrypt objects; objects that existed
before encryption was enabled, will not be encrypted; if cross-region
replication is enabled and source bucket is encrypted using SSE-S3 or SSE-KMS,
the replica bucket will use the same encryption (if source has no encryption,
replica can still enable its own)
+ client-side - encrypt data before sending to S3 (client manages the tools
used)

`S3` bucket policy specifies allowed actions for principles on a bucket level.
ACLs can grant access on bucket or object level. Least privileged access is
granted in the event of conflicts. Disable permissions that block public ACL or
policy adding to grant public access policy or ACL.

### Storage classes

[Docs](https://aws.amazon.com/s3/storage-classes/)

+ frequently accessed objects
	+ `Standard` (default) - frequently accessed data, stored in a minimum of 3
	  AZs
	+ `Reduced redundancy` - non-critical, reproducible data (not recommended,
	  legacy)
+ infrequently accessed objects
	+ `Standard-Infrequent Access`, `Standard-IA` - same as `Standard`, but
	  lower storage price and higher retriaval price (3 AZs)
	+ `One Zone-Infrequent Access`, `One Zone-IA` - only one AZ, less expensive
	+ `Glacier` - archiving data, long-term backup
	+ `Glacier Deep Archive` - the least expensive, even longer retrieval time
	  that `Glacier`
+ `Intelligent-Tiering` - Amazon automatically optimizes frequently and
infrequently accessed objects based on access patterns (moves between `Standard`
and `Standard-IA`, upon activation can then move to archive and deep archive
tiers)

`S3 Glacier` stores archives (base unit of `Glacier`) in vaults (containers).
Vault can be created in AWS Console and need name and region to be specified
(name must be unique within a region). However, files can not be uploaded or
downloaded through Console, and must be done programmatically (CLI, SDK...) or
by life-cycle rules. To upload data, first, archive is created in a vault, then
data is uploaded to this archive (last step is to complete the upload). One
`Glacier` bucket can have multiple vaults, each vault can have multiple
archives. Archive gets an auto-generated ID and can also get optional description
at the upload time. Retrieval is done through request.

Minimum storage duration:
+ `Glacier` 90 days
+ `Glacier Deep Archive` 180 days

`Glacier` data retrieval has 3 options, which differ in retrieval speeds (make a
request, wait for completion notification, download data):
+ expedited - 1-5 minutes, less that 250 MB
+ standard - 3-5 hours
+ bulk - 5-12 hours, petabytes, large amount of data

`Glacier Deep Archive` data retrieval:
+ standard - within 12 hours
+ bulk - with 48 hours

---

### Versioning

Preserves and stores every version of objects. Deletion results in creation of
a delete marker, while object is not really deleted. Deleting a delete marker
effectively restores the object. Overwriting an object creates a new object
with its own unique ID.

Once versioning is enabled it can only be suspended (meaning older version are
still kept in the bucket, but can be explicitly deleted). New uploads are going
to overwrite latest version.

In CLI the oldest version is specified by `versionID` equal to null.

---

### Lifecycle

Lifecycle configuration rules can transition objects to less expensive class,
archive or delete them.

+ transition actions move objects to another class (based on time, based on
usage is provided only by intelligent-tiering)
+ expiration actions delete expired objects

---

### Buckets management

Tagging can be used to categorize `S3` objects for fine-grained permission
control (f.e. grant a user "read-only" permissions on objects with specific
tags), to mark objects for other AWS services (f.e. tag `EBS` volume to create
automated snapshots using `DLM`), to specify objects that life-cycle rules are
applied to; objects inside bucket do not inherit bucket tags.
+ tags can be added to new or existing objects
+ up to 10 tags for object
+ up to 128 unicode characters for key
+ up to 256 unique characters for value
+ both keys and values are case sensitive

---

### Monitoring

`CloudWatch` collected metrics:
+ daily storage metrics for buckets - BucketSizeBytes, NumberOfObjects (free,
once per day)
+ request metrics - f.e. GetRequests, PostRequests, AllRequests, etc (not free)

---

### Costs

+ storage cost - charged hourly (per GB); `Glacier Deep Archive` is the cheapest
option
+ api cost for operation on files - charged per request (read & write); write
is 10 times more expensive
+ data transfer outside AWS region - charged per GB

# Databases

Other options:
+ `DocumentDB` (MongoDB compatible - document database program) - good for
content management, catalogs, or user profiles
+ `Neptune` - graph database; social networking and recommendation engines
+ `Quantum Ledger database` (QLDB) - immutable ledger; supply chain, banking,
financial records
+ `Managed Blockchain`
+ `SimpleDB` - NoSQL database with some limitations compared to `DynamoDB`
(storage up to 10 GB, limited request capacity,	managing partitioning for
additional space is on customer); good use case for smaller workloads and
provides flexible queries, as it automatically indexes all item attributes

Database acceleration
+ `ElastiCache` - caching layer for databases; Memcached or Redis flavor
+ `DynamoDB Accelerator` (DAX) - native caching layer

## Relational Database Service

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

## Dynamo Database

`DynamoDB` is a non-relational, noSQL database; serverless, automatically
scalable.

## Redshift

Data warehousing service that can be used for data analytics (historical
analysis as opposed to operational analysis). Can collect data from many
sources and understand relationships and trends in the data.

`Redshift Spectrum` - enable querying of exabytes of data in `S3`.

## Database Migration Service

Homogeneous migration (databases of the same type). Source can be on-prem, `EC2`,
or `RDS`, target can be `EC2` or `RDS`.

Heterogeneous migration (different type) first uses `Schema Conversion Tool` to
convert source schema and code, then migrates the data.

Can also be used for development and test database migrations (copy production
data for testing), database consolidation (many dbs into one), continuous
database replication.

# Data

`Glue` - managed Extract, Transform, and Load (ETL) service (serverless).
Supports `RDS`, `DynamoDB`, `Redshift`, and `S3`.

`Elastic Map Reduce` (EMR) - big-data cloud processing. Enables big-data
processing on `EC2` and `S3`. Supports popular open-source frameworks and tools
like Apache Spark, Apache Flink, Apache Hive, Apache Hudi, Apache Hbase,
Presto. Operates in a clustered environment.

`Data Pipeline` - data workflow orchestration service across AWS. Also a
managed ETL, supports `S3`, `EMR`, `Redshift`, `DynamoDB`, and `RDS`. Can
integrate on-prem data stores.

`Athena` - service for querying data that is in `S3`. Queries can be written in
SQL. Charges for the amount of data scanned.

`Quicksight` - business intelligent	service enabling dynamic data dashboards.

`CloudSearch` - managed search service for custom apps. Charges per hour and
instance type for underlying infrastructure.

Artificial intelligence
+ `Transcribe` - speech recognition service (converted into text), includes
specific sub-service for medical use, works both in batch and real-time, around
31 languages are supported
+ `Comprehend` - discover patterns in text
+ `Fraud Detector` - discover potential fraudulent online activities
+ `Lex` - build voice and text chatbots

Machine learning
+ `SageMaker` - quickly build, train, and deploy machine learning models at
scale
+ `Textract` - extracts text and data from scanned documents
+ `Augmented AI` (Amazon A2I) - provides built-in human review workflows for
common machine learning use cases, such as content moderation and text
extraction from documents; can also create your own workflows for machine
learning models built on `SageMaker` or any other tools
+ `Rekognition` - image and video recognition deep learning service, can
identify objects in images (and actions for video), can detect specific people
using facial analysis
+ `Translate` - supports around 54 languages, can perform language
identification, works both in batch and real-time

`DeepRacer` - autonomous 1/18 scale race car that you can use to test
reinforcement learning models.

# Security

[Service Control Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html),
(SCP) allows to put restrictions on AWS services, resources, and individual API
calls that users and roles can access. Can be applied to organization root,
individual member account or OU, thus, affecting all users, groups and roles
within an account (in contrast, IAM policies can not be applied to root
account).

`Organizational units` (OU) grouping accounts with similar business or security
requirements. Policies can be attached to OU.

`Artifact` - service that provides on-demand access to AWS security and
compliance reports.
+ `Agreements` - review, accept and manage agreements for an individual or
  all accounts in AWS Organizations
+ `Reports` - provides compliance reports from third-party auditors

`Shield` - service against DDoS attacks.
+ standard - automatically enabled, protects resources from the most common,
frequently occurring types at no cost
+ advanced - paid service providing detailed attack diagnostics (network and
transport layer); can be integrated with `CloudFront`, `Route 53`, `ELB`, `WAF`;
(also provides financial protection against DDoS-related spikes related for
charging of these services, plus `EC2`)

`Macie` - data protection powered by machine learning. Analyzes data stored in
`S3`; detects personal data and intellectual property. Provides dashboards
showing how data is accessed and stored; enables alerts if unusual data access
is detected.

`Key Management Service` (KMS) - service for creating, managing and using
cryptographic keys.

`Cloud Hardware Security Module` (HSM) - is a cloud-based hardware security
module that enables you to easily generate and use your own encryption keys on
the AWS Cloud.

[Web Application Firewall](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)
(WAF) - monitors network requests; works together with `CloudFront` and `EBS`
and has similar functionality to ACLs; protects against common web exploits

`Inspector` - provides advices on best practices by running automated security
assessments (uses agents on resources); use AWS standards or define custom ones
to be followed.
+ network reachability assessment
+ host assessment - up to date patch, common configuration errors

`GuardDuty` - intelligent threat detection for AWS infrastructure and resources
(continuous monitoring of network and account activity).

`Cognito` - managed service that handles authentication and aspects of
authorization for custom web and mobile apps through AWS (`IAM` for
applications). Provides UI components for many platforms. Also enables
controlled access to AWS resources. Has support for identity federation
(Google, Amazon, Facebook, Microsoft Active Directory, SALM 2.0).

`Secrets Manager` - secure way to integrate credentials, API keys, tokens, etc.
Integrates natively with `RDS`, `DocumendDB`, and `Redshift`. Can auto-rotate
credentials. Possible fine-grained access control to secrets.

## IAM

[Docs](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)

| Object	| Description	|
|:---------:|---------------|
| Users		| users or services with unique name or identifier; can belong to multiple groups	|
| Federated users	| existing enterprise users; identity management solution must support SAML 2.0 or one of the AWS's federation samples	|
| Group		| collection of users; one or more policies can be attached to a group	|
| Role		| set of permissions for making AWS service requests; are not associated with users or groups, but rather assumed by trusted entities like users, applications or AWS services (for example, EC2); one or more policies can be attached to a role; external users can access an AWS account using federated identities from corporate directories (Active Directory) or websites (facebook); all previous permissions are abandoned; best practice to use is for granting temporary access	|
| Policy	| documents that explicitly lists permissions; can be assigned to user, group, role, or resource; in case of conflicting policies the least access is preferred	|

### Policy

Structure:
+ `Effect` - allow or deny the following action
+ `Action` - list of service-level action in the `noun:verb` (service:action)
form s3:ListBucket; `NotAction` explicitly matches any actions except specified
ones
+ `Resource` - list of resources within services; `NotResource` parameter works
as an opposite - allow effect will work on all resources, except listed ones,
while deny will all services not listed
+ `Condition` (optional)

`Amazon Resource Name` (ARN) - unique name that every resource has; missing
parameters are assumed to be defaults (f.e. arn:aws:ec2:::instance/instance-id)

Policy types:
+ identity-based
+ resource-based
+ organization service control
+ ACL

Inline policy is directly attached to a resource (modifies resource) and can
not be reused.

Managed policy versioning can save up to 5 versions. If maximum is reached, one
has to be removed explicitly. Newer version becomes the default (can be changed
to previous ones). Default version can not be deleted (first make another one
the default).

Each policy has the following summary structure:
+ policy summary - list of services and summaries of permission defined by the
policy
+ service summary - list of actions and summaries of permissions defined by the
policy for the chosen service
+ action summary - list of resources and associated conditions that apply to
the chosen action

Access Advisor - IAM feature to access policy usage at user, group, role, or
policy level. Shows only the current state. Tracks for 365 days. Overall tool
is good for identifying unused and unnecessary policies.

[Policy simulator](https://policysim.aws.amazon.com) - users have to have
appropriate permissions to use simulator. Can edit policies inside simulator
without affecting actual environment!

Condition operators (not all):
+ `StringEquals`
+ `StringNotEquals`
+ `StringEqualsIgnoreCase`
+ `StringNotEqualsIgnoreCase`
+ `StringLike`
+ `StringNotLike`

Policy condition consists of key (not case-sensitive) and value
(case-sensitive).

Permission boundary is an advance IAM feature that sets a limit on the maximum
that a user or role can have. Can only be in a form of managed policy.
Principals final permissions are identified by overlapping of actual policies
and boundary.

# Monitoring

## CloudWatch

[Docs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)

Web service	that enables monitoring and managing various metrics and
configuring alarms based on metric data (f.e. resource utilization, application
performance and operational health). Collects logs (from custom application as
well), metrics, and events from most AWS services.

`CloudWatch` alarm uses topics to specify who gets the notification. Topic is
created in `SNS`.

## CloudTrail

Comprehensive API auditing and monitoring (event tracker and security analysis
tool). Used for logging actions taken by users on resources. Records what
resources were modified and who or what took which action. Automatically enabled
when account is created. Logs are saved as gzip JSON files in S3 or into
`CloudWatch` logs.

Typically takes about 15 minutes to update after an API call. Review, filter,
and downloading of account activity for past 90 days is free. It is possible to
set up delivery of management event in each region to `S3`.

Trail enables specific logging on a chosen resource (organizes logs together).
Management (Read/Write events) or Data (insights, extra charge) events can be
logged. Log files are available in the bucket, which was chosen when creating
trail.

[Table schema for queering CloubTrail
logs](https://docs.aws.amazon.com/athena/latest/ug/cloudtrail-logs.html) - last
line contains the full path to `S3` bucket where log files are saved.


[CloudTrail Insights](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-insights-events-with-cloudtrail.html)
is an optional feature that automatically detects unusual activities.

## Trusted Advisor

Inspects AWS infrastructure and provides real-time recommendations based on AWS
best practices, in the following categories:
+ cost optimization
+ performance
+ security
+ fault tolerance
+ service limits

7 core `Trusted Advisor` checks (for free):
+ `S3` bucket permissions
+ security groups
+ `IAM` use
+ MFA on root
+ `EBS` public snapshots
+ `RDS` public snapshots
+ service limits

# Management

## CloudFormation

Infrastructure as a code tool (free service). Templates can be json or yaml.
Provides drift detection to find changes in infrastructure.

## Config

Continually evaluates infrastructure against set of rules, automates the
evaluation of recorded configurations against desired configuration.

Provides configuration history for resource. Can work with `Organizations` for
cross-region and cross-account setup. Provides remediation steps. Also provides
Conformance packs with rules for specific compliance standards.

## Systems manager

Provides operational data and automation across infrastructure (f.e. update
system library on predefined set of VMs).

Gives a secure way of accessing servers using AWS credentials. Securely stores
commonly used parameters.

## OpsWorks

Configuration managements service. Provides managed instances of Chef and
Puppet.

## Control tower

Creates a multi-account environment that follows best practices in operational
efficiency, security, and governance.

Centralizes users across all accounts, provides templates that can be used to
create new accounts, integrates Guardrails (specific protections are on, f.e.
`CloudTrail`)

# App integration

## SQS and SNS

`Simple Queue Service` - sends, stores, receives messages between software
components. Up to 256 KB of data and up to 14 storage.
+ standard - no order guarantee
+ FIFO queue

`Simple Notification Service` - publisher/subscriber model, where topic (channels)
contains one or multiple subscribers (HTTP, Email, SMS, Lambda, etc).

## Step function

Enables orchestration of workflows. Supports serverless architecture. Charges
occur on state transition and services leveraged. Wordkflow is defined using
Amazon States Language.


# Serverless

[General info](https://aws.amazon.com/getting-started/deep-dive-serverless/)

## Lambda

Code is put into Lambda function and trigger is configured to execute function
on the event. Designed to run code under 15 minutes (web backend, request
processing, event-driven apps, etc).

## Elastic Container Service

Supports Docker containers (both Community and Enterprise editions).

## Elastic Kubernetes Service

## Fargate

Manages the server infrastructure (cluster) for ECS or EKS.

---

# Pricing and support

Fundamental drivers of cost:
+ compute - hourly from start to termination
+ storage - per GB
+ data transfer - pay for outbound; usually no charge for inbound or between AWS
services within the same region (f.e. `EC2` and `S3`)

[Free tier services](https://aws.amazon.com/free/)
+ always (f.e. `Lambda` allows 1 million free invocations per month)
+ first 12 months (f.e. `S3` for 5 GB)
+ trial (f.e. `LightSail` 1 month of up to 750 hours)

[How pricing works](http://d1.awsstatic.com/whitepapers/aws_pricing_overview.pdf)

[Pricing Calculator](https://calculator.aws/#/) estimates the cost per service,
service group or total infrastructure.

[Billing and Cost Management](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html)

AWS Organizations provides [Consolidated billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
feature that groups multiple accounts billing info into one (by creating one
payer account that can view and pay combined bills of all linked accounts). It
can also apply bulk discounts and Savings Plans to multiple accounts (f.e.
Dedicated instances or total volume used by S3). Feature is free.

`Total Cost of Ownership` calculator (TCO) creates a report on estimated
savings on moving from on-premises IT to AWS cloud.

`Budgets` can be used to create budget plan of service usage, costs and
instance reservations. Can track cost per service, reserved instances, `Savings
Plan` utilizations and coverage. Also provides fully customizable alert system
(f.e. if budget has reached certain percentage). Updates 3 times a day.

`Cost Explorer` provides cost analytics over specified period of time, forecast,
and recommendations (all accessible via API as well). Among many grouping
options (f.e. resource, region) can also leverages tags.

[Support plans](https://aws.amazon.com/premiumsupport/plans/):

| Plan		| Cost	| Support	| Trusted Advisor	| Other	|
|:---------:|:-----:|-----------|-------------------|-------|
| Basic		| free	| 24/7 customer service limited to account and billing info, documentation, support forums | 7 core	checks	| `Personal Health Dashboard` - alert and remediation guidance when AWS is experiencing events that may affect you	|
| Developer	| $29/month or 3% of AWS costs		| Basic, plus email access to customer service, one person is specified as a primary contact (also can ask technical questions)	| 7 core checks	| Basic	|
| Business	| $100/month or 3-10% of AWS costs	| Developer, plus direct phone, chat access to customer support	| full aspect of best practices	| Infrastructure event management (extra fee)	|
| Enterprise| $15000/month or 3-10% of AWS costs| Business, plus 15-minute SLA for business critical workloads	| full aspect of best practices	| dedicated Technical Account Manager (TAM), concierge support team	|

`SLA` (Service-level Agreement) specifies response time. Paid support plans (all
except Basic) are on month-to-month basis.

Expenses types running own data center:
+ capitalized expenditure (CapEx) - upfront costs for the building, servers,
and supporting equipments
+ operational expenditure (OpEx) - regular day to day expeses on ongoing
connectivity, utility and maintenance

# Development

`CodeCommit` - managed source code repository. Utilizes git and controls access
IAM policies.

`CodeBuild` - continuous integration service.

`CodeDeploy` - managed deployment service; works with `EC2`, `Fargate`,
`Lambda` and on-prem.

`CodePipeline` - works with previously mentioned services to creata a pipeline
(continuous delivery).

`CodeStar` - bootstrapping; complete continuous delivery toolchain for custom
applications.

# Other

`Service Catalog` - managed catalog of IT services to be used within
organizations. Serves as an organizational catalog for the cloud. Supports
lifecycle for service releases.

[Marketplace](https://aws.amazon.com/marketplace) - software from third-party
providors.


## Migration

[Cloud Adoption Framework](https://d1.awsstatic.com/whitepapers/aws_cloud_adoption_framework.pdf) (AWS CAF)

Organizes guidance in 6 areas (perspectives) to focus on for the migration:
+ business
+ people
+ governance
+ platform
+ security
+ operations

[Migration strategies](https://aws.amazon.com/blogs/enterprise-strategy/6-strategies-for-migrating-applications-to-the-cloud/)
+ rehosting - move applications as is
+ replatforming - moving with few cloud optimizations (not core)
+ refactoring - re-architecturing and developing application with cloud-native
features
+ repurchasing - moving from traditional licence to software-as-a-service model
(changing existing vendor to cloud-based version)
+ retaining - keeping critical applications (might require major refactoring or
can be postponed)
+ retiring - removing applications that are not being used

### Snow 

`Snowcone` - small and secure edge computing and storage device; edge computing
is `EC2` and `IoT Greengrass`; features 2 CPUs, 4 GB of memory, and 8 TB of
usable storage. Onced ordered in Management console, gets shipped to customer and
finally data transferred to (usually) `S3` bucket.

`Snowball` - secure data transport solution to transfer large amounts of data
in or out of AWS Cloud. Can be attached to existing network and run `Lambda`
functions, `EC2` instances or `IoT Greengrass`.
+ storage optimized (80 TB, 40 vCPUs, 80 GiB mem) - large scale data-migration
+ compute optimized (42 TB, 52 vCPUs, 208 GiB) - machine learning, video
analysis, analytics

To order the above products create a job in AWS Console. Back shipment is
tracked via `SNS`, text messages or in the Console.

`Snowmobile` - bigger scale `Snowball`, shipping container, on a truck!!! (up to
100 petabytes of data)

# Disaster recovery

Types(increasing cost, complexity and decreasing recovery time further down):
+ backup and restore - all data backed up to `S3` (could even add `EBS`
snapshots); completely new environment is launch upon disaster recovery event
+ pilot light - key infrastructure are kept running in the cloud, AMIs are
prepared to run additional systems
+ warn standby - scaled-down version of full environment; ramp up for disaster
recovery event
+ multi site - full environment running

Recovery Time Objective (RTO) - time it takes to get systems back up and
running to the ideal business state

Recovery Point Objective (RPO) - amount of data loss (in terms of time) for a
production system during disaster recovery event.

# CLI

[docs](https://docs.aws.amazon.com/cli/index.html)

configure credentials (will be then asked `Access Key ID` and
`Secret Acess Key`, which are obtained from `IAM->User->Create User` page and
can be downloaded as csv); hard-coding way, not preferred (use roles instead).
```shell
$ aws configure [--profile NAME]
$ cat ~/.aws/credentials
```

Various examples; omitting `--profile NAME` parameter implies the use of
default profile, specify profile if another one should be used:
```shell
# create an s3 bucket, mb stands for make bucket
$ aws s3 mb s3://test-bucket

# copy files between S3 and EC2:
$ aws s3 cp s3://test-bucket/file.txt file.txt
$ aws s3 cp file.txt s3://test-bucket/file.txt
$ aws s3 cp s3://test-bucket1/file.txt s3://test-bucket/file.txt

# syncing files between S3 and EC2:
$ aws s3 sync s3://test-bucket1 s3://test-bucket2
$ aws s3 sync . s3://test-bucket/file.txt
$ aws s3 sync s3://test-bucket1/file.txt .

# create an ec2 instance 
$ aws ec2 run-instances --image-id {take from images page} --instance-type t2.micro

# list instances(shows full info in json format):
$ aws ec2 describe-instances

# query specific info from previous command (second line also utilizes filtering):
$ aws ec2 describe-instances --query 'Reservations[].Instances[].PublicIpAddress'
$ aws ec2 describe-instances --query 'Reservations[].Instances[].PublicIpAddress' --filters "Name=platform,Values=windows"

# stop/terminate an instance:
$ aws ec2 stop-instances --instance-ids {id}
$ aws ec2 terminate-instances --instance-ids {id}
```

create roles in the same page as `IAM->User`, then attach to running ec2 or
select when creating it; now access tokens are are automatically rotated and
can be accessed as this:
```shell
$ curl 169.254.169.254/latest/meta-data/iam/security-credentials/
$ curl 169.254.169.254/latest/meta-data/iam/security-credentials/{output from previous command}/
```

# Learning and certification

+ [Knowledge center](https://aws.amazon.com/premiumsupport/knowledge-center/)
+ [Glossary](https://docs.aws.amazon.com/general/latest/gr/glos-chap.html)
+ [Hands on](https://aws.amazon.com/getting-started/hands-on/)
+ [Hands on databases](https://aws.amazon.com/getting-started/hands-on/?awsf.getting-started-category=category%23storage&awsf.getting-started-content-type=content-type%23hands-on)
+ [Deep dive databases](https://aws.amazon.com/getting-started/deep-dive-databases/)
+ [AWS learning portal](https://www.aws.training/)
+ [Cloud Practitioner Essentials](https://www.aws.training/Details/eLearning?id=60697)
+ [Fundamental Core concepts](https://aws.amazon.com/getting-started/fundamentals-core-concepts/)
