# Content

+ [CloudWatch](#cloudwatch)
+ [CloudTrail](#cloudtrail)
+ [Trusted Advisor](#trusted-advisor)
+ [Config](#config)

# CloudWatch

Application and infrastructure monitoring service.

[What is CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)

Enables monitoring and managing various metrics and configuring alarms based on
metric data (f.e. resource utilization, application performance and operational
health). Collects logs (from custom application as well), metrics, and events
from most AWS services. Both built-in and custom metrics can be monitored in.
Information can be gather from both AWS and On-prem.

`CloudWatch` alarm uses topics to specify who gets the notification. Topic is
created in `SNS`.

Targets:
+ resources
+ application
+ operations (combination of first 2)

Configuration:
1. Create a CloudWatch log group (similar to folder, where related logs can be
   placed)
2. Create IAM service role for CloudTrail
	+ grant permission to send logs to CloudWatch logs
	+ trust policy to allow CloudTrail to assume the role

### CloudWatch logs

Aggregates logs from CloudTrail	and non-AWS resource and provides interface to
view and search logs.

Filter results with JSON specific syntax format. F.e. see all events performed
on CloudWatch log service - pass the following string in search bar:
```json
{ $.eventSource = logs.amazonaws.com }
```

### Alarm

CloudWatch alarms are based on metrics.

Create an alarm for CloudTrail event:
1. Select Logs -> Log Group Metrics -> IncomingLogEvents metric
2. Set _statistic_ to __sum__, _period_ to __1 minute__
3. In conditions set _threshold type_ to __static__, __greate/equal than 1__
4. Additional configuration - missing data treat as __good__
5. Select SNS topic to deliver message

### Example

Log S3 bucket object deletion.

1. Create CloudTrail trail - choose a location where to save trail (S3 bucket)
   and desired resources to monitor - all or specific S3 bucket
2. Create Lambda function - perform specific action when event occurs; in this
   example write log, which can be later found in CloudWatch
3. Create CloudWatch rule - specify event pattern (specific to resource) and
   target (in this example a Lambda function)

# CloudTrail

Comprehensive API auditing and monitoring (event tracker and security analysis
tool).

Logs most actions taken on AWS resources, such as API calls, AWS Console
actions, and action by other AWS services. That includes what resources were
modified and who or what took which action. Automatically enabled when account
is created. By default, saves all activity in the last 90 days - available in
`Event history`. To retain logs, create metric events, trigger alerts and so
on, create a trail (stores logs in S3 bucket).

Typically takes about 15 minutes to update after an API call. Review, filter,
and downloading of account activity for the past 90 days is free.

Logs can be easily searched and filtered using `CloudWatch Logs` or `Athena`.
Create `Athena` table directly in `CloubTrail Event history` page.

[Table schema for queering CloubTrail logs](https://docs.aws.amazon.com/athena/latest/ug/cloudtrail-logs.html)
- last line contains the full path to `S3` bucket where log files are saved.

[CloudTrail Insights](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-insights-events-with-cloudtrail.html)
is an optional feature that automatically detects unusual activities.

### Event types

Management events include configuration changes to AWS services (creating
`VPC`, instances), reading resources (enumerating security groups), logging
into management console, assuming a role and so on.

Data events include object level access to S3, Lambda function execution.
Generally high volume events.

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

# Config

Track configuration changes over time.

Keeps record of changes in `S3`. Can optionally send `SNS` notification about
changes.
