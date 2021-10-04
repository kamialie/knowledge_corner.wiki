# Content

+ [IAM](#identity-and-access-management)
+ [KMS](#key-management-service)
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

| Object	| Description	|
|:---------:|---------------|
| Users		| users or services with unique name or identifier; can belong to multiple groups	|
| Federated users	| existing enterprise users; identity management solution must support SAML 2.0 or one of the AWS's federation samples	|
| Group		| collection of users; one or more policies can be attached to a group	|
| Role		| set of permissions for making AWS service requests; are not associated with users or groups, but rather assumed by trusted entities like users, applications or AWS services (for example, EC2); one or more policies can be attached to a role; external users can access an AWS account using federated identities from corporate directories (Active Directory) or websites (facebook); all previous permissions are abandoned; best practice to use is for granting temporary access	|
| Policy	| documents that explicitly lists permissions; can be assigned to user, group, role, or resource; in case of conflicting policies the least access is preferred	|

### Policy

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
| Condition	| optional, can require MFA, IP range, time, etc	|

Policy types:
+ identity-based
+ resource-based
+ organization service control
+ ACL

`Inline policy` is directly attached to a resource (modifies resource) and can
not be reused. F.e. user, group, S3 bucket.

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

# Key Management Service

Encryption key management.

Key administrators are principals that can make changes to the key, but not use
it. However, those principals can add permissions to also use the key. Key
usage permissions selects principals that can encrypt and decrypt data using
this key. These UI settings actually generate a key (resource) policy.

Principal's IAM policy is not enough to allow it to use a particular key. That
principal should be listed in key's policy as well.

# Other services

+ [Articact](#artifact)
+ [Shield](#shield)
+ [Macie](#macie)
+ [KMS](#key-management-service)
+ [HSM](#cloud-hardware-security-module)
+ [Inspector](#inspector)
+ [GuardDuty](#guardduty)
+ [Cognito](#cognito)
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

### Cognito

Authentication and authorization provider for web an mobile applications.

Provides UI components for many platforms. Enables controlled access to AWS
resources. Has support for identity federation (Google, Amazon, Facebook,
Microsoft Active Directory, SALM 2.0).

---

### Secrets Manager

Provides secure way to integrate credentials, API keys, tokens, etc. Native
integration with `RDS`, `DocumendDB`, and `Redshift`. Can auto-rotate
credentials. Possible fine-grained access control to secrets.
