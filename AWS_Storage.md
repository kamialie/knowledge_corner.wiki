# Content

+ [Elastic Block Store](#elastic-block-store)
+ [Elastic File System](#elastic-file-system)
+ [Simple Storage Service](#simple-storage-service)
+ [Other services](#other-services)

Kerberos is a network authentication protocol that uses secret-key cryptography
to provide authentication of credentials sent over the network.

# Elastic Block Store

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

As of early 2020 can be connected to up to 16 EC2s. Some restrictions apply:
+ can not be a boot volume
+ EC2 must be in the same AZ
+ instances must be based on nitro system instance types

Repliaced in multiple AZs in a region.

Storage types:
+ SSD (IOPS optimized)
	+ provisioned (highest performace)
	+ general purpose 
+ HDD (throughput optimized)
	+ cold HDD storage (less frequently accessed data)
	+ throughput optimized data (frequently accessed data)

Elastic volumes - grows and shrinks based on amount of data stored.

# Elastic File System

[How it works](https://docs.aws.amazon.com/efs/latest/ug/how-it-works.html)

Fully managed NFS file system, designed for Linux workloads (regional resource).
Multiple instances can access (read/write) `EFS` at the same time. Automatically
scales up or down. Provides configurable lifecycle data rules.

Storage classes:
+ standard
+ infrequent access

Can be accessed through `Direct Connect` as well.

`FSx` - fully managed native Windows file system.

Provides shared access to data. Payment is based on the amount of data stored
(elastic). Data is stored across multiple AZs within a region.

Performance options:
+ general purpose
+ max I/O - scales for high level of throughput, good for parallel access

Throughput options:
+ bursting - manages spikes
+ provisioned - consistent high throughput

Soon to come - storage classes and lifecycle management.

# Simple Storage Service

+ shared access
+ low latency
+ high throughput
+ high availability
+ data durability

Features:
+ encryption
+ access management
+ lifecycle management
+ query-in-place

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

Data stored in Glacier is immutable. Query is possible across the data without
retrieval.

Data retrieval options:
+ expedited (in a matter of minutes) for a premuim price
+ standard (1-5 hours)
+ bulk () - even cheaper than standard

Glacier Deep Archive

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

# Other services

+ [Storage gateway](#storage-gateway)
+ [DataSync](#datasync)

### Storage gateway

Provides connection between on-premises storage with AWS storage solutions (on
premises VM acts as a gate between AWS and corporate users).

+ file based - files are stored as objects in `S3` (one-to-one representation),
asynchronously updated; local latency, local cache
+ volume based - operates with blocks of files, acting as virtual hard disk
(`EBS` snapshots)
	+ stored volume - complete copy on premises, sending incremental backups to
	  AWS
	+ cached volume - recently accessed data on-premises, complete copy on AWS
+ tape based - Glacier family; enables tape backup processes to store to cloud
on virtual tapes

---

### DataSync

Automated data transfer service

Uses agent deployed as a VM in local network. Integrates with `S3`, `EFS`, `FSx
for Windows File Server`. Uses AWS custom protocol and optimizations. Charges
per GB transferred.
