Vault is a secrets management solution. It provides central location where all
secrets are stored, encryption at rest and in transit, ACL (Access Control
List), audit. Exposes RESTful JSON API. Distributed as a single binary that
contains both client and server applications.

# Contents

+ [Simple workflow](#simple-workflow)
+ [Concepts](#concepts)
	+ [Dev server](#dev-server)
	+ [Seal/Unseal](#seal/unseal)
	+ [Lease, renew and revoke](#lease,-renew-and-revoke)
	+ [Tokens](#tokens)
	+ [Response wrapping](https://www.vaultproject.io/docs/concepts/response-wrapping)
	+ [Policies](#policies)
	+ [Password policies](#password policies)
	+ [Features](#features)
	+ [UI](#ui)
	+ [Agent](#agent)
+ [Components](#components)
	+ [Storage backend](#storage-backend)
	+ [Secrets engine](#secrets-engine)
	+ [Authentication](#authentication)
	+ [Auditing](#auditing)
+ [Configuration](#configuration)
	+ [Listener](#listener)
	+ [Storage](#storage)
+ [CLI](#cli)
+ [API](#api)
+ [References](#references)

Vault protects data in transit with TLS (assymetric algorithm, one key is used
to encrypt data, while another key is used to decrypt it).

CLI command arguments that include time period default to integer seconds. Can
also specify a string duration of minutes, hours or seconds - `1h`, `20m`,
`30s`. Can mix in any order - `35m2h10s`.

# Simple workflow

Default kv secrets engine outputs metadata as well (on `put`, `get`, etc)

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

# Concepts

Vault operates as a client/server application.

All of Vault's capabilities are accessible via HTTP API in addition to CLI
(most CLI commands invoke HTTP API). Some features are only accessible via
HTTPS API.

[Overview](https://www.vaultproject.io/docs/concepts)

## Dev server

Vault has a built-in, pre-configured (requires no further setup, f.e. CLI is
automatically authenticated) _dev_ server for local testing and development.
Root token is shown on a start up process (can also be optionally set).

Properties:
+ initiazlied and unsealed
+ in-memory storage (all data stored in-memory)
+ boud to local address (127.0.0.1) without TLS
+ automatically authenticated (Vault stores token and prints it out)
+ single unseal key (for seal/unseal experimentation)
+ KV v2 is mounted as `secret/`
+ UI enabled

```shell
# start a dev server
$ vault server -dev

# to configure Vault client set VAULT_ADDR variable
$ export VAULT_ADDR='http://127.0.0.1:8200'

# provide the token, VAULT_TOKEN, to interact with Vault
# value is Root Token in the output of the dev server
$ export VAULT_TOKEN=value
```

## Seal/Unseal

All data stored by Vault is encrypted by key in a keyring, which is encrypted by
the master key, which is encrypted by the seal key. Every initialized Vault
server starts in a _sealed_ state. Prior to _unsealing_ only _unseal_ and check
the status of the _seal_ commands are available (via API or CLI).

Default configuration uses [Shamir seal](https://en.wikipedia.org/wiki/Shamir%27s_Secret_Sharing),
which splits unseal key into multiple shards. Certain threshold of shards (any
order) is required to reconstruct the unseal key. Shards are not verified to be
correct until _threshold_ number of keys is passed (nature of the algorythm).
Unseal process is stateful. It is intended that multiple operators enter keys
(so should be possible from multiple locations).

Single operator (with root privilages) can seal Vault again. All state is
cleared from memory, including encryptions key. It will also be sealed, if
server has restarted or if storage layer encounters an unrecoverable error.

During UI initialization use `keys` (not `keys_base64`) to enter _Unseal key
portion_.

```shell
# Unseal (inter threshold number of keys, one by one)
$ vault operator unseal

# Seal
$ vault operator seal
```

[Seal migration](https://www.vaultproject.io/docs/concepts/seal#seal-migration)

### Auto Unseal

Delegates the responsibility of securing the unseal key from users to a trusted
device or service. At startup Vault will connect to the device or service
implementing the seal and ask it to decrypt the master key Vault read from
storage.

Certain operations in Vault require a quorum of users to perform. When using a
Shamir seal the unseal keys must be provided to authorize these operations. When
using Auto Unseal these operations require recovery keys instead. Initializing
with an Auto Unseal yields recovery keys.

Once Vault is sealed via API, unseal API with Auto Seal required the recovery
key fragments.

[Auto unseal with AWS KMS](https://learn.hashicorp.com/tutorials/vault/autounseal-aws-kms)

## Lease, renew and revoke

All dynamic secrets and `service` type authentication tokens have associated
_lease_ - metadata such as time duration, renewability, etc.

A _lease_ can be revoked - secret is immediately invalidated and renewals are
prevented. Can be done manually via API, CLI, or automatically by Vault (when
lease is expired). When a token is revoked, all associated leases will be
revoked as well.

`lease_id` is a unique identifier for a _lease_ - can be obtained by `vault
read` command. Used in _lease_ management commands, such as `vault lease
renew`. Contains a prefix, which is the path, where the secret was requested
from. Prefix can be used to revoke tree of secrets, f.e. `vault lease revoke
-prefix aws/`.

_Lease duration_ is TTL in seconds for which _lease_ is valid. Consumer must
renew the lease within that time. User can optionally request a specific amount
of remaining on the lease (`increment`) - _from the current time_. Secrets
backend may ignore `increment` argument, thus, return value should always be
inspected.

## Tokens

+ [Token accessor](#token-accessor)
+ [Root token](#root-token)
+ [Token TTL](#token-ttl)
+ [Orphan token](#orphan-token)
+ [CLI](#cli)

Tokens is the core authentication method. Token auth (`Token store`) is
automatically enabled and can not be disabled. It is responsible for creating
and storing tokens, and doesn't have login capability except existing token.
Tokens can be created via auth methods (f.e. GitHub) or parent tokens. Root
token can also be created through special process.

Policies are attached to token, which control what token owner is allowed to do.
Tokens also include creation time, renewal time, and more, which is included in
audit logs. By default, child token inherits the policies from its parent.

Tokens created by the current token become its children. When parent token is
revoked all of its children and hierarchy is revoked alongside all leases.
Authenticating a second time returns a new token, but does not invalidate the
original token.

Tokens can be limited by a number of uses. Token with use limit expires at the
end of the last use regardless of TTL.

```shell
# Create repiodic token
$ vault token create -use-limit=2
```

Token types:
| service	| batch	|
|-----------|-------|
| "normal" tokens				| encrypted blobs				|
| support all features			| lack flexibility and features	|
| heavyweight					| lightweight					|
| stored in Vault				| not stored					|
| managed by accessor or ID		| do not have accessor			|
| calculated lifetime (TTL, renewals)	| static lifetime (set at creation and can not be altered)	|
| can create child tokens (either service or batch)	| can not create child tokens	|
| default in most situations	| must be explicitly created	|
| ID begins with `s.`			| ID begins with `b.`			|

Create batch token with `-type=batch` parameter. Batch token can not be root,
therefore, specify policy as well.

### Token accessor

Token accessor is created alongside token. It acts as a reference to a token
and is intended to be used by administrators and automation systems to perform
actions on tokens without having actual tokens. Only following actions can be
performed via token accessor (token making the calls, not the token associated
with accessor, must have appropriate permissions):
+ lookup token's properties (excluding the actual token ID)
+ look up token's capabilities on a path
+ renew the token
+ revoke the token

To run commands using token accessor pass `-accessor <id>` parameter to
command.
```shell
# "List" tokens
$ vault list auth/token/accessors

# Lookup token info via token accessor
$ vault token lookup -accessor <id>
```

---

### Root token

Root token is the one that has root policy attached to it. Root token can
perform any actions in Vault and is the only type that can be set to never
expire. There are 3 ways to create root token:
1. initial root token generated by `vault operator init` (never expires)
2. create using another root token (root token with expiration can not create
   root token that never expires)
3. `vault operator generate-root` with the permission of a quorum of unseal key
   holders, [example](https://learn.hashicorp.com/tutorials/vault/generate-root)

Best practice is to use root token just for initial setup and revoke it
afterwards. Create one on the fly with 3rd option and revoke when no longer
needed.

---

### Token TTL

Every non-root token has a time-to-live (TTL) associated with it, which is a
current period of validity since either the token's creation time or last
renewal time, whichever is more recent. After the current TTL is up, the token
is revoked along with its associated leases and children tokens.

If the token is renewable, it can be renewed to extend the it's TTL before it
expires. Token can be repeatedly renewed until it reaches its maximum TTL.

#### general case

Token's lifetime since it was created is compared to maximum TTL, which is
dynamically generated based on the following settings:
+ system's max TTL set in Vault's config file (default 32 days or 768 hours)
+ max TTL set on an auth method mount (using mount tuning, `vault tune`) -
  allowed to override system value and can be shorter or longer
+ value suggested by auth method that issued the token; overrides system or
  mount value, but can only if it is shorter; might be configured on a
  per-role, per-group, or per-user basis (set by `vault write`)

Since last 2 settings can be changed at any time, the TTL returned from renewal
operation must be checked - if it hasn't extended or it hit it's max value, and
client should reauthenticate.

```shell
# Set mount TTL
$ vault auth enable	-max-lease-ttl=700h <auth_method>
```

---

#### explicit max TTL

Explicit max TTL can be set on token itself, which becomes it's hard limit
(overrids general case settings). Can be set explicitly in command or
implicitly through configuration.

---

#### periodic tokens

Periodic tokens have a TTL (validity period), but no max TTL. At renewal time
TTL is set again to configured value at issue time (`-increment` parameter is
ignored if passed). As long as renewal is within TTL, token will never expire
(the only way to have unlimited time, except root tokens).

Can be created:
+ by having sudo capability or a root token with the `auth/token/create`
  endpoint
+ by using token store roles
+ supported auth methods, such as AppRole

When both period and explicit max TTL are set on a token, it behaves as a
periodic token. However, once max TTL is reached, the token will be revoked.

When a periodic token is created via a token store role, the current value of
the role's period setting will be used at renewal time. A token with both a
period and an explicit max TTL will act like a periodic token but will be
revoked when the explicit max TTL is reached.

Some tokens are able to be bound to CIDR (except non-expiring root tokens).

```shell
# Create periodic token
$ vault token create -period=24h
```

---

### Orphan token

Users with appropriate permissions can create _orphan_ token (has no parent and
is root for its own hierarchy). Users with appropriate permissions can revoke
_orphan_ tokens via `auth/token/revoke-orphan`, which revokes just the given
token, setting any children to be orphans. _Orphan_ token can be created:
1. via `write` access to `auth/token/create-orphan`
2. by having `sudo` or `root` access to `auth/token/create` and setting
   `no_parent` to `true`
3. via token store roles
4. by logging in with any (non-token) auth method
5. revoke parent token with `-mode=orphan` - all children will continue to
   exist and become orphans

Create orphan token by `-orphan` option of `vault token create` command.

---

### CLI

Output of commands acquiring tokens, f.e. `vault token create`, `vault write
auth/approle/login role_id="$ROLE_ID" secret_id="$SECRET_ID"`, output 3 policy
related fields:
+ `token_policies` - represent all policies attached by auth methods
+ `identity_policies` - represent all policies attached by identity secrets
  engine
+ `policies` - correlation of fields above to show all available policies

Some commands default to the token issuing the command, if no token was
provided as an argument.

```shell
# Create new token
$ vault token create
# Output just token to save it to file or environment variable
$ vault token create -field=token

# Create new token, attach a policy and set ttl
$ vault token create -policy=<policy_name> -ttl=60s

# Login with token
$ vault login <token>

# View info on token
$ vault token lookup <token_id>
# View info using accessor
$ vault token lookup -accessor <accessor>

# Check permissions on a path
$ vault token capabilities <token> <path>

# Renew token
$ vault token renew <token>
# Optionally change the TTL, that was set at creation time
$ vault token renew -increment=60 <token>

# Revoke token
$ vault token revoke <token>
# Revoke current token
$ vault token revoke -self

# Show currently used token
$ vault print token

# Create and store token
$ TOKEN=$(vault token create -format=json -policy=<policy> | jq -r ".auth.client_token")
```

Token role can be used to set multiple parameters at once.
```shell
$ vault write auth/token/roles/zabbix \
    allowed_policies="policy1, policy2, policy3" \
    orphan=true \
    period=8h
$ vault create token -role=zabbix
```

## Response wrapping

Initial token is stored in the cubbyhole secrets engine. The wrapped secret can
be unwrapped using the single-use wrapping token. Noone except wrapping token
can access the original value, including user or system that created the initial
token and root. The wrapping token is short-lived and can be revoked. Any Vault
response can be distributed using the response wrapping.

Environemnt:
+ Vault
+ DevOps automation (f.e. Jenkins)
+ Application
+ Database

In naive setup with AppRole, Jenkins requests token from Vault and embeds it
into application, which then uses this token to request database credentials.
However, that token is saved on disk or environment variable and can be
accessable, if application is compromised.

With response wrapping technique, Vault generates wrapping token using
cubbyhole's secrets engine. Cubbyhole stores permanent token and returns
temporary, wrapping, token to requester, which can be used only once for
writing and once for reading. Permanent token is revoked once wrapping token
expires. Jenkins receives wrapped token from Vault and passes it to
application. On startup application unwrappes the token (makes request to Vault
with wrapped token to receives permanent token), thus, permanent token in
stored only in memory. Once wrapping token used it becomes invalid and can't be
used again. In case application gets error on unwrapping token, alert can be
set to warn about potentially compomised secret.

## Policies

Policies grand or deny access to certain paths and operations in Vault
(authorization). By default policy denies access. Prefix matching is used to
determine which policy is used - either exact match or longest-prefix glob
match. Can be associated with single user or group of users (if auth method
supports it).

Policies can be assigned directly to token, to an entity though identity
secrets engine or applied though auth method.

### Built-in policies

Built-in policies can not be removed.

`root` policy grands sudo access to all paths (including sys), but can't access
cubbyhole; can't be deleted or modified

`default` is attached to all tokens by default (unless explicitly excluded); can
be modified; defines a common set of capabilities that enable a token the
ability to reflect and manage itself

---

### Syntax

Policies defines _capabilities_ on a path (API verb in parenthesis):
+ create (POST/PUT) - allows to both create, if didn't exist before, or update
  an existing one
+ read (GET)
+ updated (POST/PUT)
+ delete (DELETE)
+ list (LIST)
+ sudo - grand access to root protected paths, typically administrative access
  to Vault's component or secrets engine
+ deny - explicitly deny a capability

KV v2 secrets engine automatically appends `/data` to the secret path, so it
should be ommited in kv commands, such as `put`, `get`, etc.

```hcl
path "secret/data/*" {
	capabilities = ["create", "update"]
}

path "secret/data/foo" {
	capabilities = ["read"]
}

path "secret/+/teamb" {
	capabilities = ["read"]
}
```

Required settings:
+ `path` can be an exact match or glob pattern, `*`, (Vault will perform prefix
  match, thus, it is only supported as the last character of the path); path
  segment match, `+`, can be used to denote any number of characters bounded
  within a single path segment;
+ `capabilities` are specified as list of strings; matching API verbs are in
  paranthesis
	+ `create` (POST/PUT)
	+ `read` (GET) - allow reading
	+ `update` (POST/PUT) - allow changing data; in most parts also implicitly
	  includes the ability to create the initial value
	+ `delete` (DELETE)
	+ `list` (LIST) - allow listing (not all backends support it)
	+ `sudo` - allow access to _root-protected_ paths; tokens can not interact
	  with these paths unless they have a `sudo` capability in addition to
	  other necessary ones, like `create`, `read`, etc
	+ `deny` - explicitly deny a capability, always takes precedence, including
	  `sudo`

```hcl
path "secret/foo" {
	capabilities = ["create"]
	required_parameters = ["bar", "baz"]
}

path "secret/foo" {
	capabilities = ["create"]
	allowed_parameters = {
		"bar" = []
		"foo" = ["zip-*", "zap"]
		"*"   = []
	}
	denied_parameters = {
		"dev" = []
	}
}
```

Optional settings (for fine-grained control); `*` can only be set to empty list;
parameters and values can make use of globbing (though might have unexpected
results with parameter globbing due to engine implementation):
+ `required_parameters` - list of parameters that must be specified
+ `allowed_parameters` - list of keys and values that are permitted in a given
  path
  + empty list value allows any values for the given parameter
  + populated list allows only specified values
  + `*` parameter set to empty list allows all parameters to be modified; can
	be combined with populater list on a parameter to restrict particular
	parameter, while allowing modification of any other parameter
+ `denied_parameters` - blacklist of parameters and values; takes precedence
  over `allowed_parameters`; same options as in `allowed_parameters`;
  non-specified parameters are, therefore, allowed, unless `allowed_parameters`
  setting is also specified

If the same patterns appears in multiple policies, uniuon of capabilities is
taken. If different patterns appear in applicable policies, only the
highest-priority match is taken. [Priority rules in the syntax
section](https://www.vaultproject.io/docs/concepts/policies#policy-syntax)

Since listing always operates on a prefix, policies must operate on a prefix
because Vault will sanitize request paths to be prefixes.

Policies support templating (injective variables) - list of available
[parameters](https://www.vaultproject.io/docs/concepts/policies#parameters)

---

### CLI

Without access to `sys` command like `vault policy list` and `vault secrets
list` will not work.

```shell
# List policies
$ vault policy list

# View policy
$ vault policy read <policy_name>

# Upload (or update) policy from local disk
$ vault policy write <policy_name> <file_path>

# Upload (or update) policy from stdin
$ cat <file_path> | vault policy write <policy_name> -

# Remove policy
$ vault policy delete <policy_name>

# Format policy according to HCL guidelines
$ vault policy fmt <file_path>
```

Assigning a policy
```shell
$ vault token create -policy=<policy_name>
$ vault write auth/userpass/users/<username> token_policies=<policy_name>
$ vault write identity/entity/name/<name> policies=<policy_name>
```

## Password policies

+ [Documentation](https://www.vaultproject.io/docs/concepts/password-policies)
+ [API documentation](https://www.vaultproject.io/api-docs/system/policies-password)

At least one charset must be specified.

```hcl
length = 20

rule "charset" {
	charset = "abcdefghijklmnopqrstuvwxyz"
	min-chars = 1
}
rule "charset" {
	charset = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
	min-chars = 1
}
rule "charset" {
	charset = "0123456789"
	min-chars = 1
}
rule "charset" {
	charset = "!@#$%^&*"
	min-chars = 1
}
```
+ `length` - integer, must be >= 4
+ `charset` rule - specifies minimum number of characters from a charset;
  multiple charsets can be specified, in which case they will combined and
  de-duplicated - can not be longer that 256 after these operations
  + `charset` - UTF-8 compatible string of printable characters
  + `min-chars` - integer, defaults to 0

### CLI

```shell
# Upload password policy
$ vault write sys/policies/password/<policy_name> policy=@file.hcl

# Generate password
$ vault read sys/policies/password/<policy_name>/generate
```

## Recovery mode

+ Vault is automatically unsealed once a recovery token is issued
+ recovery token operations and `sys/raw` endpoint are available
+ `raw` requets must be authenticated with recovery token
+ clusters will not be formed (also requsts from standbys won't be handled)

Recovery token is not persistent and is regenerated on restart.

## Resource Quotas

Operators can create rate limit quotas to avoid DOS issues. Limits can be set
globally (no `path` specified), on a namespace or mount to the specified path.
Most specific rule is applied.

Optional `block_interval` can be set to block user for subsequent requests for
a set duration, if threshold is hit.

The following paths are exempt from rate limiting, but this list can be updated
by setting `rate_limit_exempt_paths` field:
+ `/v1/sys/generate-recovery-token/attempt`
+ `/v1/sys/generate-recovery-token/update`
+ `/v1/sys/generate-root/attempt`
+ `/v1/sys/generate-root/update`
+ `/v1/sys/health`
+ `/v1/sys/seal-status`
+ `/v1/sys/unseal`

## Features

+ [Secure secrets storage](#secure-secrets-storage)
+ [Dynamic secrets](#dynamic-secrets)
+ [Cryptography](#cryptography)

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

## UI

Not enabled by default in production mode. Runs on the same port as API, f.e.
`http://127.0.0.1:8200/ui`.

To launch API explorer check `learn_ui_api.hcl` policy, launch web CLI and type
`api` in search bar.

Interpret `/sys/mounts` output
```shell
$ jq -r '.data | keys' response_<unix_timestamp.json
```

## Agent

Vault Agent is a client daemon that provides the following features:
+ Auto-Auth - automatically authenticate to Vault and manage the token renewal
  process for locally-retrieved dynamic secrets.
+ Caching - client-side caching of responses containing newly created tokens
  and responses containing leased secrets generated off of these newly created
  tokens
+ Templating - rendering of user supplied templates, using the token generated
  by the Auto-Auth step

### Configuration

```hcl
pid_file = "./pidfile"

auto_auth {
  method "aws" {
    mount_path = "auth/aws"
    config = {
      type = "iam"
      role = "app-role"
    }
  }

  sink "file" {
    config = {
      path = "/home/ubuntu/vault-token-via-agent"
    }
  }
}

vault {
  address = "http://10.0.101.62:8200"
}

template {
  source      = "/home/ubuntu/customer.tmpl"
  destination = "/home/ubuntu/customer.txt"
}
```

```template
{{ with secret "secret/data/customers/acme" }}
Organization: {{ .Data.data.organization }}
ID: {{ .Data.data.customer_id }}
Contact: {{ .Data.data.contact_email }}
{{ end }}
```

Options:
+ [vault stanza](https://www.vaultproject.io/docs/agent#vault-stanza) specifies the connection settings to Vault server
+ [auto_auth stanza](https://www.vaultproject.io/docs/agent/autoauth) specifies the method and other options for Auto-Auth functionality. 
+ [cache stanza](https://www.vaultproject.io/docs/agent/caching)
+ [listener stanza](https://www.vaultproject.io/docs/agent#listener-stanza)
+ [template stanza](https://www.vaultproject.io/docs/agent/template)
+ [template_config stanza](https://www.vaultproject.io/docs/agent/template-config)
+ `pid_file` - path to the file in which the agent's Process ID (PID) should be
  stored
+ `exit_after_auth` (default is `false`) - if set to true, the agent will exit
  with code 0 after a single successful auth

### CLI

```shell
$ vault agent -h

$ vault agent -config=<path>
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

## Storage backend

### Integrated storage

## Secrets engine

Vault abstracts away handling of secrets, thus, making it possible to work with
physical systems, databases, HSMs, AWS AMI, etc. Read/write/delete/list
operations are forwarded to the corresponding secrets engine.

Path prefix is used to determine (longest prefix match) which secrets engine
should request be forwarded to. Paths (thus, engines) are completely isolated
and can't communicate with each other.

Enable secrets engine (path defaults to the name of the engine, so examples
below are equivalent)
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

---

Write data to secrets engine
```shell
$ vault write <secrets_engine_path>/<engine_specific_endpoint>
```

### KV

KV Secrets Engine has 2 versions: `kv` and `kv-v2`, which is a versioned `kv`
engine. By default [KV Secrets Engine](https://www.vaultproject.io/docs/secrets/kv/kv-v2)
(`kv-v2`) is enabled at `secret/` when running in dev mode.

```shell
# Enable v1
$ vault secrets enable -version=1 kv

# Enable v2
$ vault secrets enable -version=2 kv
$ vault secrets enable kv-2
```

Key/value pairs can be passed in 2 ways:
+ inline
	```shell
	# Enter value inline or put file's contents
	$ vault kv put secret/<path> key=value key2=@file

	# Promt for value, press Ctrl+d to end
	$ vault kv put secret/<path> key=-
	```
+ via JSON file
	```JSON
	{
		"key": "value",
		"key2": "value",
	}
	```
	```shell
	$ vault kv put secret/customers/acme @data.json
	```

---

#### Version 2

Omitting the `version` parameter when reading secrets, returns the latest
version of the secrets at the path. By default keeps up to 10 version.

Includes key metadata, thus, path is separated between `data`, where key and
it's value are located, and `metadata`, where key metadata is located. F.e. kv
secrets engine enabled at `secret` path and a secret with a key value of `new`
will have the following paths generated:
+ `secret/data/new`
+ `secrets/metadata/new`

Creating secrets at the same path replaces existing data (fields are not
merged) and results in the next version. However, `patch` command can be used
to create new version with merged fields:
```shell
$ vault kv patch secret/<path> key=value
```

```shell
# View specific version
$ vault kv get -version=1 secret/<path>

# Delete versions
$ vault kv delete -versions="4,5" secret/<path>
# Undelete version
$ vault kv undelete -versions=5 secret/<path>
# Permanently delete
$ vault kv destroy -versions=4 secret/<path>
# Delete all versions
$ vault kv metadata delete secret/<path>

# View metadata of secret
$ vault kv metadata get secret/<path>

# View configurations
$ vault read secret/config
# Set maximum number of version to keepy
$ vault write secret/config max_versions=4
# Configure specific path
$ vault kv metadata put -max-versions=4 secret/<path>
# Set automatic deletion on a path (not destroyed)
$ vault kv metadata put -delete-version-after=40s secret/<path>
```

Supports _Check-And-Set_ operation to prevent unintentional overwrite. Can be
enabled on secrets engine or specific path (disabled by default). After being
enabled requires `-cas=<number>` to write to a specific version. `-cas=0`
checks if secret does not exist at that path.
```shell
# Enable
$ vault write secret/config cas-required=true
$ vault kv metadata put -cas-required=true secret/<path>

# Write data
$ vault kv put -cas=1 secret/<path> key=value
```

---

### Cubbyhole

Used for [response wrapping](#response-wrapping). Acts as a special "locker"
for secrets. Namespaced under particular token (even root token can not access
this data). If that token expires or is revoked, all secrets are revoked as
well.

Enabled by default at `cubbyhole` path. All tokens can read and write to
cubbyhole by `default` policy.

```shell
# Request wrapping token (actual token is saved in cubbyhole)
$ vault token create -wrap-ttl=5m

# Unwrap actual token
$ vault unwrap <wrapping_token>
# Or authenticate as wrapping token and run unwrap command
$ VAULT_TOKEN=<WRAPPING_TOKEN> vault unwrap
# 3rd option
$ vault login <WRAPPING_TOKEN>
$ vault unwrap
```

Can be used as a private storage - only original token that created secret can
access it (root token can not access it either).
```shell
$ vault write cubbyhole/<PATH> <KEY>=<VALUE>
$ vault read cubbyhole/<PATH>
```

---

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
$ vault write aws/roles/my-role \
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
$ vault lease revoke <lease_id>
```

---

### Transit

[Documentation](https://www.vaultproject.io/api-docs/secret/transit)

---

### SSH

#### OTP authentication via Vault

On Vault server:
+ enable ssh secrets engine
	```shell
	$ vault secrets enable ssh
	```
+ create a role (`cidr_list` allows all hosts)
	```shell
	$ vault write ssh/roles/<role_name> key_type=otp default_user=<username> cidr_list=0.0.0.0/0,0.0.0.0/0
	```
+ get otp
	```shell
	$ vault write ssh/creds/<role_name> ip=<ssh_server>
	```

On ssh server:
+ download [Vault SSH helper](https://github.com/hashicorp/vault-ssh-helper)
+ create vault helper config file, `config.hcl` (on SSH server)
	```hcl
	vault_addr = "http://vaultserver:8200"
	ssh_mount_point = "ssh"
	tls_skip_verify = true # local experimentation
	allowed_roles = "*" # roles can be specified
	```
+ verify connection to Vault server:
	```shell
	$ vault-ssh-helper -dev -verify-only -config=path/to/config.hcl
	```
+ modify `/etc/pam.d/sshd` following lines to disable common authentication and
  enabled otp
	```ssh config
	#@include common-auth
	auth requisite pam_exec.so quiet expose_authtok log=/tmp/vaultssh.log /usr/local/bin/vault-ssh-helper -dev -config=path/to/config.hcl
	auth optional pam_unix.so not_set_pass use_first_pass nodelay
	```

---

### Database

The database secrets engine generates database credentials dynamically based on
configured roles. _Static roles_ is a 1-to-1 mapping of Vault Roles to username
in a database - only password is rotated. In contrast, _dynamic secrets_
generate a unique username and password for each credential request. Not all
database types asupport _static roles_.

Workflow:
1. client authenticates with Vault
2. Vault creates user with credentials via SQL query
3. Vault generates dynamic credentials
4. User authenticates with dynamic credentials

Setup:
1. enable database secrets engine
	```shell
	$ vault secrets enable database
	```
2. configure database secrets engine; choose appropriate plugin based on
  database; provided database credentials are used by Vault to create dynamic
  credentials - it is recommended to rotate password, so that only Vault can
  use these credentials; optional [password policy](#password policies) and
  [username template](https://www.vaultproject.io/docs/concepts/username-templating)
  settings
	```shell
	$ vault write database/config/<database_name> \
		plugin_name="..." \
		connection_url="..." \
		allowed_roles="..." \
		username="..." \
		password="..." \
		password_policy=<policy_name> \
		username_template="..."

	$ vault write -f database/rotate-root/<database_name>

	# Example
	$ vault write database/config/<config_name> \
		plugin_name=mysql-database-plugin \
		connection_url="{{username}}:{{password}}@tcp(mariadb:3306)/" \
		allowed_roles="<role_one>,<role_two>" \
		username="root" \
		password="mysql"
	```
3. configure a role that maps a name in Vault to a set of creation statements to
  create database credential (the `{{username}}` and `{{password}}` fields will
  be populated by the plugin with dynamically generated values)
	```shell
	$ vault write database/roles/<role_name> \
		db_name=<database_name> \
		creation_statements="..." \
		default_ttl="1h" \
		max_ttl="24h"

	$ vault write database/roles/<role_one> \
		db_name=<database_name> \
		creation_statements="CREATE USER '{{name}}'@'%' IDENTIFIED BY '{{password}}';GRANT SELECT ON *.* TO '{{name}}'@'%';" \
		default_ttl="1h" \
		max_ttl="24h"

	$ vault write database/roles/<role_two> \
		db_name=<database_name> \
		creation_statements="CREATE USER '{{name}}'@'%' IDENTIFIED BY '{{password}}';GRANT ALL ON *.* TO '{{name}}'@'%';" \
		default_ttl="1h" \
		max_ttl="24h"
	```
4. get credentials (identified within Vault by `lease_id`)
	```shell
	$ vault read database/creds/<role_one>
	```

Databases can optionally set a password policy for use across all roles for
that database.

PostgreSQL example with database role:
1. create role in database
	```sql
	CREATE ROLE ro NOINHERIT;
	GRANT SELECT ON ALL TABLES IN SCHEMA public TO "ro";
	```
2. write SQL creation statement to `readonly.sql` file
	```sql
	CREATE ROLE "{{name}}" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}' INHERIT;
	GRANT ro TO "{{name}}";
	```
3. create a Vault role
	```shell
	$ vault write database/roles/readonly \
		db_name=postgresql \
		creation_statements=@readonly.sql \
		default_ttl=1h \
		max_ttl=24h
	```

Manage leases
```shell
# List leases
$ vault list sys/leases/lookup/<database_path>/creds/<role_name>

# Renew
$ vault lease renew <database_path>/creds/<role_name>/<lease_id>

# Revoke
$ vault lease revoke <database_path>/creds/<role_name>/<lease_id>
# Revoke all leases associated with a path
$ vault lease revoke -prefix <database_path>/creds/<role_name>
```

---

### Identity

Identity secrets engine is the identity management solution for Vault. Mounted
by default, can not be disabled or moved. Each client is mapped as _entity_,
while each account is mapped as _alias_. An _entity_ may have multiple
_aliases_ associated with it. Policies can be attached to _alias_ and/or to
_entity_. Capabilities granted to token via _entities_ are an addition to
existing capabilities.

The alias name in combination with the authentication backend mount's accessor,
serve as the unique identifier of an alias.
[Auth methods and how they form aliases](https://www.vaultproject.io/docs/secrets/identity#mount-bound-aliases).

Setup example:
1. create 3 policies: base, first account and second account
2. get _mount accessor_ of auth method used for each account (example below
   gets value for userpass auth method)
	```shell
	$ vault auth list -format=json | jq -r '.["userpass/"].accessor' > accessor.txt
	```
3. create an entity (attach base policy, add custom metadata)
	```shell
	$ vault write identity/entity name=<entity_name> policies=<base_policy_name> \
		metadata=organization="ACME Inc." \
		metadata=team="QA"
	```
4. attach account to entity (previous command outputs `entity_id`)
	```shell
	$ vault write identity/entity-alias name=<account_username> \
        canonical_id=<entity_id> \
        mount_accessor=<accessor>
	```
5. review entity details
	```shell
	$ vault read identity/entity/id/<entity_id>
	```

_Groups_ can also be used to provide base policy to multiple _entities_. A
group can also have a subgroup. Group created in identity store is an internal
group (normal membership management). Specify `member_entity_ids` and/or
`member_group_ids` to add members.

Setup example:
1. create and upload group policy
2. create _group_, attach policy and member IDs (entity ID)
	```shell
	$ vault write identity/group name=<group_name> \
        policies=<group_policy> \
        member_entity_ids=<entity_id> \
        metadata=team="Engineering" \
        metadata=region="North America"
	```

External group can be created to serve as a mapping between to a group outside
of the identity store (f.e. LDAP, GitHub, etc). External group can have only
one alias. Changes made in the outside group get reflected in Vault only upon
subsequent login or renewal operation.

Setup example (GitHub):
1. get _mount accessor_ fot GitHub auth method:
	```shell
	$ vault auth list -format=json | jq -r '.["github/"].accessor' > accessor.txt
	```
2. configure to point to your organization
	```shell
	$ vault write auth/github/config organization=<organization_name>
	```
3. create external group
	```shell
	$ vault write identity/group name=<group_name> \
        policies=<policy_name> \
        type="external" \
        metadata=organization="Product Education"
	```
4. create _group alias_
	```shell
	$ vault write identity/group-alias name=<group_alias_name> \
        mount_accessor=$(cat accessor.txt) \
        canonical_id="<group_ID>"
	```

[Identity tokens](https://www.vaultproject.io/docs/secrets/identity#identity-tokens)

## Authentication

Before a client can interract with Vault, it must authenticate against an auth
method. Upon authentication, a token is generated. The token may have policy
attached, which is mapped at authentication time.

Identities have leases associated with them. User must reauthenticate after
given lease period. Identities can be renewed to avoid reauthentication - just
renew token with `vault token renew <token>`.

---

[Available methods](https://www.vaultproject.io/docs/auth)

Auth method is available at `auth/<path>` after being enabled, f.e.
`auth/github/`. However, they are enabled at `/sys/auth`, thus, user that
enables auth method needs access to that path.  Default path is auth method
name.

Userpass, Approle, Token (enabled by default) methods are built-in.

+ [AppRole](#approle)

### AppRole

[Documentation](https://www.vaultproject.io/docs/auth/approle)

Credentials are `RoleID` and `SecretID` (similar to username and password).
`SecretID` can be constrained by CIDR address.

Setup:
1. enable AppRole
2. create policy, f.e.
	```hcl
	# Login with AppRole
	path "auth/<path>/login" {
		capabilities = ["create", "read"]
	}

	# Read secrets
	path "secrets/dev/*" {
		capabilities = ["read"]
	}
	```
3. upload policy to Vault
4. create role
	```shell
	$ vault write auth/<path>/role/<role_name> policies=<policy_name>
	```
5. get role's credentials
	```shell
	$ vault read auth/<path>/role/<role_name>/role-id
	$ vault write -f auth/<path>/role/<role_name>/secret-id
	```
6. log in
	```shell
	$ vault write auth/<path>/login role_id=<role_id> secret_id=<secret_id>
	```

### Userpass

---

### CLI

If auth method is defined at custom path, specify `-path` with `vault login` as
well. All commands that are only used in the context of auth methods (such as
`vault tune`, `vault disable`, etc) can work with short version of path, f.e.
`custom` instead of `auth/custom`.

```shell
# Get help on auth method
$ vault auth help <method>

# List available auth methods
$ vault auth list

# Enable auth method
$ vault auth enable <method>
$ vault auth enable -path=<path> <method>
$ vault write sys/auth/<path> type=<auth_method>

# Login with interactive auth methods
$ vault login -method=<method> [auth specific key/value pairs]
# Userpass
$ vault login -method=userpass username=<username>

# Login programatically
$ vault write auth/<path>/login[/auth_specific_path] [auth specific key/value pairs]

# Remove all tokens generated by auth method
$ vault token revoke -mode path auth/github

# Disable auth method (also deletes all data stored by auth method)
$ vault auth disable <path>
```

After being enabled Auth method can be further configured or tuned. Tuning is
setting general settings that all methods share, such as default TTL or
description. Configuration is method specific; run `path-help` to find out
endpoints and their parameters.

```shell
# Set configurations - GitHub example
$ vault write auth/github/config organization=<name>

# Tune auth method
$ vault tune -description=<custom text> <path>
```

Each auth methods implements its own login endpoint. Use the
`vault path-help` mechanism to find the proper endpoint. F.e. GitHub is
`auth/github/login`. To determine available arguments run `path-help` on full
path with login endpoint.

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

## Auditing

All access to secrets can be audited. Record are stored in storage backend.

If auditing is enabled, failure to audit will prevent secret access.

# Configuration

Vault is configured using HCL files. Start production-syle server via command:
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
# Start Vault server with configuration file
$ vault server -config=<path_to_config>

# Initialize Vault
$ vault operator init
```

`operator init` outputs the following info only once:
+ _unseal keys_
+ _initial root token_

### Storage

Physical backend that Vault uses for storage. Dev server uses _inmem_ (in
memory).

+ `file` - saves in the local filesystem
+ `raft` - uses local directory and it must exist

---

### Listener

One or more listeners determine how Vault listens for API requests.

TLS enabled connection requires a certificate file and key file on each Vault
host. To disable TLS set `tls_disable` option to `1` or `"true"`.

# CLI

Constuct commands in the following way (options precede path and its
arguments):
```shell
$ vault <command> [options] [path] [args]
```

Intall auto-complete (adds setup to shell profile file):
```shell
$ vault -autocomplete-install
```

If the `VAULT_*` environment variables are set, the autocompletion will
automatically query the Vault server and return helpful argument suggestions.

Get help:
+ `vault <command> -help`
+ `vault path-help PATH`

### Token cache

Default token helper stores (cache) token in `~/.vault-token` file after
authentication.

---

### Writing data

Some commands can read data from stdin. If `-` is the entire argument, Vault
expects to read a JSON object, otherwise it expects just a value:
```shell
$ echo -n '{"value":"itsasecret"}' | vault kv put secret/password -
$ echo -n "itsasecret" | vault kv put secret/password value=-
```

Similar to stdin, Vault can also read data from files:
```shell
$ vault kv put secret/password @data.json
$ vault kv put secret/password value=@data.txt
```

---

### Environment variables

+ `VAULT_TOKEN` - Vault authentication token; overwrites valut in token helper
  (saved by `vault login`)
+ `VAULT_ADDR` - address of a Vault server as URL and port, f.e.
  `http://127.0.0.0:8200/`
+ `VAULT_FORMAT` - provide Vault output (read/status/write) in the specified
  format; valid formats are "table", "json", or "yaml"
+ `VAULT_SKIP_VERIFY` - if TLS is enabled and certificate is self signed

# API

[Documentation](https://www.vaultproject.io/api-docs)

Usefull endpoints:
+ `/sys/host-info` - underlying host system information
+ `/sys/mounts` - listing of enabled secrets engines

[Root protected API endpoints](https://learn.hashicorp.com/tutorials/vault/policies?in=vault/policies#root-protected-api-endpoints)

Include `X-Vault-Token` header with token value when running API requests,
f.e. cURL. Reneral form - `VAULT_ADDR/v1/<endpoint>` (as of now the only
available version is `v1`.

# References

+ [HashiCorp Certificate Prep](https://learn.hashicorp.com/collections/vault/certification)
+ [LinkedIn course](https://www.linkedin.com/learning/learning-hashicorp-vault/secrets-management-with-vault?u=2113185)
+ [Pluralsight certificate path](https://app.pluralsight.com/paths/certificate/hashicorp-certified-vault-associate)
