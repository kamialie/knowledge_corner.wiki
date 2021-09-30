# Content

+ [CloudWatch](#cloudwatch)
+ [CloudTrail](#cloudtrail)
+ [Trusted Advisor](#trusted-advisor)

# CloudWatch

[Docs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)

Web service	that enables monitoring and managing various metrics and
configuring alarms based on metric data (f.e. resource utilization, application
performance and operational health). Collects logs (from custom application as
well), metrics, and events from most AWS services.

`CloudWatch` alarm uses topics to specify who gets the notification. Topic is
created in `SNS`.

AWS has built-in and allows custom metrics to be monitored in CloudWatch.
Information can be gather from both AWS and On-prem.

Targets:
+ resources
+ application
+ operations (combination of first 2)

### Example

Log S3 bucket object deletion.

1. Create CloudTrail trail - choose a location where to save trail (S3 bucket)
   and desired resources to monitor - all or specific S3 bucket
2. Create Lambda function - perform specific action when even occurs; in this
   example write log, which can be later found in CloudWatch
3. Create CloudWatch rule - specify event pattern (specific to resource) and
   target (in this example a Lambda function)

# CloudTrail

CloudTrail Event history logs most actions taken in the account in the
management console, cli or even by other AWS services. Stores recent 90 days of
events.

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

# Trusted Advisor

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
