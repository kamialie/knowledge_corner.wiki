# Contents

+ [Installation](#installation)
+ [General](#general)
	+ [Architecture](#architecture)
	+ [Namespace](#namespace)
+ [Controllers](#controllers)
	+ [ReplicaSet](#replicaset)
	+ [Deployment](#deployment)
	+ [StatefulSet](#statefulset)
	+ [DaemonSet](#daemonset)
	+ [Job](#job)
	+ [CronJob](#cronjob)
+ [Storage](#storage)
	+ [ConfigMap](#configmap)
	+ [Secret](#secret)
	+ [PersistentVolume](#persistentvolume)
+ [Networking](#networking)
	+ [Service](#service)
+ [Monitoring and Logging](#monitoring-and-loggin)
	+ [Probes](#probes)
+ [Security](#security)
+ [CLI](#cli)
+ [Certification](#certification)
+ [Links](#links)

# Installation

For minicube:
```shell
$ brew install minikube
$ minikube start
$ minikube addons enable ingress
$ minikube status
```

# General

Registration (new nodes can easily register with a master node and accept a
workload) and service discovery (automatic detection of new services via DNS or
environment variables) enables easy scalability and availability.

Containers are isolated user spaces per running application code. The user
space is all the code that resides above the kernel, and includes the
applications and their dependencies. Abstraction is at the level of the
application and its dependencies.

Containerization helps with dependacy isolation and integration problem
troubleshooting.

Core technologies that enhanced contanerization:
+ process - each process has its own virtual memory address space seperate from
others
+ Linux namespaces - used to control what application can see (process ID
numbers, directory trees, IP addresses, etc)
+ cgroups - controls what application can use (CPU time, memory, IO bandwidth,
etc)
+ union file system - incapsulating application with its dependacies

Everything in Kubernetes is represented by an object with state and attributes
that user can change. Each object has two elements: object spec (desired state)
and object state (current state). All Kubernetes objects are identified by a
unique name(set by user) and a unique identifier(set by Kubernetes).

Self-install options:
+ [kubeadm](https://kubernetes.io/blog/2016/09/how-we-made-kubernetes-easy-to-install/)
+ [kops](https://github.com/kubernetes/kops),

[how to](https://cloudacademy.com/blog/kubernetes-operations-with-kops/)

---

## Architecture

[Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)

[Kuberneter networking model](https://sookocheff.com/post/kubernetes/understanding-kubernetes-networking-model/)

Cluster Add-on pods provide special services to the cluster, f.e. DNS, Ingress
(HTTP load balancer), dashboard.

### Master node

In other words, control plane has the following components:
+ kube-APIserver - accepts commands to view or change the state of cluster (user
interracts with it via `kubectl` command); also authenticates commands and
manages admission control
+ kube-scheduler - schedules pods into nodes; discovers policies, hardware and
software to assign pod to a node by simply writing it in pod object.
+ kube-controller-manager - continuously monitors cluster's state through
kube-APIserver and applies changes if they are needed; has multiple roles all
in one binary:
	+ node controller - worker states
	+ replication controller - maintaining correct number of Pods
	+ end-point controller - joins services and pods together
	+ service account and token controller - access management
+ [etcd](https://etcd.io/) - cluster's database (distributed key-value store);
stores cluster's state, configuration and dynamic data
+ kube-cloud-manager (in gcloud at least) - manages controllers that interact
with underlying cloud providers

### Worker node

+ container runtime (which actually handles container lifecycle) - kubernetes
supports Docker(which uses [containerd](https://containerd.io/)),
[CRI-O](https://cri-o.io/), [frakti](https://github.com/kubernetes/frakti#frakti)
and can use any other that is CRI (Container Runtime Interface) compliant
+ kubelet (runs on nodes) - kubernetes agent that kube-APIserver talks to;
responsible for pod life cycle; reports on pod and node states
	+ executes containers via container runtime
	+ mounts and runs pod volumes and secrets
	+ executes healthchecks for pod/node
+ kube-proxy (runs on nodes) - provides network connectivity among pods in a
cluster; maintains all networking rules; also works as a local load-balancer,
forwards TCP, UDP traffic, and so on; most popular implementation is through ip
tables; implements services

kube-proxy has 3 modes:
+ user mode
+ iptables mode
+ ipvs mode (alpha)

---

## Namespace

Namespaces can abstract single physical layer into multiple clusters. They
provide scope for naming resources like pods, controllers and deployments. User
can create namespaces, while k8s has 3 default ones:
+ default - for objects with no namespace defined
+ Kube-system - for objects created by Kubernetes itsef (ConfigMap, Secrets,
Controllers, Deployments); by default these items are excluded, when using
kubectl command (can be viewed explicitly)
+ Kube-public - for objects publicly readable for all users

Can be applied for a resource in command line or manifest file, while first
option is preferred for manifest file to be more flexible.

Some related commands:
+ create namespace

	```shell
	$ kubectl create namespace [NAME]
	```
+ deploy object in a specific namespace, append `-n [NAMESPACE_NAME]`

# Controllers

[Pod](https://kubernetes.io/docs/concepts/workloads/pods/) is the smallest
deployable object (not container). Pod embodies the environment where container
lives, which can hold one or more containers. If there are several containers in
a pod, they share all resources like networking and storage. Kubernetes assigns
unique IP address to a pod, which containers inside share among each other
(containers in a pod can also communicate through localhost).

Pod states:
+ `Pending` - image is retrived, but container hasn't started yet
+ `Running` - pod is scheduled on a node, all containers are created, at
least one is running
+ `Succeded` - containers terminated successfully and won't be restarting
+ `Failed` - all container have terminated with at least one with failed
status
+ `Unknown` - most likely comminucatin error between master and kubelet
+ `CrashLoopBackOff` - one of containers unexpectdly exited after it was
restarted at least once (most likely pod isn't configured correctly); k8s
repeatedly makes new attempts

## ReplicaSet

Ensures that a specified number of replicas of a pod are running at all times.
However, can not be used by itself, but rather within `Deployment`.

## Deployment

Deployments describe the desired state of pods.

`Deployment` object really creates a `ReplicaSet` object to manage the pods
(specific version), while user acrually interacts with Deployments object. This
allows the latter to perform a rolling upgrade by creating a second
`ReplicaSet` object and increase the number of upgraded Pods in the second
`ReplicaSet` while it decreases the number in the first `ReplicaSet`. It is
also possible to roll back to a previous version, pause the deployment and make
changes.

Designed for stateless applications, like web front end, that don't store data
or application state to a persistent storage.

`Replication` controller performs a similar role to the combination of ReplicaSets
and Deployments, but their use is no longer recommended. Deployments provide a
helpful "front end" to ReplicaSets.

Changes in yaml config file automatically trigger rollign updates (?). You can
pause, resume and check status of this behaviour.
```shell
$ kubectl rollout [pause|resume|status] deployment [DEPLOYMENT_NAME]
```

Save deployment configuration:
```shell
$ kubectl get deployment [DEPLOYMENT_NAME] -o yaml > this.yaml
```

#### Creation

2 ways to create deployment:
+ declaratively via yaml file:
```shell
$ kubectl apply -f [DEPLOYMENT_FILE]
```
+ imperatively using `kubectl run` command:
```shell
$ kubectl run [DEPLOYMENT_NAME] \
			--image [IMAGE]:[TAG]
			--replicas 3
			--labels [KEY]:[VALUE]
			--port 8080
			--generator deployment/apps.v1 # api version to be used
			--save-config # saves the yaml config for future use
```

#### Scaling

```shell
$ kubectl scale deployment [DEPLOYMENT_NAME] -replicas=5 # manual scaling
$ kubectl autoscale deployment [DEPLOYMENT_NAME] \
				--min=5 \
				--max=15 \
				--cpu-percent=75 # autoscale based on cpu threshold
```

Autoscaling creates `horizontal pod autoscaler` object. Autoscaling has a
thrashing problem, that is when the target metric changes frequently, which
results in frequent up/down scaling. Use
`--horizontal-pod-autoscaler-downscale-delay` flag to control this behavior (by
specifying a wait period before next down scale; default is 5 minute delay.

#### Updating

3 ways to roll out an update:
+ apply modified manifest (config) file

	```shell
	$ kubectl apply -f [DEPLOYMENT_NAME]
	``` 

+ `set` command can change pod template, specifications for deployment (image,
resources, selector values, etc):

	```shell
	$ kubectl set image deployment [DEPLOYMENT_NAME] [IMAGE] [IMAGE]:[TAG]
	```

+ `edit` command, which opens specification file in vim and applies changes once
you save and exit:

	```shell
	$ kubectl edit deployment [DEPLOYMENT_NAME]
	```

Strategies:
+ ramp strategy - new pods are launched in new `ReplicaSet`, then old ones are
deleted; ensures availability, but doesn't provide control of traffic to old and
new instances.
+ rolling update strategy provides `maxUnavailable` and `maxSurge` fields to
control number of unavailable pods and number of concurrenty pods in a new
`ReplicaSet`; both can be specified by a number of pods or percentage (percentage
is taken from the total number - old and new pods)
+ blue/green deployment creates completely new delpoyment and ReplicaSet of an
application also changing the app's version; traffic can be redirected using
kubernetes services; good for testing, disadvantage in doubled resources
+ canary deployment is based on blue/green, but traffic is shifted gradually to
a new version; this is achived by avoiding specifying app's version and just by
creating pods of a new version
+ `Recreate` strategy simply deletes old pods before creating new ones (good
when clean break is needed)

## StatefulSet

Better choice for applications that maintain local state. Unlike `Deployment`,
pods in `StatefulSet` have persistent identities with stable network identity and
persistent disk storage.

Each pod maintains a persitent identity and has an ordinal index with a relevant
pod name, stable hostname, and stably identified storage. Ordinal index is just
a unique sequential number given for each pod representing the order in
sequence of pods. Deployment, scaling and updates are performed based on this
index. For example, second pod waits until first one is ready and running before
it is deployed. Scaling and updates happen is reverse order. Can be changed in
pod management policy, where `OrderedReady` is default and can be switched to
`Parallel`. Each pod has it's own unique PVC, which uses `ReadWriteOnce` access
mode.

`StatefulSet` require a service to control their networking. `example.yml`
specifies headless service with no load balancing by `clusterIP: None` option.

## DaemonSet

Ensures that a specific Pod is always running on all or some subset of the
nodes. If new nodes are added, `DaemonSet` will automatically set up Pods in
those nodes with the required specification. The word `daemon` is a computer
science term meaning a non-interactive process that provides useful services to
other processes. A k8s cluster might use a `DaemonSet` to ensure that a logging
agent like `fluentd` is running on all nodes in the cluster.

## Job

The Job controller creates one or more Pods required to run a task. When the
task is completed, Job will then terminate all those Pods. A related controller
is `CronJob`, which runs Pods on a time-based schedule.

`Job` controller tracks the task completion and recreates pod if run was not
successful. Removes all pods upon completion.

`activeDeadlineSeconds` option can be used to specify an active deadline period
fot the job to finish. Has precedence over `backoffLimit` option.

Failed pods are recreated with an exponentially increasing delay: 10, 20, 40...
seconds, to a maximum of 6 minutes.

Retain job pods after deleting job:
```shell
$ kubectl delete job [JOB_NAME] --cascade false
```

#### Non-parallel

Creates only one pod at a time; job is completed when pod terminates
successfully or, if completion counter is defined, when the required number of
completions is performed.

Execute from cli:
```shell
$ kubectl run pi --image perl --restart Never -- perl -Mbignum -wle 'print bpi(2000)'
```

#### Parallel

Parallel job can launch multiple pods to run the same task. There are 2 types of
parallel jobs - fixed task completion count and the other which processes a work
queue.

Work queue is created by leaving `completions` field empty. Job comtroller
launches specified number of pod simultaneously and waits until one of them
signals successfull completion. Then it stops and removes all pods.

In a situation of a job with both completion and parallelism options set, the
controller won't start new containers if the remaining number of completions is
less that parallelism value.

## CronJob

Kubernetes object that creates job in repeatable manner to a defined schedule.

By default looks at the time a job was scheduled and when failed atttempts reach
100 an error is logged and no more jobs are scheduled.

Depending on how frequently jobs are scheduled and how long it takes ti finish a
job, CronJob might end up executing more than one job concurrenlty.
`concurrencyPolicy` option is used to control that behavior. Available options
are `Allow`,`Forbid`, `Replace`.

Kubernetes retains number of successful and failued jobs in history, which is by
default 3 and 1 respectively. Options `successfulJobsHistoryLimit` and
`failedJobsHistoryLimit` may be used to control this behaviour.

`suspend: false` option can be used to run `CronJob` indefinitely, until it is
set to `true`.

# Storage

Kubernetes provides storage abstraction as volumes and persistent volumes.
Volumes is a method by which storage is attached to pods (not containers).

## emptyDir

Simply empty directory that pods can use to read and write to. It is created
when a pod is assigned to a node, and deleted when pod is removed from a node
for any reason. Kubernetes creates `emptyDir` volume from a node's local disk or
using a memory band file system.

## ConfigMap

Provides a way to inject application configuration data into pods. Can be
referenced in a volume.

Used to store config files, command line arguments, environment variables, port
number, etc.

`kubelet` periodically syncs with `ConfigMap`s to keep `ConfigMap` volume up to
date. Data is updated even if it is already connected to a pod (matter of
seconds-minutes).

Pods can refer to `ConfigMaps` in 3 ways:
+ setting pod environment variable
+ in pod commands
+ by creating a volume

`ConfigMap` from command line:
```shell
# create
$ kubectl create configmap [NAME] [DATA]
$ kubectl create configmap [NAME] --from-file=[KEY_NAME]=[FILE_PATH]

# examples
$ kubectl create configmap demo --from-literal=lab.difficulty=easy
$ kubectl create configmap demo --from-file=color.properties
$ cat color.properties
color.good=green
color.bad=red
```

## Secret

Similar to `ConfigMap`, but used to store sensitive data.

In case of passing value from files, they should have single entries. File names
will serve as keys, while content will be its value. Command-line creating is
similar to `ConfigMaps`.

`Kubelet` syncs `Secret` volumes just as `ConfigMap` volumes.

Values passed will be base64 encoded strings (check result with commands below):
```shell
$ echo -n "admin" | base64
$ echo -n "password" | base64
```

Example manifest file that uses encoded earlier strings.

Types of secrets:
+ Generic - creating secrets from files, directories or literal values
+ TLS - private-public encryption key pair; pass Kubernetes public key
certificate encoded in PEM format, and also supply the private key of that
certificate
+ Docker registry - can be used to pass credential to a private docker registry
to be able to pull images

## downwoardAPI

Provides downwoard API data to apps. It is a way container learns about it's
environment.

## PersistentVolume

Persistent volume abstractions has 2 components: `PersistentVolume` and
`PersistentVolumeClaim`. `PersistentVolume` is a durable and persistent storage
resources managed at the cluster level. `PersistentVolumeClaims` are request and
claims made by pods to use `PersistentVolumes`. There you specify volume size,
access mode, and storage class (storage characteristics). If claim matches a
volume, then claim is bound to that volume and pod can consume that resource.

In order for claim to be successful storage class and access mode must match. If
no match can be found, Kubernetes will try to allocate one dymanically.

GKE has a default `standard` storage class that uses Compute Engine standard
Persistent Disk. In GKE PVC with no defined storage class will use `standard`
one.

By default, deleting PVC will also delete the provisioned PV, unless
`persistentVolumeReclaimPolicy: Retain` is specified in PVC.

Access modes:
+ `ReadWriteOnce` - mounts as read/write to a single node
+ `ReadOnlyMany` - read-only to many nodes
+ `ReadWriteMany` - read/write to many nodes (GCP persitent disk do not support
this mode)

# Networking

All pods can communicate with each other on all nodes.

Network types:
+ pod
+ node (real infrastructure)
+ cluster

Pause/Infrastructure container starts first and sets up the namespace and
network stack inside a pod, which is then used by the application container(s).
This let's container(s) restart without interrupting network namespace. Pause
container has a lifecycle of the pod (created and deleted along with the pod).

Container Network Interface (CNI) is abstraction for implementing container and
pod networking (setting namespaces, interfaces, bridge configurations, IP
addressing). CNI sits between k8s and container runtime. CNI plugins are usually
deployed as pods controlled by DaemonSets running on each node.

## Service

Acts as a network abstraction for pod access. Allows communication between one
set of deployments with another. At creation is assigned with a uniqie ID, which
can be used by other Pods to talk to each other.

Kid of services:
+ internal - only within cluster
+ external - endpoint available through node ip: port (NodePort)
+ load balancer - expose application to the internet with a load balancer
(available with a cloud provider)

### ClusterIP

Exposes the service on an IP address that is only accessible from within this
cluster. This is the default type (not specifying type of service defaults to
`ClusterIP`). If service is created before corresponding pods, they get hostname
and IP address as environment variables.

### NodePort

Exposes the service on the IP address of each node in the cluster, at a specific
port number, making it available outside the cluster. Built on top of
`ClusterIP` service. `nodeport` option is set automatically from the range 30000
to 32767 or can be specified by user if falls within range.

### LoadBalancer

Exposes the service externally, using a load balancing service provided by a cloud
provider or add-on. Builds on the `ClusterIP` service.

With GKE it is implemented using GCP's network Load Balancer. GCP will assign
assign static IP address to load balancer and it will further direct traffic to
nodes (random). `kube-proxy` will choose random pod, which may reside on a
different node to ensure even balance (this is default). Respond will take same
route back. Use `externalTrafficPolicy: Local` option to disable this behaviour
and enforce `kube-proxy` to direct traffic to local pods.

# Monitoring and logging

[Kubernetes in Docker Desktop for
Mac](https://medium.com/backbase/kubernetes-in-local-the-easy-way-f8ef2b98be68)

Install k8s dashboard (runs pods in `kubernetes-dashboard` namespace):
```shell
$ kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-rc3/aio/deploy/recommended.yaml
```

Start k8s proxy:
```shell
$ kubectl proxy
```

Access the following page (port may vary)
`http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy`

Choose token option and supply the output of the following command:
```shell
$ kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | awk '/^deployment-controller-token-/{print $1}') | awk '$1=="token:"{print $2}'
```

Run very first command with `delete` instead of `apply` to remove all
resources.

+ [why logging](https://theagileadmin.com/2010/08/20/logging-for-success/)
+ [Logging with kibana and elasticsearch](https://kubernetes.io/docs/tasks/debug-application-cluster/logging-elasticsearch-kibana/)
+ [Logging with fluentd, kibana and elasticsearch](https://logz.io/blog/kubernetes-log-analysis/)
+ [Fluentd architecture](https://www.fluentd.org/architecture)
+ [cAdvisor](https://hub.docker.com/r/google/cadvisor/)
+ [Comparing monitoring options](http://rancher.com/comparing-monitoring-options-for-docker-deployments/)

## Probes

Probes let you run custom health checks of containers. Health checks are
performed as liveness and readiness probes. With a liveness probe, Kubernetes
checks to see whether the container is running.  If the liveness pro fails and
if the restart policy is set to always or on failure, cubelet will restart the
container.  With the readiness probe, Kubernetes checks whether the container is
ready to accept requests.  If a readiness probe fails, the pods IP addresses
removed from all service endpoints by the endpoint controller.

Probes can be defined using 3 types of handlers; command, HTTP, and TCP.

If command exic code is zero, it is considered healthy:
```yaml
[...]
spec:
  containers:
    - name: liveness
      livenessProbe:
        exec:
          command:
            - cat
            - /tmp/ready
```

If HTTP GET request returns a code range from 200 to 400, it is considers
healthy:
```yaml
[...]
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
```

kubelet attempts to set a tcp connection; if it is established, container is
considered healthy:
```yaml
[...]
livenessProbe:
  tcpSocket:
    port: 8080
```

# Security

## Authentication and authorization

Kubernetes provides two types of users: normal user and service account. Normal
users are managed outside Kubernetes, while service accounts are created by
Kubernetes itself to provide identity for processes in pods to intereact with
Kubernetes cluster. Each namespace has default service account.

After successful authentication, there are two main ways to authorize what an
account can do: Cloud IAM and RBAC (Kubernetes roles-base access control). Cloud
IAM is access control system to use cloud resources and perform operations on
project and cluster levels (outside cluster - view and change configuration of
Kubernetes cluster). RBAC provides permission inside cluster at the cluster and
namespace levels (view and change Kubernetes objects).

API server listens for remote requests on HTTPS port and all requests must be
authenticated before it's acted upon. API server provides 3 methods for
authentication: OpenID connect tokens, x509 client certs and basic
authentication using static passwords. While OpenID is preferred method, last
two are disabled by default in GKE.

### RBAC

[How to configure](https://docs.bitnami.com/kubernetes/how-to/configure-rbac-in-your-kubernetes-cluster/)

Built on 3 base elements: subject (who - users or processes that can make
requests to Kubernetes API), which (resources - API objects such as pods,
deployments..), what (verbs, operations such as get, watch, create).

Elements are connected together using 2 RBAC API objects: Roles (connect API
resources and verbs) and RoleBidnings (connect Roles to subjects). Both can be
applied on a cluster or namespace level.

RBAC has Roles (defined at namespace level) and ClusterRoles (define at cluster
level).

`get`, `list` and `watch` are often used together to provide read-only access.
`patch` and `update` are also usually used together as a unit.

Only `get`, `update`, `delete` and `patch` can be used on named resources.

# CLI

[Cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

[Auto-complete](https://kubernetes.io/docs/tasks/tools/install-kubectl/#enabling-shell-autocompletion)

`kubectl` interacts with `kube-APIserver` and uses `kubeconfig` file as a
source of server information and authentication.

All commands can be supplied with object type and a name separately or in the
form `object_type/object_name`.

`kubetctl`:
+ `explain [OBJECT]` - show built-in documentation, can also pass object's
properties via dot notation, fe `pod.spec.containers`
+ `get [OBJECT] [NAME]` - show info on object group (`pods`, `deployments`,
`all`)
	+ `--show-labels` - adds extra columb `Labels` to the output
	+ `-l`, `--selector [LABEL=VALUE]` - search using labels; add more labels
	after comma; can also be supplied to other commands, such as `delete`
		+ `label in (value1,value2)` - outputs objects that satisfy the
		supplied list of possible values; `notin` operator can be used to show
		inverse
	+ `-o yaml` - show full info in yaml format
+ `delete [OBJECT] [NAME]` - delete k8s object
+ `describe [OBJECT] [NAME]` - get detailed info on specific object
+ `label [OBJECT] [NAME] [NEW_LABEL=VALUE]` - add a label to a resource, supply
`--overwrite` flag if changing the existing label
+ `label [OBJECT] [NAME] [LABEL]-` - delete label
+ `logs [POD_NAME]` - view logs of a pod; use `-c` flag to specify
container; contains both stdout and stderr
	+ `--tail=[number]` - limit output to the last 20 lines
	+ `--since=3h` - limit output based on time limit
+ `exec [POD_NAME] -- [COMMAND]` - execute commands and application on a
pod; use `-c` flag to specify container
+ `cp path/on/host $[POD_NAME]:path/in/container` - copy files
+ `top nodes` - info on nodes status

Get container IDs in a pod:
```shell
$ kubectl get pod <pod_name> -o=jsonpath='{range .status.containerStatuses[*]}{@.name}{" - "}{@.containerID}{"\n"}{end}'
```

Fire up ubuntu pod:
```shell
$ kubectl run my-shell --rm -i --tty --image ubuntu -- bash
```

# Certification

# Links

+ [Tutorials](https://kubernetes.io/docs/tutorials/)
