+ [Overview](#overview)
+ [Compute](#compute)
	+ [VM](#virtual-machines)
	+ [Container Instances](#container-instances)
	+ [Kubernetes](#kubernetes-service)
	+ [App](#app-service)
	+ [Functions](#functions)
	+ [Logic Apps](#logic-apps)
	+ [Virtual Desktop](#virtual-desktop)
+ [Networking](#networking)
	+ [VNet](#virtual-network)
		+ [Security Group](#network-security-group)
	+ [Load Balancer](#load-balancer)
	+ [Application Gateway](#application-gateway)
	+ [VPN Gateway](#vpn-gateway)
	+ [DNS](#dns)
	+ [CDN](#content-delivery-network)
	+ [Traffic Manager](#traffic-manager)
	+ [ExpressRoute](#expressroute)
	+ [Network Watcher](#network-watcher)
	+ [Firewall](#firewall)
	+ [Virtual WAN](#virtual-wan)
+ [Storage](#storage)
	+ [Disk](#disk)
	+ [Blob](#blob)
	+ [File](#file)
	+ [Queue](#queue)
	+ [Table](#table)
+ [Databases](#databases)
	+ [Cosmos](#cosmos-db)
	+ [SQL Database](#sql-database)
	+ [SQL Managed Instance](#sql-managed-instance)
	+ [MySQL](#mysql)
	+ [PostgreSQL](#postgresql)
	+ [MariaDB](#mariadb)
	+ [DMS](#database-migration-service)
	+ [Redis](#cache-for-redis)
+ [Data](#data)
	+ [Synapse Analytics](#synapse-analytics)
	+ [HDInsights](#hdinsights)
	+ [Databricks](#databricks)
	+ [Data Lake Analytics](#data-lake-analytics)
+ [IoT](#iot)
	+ [IoT Hub](#iot-hub)
	+ [IoT Central](#iot-central)
	+ [Sphere](#sphere)
+ [AI](#artificial-intelligence)
	+ [Machine Learning](#machine-learning)
	+ [Cognitive Services](#cognitive-services)
	+ [Bot Service](#bot-service)
+ [DevOps](#devops)
	+ [DevOps Services](#devops-services)
	+ [GitHub, GitHub Actions](#github-and-github-actions)
	+ [DevTest Labs](#devtest-labs)
+ [Monitoring](#monitoring)
	+ [Advisor](#advisor)
	+ [Monitor](#monitor)
	+ [Service Health](#service-health)
+ [Security](#security)
	+ [IAM](#iam)
	+ [Security Center](#security-center)
	+ [Sentinel](#sentinel)
	+ [Monitor Workbooks](#monitor-workbooks)
	+ [Key Vault](#key-vault)
	+ [Firewall](#firewall)
	+ [DDoS Protection](#ddos-protection)
+ [Management](#management)
	+ [Bluprints](#bluprints)
	+ [Policy](#policy)
	+ [Azure Portal](#azure-portal)
	+ [PowerShell](#powershell)
	+ [CLI](#cli)
	+ [Resource Manager](#resource-manager)
	+ [Active Directory](#active-directory)
+ [Compliance](#compliance)
	+ [Trust Center](#trust-center)
+ [Cost Management](#cost-management)

# Overview

SKU - stock-keeping unit

[Cloud Adoption Framework](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/)

[Azure updates](https://azure.microsoft.com/en-us/updates/) (new products and
features lifecycle).

# Compute

Supports Linux, Windows Server, SQL Server, Oracle, IBM, and SAP.

## Virtual Machines

`Virtual Machine Scale Sets` - resource to deploy and manage a set of
identical, load-balanced VMs. Scaling can be done manually or automatically
(based on demand or on schedule).

`Batch` - manage large-scale parallel and HPC batch jobs with ability to scale
to tens, hundreds, or thousands of VMs. Starts pool of VMs, installs
applications and data, queues jobs, identifies failures, scales down as jobs
complete.

`Dedicated Host` runs VM on dedicated hardware. Provides visibility into server
infrastructure, allows to choose number of processors, server capabilities, VM
series and sizes within same host. _Host group_ is a collection on dedicated
hosts. _Maintenance control_ allows to control when regular maintenance occurs
with 35-day rolling window. Charged per host, independent of number of VMs on
it.

`Custom Script Extention`

### VM costs

1 or 3 Azure Reserved Virtual Machine Instances, up front or monthly payment.
Up to 72% savings.

### VM CLI

```shell
# Create VM
$ az vm create \
	--resource-group <group_name> \
	--name <vm_name> \
	--image UbuntuLTS \
	--admin-username <username> \
	--generate-ssh-keys

# Install Nginx
$ az vm extension set \
	--resource-group <group_name> \
	--vm-name <vm_name> \
	--name customScript \
	--publisher Microsoft.Azure.Extensions \
	--version 2.1 \
	--settings '{"fileUris":["https://raw.githubusercontent.com/MicrosoftDocs/mslearn-welcome-to-azure/master/configure-nginx.sh"]}' \
	--protected-settings '{"commandToExecute": "./configure-nginx.sh"}'
```

## Container Instances

Container orchestration service (without provisioning VMs). 

## Kubernetes Service

Managed Kubernetes service.

## App service

Deploy and manage web, mobile, API apps without infrastructure (PaaS).

Provides automatic scaling and HA. Supports Windows and Linux deployments from
GitHub, Azure DevOps, or any other Git repo for continuous deployment.

App service styles:
+ Web - ASP.NET, ASP.NET Core, Java, Ruby, Node.js, PHP, or Python
+ API - any language or framework, Swagger support and the ability to package
  and publish in Azure Marketplace
+ WebJobs - run a program (.exe, Java, PHP, Python, or Node.js) or script
  (.cmd, .bat, PowerShell, or Bash) in the same context as Web, API, or mobile
  app. Can be scheduled or run by a trigger. Often used to run background tasks
  as part of application logic
+ Mobile - backend for iOS or Android. Storage, authentication (common
  providers MSA, Google, Facebook), push notifications, custom backend-logic
  in C# or Node.js. SDK support for iOS, Android, Xamarin, React

Payment is based on compute resources used based on chosen plan. Free tier is
available for small, low-traffic sites.

## Functions

Event-driven serverless compute service.

Triggered by event (API call), timer or message from another Azure service.

Can be stateless (default) or stateful (`Durable Functions`). Can run locally
or in the cloud.

## Logic Apps

Low-code/no-code development platform (stateful). Works as web-based designer
that provides triggers and actions with connectors. Mostly used as
orchestration service.

Similar to `Functions`, but executes _workflows_ built from predefined logic
blocks. _Workflows_ contain _actions_, which can include data conversions and
flow controls (conditional statements, loops, etc). _Actions_ are created and
connected in GUI; resulting _workflows_ are persisted as JSON files (_workflow
schema_).

Connectors offer integrations with other services such as Salesforce, SAP,
Oracle DB, etc. Custom connectors can also be added.

Pricing is based on number of executions and connector types being used.

## Virtual Desktop

Desktop and application virtualization service. Uses reverse connect technology
(safer than Remote Desktop Protocol).

Session host VMs can be set up to run near apps and services that are being
used.  Personal desktops can be provided for persistent desktops. 

Provides centralized security management through Azure AD. Can assign RBAC and
MFA.

Users are load balanced to _host pool_, which is a collection of VMs with
similar configurations. 
+ breadth mode - users are allocated sequentially
+ depth mode - users are fully allocated on one VM before moving to the next

Free of cost, if Microsoft 365 is already present - just pay for allocated
resources. VM reservations can be applied to resources. 

# Networking

A VM in Azure is able to connect to the internet by default. To enable incoming
internet connections define a public IP or public load balancer. Connect to VM
via CLI, Remote Desktop Protocol or Secure Shell.

## Virtual Network

`Service Endpoints` - connect VMs to other Azure services via private
connections.

By default, traffic is routes between subnets on any connected virtual
networks, on-prem networks, and internet. Can be managed with Route tables, or
`Border Gateway Protocol` (works with Azure VPN gateways or `ExpressRoute` to
propagate on-prem `BGP` to virtual networks.

`Network virtual appliances` - specialized VM, running a firewall or performing
wide area network optimizations.

`VNet`s can be linked via _peering_, even from different regions.

`UDR` - user-defined routing.

### Network Security Group

`Network security groups` contain multiple inbound and outbound rules that can
allow or block traffic based on various factors, such as source and destination
IP, port, protocol. Traffic filtering is performed on subnet level.

Rule properties:
+ name
+ priority - between 100 and 4096
+ source or destination - single IP, IP range, service tag or application
  security group
+ protocol
+ direction - inbound or outbound
+ port range - single or range
+ action - allow or deny

Azure creates set of default rules that can not be removed, but can be
overwritten by setting new rules with higher priorities.

Every VM is associated with at least one security group. Implicit deny.

#### Security Group CLI

```shell
# List security groups
$ az network nsg list \
	--resource-group <group_name> \
	--query '[].name' \
	--output tsv

# List rules in security group
$ az network nsg rule list \
	--resource-group <group_name> \
	--nsg-name <security_group_name>

# List rules in security group (pretty format)
$ az network nsg rule list \
	--resource-group <group_name> \
	--nsg-name <security_group_name> \
	--query '[].{Name:name, Priority:priority, Port:destinationPortRange, Access:access}' \
	--output table

# Add new rule to security group
$ az network nsg rule create \
	--resource-group <group_name> \
	--nsg-name <security_group_name> \
	--name allow-http \
	--protocol tcp \
	--priority 100 \
	--destination-port-ranges 80 \
	--access Allow
```

## Load Balancer

## Application Gateway

Provides `WAF` (Web Application Firewall) feature.

## VPN Gateway

Connection types:
+ site-to-site - on-prem to `VNet`
+ point-to-site - individual device to `VNet`
+ network-to-network - `VNet` to `VNet`

Types:
+ policy-based - statically specify IP address of packets that should be
  encrypted through each tunnel. Supports only IKEv1, uses static routing,
  where both source and destination networks are specified. Mostly used with
  legacy on-prem VPN devices.
+ route-based - IP routing (either static or dynamic routing protocols) decide
  which tunnel interface to	use when sending packet. Supports IKEv2, uses
  any-to-any (wildcard) traffic selectors. Traffic is encrypted based on
  routing tables that are created dynamically using routing protocols such as
  `BGP`

Only one VPN gateway per `VNet`.

IKE - Internet Key Exchange

Basic gateway should only be used for dev/test purposes. Doesn't support `BGP`
and migration to VpnGw1/Az, VpnGw2/Az, VpnGw3/Az sizes. Supports maximum 10
tunnels. VpnGws provide maximum 30 tunnels, support `BGP` and aggregate
throughput as 650 Mbps, 1 and 1.25 Gbps.

Deployment requirements in Azure:
+ `VNet` with enough addresses for VPN gateway; `VNet` CIDR can no overlap with
  on-prem network
+ `GatewaySubnet` with at least /27 mask for future growth; other resources can
  be deployed here as well
+ public IP if using non-zone-aware gateway; address is dynamic, but won't
  change unless gateway is re-created
+ Local network gateway defines on-prem network configurations, such as on-prem
  VPN device public IP and routable networks -prem gateway with network
  configurations
+ Virtual network gateway - route traffic from `VNet` to on-prem or other
  `VNets`; can be VPN or `ExpressRoute` gateway
+ Connection resource, which is a logical connection between local and VPN
  gateways (associated public IPs); multiple connections can be created

On-prem requirements include VPN device that supports policy-based or
route-based VPN gateways and public IP

Active/standby configuration (two instances) is used by default. During planned
maintenance and in the event of disruption active node connection fails over to
standby. `BGP` allows configuring active/active setup by assigning unique IP to
each VPN gateway instance and creating separate tunnels from on-prem device to
each IP. Multiple on-prem devices can also extend HA.

Can also be used as `ExpressRoute` failover.

Zone-redundant option can be deployed in regions that support AZs, and requires
different SKU and Standard public IP (instead of Basic).

## DNS

## Content Delivery Network

## DDoS Protection

## Traffic Manager

Traffic distribution across regions.

## ExpressRoute

Dedicated high-bandwidth secure private connection to Azure (uses `BGP`). DNS
queries, certificate revocation list checking and Azure CDN requests are still
performed over public internet.

Provides direct access in all regions:
+ Microsoft Office 365 (accessed securely and reliably over internet, thus,
  `ExpressRoute` option is for specific scenarios)
+ Microsoft Dynamics 365
+ Azure compute services
+ Azure cloud services

Connection options:
+ `CloudExchange` colocation - can request virtual cross-connection to
  Microsoft cloud
+ point-to-point Ethernet connection
+ any-to-any connection - integrate with WAN

`Global Reach` allows exchanging data between on-prem sites by connection
`ExpressRoute` circuits.

## Network Watcher

Scenario-based network monitoring and diagnoses.

## Firewall

## Virtual WAN

Unified wide area network (connect on-prem with cloud).

# Storage

`Azure Storage account` needs to be created to begin using storage
services. Acts as a unique namespace for all resources within it.

## Disk

Provides disks for VMs. Can be accessed only through attached VM.

SSD and HDD options available.

## Blob

Object storage solution. Can be used for storing images, video and audio
streaming, distributed file access, backup storage, archiving.

Store up to 8TB of data for VMs.

Blobs are stored in containers (mainly for organizing data).

Access tiers:
+ hot - frequently accessed data
+ cool - infrequently accessed data, stored at least for 30 days
+ archive - rarely access data, stored at least for 180 days

Archive access tier isn't available at account level.

Tier setting can be set at blob level during or after upload.

## File

File share service (can be used as file server). Supports SMB and NFS
protocols. Can be concurrently mounted by cloud VMs or on-prem.

Files can be accessed via URL. Shared Access Signatures (SAS) can be used to
grant temporary access to private assets.

## Queue

A data store for queuing and reliably delivering messages between applications.

## Table

NoSQL data storage.

# Databases

## Cosmos DB

Globally distributed database with NoSQL support.

Stores data in ARS (atom-record-sequence) format, which is then abstracted and
exposed in a chosen API - SQL, MongoDB, Cassandra, Tables, or Gremlin.

## SQL Database

Relational database based on latest stable version of Microsoft SQL Server
database engine.

Fully managed and serverless service with built-in availability, backups,
upgrading, patching and monitoring. Can be used to relational and
non-relational data, such as graphs, JSON, spatial, and XML.

## SQL Managed Instance

Offers similar features to `SQL Database` such as automatic provisioning,
upgrading, scaling, HA and so on. But also offers some additional features,
such as collation.

[List of differences](https://docs.microsoft.com/en-us/azure/azure-sql/database/features-comparison)

## MySQL

Point-in-time restore up to 35 days back.

## PostgreSQL

Deployment options:
+ single server
+ hyperscale (citus)

### Single server

Pricing tiers:
+ Basic
+ General Purpose
+ Memory Optimized

### Hyperscale (Citus)

Scales queries horizontally using sharding. Generally used for workloads around
or exceeding 100GB. Supports multi-tenancy, real-time operational analytics,
high throughput transactional workloads.

## MariaDB

SQL on Virtual Machine

## Database Migration Service

## Cache for Redis

# Data

## Synapse Analytics

Data warehouse and analytics service (formerly SQL Data Warehouse).

Data query with serverless or provisional options.

## HDInsights

Fully managed open-source analytics service that can run Spark, Hadoop, Kafka,
Hbase, Storm and machine learning services. Also supports ETL, data
warehousing, machine learning and IoT.

## Databricks

Building artificial intelligence solutions. Supports Python, Scala, R, Java,
and SQL, as well as TensorFlow, PyTorch, and scikit-learn.

## Data Lake Analytics

On-demand analytics job service.

Write queries to transform data and extract insights, while infrastructure is
fully managed.

# IoT

## IoT Hub

Central messaging hub for bi-directional communication between IoT application
and devices. Offer monitoring.

Supports multiple messaging patterns: device-to-cloud telemetry, file upload
from device, request-reply methods. Received messages can be then routed to
other Azure services. Provides manual or automatic remote control of connected
devices.

## IoT Central

Built on top of `IoT Hub` by adding dashboards that allow to connect, monitor,
and manage IoT devices.

Provides alerts and notifications, and allow pushing firmware updates. Also
provides starter templates for common scenarios.

## Sphere

End-to-end solution that includes hardware, OS on devices and secure message
delivery to message hub. 

### Micro-controller unit (MCU)

Processes the OS and signals from attached sensors.

### Customized Linux OS

Handles communications with security service and can run vendor's software

### Security Service (AS3)

Provides device authentication (certificate-based). Ensures device has not been
tampered or compromised.

# Artificial Intelligence

## Machine Learning

Platform for making decisions. Consists of tools and services for training and
testing models to generate most accurate algorithms, which can be then be
deployed and used in real time data via web API.

## Cognitive Services

Pre-built machine learning models that enable apps to see, hear, speak,
understand and more.

+ language
+ speech
+ vision
+ decision

`Cognitive Services Personalizer`

## Bot Service

`Bot Service` and `Bot Framework` are platforms for creating virtual agents.
Used to interact with humans, and uses `Cognitive Services` behind the scenes.

`QnA Maker` - pre-packed virtual assistant solution, available in Marketplace.

# Management

_Management group_ - manage access, policy and compliance of multiple
_subscriptions_. All _subscriptions_ inherit conditions applied to a group. All
subscriptions within a single management group must trust the same Azure AD
tenant.

Single directory can support 10,000 _management groups_. Maximum 6 levels of
depth, excluding root and _subscription_ levels. _Management group_ or
_subscription_ can only have one parent.

_Subscription_ - groups together user account and resources created by them.
Each _subscription_ has limits and usage quotas on various services - allows to
separate billing and apply different access control in different subscriptions.

One billing report can be created per subscription. _Subscription_ is a
deployment boundary. Every _subscription_ is associated with Azure AD tenant.

_Resource group_ - logical container for related resources that are combined
to be managed and deployed as a unit. All resources must be in a _resource
group_; a single resource can be a member of only one group; _resource groups_
can not be nested. Deleting a resource group also deletes all resources within
it.  Authorization (RBAC) can be applied to a group.

---

Region is a geographical area that contains at least one physical data center.

Special regions:
+ US DoD Central, US Gov Virginia, US Gov Iowa, etc - physically and logically
  network-isolated regions for US government and agencies
+ China East, China North, etc - partnership with 21Vianet, where Microsoft
  doesn't directly maintain data centers

Each region is always paired another region at least 300 miles away. F.e. West
US is paired with East US. If one region goes down, services automatically fail
over to its region pair. Some services offer automatic geo-redundant storage.

Availability zone - physically separate data centers within a region (made up
of one or multiple data centers), which is set up to be an isolation boundary.
Connected through high-speed, private fiber-optic networks. Not all regions
support AZ.
+ zonal services - specify zone on launch (VMs, manages disks, etc)
+ zone-redundant services - replication done by platform (storage, SQL
  database, etc)
+ non-regional services

Minimum 3 zones within a region.

---

_Resource lock_ prevent accidental deletion.

Levels:
+ __CanNotDelete__ - authorized users can view and modify resource, but can not
  delete it without first removing the lock
+ __ReadOnly__ - authorized users can read resource, but not modify or delete;
  same as applying __Reader__ role

## Bluprints

Defines a set of resources that are required, f.e. certain resource lock must
exist.

Supports versioning.

_Artifact_ - each component in blueprint definition; can have 0, 1 or more
parameters (configurations).

+ role assignments
+ policy assignments
+ Resource Manager templates
+ resource groups

## Policy

Create, assign, manage policies that control or audit resources. Can define individual policies or _initiatives_ (group of policies). Non-compliant
resources are either highlighted; can also prevent creating non-compliant
resources. In some cases can automatically remediate non-compliant resources.
Integrates with `Azure DevOps`. Policy takes place within a specific scope (
management group, single subscription or a resource group), and is inherited by
all children within that scope; specific subscope can be excluded.

## Azure portal

## PowerShell

Available in `Cloud Shell`.

_cmdlets_ (command-lets) - commands in PowerShell.

## CLI

Available in `Cloud Shell`.

Same functionality as in `PowerShell`, but in Bash.

## Resource Manager

Deployment and management service.

Receives any request related to resources from all sources, authenticates and
authorizes the request, then send it to Azure service to take action. Provides
monitoring of deployed groups. Resources can be organized using tags.

`Azure Resource Management template` (ARM template) - JSON file (declarative
templates) that contains a definition of resources to be created. Can include
`PowerShell` and `CLI` scripts.

New functionality presented through API is available in portal within 180 days.

## Active Directory

Features:
+ Authentication - identity verification and additional features, such as MFA,
  self-service password reset, etc
+ SSO
+ Application management - Application Proxy, SaaS apps, My Apps portal
+ Device management - register devices to be management by `Intune`

`Azure AD Connect` can be used to link and synchronize identities between
on-prem and Azure ADs.

`Azure AD Multi-Factor Authentication` is enabled for administrators (with
_global admin_ level of access) in Azure AD free edition. Enabling _security
defaults_ in Azure AD tenant enforced MFA for all users via Microsoft
Authentication app only. Premium (P1 and P2) licences provide comprehensive and
more granular configuration of AD MFA through `Conditional Access policies`.

`Conditional Access` allows or denies access to resources based on identity
_signals_ (who the user is, where the user is, and what device the user is
using).

# DevOps

## DevOps Services

+ Repos
+ Boards
+ Pipelines
+ Artifacts
+ Test Plans

## GitHub and GitHub Actions

## DevTest Labs

Lab environment management service.

Builds, sets up, and tears down compute services for testing environment
on-demand. Resources are specified via ARM template.

# Monitoring

[Status of services globally](https://status.azure.com/status)

## Advisor

Evaluates all resources and subscriptions and provides recommendations in the
following areas:
+ reliability
+ security
+ performance
+ cost
+ operational excellence

Can set up notifications to alert on new recommendations.

## Monitor

Platform for collecting, analyzing, visualizing, and taking actions based on
metrics and logs.

## Service Health

Personalized view of the health of Azure services, regions and resource that
client uses.

`status.azure.com` shows only major global issues.

After an outage, official incident reports are issued, root cause analysis
(RSAs).

Event types:
+ service issues - affect immediately
+ planned maintenance - possible impacts, in rare cases schedule maintenance
+ health advisories - service retirements, breaking changes; announced
  beforehand

# Security

## IAM

### Role-based Access Control

RBAC is applied to a _scope_ (management group, subscription, resource group,
resource). Role applied at a parent scope is inherited by all child scopes.
Union of permissions is granted to the actor, when multiple roles are assigned.

Role is applied to a single user, group or special identity types used by
services applications - service principal and managed identity.

## Security Center

Security monitoring service that provides visibility across all services, both
on Azure and on-prem.

Features:
+ security settings monitoring and continuous assessment
+ automatic enforcement of required settings on new resources
+ machine learning used to detect malware; _adaptive application controls_
  define allowed applications
+ potential inbound attack detection and analysis
+ just-in-time network port access

_Workflow automation_ is an automatic response to security alert or
recommendation, which uses `Logic Apps` and `Security Center` connectors.

## Sentinel 

SIEM (Security Information and Event Management) system. Uses intelligent
security analysis and threat analysis.

Capabilities:
+ collect data at scale - users, devices, apps, infrastructure
+ detect previously undetected threats - minimize false positives
+ investigate threats with AI
+ orchestrate and automate common tasks

Microsoft and 3rd party tools can be connected through available connectors.
Other sources that use the Common Event Format (CEF) messaging standar, syslog
or REST API are also supported.

_Built in analytics_ use templates designed by Microsoft that can also be
customized. Some templates use machine learning behaviour analytics.

_Custom analytics_ are rules created by client to search for specific criteria
in environment.

## Monitor Workbooks

Can be used to automate responses to threats detected by `Sentinel`. Runs
manually or automatically when a rule triggers an alert.

## Key Vault

Centralized secret storage.

Capabilities:
+ manage various secrets such as tokens, passwords, certificates, API keys, etc
+ encryption key management - create and controls keys
+ manage SSL/TLS certificates both for cloud and on-prem
+ store secrets backed by HSMs

## Firewall

Network security service that helps protect resource in `VNet`s - between each
other, the internet and on-prem networks (stateful).

Integrates with `Monitor` to enable logging and analytics.

Typically deployed on in central `VNet` to control general network access.

Configurations:
+ apps rules that define FQDNs that can be accessed from a subnet
+ network rules that define source address, port and protocol and destination
  address
+ NAT rules that define destination addresses and ports to translate inbound
  traffic

## DDoS Protection

Provides _Basic_ and _Standard_ tiers. _Basic_ tier is automatically enabled
for free, and provides always-on traffic monitoring and real-time mitigation of
common network-level attacks. _Standard_ tier provides additional capabilities
related to `VNet` resources.

_Standard_ tier can prevent the following types of attacks:
+ volumetric - flooding network layer with seemingly legitimate traffic
+ protocol - exploiting vulnerabilities in the layers 3 and 4
+ resource-layer (app layer) - works with `WAF`

# Compliance

[Azure Compliance Documentation](https://docs.microsoft.com/azure/compliance/)
provides detailed documentation about legal and regulatory standards and
compliance on Azure across Global, US government, Financial services, Health,
Media and manufacturing, and Regional categories.

[Azure Government](https://azure.microsoft.com/global-infrastructure/government/)
is a separate instance of Azure to be used by US government agencies and
partners. Data centers and networks are physically isolated and located in US.

[Azure China 21Vianet](https://docs.microsoft.com/azure/china/) is operated by
21Vianet, physically separated instance of cloud services in China.

### Microsoft Privacy Statement

What personal data Microsoft collect, how it is used and for what purposes.
Includes absolutely all services offered by Microsoft including devices.

### Online Services Terms

Legal agreement between Microsoft and customer. Outlines obligations by both
parties with respect to processing and security of customer and personal data.
Applies specifically to the subscription - Azure, 365, or Bing Maps.

### Data Protection Addendum

Further defines data processing and security of online services, including:
+ compliance with laws
+ discloser of processed data
+ data security - best practices, policies, data encryption, access, customer
  responsibilities, compliance with auditing
+ data transfer, retention, deletion

## Trust Center

[Link](https://www.microsoft.com/trust-center)

Provides in-depth information about security, privacy, policies, features, and
practices across Microsoft cloud products. Also contains links to blogs and
upcoming events.

# Cost management

`Azure subscription` is a logical container for provisioning resources. Each
resource created in Azure account belongs to a _subscription_. Billing is first
aggregation at a _subscription_ level. Multiple subscriptions can be used to
organize multiple environments, follow organizational structure, etc.
_Subscriptions_ also have limits with particular services.
+ free trial - 12 months popular services for free, credit for first 30 days
  for other services, 25 services always free
+ pay-as-you-go - attach debit/credit card; apply volume discounts and prepaid
  invoicing
+ member offers - Visual Studio, Microsoft Partner Network, Microsoft for
  Startup, Microsoft Imagine members and subscribers could be eligible for for
  credits and reduced rates on Azure

Multiple _subscriptions_ can be organized into _invoice sections_, which appear
as a line item in the final monthly invoice. _Billing profiles_ can include multiple
_invoices_ and each have their own payment method and monthly invoice.

Purchase options:
+ Enterprise agreement - predetermined amount on Azure over a period of 3 years
  (typically paid annually)
+ Web Direct (Azure Portal) - standard pricing, monthly payment
+ Cloud Solution Provider - helps building solutions on top of Azure, bills for
  Azure usage at the price they determine

Spending limits.

Support plans:
+ Developer - non-critical workloads, 1 business day response time 
+ Standard - production workloads, 1 hour repose for critical cases
+ Professional Direct - business-critical workloads, 1 hour response +
  priority, proactive technical support 

[TCO Calculator](https://azure.microsoft.com/en-us/pricing/tco/calculator/)

[Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/)

`Advisor` provides personalized recommendations how to optimize costs and
performance.

`Reservations` offer discounts by providing prepay options over 1 or 3 years
use of VMs, database compute, database throughput, and other services.
Available for customers with Enterprise Agreement, Cloud Solutions Provider,
and pay-as-you-go subscriptions.

`Cost Management + Billing` - free service to manage account and subscriptions,
monitor and control spending, and optimize resource use.

[SLAs](https://azure.microsoft.com/en-us/support/legal/sla/). Composite SLA for
a set of services is calculated by multiplying SLA of each service.
