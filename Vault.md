Vault is a secret management solution. It provides central location where all
secrets are stored, encryption at rest and in transit, ACL (Access Control
List), audit. Exposes RESTful JSON API.

# Contents

+ [General](#general)
	+ [Dev server](#dev-server)
	+ [Simple workflow](#simple-workflow)
	+ [Features](#features)
	+ [UI](#ui)
+ [Components](#components)
	+ [Secrets engine](#secrets-engine)
	+ [Authentication](#authentication)
		+ [Policies](#policies)
		+ [Methods](#methods)
			+ [AppRole](#approle)
		+ [HTTP API](#https-api)
+ [Deployment](#deployment)
+ [API](#api)

# General

Vault operates as a client/server application.

All of Vault's capabilities are accessible via HTTP API in addition to CLI
(most CLI commands invoke HTTP API). Some features are only accessible via
HTTPS API.

## Dev server

It has a buil-in, pre-configured (requires no further setup, f.e. CLI is
automatically authenticated) "dev" server for local testing and development.
Initial root token can be optionally set.

Properties:
+ initiazlied and unsealed
+ in-memory storage (all data stored in-memory)
+ boud to local address (127.0.0.1) without TLS
+ automatically authenticated (Vault stores token and prints it out)
+ single unseal key (for seal/unseal experimentation)
+ KV v2 is mounted as `secret/`

```shell
# start a dev server
$ vault server -dev

# to configure Vault client set VAULT_ADDR variable
$ export VAULT_ADDR='http://127.0.0.1:8200'

# provide the token, VAULT_TOKEN, to interact with Vault
# value is Root Token in the output of the dev server
$ export VAULT_TOKEN=value
```

## Simple workflow

#### Put (write) a secret

In dev mode [KV Secrets Engine](https://www.vaultproject.io/docs/secrets/kv/kv-v2)
is available at `secret/` path. This is where arbitrary secrets can be written
to.

Multiple secrets can be put under one path. It is more secure to use files for
sending secrets, rather than CLI.

```shell
$ vault kv put <path> <secret>
$ vault kv put secret/hello foo=world
$ vault kv put secret/hello foo=world one=two
```

#### Get a secret

Specify desired key with `-field=` parameter. `-format=json` parameter can be
provided for easy integration with other tools, like jq.

```shell
$ vault kv get <path>
$ vault kv get secret/hello
$ vault kv get -field=foo secret/hello
```

#### Delete a secret

```shell
$ vault kv delete <path>
$ vault kv delete secret/hello
```

## Features

+ [Secure secrets storage](#secure-secrets-storage)
+ [Dynamic secrets](#dynamic-secrets)
+ [Cryptography](#cryptography)
+ [Leasing and renewal](#leasing-and-renewal)
+ [Revocation](#revocation)

### Secure secrets storage

Arbitrary key/value secrets can be stored in Vault. Vault encrypts secrets prior
to writing them to persistent storage.

---

### Dynamic secrets 

Dynamics secret is a way to provide temporary credentials to the clients (f.e.
application) instead of long lived credentials (since application could reveal
secrets in logs, error reports, monitoring and so on). Also each client gets a
unique set of credentials. This makes it easy to revoke the compromised
secret that affects only one client.

Dynamic secrets are generated when they are accessed (do not exist until they
are read).

---

### Cryptography

Vault also provides cryptography as a service. Instead of just providing
encryption key to application to implement cryptography, Vault is able to do
the following:
+ create named keys
+ provide high level APIs for doing cryptography (f.e. encrypt, decrypt, sign,
  verify)

---

### Leasing and renewal

All secrets are associated with _lease_. Vault automatically revokes secrets at
the end of lease. Clients can update lease via buit-in APIs.

---

### Revocation

Vault can revoke not only a single secret, but a tree of secrets - f.e. all
secrets created by a user, or all secrets of particular type.

## UI

To launch API explorer check `learn_ui_api.hcl` policy, launch web CLI and type
`api`.

Interpret `/sys/mounts` output
```shell
$ jq -r '.data | keys' response_<unix_timestamp.json
```

# Components

Vault architecture consists of _core_, which is responsible for lifecycle
management, processing requests, etc, and plugins with different
functionaloties:.
+ Authentication methods - use a trusted system (AWS AIM, LDAP/Active Directory,
  Kubernetes RBAC) to authenticate clients to Vault.
+ Audit - stream out response/request to external system
+ Storage backend - where Vault stores data at rest (AWS RDS, Consul); storage
  never sees the original secret, as it is first encrypted
+ [Secret engines](#secret-engine) - implementation of secrets, f.e. key/value
  pair, database plugin (for MySQL, PostreSQL, Oracle, etc), which has dynamic
  secret feature, RabbitMQ, AWS IAM, PKI (certificates), SSH and so on.

## Secrets engine

Vault abstracts away handling of secrets, thus, making it possible to work with
physical systems, databases, HSMs, AWS AMI, etc. Read/write/delete/list
operations are forwarded to the corresponding secrets engine.

Path prefix is used to determine (longest prefix match) which secrets engine
should request be forwarded to. By default [KV Secrets Engine](https://www.vaultproject.io/docs/secrets/kv/kv-v2)
(`kv-v2`) is enabled at `secret/` when running in dev mode. Paths (thus,
engines) are completely isolated and can't communicate with each other.

KV Secrets Engine has 2 versions: `kv` and `kv-v2`, which is a versioned `kv`
engine.

When enabling secret engine the path default to the name of engine, so examples
below are equivalent:
```shell
$ vault secrets enable -path=kv kv
$ vault secrets enable kv
```

List available engines with `vault secrets list`.

Secrets engine can be disabled when no longer needed. This also revokes all
secrets and removes Vault data and configuration.
```shell
$ vault secrets disable <path>
$ vault secrets disable kv/
```

After secrets engine is enabled `path-help` command can be used to get the
descriptions and available paths. Takes path as an argument. Available paths
can also be specified to dive deeper and get information about specific path
inside secrets engine. Non existent path can also be passed.
```shell
$ vault path-help aws
$ vault path-help aws/config/lease
$ vault path-help aws/creds/my-non-existent-role
```

[Secrets engine mount parameters](https://www.vaultproject.io/api-docs/system/mounts#parameters)

### AWS secrets engine

[Example policy](https://www.vaultproject.io/docs/secrets/aws#example-iam-policy-for-vault)
with required IAM permissions for Vault. 

Configure secrets engine:
```shell
$ vault write aws/config/root \
    access_key=$AWS_ACCESS_KEY_ID \
    secret_key=$AWS_SECRET_ACCESS_KEY \
    region=us-east-1
```

Roles are used to tell Vault what permissions to attach to the user. AWS IAM
policy is attached to Vault role, so when credentials for a role are requested,
user is created and the IAM policy is attached to it.
```shell
vault write aws/roles/my-role \
        credential_type=iam_user \
        policy_document=-<<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1426528957000",
      "Effect": "Allow",
      "Action": [
        "ec2:*"
      ],
      "Resource": [
        "*"
      ]
    }
  ]
}
EOF
```

Generate credentials; each time the request is made Vault creates new use with
new credentials. `lease_id` value is used for renewal, revocation, and
inspection.
```shell
$ vault read aws/creds/my-role
```

Revoke the secret
```shell
vault lease revoke <lease_id>
```

---

### Transit

[Documentation](https://www.vaultproject.io/api-docs/secret/transit)

## Authentication

Token authentication is automatically enabled. Dev server outputs root token on
start up process, which is assigned `root` policy, allowing it to perform any
actions, including creating new tokens. By default, child token inherits the
policies from its parent.

Revoking a token also revokes all token that were created with that token.

Output of commands acquiring tokens, f.e. `vault token create`, `vault write
auth/approle/login role_id="$ROLE_ID" secret_id="$SECRET_ID"`, output 3 policy
related fields:
+ `token_policies` - represent all policies attached by auth methods
+ `identity_policies` - represent all policies attached by identity secrets
  engine
+ `policies` - correlation of fields above to show all available policies

```shell
# Create new token
$ vault token create

# Create new token and attach a policy
$ vault token create -policy=<policy_name>

# Login with token
$ vault loging <token>

# View info on token
$ vault token lookup
# View attached policies
$ vault token lookup | grep policies

# Revoke token
$ vault token revoke <token>

# Show currently used token
$ vault print token
```

Authentication method is available at `auth/<path>` after being enabled, f.e.
`auth/github/`.

```shell
# Enable auth method
$ vault auth enable github

# List available auth methods
$ vault auth list

# Set configurations
$ vault write auth/github/config organization=<name>

# Get help on auth method
$ vault auth help <method>

# Login with auth method
# Github example will prompt for Personal Access Token
# Logs in and provides Vault token upon success
$ vault login -method=github

# Remove all token generated by auth method
$ vault token revoke -mode path auth/github

# Disable auth method
$ vault auth disable github
```

### Policies

Policies control what a use can access (authorization). By default deny access,
so access to not unspecified paths is denied. Prefix matching is used to
determine which policy is used - either exact match or longest-prefix glob
match.

KV v2 secrets engine automatically appends `/data` to the secret path, so it
should be ommited on CLI commands.
```terraform
path "secret/data/*" {
	capabilities = ["create", "update"]
}

path "secret/data/foo" {
	capabilities = ["read"]
}
```

`root` and `default` policies are built-in and can't be removed. `default`
provides common set of permissions and is included on all tokens. `root` grants
super admin permissions.

Without access to `sys` command like `vault policy list` and `vault secrets
list` will not work.

```shell
# View policy
$ vault policy read <policy_name>

# Upload policy from local disk
$ vault policy write <policy_name> <file_path>

# Upload policy from stdin
$ cat <file_path> | vault policy write <policy_name> -

# List policies
$ vault policy list
```

Authentication methods can be configured to automatically assign set of
policies to token that are created by authenticating with certain auth methods.

### Methods

#### AppRole

[Docs](https://www.vaultproject.io/docs/auth/approle)

---

### HTTP API

To get the cURL equivalent of the CLI command add `-output-curl-string` flag,
f.e. `vault auth enable -output-curl-string approle`.


Example workflow:
+ get initial root token (and unseal key):
	```shell
	$ curl \
		--request POST \
		--data '{"secret_shares": 1, "secret_threshold": 1}' \
		http://127.0.0.1:8200/v1/sys/init | jq
	```
+ unseal Vault (take the value of `keys_base64` from the output of command above):
	```shell
	$ curl \
		--request POST \
		--data '{"key": "/ye2PeRrd/qruh9Ppu9EyUjk1vLqIflg1qqw6w9OE5E="}' \
		http://127.0.0.1:8200/v1/sys/unseal | jq
	```
+ validate initialization
	```shell
	$ curl http://127.0.0.1:8200/v1/sys/init
	```
+ enable auth method
	```shell
	$curl \
		--header "X-Vault-Token: $VAULT_TOKEN" \
		--request POST \
		--data '{"type": "approle"}' \
		http://127.0.0.1:8200/v1/sys/auth/approle
	```
+ create policy
	```shell
	$ curl \
		--header "X-Vault-Token: $VAULT_TOKEN" \
		--request PUT \
		--data '{"policy":"# Dev servers have version 2 of KV secrets engine mounted by default, so will\n# need these paths to grant permissions:\npath \"secret/data/*\" {\n  capabilities = [\"create\", \"update\"]\n}\n\npath \"secret/data/foo\" {\n  capabilities = [\"read\"]\n}\n"}' \
		http://127.0.0.1:8200/v1/sys/policies/acl/my-policy
	```
+ enable KV v2 (since policy expects that path)
	```shell
	$ curl \
		--header "X-Vault-Token: $VAULT_TOKEN" \
		--request POST \
		--data '{ "type":"kv-v2" }' \
		http://127.0.0.1:8200/v1/sys/mounts/secret
	```
+ associate AppRole tokens with new policy
	```shell
	$ curl \
		--header "X-Vault-Token: $VAULT_TOKEN" \
		--request POST \
		--data '{"policies": ["my-policy"]}' \
		http://127.0.0.1:8200/v1/auth/approle/role/my-role
	```
+ get RoleID and SecretID
	```shell
	$ curl \
		--header "X-Vault-Token: $VAULT_TOKEN" \
		http://127.0.0.1:8200/v1/auth/approle/role/my-role/role-id | jq -r ".data"
	$ curl \
		--header "X-Vault-Token: $VAULT_TOKEN" \
		--request POST \
		http://127.0.0.1:8200/v1/auth/approle/role/my-role/secret-id | jq -r ".data"
	```
+ fetch Vault token
	```shell
	$ curl \
		--request POST \
		--data '{"role_id": "3c301960-8a02-d776-f025-c3443d513a18", "secret_id": "22d1e0d6-a70b-f91f-f918-a0ee8902666b"}' \
		http://127.0.0.1:8200/v1/auth/approle/login | jq -r ".auth"
	```

# Deployment

Vault is configured using HCL files.

```hcl
storage "raft" {
  path    = "./vault/data"
  node_id = "node1"
}

listener "tcp" {
  address     = "127.0.0.1:8200"
  tls_disable = "true"
}

api_addr = "http://127.0.0.1:8200"
cluster_addr = "https://127.0.0.1:8201"
ui = true
```
+ `api_addr` - specifies the address to advertise to route client requests
+ `cluster_addr` - indicates the address and port to be used for communication
  between the Vault nodes in a cluster
+ `ui` - activates the UI (automatically enabled in dev server); UI runs on the
  same port as the Vault listener; accessible at `<host>:<port>/ui`

Initialization is the process of configuring Vault. This only happens once when
the server is started against a new backend that has never been used with Vault
before. When running in HA mode, this happens once per cluster, not per server.
During initialization, the encryption keys are generated, unseal keys are
created, and the initial root token is setup.

```shell
# Initialize Vault
$ vault operator init
```

`operator init` outputs only one time:
+ _unseal keys_
+ _initial root token_

Every initialized Vault server starts in a _sealed state_. The process of
teaching Vault how to decrypt the data is known as _unsealing the Vault_.
Unsealing happens every time Vault starts via API or command line. User must
have _threshold_ number of keys. Vault doesn't know if key is correct until
_treshold_ number of keys are passed (nature of the algorythm). Unseal process
is stateful. It is intended that multiple operators enter keys (so should be
possible from multiple locations).

Single operator can seal Vault again. All state is cleared, including
encryptions key, from memory.

```shell
# Unseal (inter threshold number of keys, one by one)
$ vault operator unseal

# Seal
$ vault operator seal
```

During UI initialization use `keys` (not `keys_base64`) to enter _Unseal key
portion_.

### Storage

Physical backend that Vault uses for storage. Dev server uses _inmem_ (in
memory).

#### raft

Raft storage backend uses local directory and it must exist.

---

### Listener

One or more listeners determine how Vault listens for API requests.

TLS enabled connection requires a certificate file and key file on each Vault
host.

# API

[Documentation](https://www.vaultproject.io/api-docs)

Usefull endpoints:
+ `/sys/host-info` - underlying host system information
+ `/sys/mounts` - listing of enabled secrets engines
