Vault is a secrets management solution. It provides central location where all
secrets are stored, encryption at rest and in transit, ACL (Access Control
List), audit. Exposes RESTful JSON API. Distributed as a single binary that
contains both client and server applications.

[HashiCorp Cloud Platform](https://learn.hashicorp.com/tutorials/cloud/vault-introduction?in=vault/cloud)

# Contents

+ [Simple workflow](#simple-workflow)
+ [Concepts](#concepts)
	+ [Dev server](#dev-server)
	+ [Seal/Unseal](#seal/unseal)
	+ [Lease, renew and revoke](#lease,-renew-and-revoke)
	+ [Tokens](#tokens)
	+ [Response wrapping](#response-wrapping)
	+ [Policies](#policies)
	+ [Password policies](#password-policies)
	+ [High availability](#high-availability)
	+ [Agent](#agent)
+ [Components](#components)
	+ [Storage backend](#storage-backend)
	+ [Secrets engine](#secrets-engine)
	+ [Authentication](#authentication)
	+ [Auditing](#auditing)
+ [Configuration](#configuration)
	+ [Listener](#listener)
	+ [Storage](#storage)
+ [UI](#ui)
+ [CLI](#cli)
	+ [Management](#management)
+ [API](#api)
+ [Enterprise](#enterprise)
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

`-format=json` parameter can be provided for easy integration with other tools,
like __jq__.

```shell
$ vault kv get <path>
$ vault kv get secret/hello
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

Single operator (with sudo on `sys/seal` path) can seal Vault again. All state
is cleared from memory, including encryptions key. It will also be sealed, if
server has restarted or if storage layer encounters an unrecoverable error.

During UI initialization use `keys` (not `keys_base64`) to enter _Unseal key
portion_.

```shell
# Initializa server and set custom number of shares and threshold
$ vault operator init -key-shares=6 -key-threshold=4

# Unseal (enter threshold number of keys, one by one)
$ vault operator unseal

# Seal
$ vault operator seal
```

### Auto Unseal

Delegates the responsibility of securing the unseal key from users to a trusted
device or service. At startup Vault will connect to the device or service
implementing the seal and ask it to decrypt the master key that Vault read from
storage.

Certain operations in Vault require a quorum of users to perform. When using a
Shamir seal the unseal keys must be provided to authorize these operations. When
using Auto Unseal these operations require recovery keys instead. Initializing
with an Auto Unseal yields recovery keys. Number of recovery key shares and
threshold number can not be the same - number of shares must be greater greater
than threshold by at least one.

```shell
# Initializa server with auto-unseal and set custom recovery shares
$ vault operator init -recovery-shares=6 -recovery-threshold=4
```

Once Vault is sealed via API, unseal API with Auto Seal requires the recovery
key fragments.

It is possible to migrate between Auto-unseal service, from Auto-unseal to
Shamir secret sharing and vice versa through
[seal migration](https://www.vaultproject.io/docs/concepts/seal#seal-migration).

[Auto unseal with AWS KMS](https://learn.hashicorp.com/tutorials/vault/autounseal-aws-kms)

## Lease, renew and revoke


All dynamic secrets and `service` type authentication tokens have associated
_leases_ - metadata such as time duration, renewability, etc.

A _lease_ can be revoked - secret is immediately invalidated and renewals are
prevented. Can be done manually via API, CLI, or automatically by Vault (when
lease is expired). When a token is revoked, all associated leases will be
revoked as well.

`lease_id` is a unique identifier for a _lease_ - can be obtained by `vault
read` command. Used in _lease_ management commands, such as `vault lease
renew`. Contains a prefix, which is the path, where the secret was requested
from. Prefix can be used to revoke tree of secrets, f.e. `vault lease revoke
-prefix aws/`, but requires `sudo` permissions.

_Lease duration_ is TTL in seconds for which _lease_ is valid. Consumer must
renew the lease within that time. User can optionally request a specific amount
of remaining on the lease (`increment`) - _from the current time_. Secrets
engine may ignore `increment` argument, thus, return value should always be
inspected. Lease duration is calculated at request time plus `increment`.
`increment` can be shorter than inital TTL, but if new duration exceeds maximum
TTL, then Vault sets lease duration to the maximum remaining TTL.

When secret revokation request is made, first, Vault revokes the lease, and
then queues the secret deletion request to secrets engine. 

```shell
# List leases
$ vault list sys/leases/lookup/<path>
$ vault list sys/leases/lookup/consul/creds/<name>

# View properties
$ vault write sys/lease/lookup// lease_id=<lease_id>

# Renew
$ vault lease renew <lease_id>

# Revoke
$ vault lease revoke <lease_id>
# Revoke all leases associated with a path
$ vault lease revoke -prefix <prefix_path>
```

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

Batch tokens are encrypted blobs that carry enough information to be used for
Vault actions. However it lack features of service tokens. Batch tokens can not
be revoked.
| Characteristic	| service	| batch	|
|-------------------|-----------|-------|
| can be root		| yes		| no	|
| can have child tokens	| yes	| no	|
| renewable, can be periodic, can have explicit max TTL	| yes	| no	|
| has accessor		| yes		| no	|
| has cubbyhole		| yes		| no	|
| revoked with parent (if not orphan)	| yes	| stops working	|
| storage			| persistent	| not stored	|
| ID prefix			|  `s.`		| `b.`	|
| Can be used across Performance Replication clusters	| no	| yes	|
| Creation scales with performance standby node count	| no	| yes	|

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

Original token is stored in the cubbyhole secrets engine. The wrapped secret
can
be unwrapped using the single-use (`lookup` does not spend the use) wrapping
token. No one except wrapping token can access the original value, including
user or system that created the initial token and root. The wrapping token is
short-lived (has separate TTL than the wrapped secret) and can be revoked. Any Vault response can be distributed using the
response wrapping. Wrapping token can only be a service token.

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
used again. 

Wrapping token validation:
+ if wrapping token did not arrive - trigger alert
+ perform lookup - immediately tells if token was unwrapped or is experied -
  should trigger alert for cause investigation
+ validate creation path (ideally full path) - matches expectation
+ failed unwrap - trigger alert

Response wrapping is per-request and is triggered by providing desired TTL for
wrapping token: `X-Vault-Wrap-TTL` for API, `-wrap-ttl` for CLI.

```shell
# Request wrapping token (actual token is saved in cubbyhole)
$ vault <command> create -wrap-ttl=<duration> <path>
$ vault token create -wrap-ttl=5m
$ vault kv get -wrap-ttl=2h secrets/<path>

# Unwrap actual token
$ vault unwrap <wrapping_token>
# Or authenticate as wrapping token and run unwrap command
$ VAULT_TOKEN=<WRAPPING_TOKEN> vault unwrap
# Or authenticate via login command
$ vault login <WRAPPING_TOKEN>
$ vault unwrap
```

`sys/wrapping` endpoint provides several action to wrapping token holder:
+ `sys/wrapping/lookup` - fetch token's creation time, creation path, and TTL
+ `sys/wrapping/unwrap` - get the original secret
+ `sys/wrapping/rewrap` - migrate data to a new response-wrapping token
+ `sys/wrapping/wrap` - a helper endpoint that echoes back the data sent to it
in a response-wrapping token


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
  capabilities        = ["create"]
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

## High Availability

High availability mode is automatically enabled when using a data store that
supports it.

One node becomes the active node, while the rest are standby. Stanby nodes are
not able to process client requests - requests are either forwarded to active
node (default option) or client is redirected (failback option). Enterprise
licence provides an option to provide read-only access for standby nodes.

Active node places a lock in a data store, with meta information about active
node. If storage backend does not support locking, then different storage can
be configured separately for HA.

Server settings:
+ `cluster_address` option in [listener](#listener)
+ `cluster_addr` in [general settings](#general-settings)
+ `api_addr` in [general settings](#general-settings)

## Agent

Vault Agent is a client daemon that assists with application integration and
secrets caching and provides the following features:
+ [Auto-Auth](#auto-auth)
+ [Caching](#caching)
+ [Templates](#templates)

```shell
# Start Vault agent
$ vault agent -config=<path>
```

Example configuration:
```hcl
pid_file = "./pidfile"

vault {
  address = "http://10.0.101.62:8200"
}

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

### Configuration

Options:
+ [vault stanza](https://www.vaultproject.io/docs/agent#vault-stanza) specifies the connection settings to Vault server
+ `pid_file` - path to the file in which the agent's Process ID (PID) should be
stored
+ `exit_after_auth` (default is `false`) - if set to true, the agent will exit
with code 0 after a single successful auth

---

### Auto-Auth

Automatically authenticates client to Vault and manages the token renewal
process for locally-retrieved dynamic secrets. Tokens can be response-wrapped
or encrypted, so application would have to perform these steps itself.

[auto_auth stanza](https://www.vaultproject.io/docs/agent/autoauth) defines
auth method to be used and its configuration.

`sink` stanza defines where to store tokens and dynamic secrets obtained from
Vault server. The only available type right now is _file_.

```hcl
auto_auth {
  method "name" {
    mount_path = "path/to/auth_method/on/vault/server"
	config = {}
  }

  sink "file" {
    config = {
	  path = "/path/to/local/file"
	}
  }
}
```

---

### Caching

Client-side caching of responses containing newly created tokens and responses
containing leased secrets generated off of these newly created tokens. Works
with `Auto-Auth` to skip authentication. Also renews and revokes secrets and
tokens.

Agent automatically evicts cache based on requests types and response code, but
it can also be triggered manually via `/agent/v1/cache-clear` endpoint.

```shell
# Completely reset cache
$ curl --request POST --data '{ "type": "all" }' \
       $VAULT_AGENT_ADDR/agent/v1/cache-clear
```

+ [cache stanza](https://www.vaultproject.io/docs/agent/caching)
+ [listener stanza](https://www.vaultproject.io/docs/agent#listener-stanza)

Listener block has a `require_request_header` setting, which is set to `true`
requers proper header (`X-Vault-Request` set to `true`) for all requests.

```hcl
cache {
  use_auto_auth_token = true
}

listener "tcp {
  address     = "127.0.0.1:8100"
  tls_disable = true
}
```

---

### Templates

Rendering of user supplied templates, using the token generated by the
`Auto-Auth`. Uses Consul template markup. Can also set permissions on the
resulting file (Unix style); by default inherits permissions from parent
directory.

Can run arbitrary command (generally under 30 seconds execution time), some
options are:
+ set env variable
+ update application

+ [template stanza](https://www.vaultproject.io/docs/agent/template)
+ [template_config stanza](https://www.vaultproject.io/docs/agent/template-config)

```hcl
template {
  source      = "/path/to/source"
  destination = "/path/to/rendered/file"
  perm        = "640"
}
```

# Components

Vault architecture consists of _core_, which is responsible for lifecycle
management, processing requests, etc, and plugins with different
functionaloties:.
+ Authentication methods - use a trusted system (AWS AIM, LDAP/Active Directory,
Kubernetes RBAC) to authenticate clients to Vault.
+ Audit - stream out response/request to external system
+ Storage backend - where Vault stores data at rest (AWS RDS, Consul); storage
never sees the original secret, as it is encrypted by Vault
+ [Secret engines](#secret-engine) - implementation of secrets, f.e. key/value
pair, database plugin (for MySQL, PostreSQL, Oracle, etc), which has dynamic
secret feature, RabbitMQ, AWS IAM, PKI (certificates), SSH and so on.

## Secrets engine

+ [KV](#kv)
+ [Cubbyhole](#cubbyhole)
+ [Identity](#identity)
+ [Transit](#transit)
+ [Database](#database)
+ [Consul](#consul)
+ [SSH](#ssh)
+ [AWS secrets engine](#aws-secrets-engine)

Vault abstracts away handling of secrets, thus, making it possible to work with
physical systems, databases, HSMs, AWS AMI, etc. Read/write/delete/list
operations are forwarded to the corresponding secrets engine.

Secrets egnine can work in one of the following ways:
+ store sensetive data in Vault (storage backend)
+ generate sensetive data (f.e. certificate)
+ encrypt existing data

Path prefix is used to determine (longest prefix match) which secrets engine
should request be forwarded to. Paths (thus, engines) are completely isolated
and can't communicate with each other. Secret engine can be moved (unlike auth
method), but all existing leases are revoked and policy paths need to be
updated.

All engines are enabled at `/sys/mounts`. Disabling engine also revokes all 
secrets and removes Vault data and configuration.
```shell
# List available engines
$ vault secrets list

# Enable
$ vault secrets enable <secret_engine>
$ vault secrets enable -path=<path> <secret_engine>

# Tune
$ vault secrets tune <path>
$ vault secrets tune -description="Custom description" <path>

# Check available configurations
$ vault path-help /sys/mounts/<path>/
# Change configurations (most likely path)
$ vault write <path>/config <parameter>=<value>

# Disable
$ vault secrets disable <path>

# Move
$ vault secrets move <source_path> <destination_path>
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

---

Dynamics secret is a way to provide temporary credentials to the clients (f.e.
application) instead of long lived credentials (since application could reveal
secrets in logs, error reports, monitoring and so on). Also each client gets a
unique set of credentials. This makes it easy to revoke the compromised
secret that affects only one client. Dynamic secrets are generated when they
are accessed (do not exist until they are read).

### KV

Simple key/value store. KV Secrets Engine has 2 versions: `kv` and `kv-v2`,
which is a versioned `kv` engine. By default [KV Secrets Engine](https://www.vaultproject.io/docs/secrets/kv/kv-v2)
(`kv-v2`) is enabled at `secret/` when running in dev mode. Version 1 can be
upgraded to version 2, but not vice versa.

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

Acts as a special "locker" for secrets. Used for [response wrapping](#response-wrapping).
Namespaced under particular token (even root token can not access this data).
If that token expires or is revoked, all secrets are revoked as well.

Enabled by default at `cubbyhole` path. Can not be disabled or removed.  All
tokens can read and write to cubbyhole by `default` policy.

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

---

### Transit

[Documentation](https://www.vaultproject.io/api-docs/secret/transit)

Provides encryption as a service (does not store data).
[List of supported key types](https://www.vaultproject.io/docs/secrets/transit#key-types).

Supported actions:
+ encrypt/decrypt
+ sign and verify
+ generate hashes
+ create random bytes

#### Key management

Create named cryptographic key. Either submit data as an argument or use `-f`
flag to let Vault do it itself (same applies for _rotate_ operation).

Each key is actually a map of keys, where key is a version. New version is
created by rotating a key. Future encryptions requests will use new key, old
data can still be decrypted by old keys in a keyring. 

Upgrade already-encrypted data to a new key - Vault will decrypt it with
appropriate key and encrypt the resulting plaintext. Does not reveal the
plaintext data.

Encryption key configuration can be changed to specify minimum version allowed
to be used to encrypt data, decrypt data, if key is allowed to be deleted, etc.
If data was encrypted with the version of the key, that is no longer availabe
(because of configuration and subsequent key rotations), the client should
rewrap it. Available versions of key are referred as _working set_ (loaded into
memory). Archived keys are stored in storage. _min_encryption_version_ set to 0
means any key can be used for encryption.

```shell
# Create a key
$ vault write -f transit/keys/<key_name>

# List keys
$ vault list <path>

# Read key info
$ vault read transit/keys/<key_name>

# Update configuration
$ vault write transit/keys/<key_name>/config <parameter>=<value>

# Rotate a key
$ vault write -f transit/keys/<key_name>/rotate

# Remove a key(s)
$ vault transit/keys/<key_name>/trim
# Remove all keys before version 5
$ vault transit/keys/<key_name>/trim min_available_version=5
```

---

#### Encrypt/decrypt data

Encrypt plaintext data with a named key. All plaintext data must be
base64-encoded, because Vault can also accept binary format, such as PDF.
Returns ciphertext with a `vault:v1` prefix - `vault` just identifies that is
was wrapped by Vault, `v1` indicates what key version was used (when key is
rotated, version is incremented). The rest is a base64 concatenation of the
initialization vector (IV) and ciphertext.

Vault API imposes a maximum request size of 32MB to prevent a
denial of service attack. This can be tuned per listener block in the Vault
server configuration.

Decrypt action returns base64-encoded string.

When large amount of data needs to be encrypted, data key (encryption key used
to encrypt data in previous steps) can be requested. Vault returns plaintext of
this data key along with its ciphertext, so that client can even save
ciphertext alongside the original data. When data needs to be decrypted, client
requests Vault to return data key (decrypt ciphertext) that was used to encrypt
it.

```shell
# Encrypt
$ vault write transit/encrypt/<key_name> plaintext=$(base64 <<< "my secret data")

# Decrypt
$ vault write transit/decrypt/<key_name> ciphertext=<...>
$ base64 --decode <<< "plaintext_value"

# Rewrap data
$ vault write transit/rewrap/<key_name> ciphertext=<...>

# Request datakey
$ vault write -f transit/datakey/plaintext/<key_name>
```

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

---

### Identity

Identity (client) management solution for Vault. Enabled
by default, can not be disabled, moved or duplicated. Each client is mapped as an _entity_,
while each account (or auth method object) is mapped as an _alias_. An _entity_ may have multiple
_aliases_ associated with it. Policies can be attached to _alias_ and/or to
_entity_. Capabilities granted to token via _entities_ are an addition to
existing capabilities.

The alias name in combination with the authentication backend mount's accessor,
serve as the unique identifier of an alias.
[Auth methods and how they form aliases](https://www.vaultproject.io/docs/secrets/identity#mount-bound-aliases).

Policies attached directly to token generally act as static policies, since
association is update only at creation and/or renewal time. With identities
each request is assessed to check which policies are assigned, thus, resulting
in more dynamic policy association.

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
	$ entity_id=$(vault read identity/entity/name/<entity_name> -format=json | jq .data.id -r
	$ vault write identity/alias name=<account_username> \
		canonical_id=<entity_id> \
		mount_accessor=<accessor>
	```
5. review entity details
	```shell
	$ vault read identity/entity/id/<entity_id>
	```

| Auth method	| Property used for name parameter (when creating alias)	|
|---------------|-----------------------------------------------------------|
| Userpass		| name	|
| AppRole		| role-id	|

_Groups_ are used to provide policies to multiple _entities_. A
group can also contain a subgroup. Group created in identity store is an internal
group (Vault membership management). Specify `member_entity_ids` and/or
`member_group_ids` to add members.

Setup example:
1. create and upload group policy
2. get entity id
	```shell
	$ vault read identity/entity/name/<entity_name> -format=json | jq .data.id -r
	```
3. create _group_, attach policy and member IDs (entity ID)
	```shell
	$ vault write identity/group name=<group_name> \
		policies=<group_policy> \
		member_entity_ids=<entity_id> \
		metadata=team="Engineering" \
		metadata=region="North America"
	```

External group can be created to serve as a mapping for group outside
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

---

### Consul

Configure access to Consul server:
```shell
$ vault write <path>/config/access address=<url> token=<consul_token>
```

Create a role that binds to consule role
```shell
$ vault write <path>/roles/<role_name> name=<role_name> policies=<consul_policy>
```

Get credentials
```shell
$ vault read <path>/creds/<role_name>
```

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

All CLI example below will use default path (name of method), but it can be set
to anything else with `-path` parameter when auth method is being enabled.

+ [AppRole](#approle)
+ [Userpass](#userpass)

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
	$ vault write auth/approle/role/<role_name> policies=<policy_name>
	```
5. get role's credentials
	```shell
	$ vault read auth/approle/role/<role_name>/role-id
	$ vault write -f auth/approle/role/<role_name>/secret-id
	```
6. log in
	```shell
	$ vault write auth/approle/login role_id=<role_id> secret_id=<secret_id>
	```

---

### Userpass

```shell
# Create user
$ vault write auth/userpass/users/<username> password=<password>
```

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

[Documentation](https://www.vaultproject.io/docs/configuration)

Vault is configured using HCL or JSON file or environment variables. Basic
block and configurations:
```hcl
listener "tcp" {}

storage "type" {}

seal "type" {}

service_registration "type" {} # Register Vault service with Consul or K8s

telemetry {}

ui            = [true | false]
disable_mlock = [true | false]
cluster_addr  = "https://address:port"
api_addr      = "https://address:port"
```

Simple example with `raft` storage:
```hcl
storage "raft" {
  path    = "./vault/data"
  node_id = "node1"
}

listener "tcp" {
  address     = "127.0.0.1:8200"
  tls_disable = "true"
}

api_addr     = "http://127.0.0.1:8200"
cluster_addr = "https://127.0.0.1:8201"
ui           = true
```

Initialization is the process of configuring Vault. This only happens once when
the server is started against a new backend that has never been used with Vault
before. When running in HA mode, this happens once per cluster, not per server.
During initialization, the encryption keys are generated, unseal keys are
created, and the initial root token is setup.

```shell
# Start Vault server with configuration file
$ vault server -config=<path_to_config>

# Check server status
# Does not require authorization
$ vault status

# Initialize Vault
$ vault operator init
```

`operator init` outputs the following info only once:
+ _unseal keys_
+ _initial root token_

## General settings

`api_addr` is the address (full URL) to advertise to route client requests
(what clients should use to communicate with current node).

`cluster_addr` indicates the address (full URL) and port to be used for
communication between the Vault nodes in a cluster (what other nodes in the
cluster should use to communicate with current node).

`ui` activates the UI (automatically enabled in dev server), Runs on the same
port as the Vault listener and accessible at `<host>:<port>/ui`.

`disable_mlock`, mlock prevents memory from being swapped to disk. Set to
`false` by default. Only available on Unix-like system, disabled on other
platforms. Can be disabled if swap is encrypted, recommended to be disabled for
integrated storage (raft).

`service_registration` used to register Vault service with Consul or K8s.

## Storage

Physical backend that Vault uses for storaging all of its data, except the
configuration audit devices, auth methods, and secrets engines.

Storage types:
+ object (AWS S3)
+ database (MySQL)
+ key/value (HashiCorp Consul)
+ file (local filesystem)
+ memory (dev server uses by default)
+ integrated storage (raft)

Officially HashiCorp supported options are Consul and Raft.

### File

Saves data in the local filesystem.

---

### Raft

Uses [raft consensus](https://www.consul.io/docs/architecture/consensus)
protocol and local storage. Meant to be run on a cluster, since data is
replicated. Directory must pre-exist.

```hcl
storage "raft" {
  path    = "/path/to/directory"
  node_id = "unique_node_identifier"

  retry_join {
    leader_api_addr = "https://node1.vault.local:8200"

	# optional, specify path to certificate
	leader_ca_cert_file = "/path/to/file"
  }
}
```

Retry join block is used to specify an existing member of a cluster for current
node to contact. Add block for each member of the cluster, including the node
on which it is configured (so that it can recognize itself, when it is the
first node in the cluster).

## Listener

One or more listeners determine how Vault listens for API requests. Currently
the only supported listener type is `tcp`.

```hcl
listener "tcp" {
  # define address on which Vault is listening
  # default port is 8200
  address = "127.0.0.1:8200"

  # if node is part of cluster
  # address for cluster communication
  # default port is listening port plus 1
  cluster_address = "127.0.0.1:8201

  # optional, path to TLS public certificate and its key
  tls_cert_file = "path/to/public/cert.crt"
  tls_key_file  = "path/to/private/cert.key"
}
```

TLS enabled connection requires a certificate file and key file on each Vault
host. To disable TLS set `tls_disable` option to `1` or `"true"`.

---

## High availability

## Seal settings

Optional stanza. Required when setting Auto-unseal.

```hcl
seal "type_name" {}
```

## Telemetry

# UI

Not enabled by default in production mode. Runs on the same port as API, f.e.
`http://127.0.0.1:8200/ui`.

To launch API explorer check `learn_ui_api.hcl` policy, launch web CLI and type
`api` in search bar.

Interpret `/sys/mounts` output
```shell
$ jq -r '.data | keys' response_<unix_timestamp>.json
```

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

To output just the value of desired field use `-field` option with the
corresponding field name, f.e.
```shell
# Output just token to save it to file or environment variable
$ vault token create -field=token
```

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

## Management

Rekeying Vault is changing values for unseal and master key (can also change
seal settings as part of it). Requires unseal key shares or recovery key shares
to perform it

Rotating encryption keyring is adding a new encryption key, but also saving
previous versions. New key is going to be used with future operations with
data. Doesn't require unseal or recovery key, but need to be logged in with an
identity that has permissions to perform this action.

```shell
$ vault operator rekey <key>
# Initialize rekey process
# Optionally update seal settings
$ vault operator rekey -init -key-shares=5 -key-threshold=3 <key>
# Continue rekey process by supplying unseal or recovery key shares
$ vault operator rekey

# Check the encryption key status 
$ vault operator key-status
# Rotate key in keyring
$ vault operator rotate
```

# API

[Documentation](https://www.vaultproject.io/api-docs)

Usefull endpoints:
+ `/sys/host-info` - underlying host system information
+ `/sys/mounts` - listing of enabled secrets engines

[Root protected API endpoints](https://learn.hashicorp.com/tutorials/vault/policies?in=vault/policies#root-protected-api-endpoints)

Include `X-Vault-Token` header with token value when running API requests,
f.e. cURL. General form - `VAULT_ADDR/v1/<endpoint>` (as of now the only
available version is `v1`).

# Enterprise

+ [Replication](#replication)
+ [HSM support](https://www.vaultproject.io/docs/enterprise/hsm)
+ [Automated integrated storage snapshots](https://www.vaultproject.io/docs/enterprise/automated-integrated-storage-snapshots)
+ [Lease count quotas](https://www.vaultproject.io/docs/enterprise/lease-count-quotas)
+ [Entropy augmentation](https://www.vaultproject.io/docs/enterprise/entropy-augmentation)
+ [Seal wrap](https://www.vaultproject.io/docs/enterprise/sealwrap)
+ [Namespaces](https://www.vaultproject.io/docs/enterprise/sealwrap)
+ [Control groups](https://www.vaultproject.io/docs/enterprise/control-groups)
+ [MFA](https://www.vaultproject.io/docs/enterprise/mfa)
+ [Sentinel](https://www.vaultproject.io/docs/enterprise/sentinel)

## Replication

Enterprise only feature. Cluster is a unit of replication. One cluster is
primary, while secondary clusters receive data (leader/follower model).
Replication is asynchonious - primary cluster does not wait for acknowledgement
from secondary clusters.

Replication options:
+ disaster recovery - all data is replicated including tokens and leases,
  however, secondary clusters do not serve any requests from clients
+ performace - each cluster keeps track of it's own tokens and leases, while
  configurations, policies and supporting secrets (K/V values, encryption keys
  for Transit engine, etc) are replicated; data modification requests are
  forwarded to the primary cluster

Using replication requires a storage backend that supports transactional
updates, such as Consul.

## Namespaces

Namespaces are isolated environments that functionally exist as _Vaults within
a Vault_. They have separate login paths and support creating and managing data
isolated to their namespace. Namespaces can be nested. Child namespace can
reference parent identities in their own policies; similarly parent namespace
can reference child identities.

API request path and `X-Vault-Namespace` header can be used to specify
namespace value. Full name can be specified in the API request or in header.
Alternatively partial header can be specified in header, while the remaining
part is specified in the request (examples below are identical):
+ request: `ns1/ns2/secret/foo`
+ request: `secret/foo`, header: `ns1/ns2/`
+ request: `ns2/secret/foo`, header: `ns1/`

API paths that can be called only from root namespace:
+ sys/init
+ sys/license
+ sys/leader
+ sys/health
+ sys/metrics
+ sys/config/state
+ sys/host-info
+ sys/key-status
+ sys/storage
+ sys/storage/raft

# References

+ [HashiCorp Certificate Prep](https://learn.hashicorp.com/collections/vault/certification)
+ [LinkedIn course](https://www.linkedin.com/learning/learning-hashicorp-vault/secrets-management-with-vault?u=2113185)
+ [Pluralsight certificate path](https://app.pluralsight.com/paths/certificate/hashicorp-certified-vault-associate)
