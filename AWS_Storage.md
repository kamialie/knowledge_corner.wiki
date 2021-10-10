Kerberos is a network authentication protocol that uses secret-key cryptography
to provide authentication of credentials sent over the network.

# Content

+ [EBS](#elastic-block-store)
	+ [Volume types](#volume-types)
	+ [Snapshots](#snapshots)
+ [EFS](#elastic-file-system)
+ [S3](#simple-storage-service)
	+ [Storage classes](#storage-classes)
	+ [Glacier](#glacier)
	+ [Access permissions](#access-permissions)
	+ [Versioning](#versioning)
	+ [Lifecycle](#lifecycle)
	+ [Buckets management](#buckets-management)
	+ [Monitoring](#monitoring)
	+ [Costs](#costs)
+ [Other services](#other-services)

# Elastic Block Store

High performance network block storage.

[EBS volumes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volumes.html)
are virtual hard drives (block-level storage volumes) that can be attached
to `EC2`s. Objects are stored in small blocks, thus, changes are applied only
to a changed block, and no full re-upload is needed, as in object storage.
Multiple `EBS`s can be attached to one instance. `EBS` volume is an AZ level
resource, thus, `EC2` must be in the same AZ to be able to attach it. Volume
grows and shrinks based on amount of data stored. Replicated in multiple AZs in
a region. `EC2` launch configuration contains `Delete on Termination` option,
which removes attached `EBS` - by default, set to __true__ for root volume, and
__false__ for additional volumes. Paying for provisioned capacity, even if not
all of it is in use.

`IOPS` - I/O Operations per Second

As of early 2020 `EBS` can be connected to up to 16 `EC2`s at the same time.
Requires special kind of file system to handle concurrent write operations.
Some restrictions apply:
+ can not be a boot volume
+ `EC2` instances must be in the same AZ
+ `EC2` instances must be based on Nitro system instance types

### Volume types

Only SSD options are available as root volumes.

| Disk type	| Option	| Family	| Description	|
|:---------:|:----------|:---------:|---------------|
| SSD		| general purpose	| gp	| balances price and performance, 2 generation are available: `gp2` has linked IOPS and throughput, while `gp3` can scale each independently	|
| SSD		| provisioned		| io	| highest performance, great for apps that need more than 16k IOPS, database workloads and critical business apps; supports `EBS` multi-attach; over 32k IOPS are available on `Nitro EC2`	|
| HDD		| throughput optimized	| st	| frequently accessed, throughput-intensive workloads, use cases are BigData, Data Warehousing, etc	|
| HDD		| cold				| sc	| lowest cost, less frequently accessed data	|

SSD is generally good for transactional workload involving frequent read/write
operations. HDD is good for streaming workloads that require optimized
throughput.

---

### Snapshots

Volume backup.

AWS allows to take incremental
[snapshots](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html)
of the `EBS` volumes that serve as a backup, if `EBS` gets corrupted. Charged
per GB per month. `EBS fast snapshot restore` is available for extra cost.
Snapshot is a region level resource - volume from a snapshot can be created in
any AZ within a region. Also snapshot can be copied over to any other region.
Snapshot encryption setting is same as volume encryption setting..

To encrypt unencrypted volume, create a snapshot, then encrypt the snapshot by
copying it and setting encryption to `true`, and finally create a volume from
encrypted snapshot. It is also possible to set encryption while creating a
volume from unencrypted snapshot.

# Elastic File System

Fully managed NFS file system, designed for Linux workloads (regional resource).

[How it works](https://docs.aws.amazon.com/efs/latest/ug/how-it-works.html)

Provides shared access to data - multiple instances can access (read/write)
`EFS` at the same time. Automatically scales up or down. Provides configurable
lifecycle data rules. Can be accessed through `Direct Connect` as well. Data is
stored across multiple AZs within a region. Payment is based on the amount of
data stored (elastic). Use cases are content management, web serving,
Wordpress.

`Security Group` is attached to `EFS` to control incoming connections. Enable
ingress on `NFS` port (2049).

`FSx` - fully managed native Windows file system.

Storage classes:
+ standard
+ infrequent access - lower prices to store, but with retrieval fee

Lifecycle management can move data between classes based on N days of last
access.

Performance options:
+ general purpose (default)
+ max I/O - scales for high level of throughput, parallel access; best use for
  BigData, media processing

Throughput options:
+ bursting (default) - manages spikes
+ provisioned - consistent high throughput, client requests throughput value
  regardless of storage size

---

### Manual attachment

1. Install `amazon-efs-utils` package
2. Create directory
3. Mount using command given in AWS Console (by DNS)

# Simple Storage Service

General purpose object storage.

Each object consists of data and metadata (can add custom metadata at the time
object is stored). Also each object has a unique key that identifies it within
a bucket. By default all buckets are private. Available in a single region,
chosen at the time of creation. The name must be unique throughout Amazon.
Offers eventual consistency for overwrite __PUTS__ (updated) and __DELETES__.

Use cases:
+ infrastructure hosting video, photo, music
+ data backup and storage for other services (`EBS` snapshots, `AMI` templates);
  `EBS` snapshots are saved to `S3` by default
+ host web site static content
+ app installers that clients can download

Data in transit is automatically encrypted (TLS).

Data at rest encryption can be performed by AWS or client (client encrypts data
before sending to `S3` - managed tools being used). AWS encryption can be set
on a particular object or while bucket. `S3` can leverage Amazon S3-managed
keys (SSE-S3) or AWS KMS-managed (SSE-KMS) keys to encrypt objects. KMS-managed
keys offers fine-grained access control and management of the key. Objects that
existed before bucket encryption was enabled will not be encrypted (because AWS
encrypts data before sending it to `S3`) - pre-existing objects would need to
be encrypted individually. If cross-region replication is enabled and source
bucket is encrypted using SSE-S3 or SSE-KMS, the replica bucket will use the
same encryption (if source has no encryption, replica can still enable its
own). Replication doesn't include existing objects. Deletion is not propagated.

Features:
+ encryption
+ access management
+ lifecycle management
+ query-in-place

`S3 Transfer Acceleration` enables fast, easy and secure file transfers over
long distances. Uses `CloudFront` - first, data arrives to edge location, then
uses optimized network path to reach `S3`. Additional charges apply. Only bucket
owner can enable transfer acceleration on the bucket; the name of the bucket
must be DNS compliant and do not contain periods. As soon as it is enabled,
clients can use accelerate endpoint - `<bucker_name>.s3-accelerate.amazonaws.com`.

### Storage classes

[Docs](https://aws.amazon.com/s3/storage-classes/)

+ frequently accessed objects
+ infrequently accessed objects
Storage classes
| Name	| Description	| AZs	| Min Storage duration	| Min billable object size	| Costs	|
|:-----:|---------------|:-----:|:---------------------:|:-------------------------:|-------|
| Standard (default)	| frequently accessed data	| >= 3	| -	| -	| charged based on object size	|
| Standard-IA	| long-lived, infrequently accessed data	| >=3	| 30 days	| 128KB	| charged based on object size and retrieval (per GB)	|
| One Zone-IA	| long-lived, infrequently accessed, non-critical  data	| >= 1	| 30 days	| 128KB	| charged based on object size and retrieval (per GB)	|
| Glacier	|  archiving data, long-term backup	| >= 3	| 90 days	| 40KB	| charged based on object size and retrieval (per GB)	|
| Glacier Deep Archive	|  the least expensive option, even longer retrieval time than __Glacier__	| >= 3	| 180	| 40KB	| charged based on object size and retrieval (per GB)	|
| Intelligent-Tiering	| transitions objects between __Standard__ and __Standard-IA__ classes; upon activation can then move to archive and deep archive tiers	| >= 3	| 30 days	| -	| charge for transition and monitoring per object	|

Data retrieval options:
+ expedited (in a matter of minutes) for a premium price
+ standard (1-5 hours)
+ bulk () - even cheaper than standard

Data usage analytics is an extra paid feature.

---

### Glacier

`S3 Glacier` stores archives (base unit of `Glacier`) in vaults (containers).
Vault can be created in AWS Console and requires name and region to be
specified (name must be unique within a region). However, files can not be
uploaded or downloaded through Console, and must be done programmatically (CLI,
SDK...) or by life-cycle rules. To upload data, first, archive is created in a
vault, then data is uploaded to this archive (last step is to complete the
upload). One `Glacier` bucket can have multiple vaults, each vault can have
multiple archives. Archive gets an auto-generated ID and can also get optional
description at the upload time. Retrieval is done through request.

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

Glacier Deep Archive

---

### Access permissions

Folder is also an object in `S3`, thus, requires same permissions as normal
objects.

Bucket (and objects inside) permissions can be granted by identity (IAM)
policy, bucket policy or ACLs. Bucket policy specifies allowed actions for
principles on a bucket level. ACLs can be specified on bucket or object level.
Least privileged access is granted in the event of conflicts. 

Grand anonymous access to bucket object:
+ grand read permissions to everyone using object's ACL
+ add bucket policy statement granting everyone `GetObject` permission against
  the object

---

### Versioning

Preserves and stores every version of objects. Can be enabled only on bucket
level. Delete action in default view create a _delete marker_ object as latest,
while original object is still there. Deleting a _delete marker_ effectively
restores the object. Overwriting an object creates a new object with its own
unique ID. Deleting version in version view deletes corresponding object.

Once versioning is enabled it can only be suspended (meaning older version are
still kept in the bucket, but can be explicitly deleted). New uploads are going
to overwrite latest version.

In CLI the oldest version is specified by `versionID` equal to null.

---

### Lifecycle

Lifecycle configuration rules can transition objects to less expensive class,
archive or delete them. __Standard__ is the default storage class. Lifecycle
transitioning does not work on objects that are less than 128KB.

+ transition actions move objects to another class (based on time, based on
  usage is provided only by intelligent-tiering)
+ expiration actions delete expired objects

When versioning is enabled, expiration action marks a current version as
deleted. From that date it becomes non-current version. When non-current
version expiration date comes, the object is completely deleted. Expiration
number of days must be higher than corresponding transition days.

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
+ API cost for operation on files - charged per request (read & write); write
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
+ tape based - `Glacier` family, enables tape backup processes to store to
  cloud on virtual tapes

---

### DataSync

Automated data transfer service.

Uses agent deployed as a VM in local network. Integrates with `S3`, `EFS`, `FSx
for Windows File Server`. Uses AWS custom protocol and optimizations. Charges
per GB transferred.
