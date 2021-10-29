# Content

+ [IAM](#identity-and-access-management)
+ [KMS](#key-management-service)
+ [Cognito](#cognito)
	+ [CUP](#user-pools)
	+ [CUP](#identity-pools)
+ [Other services](#other-services)

[Service Control Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html),
(SCP) allows to put restrictions on AWS services, resources, and individual API
calls that users and roles can access. Can be applied to organization root,
individual member account or OU, thus, affecting all users, groups and roles
within an account (in contrast, IAM policies can not be applied to root
account).

`Organizational units` (OU) grouping accounts with similar business or security
requirements. Policies can be attached to OU.

STS - Security Token Service.

# Identity and Access Management

[Docs](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)

Each account has only one root user, which has full access to all AWS
resources.

IAM objects:
+ [user](#user)
+ [group](#group)
+ [role](#role)
+ [policy](#policy)

`Credentials Report` - list of all account's users and the status of their
credentials.

`Access Advisor` - shows service granted permissions and usage at user, group,
role, or policy level. Shows only the current state. Tracks for 365 days. Good
for identifying unused and unnecessary policies.

By default, full access IAM user doesn't have access to billing information on
the account. This can be enabled by root in _My account_ settings.

### User

User object represents a user or service with unique name or identifier. It can
belong to multiple groups.

__Federated users__	are existing enterprise users, f.e. Active Directory or
Facebook. Identity management solution must support SAML 2.0 or one of the
AWS's federation samples.

---

### Group

Group object is a collection of users (can not contain other groups). One or
more policies can be attached to a group.

---

### Role

Role object	contains a set of permissions in the form of attached policies and
a list of entities that can assume it, f.e. users, AWS service, etc.

When an entity assumes a role All previous permissions are abandoned. Best
practice is to use roles to grant temporary access.

---

### Policy

Policy object is a JSON	document that explicitly lists permissions. It can be
assigned to user, group, role, or resource (`Inline policy`, modifies resource
and can not be reused). In case of conflicting policies the least access is
preferred.

`Amazon Resource Name` (ARN) - unique name that every resource has. Missing
parameters are assumed to be defaults (f.e. arn:aws:ec2:::instance/instance-id)

Structure:
| Element	| Description	|
|-----------|---------------|
| Effect	| allow or deny specified action(s)	|
| Action	| list of service-level action(s) in the `noun:verb` (service:action) form, f.e. `s3:ListBucket`	|
| NotAction	| explicitly matches any actions except specified ones	|
| Resource	| list of resources within services	|
| NotResource	| allow effect will work on all resources, except listed ones, while deny will affect all services that are not listed	|
| Condition	| optional, can require MFA, IP range, time, etc; consists of key (not case-sensitive) and value (case-sensitive)	|

Policy types:
+ identity-based
+ resource-based
+ organization service control
+ ACL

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

Permission boundary is an advance IAM feature that sets a limit on the maximum
that a user or role can have. Can only be in a form of managed policy.
Principal's final permissions are identified by overlapping of actual policies
and boundary.

# Key Management Service

Encryption key management.

Key administrators are principals that can make changes to the key, but not use
it. However, those principals can add permissions to also use the key. Key
usage permissions selects principals that can encrypt and decrypt data using
this key. These UI settings actually generate a key (resource) policy.

Principal's IAM policy is not enough to allow it to use a particular key. That
principal should be listed in key's policy as well.

# Cognito

Authentication and authorization provider for web and mobile applications.

Provides UI components for many platforms. Enables controlled access to AWS
resources. Has support for identity federation (Google, Amazon, Facebook,
Microsoft Active Directory, SALM 2.0).

### User Pools

Provides user directory (with user profiles) that clients can use to sign in to
web and mobile apps. Users can also sign in through social identity provides
(Facebook, Google, SAML 2.0, etc). Provides client a JWT upon authentication.

Some features:
+ built-in, customizable UI for many platforms
+ email/phone verification
+ MFA

Integrates with `API Gateway` for authentication.

---

### Identity Pools

Also called _federated identities_, allows creating unique identities and
federate them with identity provides, such as Facebook, Google, `Cognito User
Pools`, SAML, etc. Then it provides temporary AWS credentials to directly
access AWS resources.

---

### Sync

Used to synchronize data from device to `Cognito`. Soon to be replaced by
`AppSync`.

Stores preferences, configurations, app state. Synchronizes with different
platforms (iOS, Android, etc). Also provides offline, when client went offline
and back online. Requires use of `Federated Identity Pool` in `Cognito`. Stores
data in datasets (max 1MB), up to 20 datasets to synchronize.

---

# Other services

+ [Articact](#artifact)
+ [Shield](#shield)
+ [Macie](#macie)
+ [KMS](#key-management-service)
+ [HSM](#cloud-hardware-security-module)
+ [Inspector](#inspector)
+ [GuardDuty](#guardduty)
+ [Secrets Manager](#secrets-manager)


### Artifact

On-demand access to AWS security and compliance reports.

+ `Agreements` - review, accept and manage agreements for an individual or
  all accounts in AWS Organizations
+ `Reports` - provides compliance reports from third-party auditors

---

### Shield

DDoS attack protection.

+ standard - automatically enabled, protects resources from the most common,
frequently occurring types at no cost
+ advanced - paid service providing detailed attack diagnostics (network and
transport layer); can be integrated with `CloudFront`, `Route 53`, `ELB`, `WAF`;
(also provides financial protection against DDoS-related spikes related for
charging of these services, plus `EC2`)

---

### Macie

Data protection powered by machine learning.

Analyzes data stored in `S3`. Detects personal data and intellectual property.
Provides dashboards showing how data is accessed and stored. Enables alerts, if
unusual data access is detected.

---

### Key Management Service

Cryptographic keys management.

---

### Cloud Hardware Security Module

Cloud-based hardware security module that enables you to easily generate and
use your own encryption keys on the AWS Cloud.

---

### [Web Application Firewall](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)
(WAF) - monitors network requests; works together with `CloudFront` and `EBS`
and has similar functionality to ACLs; protects against common web exploits

---

### Inspector

Best practices provided by automatic security assessments.

Runs assessments uses agents on resources. Use AWS standards or define custom ones
to be followed.
+ network reachability assessment
+ host assessment - up to date patch, common configuration errors

---

### GuardDuty

Intelligent threat detection for AWS infrastructure and resources
(continuous monitoring of network and account activity).

---

### Secrets Manager

Provides secure way to integrate credentials, API keys, tokens, etc. Native
integration with `RDS`, `DocumendDB`, and `Redshift`. Can auto-rotate
credentials. Possible fine-grained access control to secrets.
