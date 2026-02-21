# Configuration Guide

pvectl uses a kubeconfig-style configuration file to manage connections to multiple Proxmox clusters. Each cluster, user credentials, and context (cluster + user pair) are defined separately, allowing you to switch between environments with a single command.

## Configuration File

### Location

The default configuration file is located at:

```
~/.pvectl/config
```

You can override this path with the `PVECTL_CONFIG` environment variable or the `--config` CLI flag.

### File Permissions

pvectl creates the configuration directory (`~/.pvectl/`) with mode `0700` and the config file with mode `0600` (owner read/write only). This protects API tokens and passwords from other users on the system.

If pvectl detects insecure permissions (readable by group or others), it prints a warning:

```
Warning: Configuration file has insecure permissions. Consider running: chmod 600 ~/.pvectl/config
```

### First Run

When no configuration file exists, pvectl launches an interactive setup wizard (if running in a terminal). The wizard prompts for:

1. **Proxmox server URL** (e.g., `https://pve.example.com:8006`)
2. **SSL verification** preference
3. **Authentication method** (API Token or Username/Password)
4. **Credentials** for the chosen method
5. **Context name** (defaults to `default`)

The wizard creates a complete configuration file with a single cluster, user, and context ready to use.

## File Format

The configuration file uses YAML with a structure inspired by kubeconfig:

```yaml
apiVersion: pvectl/v1
kind: Config

clusters:
  - name: production
    cluster:
      server: https://pve1.example.com:8006
      insecure-skip-tls-verify: false
      certificate-authority: /path/to/ca.crt    # optional
      timeout: 30                                # optional, seconds
      retry-count: 3                             # optional
      retry-delay: 1                             # optional, seconds
      max-retry-delay: 30                        # optional, seconds
      retry-writes: false                        # optional

users:
  - name: admin-prod
    user:
      token-id: root@pam!pvectl
      token-secret: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

contexts:
  - name: prod
    context:
      cluster: production
      user: admin-prod
      default-node: pve1                         # optional

current-context: prod
```

### Top-Level Fields

| Field | Required | Description |
|-------|----------|-------------|
| `apiVersion` | Yes | Always `pvectl/v1` |
| `kind` | Yes | Always `Config` |
| `clusters` | Yes | List of cluster definitions |
| `users` | Yes | List of user credentials |
| `contexts` | Yes | List of contexts binding clusters to users |
| `current-context` | Yes | Name of the active context |

## Concepts: Clusters, Users, Contexts

The configuration is built around three independent concepts that are composed together:

### Clusters

A **cluster** defines _where_ to connect. It contains the Proxmox server URL, SSL settings, and optional connection tuning (timeouts, retries).

```yaml
clusters:
  - name: production
    cluster:
      server: https://pve1.example.com:8006
      insecure-skip-tls-verify: false
```

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `server` | Yes | -- | Proxmox API URL with port |
| `insecure-skip-tls-verify` | No | `false` | Skip TLS certificate verification |
| `certificate-authority` | No | -- | Path to custom CA certificate |
| `timeout` | No | `30` | Request timeout in seconds |
| `retry-count` | No | `3` | Maximum retry attempts |
| `retry-delay` | No | `1` | Base delay between retries (seconds) |
| `max-retry-delay` | No | `30` | Maximum delay cap for exponential backoff |
| `retry-writes` | No | `false` | Whether to retry write (mutating) operations |

### Users

A **user** defines _who_ is connecting. It contains authentication credentials -- either an API token or username/password.

```yaml
users:
  - name: admin-prod
    user:
      token-id: root@pam!pvectl
      token-secret: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### Contexts

A **context** binds a cluster and a user together, defining a complete connection profile. It optionally specifies a default node for operations that require one.

```yaml
contexts:
  - name: prod
    context:
      cluster: production      # references a cluster by name
      user: admin-prod         # references a user by name
      default-node: pve1       # optional
```

The `cluster` and `user` fields are references -- they must match the `name` of an entry in the `clusters` and `users` lists respectively.

**Think of it this way:** _Cluster_ = where, _User_ = who, _Context_ = where + who combined under a single name.

## Authentication Methods

### API Token (Recommended)

API tokens are the preferred authentication method. They are scoped, revocable, and do not expire when a user's password changes.

```yaml
users:
  - name: admin-prod
    user:
      token-id: root@pam!pvectl
      token-secret: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

The `token-id` format is `<user>@<realm>!<token-name>`:
- `root@pam!pvectl` -- token named `pvectl` for the `root` user in the `pam` realm
- `admin@pve!automation` -- token named `automation` for the `admin` user in the `pve` realm

To create an API token in Proxmox, go to **Datacenter > Permissions > API Tokens** or use the Proxmox CLI:

```bash
pveum user token add root@pam pvectl --privsep=0
```

> **Note:** `--privsep=0` disables privilege separation, giving the token the same permissions as the user. For production, consider creating a dedicated user with minimal permissions and a privilege-separated token.

### Username/Password

Username/password authentication is supported but not recommended for automation. Passwords may change, and this method requires pvectl to store the password in plain text in the config file.

```yaml
users:
  - name: dev-user
    user:
      username: root@pam
      password: your-password-here
```

> **Warning:** Password authentication stores credentials in plain text. Make sure the config file has restrictive permissions (`chmod 600 ~/.pvectl/config`). Prefer API tokens whenever possible.

## Managing Multiple Clusters

A key strength of the configuration system is managing multiple Proxmox clusters from a single config file. Define separate clusters, users, and contexts, then switch between them.

### Example: Production + Staging

```yaml
apiVersion: pvectl/v1
kind: Config

clusters:
  - name: production
    cluster:
      server: https://pve-prod.example.com:8006
      insecure-skip-tls-verify: false
  - name: staging
    cluster:
      server: https://pve-staging.example.com:8006
      insecure-skip-tls-verify: true

users:
  - name: admin-prod
    user:
      token-id: root@pam!pvectl
      token-secret: aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee
  - name: admin-staging
    user:
      token-id: root@pam!pvectl
      token-secret: 11111111-2222-3333-4444-555555555555

contexts:
  - name: prod
    context:
      cluster: production
      user: admin-prod
      default-node: pve1
  - name: staging
    context:
      cluster: staging
      user: admin-staging

current-context: prod
```

### Switching Contexts

```bash
# See all available contexts (active marked with *)
pvectl config get-contexts

# Switch to staging
pvectl config use-context staging

# Temporarily override without changing config file
PVECTL_CONTEXT=staging pvectl get vm
```

## Config Subcommands

All configuration management is done through `pvectl config <subcommand>`:

| Subcommand | Description |
|------------|-------------|
| `config view` | Display current configuration (secrets masked) |
| `config get-contexts` | List all contexts (active marked with `*`) |
| `config use-context NAME` | Switch to a different context |
| `config set-context NAME` | Create or modify a context |
| `config set-cluster NAME` | Create or modify a cluster definition |
| `config set-credentials NAME` | Create or modify user credentials |

### `config view`

Displays the full configuration file with secrets (token secrets, passwords) replaced by `********`.

```bash
pvectl config view              # YAML output (default)
pvectl config view -o json      # JSON output
```

### `config get-contexts`

Lists all defined contexts. The currently active context is marked with `*`.

```bash
$ pvectl config get-contexts
  CURRENT  NAME     CLUSTER     USER           NODE
  *        prod     production  admin-prod     pve1
           staging  staging     admin-staging
```

### `config use-context`

Switches the active context. The change is persisted to the config file immediately.

```bash
$ pvectl config use-context staging
Switched to context "staging".
```

### `config set-cluster`

Creates a new cluster definition or modifies an existing one.

```bash
# Add a new cluster
pvectl config set-cluster lab \
  --server=https://pve-lab.local:8006 \
  --insecure-skip-tls-verify

# Modify an existing cluster's server URL
pvectl config set-cluster production \
  --server=https://pve-new.example.com:8006

# Set a custom CA certificate
pvectl config set-cluster production \
  --certificate-authority=/etc/ssl/certs/proxmox-ca.crt
```

### `config set-credentials`

Creates or modifies user credentials. Supports both API token and password authentication.

```bash
# Set API token credentials (recommended)
pvectl config set-credentials admin \
  --token-id=root@pam!pvectl \
  --token-secret=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

# Set username/password credentials
pvectl config set-credentials dev-user \
  --username=root@pam \
  --password=secret
```

For new users, you must provide a complete set of credentials (either `--token-id` + `--token-secret` or `--username` + `--password`). For existing users, you can update individual fields.

### `config set-context`

Creates a new context or modifies an existing one. A context links a cluster to a user.

```bash
# Create a new context
pvectl config set-context prod \
  --cluster=production \
  --user=admin

# Set a default node for the context
pvectl config set-context prod \
  --default-node=pve1
```

For new contexts, `--cluster` and `--user` are required. For existing contexts, only the fields you provide are updated.

### Full Setup Example

Setting up a new cluster from scratch using subcommands:

```bash
# 1. Define the cluster (where)
pvectl config set-cluster production \
  --server=https://pve.example.com:8006

# 2. Define the credentials (who)
pvectl config set-credentials admin-prod \
  --token-id=root@pam!pvectl \
  --token-secret=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

# 3. Create a context (where + who)
pvectl config set-context prod \
  --cluster=production \
  --user=admin-prod \
  --default-node=pve1

# 4. Switch to the new context
pvectl config use-context prod

# 5. Verify connectivity
pvectl ping
```

## Environment Variables

Environment variables override config file values, providing a way to use pvectl in CI/CD pipelines and scripts without a config file.

| Variable | Description | Config Equivalent |
|----------|-------------|-------------------|
| `PROXMOX_HOST` | Proxmox server URL | `clusters[].cluster.server` |
| `PROXMOX_TOKEN_ID` | API token ID | `users[].user.token-id` |
| `PROXMOX_TOKEN_SECRET` | API token secret | `users[].user.token-secret` |
| `PROXMOX_USER` | Username (password auth) | `users[].user.username` |
| `PROXMOX_PASSWORD` | Password (password auth) | `users[].user.password` |
| `PROXMOX_VERIFY_SSL` | SSL verification (`true`/`false`/`1`/`0`/`yes`/`no`) | `clusters[].cluster.insecure-skip-tls-verify` |
| `PROXMOX_TIMEOUT` | Request timeout in seconds | `clusters[].cluster.timeout` |
| `PROXMOX_RETRY_COUNT` | Maximum retry attempts | `clusters[].cluster.retry-count` |
| `PROXMOX_RETRY_DELAY` | Base retry delay in seconds | `clusters[].cluster.retry-delay` |
| `PROXMOX_MAX_RETRY_DELAY` | Maximum retry delay cap | `clusters[].cluster.max-retry-delay` |
| `PROXMOX_RETRY_WRITES` | Retry write operations (`true`/`false`) | `clusters[].cluster.retry-writes` |
| `PVECTL_CONTEXT` | Override active context | `current-context` |
| `PVECTL_CONFIG` | Alternative config file path | `--config` flag |

### CI/CD Example

Using environment variables in a CI pipeline (no config file needed):

```bash
export PROXMOX_HOST=https://pve.example.com:8006
export PROXMOX_TOKEN_ID=ci@pve!automation
export PROXMOX_TOKEN_SECRET=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
export PROXMOX_VERIFY_SSL=true

pvectl get vm
pvectl get node
```

### Temporary Context Override

Override the active context for a single command without modifying the config file:

```bash
PVECTL_CONTEXT=staging pvectl get vm
```

## Loading Hierarchy

Configuration values are resolved with the following priority (highest wins):

```
CLI flags  >  Environment variables  >  Config file  >  Built-in defaults
```

For example, if `timeout` is set to `30` in the config file, `60` in the `PROXMOX_TIMEOUT` environment variable, and not specified on the CLI -- the effective value is `60`.

### Built-in Defaults

When a value is not specified in any source, these defaults apply:

| Setting | Default |
|---------|---------|
| `timeout` | `30` seconds |
| `retry-count` | `3` |
| `retry-delay` | `1` second |
| `max-retry-delay` | `30` seconds |
| `retry-writes` | `false` |
| `insecure-skip-tls-verify` | `false` (SSL verified) |

## Security Notes

### File Permissions

- The config directory (`~/.pvectl/`) is created with mode `0700` (owner only)
- The config file is created with mode `0600` (owner read/write only)
- pvectl warns at startup if permissions are too open
- Always run `chmod 600 ~/.pvectl/config` after manual edits

### Secret Masking

- `pvectl config view` replaces all `token-secret` and `password` values with `********`
- Secrets are never printed in logs or error messages

### API Tokens Over Passwords

Prefer API tokens for these reasons:
- **Scoped** -- tokens can have limited permissions via privilege separation
- **Revocable** -- revoke a token without changing the user's password
- **Stable** -- tokens survive password changes and rotations
- **No session** -- tokens authenticate directly, no login/ticket flow needed

### Environment Variable Security

When using environment variables (e.g., in CI/CD):
- Never echo or log variables containing secrets
- Use your CI system's secret management (GitHub Actions secrets, GitLab CI variables, etc.)
- Set variables only for the duration of the command when possible:
  ```bash
  PROXMOX_TOKEN_SECRET=xxx pvectl get vm
  ```
