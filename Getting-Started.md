# Getting Started

This guide walks you through installing pvectl, connecting to your Proxmox cluster, and running your first commands.

## Installation

### From RubyGems

```bash
gem install pvectl
```

### Via Bundler

Add pvectl to your `Gemfile`:

```ruby
gem "pvectl"
```

Then run:

```bash
bundle install
```

### Requirements

- **Ruby** >= 3.0.0
- A Proxmox VE cluster with API access enabled
- An API token or user credentials (API token is recommended)

> **Tip:** If you are unsure which Ruby version you have, run `ruby --version`.

## Initial Configuration

When you run pvectl for the first time without a configuration file, it launches an interactive wizard that guides you through the setup.

Simply run any command (for example, `pvectl get nodes`) and the wizard will start automatically:

```
$ pvectl get nodes
Proxmox server URL (e.g., https://pve.example.com:8006): https://pve.example.com:8006
Verify SSL certificate? (y/n) y
Authentication method:
  1. API Token (recommended)
  2. Username/Password
Enter number: 1
Token ID (e.g., root@pam!tokenid): root@pam!pvectl
Token Secret: ********
Context name: [default] production
```

After completing the wizard, pvectl saves your configuration to `~/.pvectl/config` in a kubeconfig-style YAML format. The resulting file looks like this:

```yaml
apiVersion: pvectl/v1
kind: Config
clusters:
  - name: production
    cluster:
      server: https://pve.example.com:8006
      insecure-skip-tls-verify: false
users:
  - name: production-user
    user:
      token-id: root@pam!pvectl
      token-secret: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
contexts:
  - name: production
    context:
      cluster: production
      user: production-user
current-context: production
```

You can also configure pvectl using environment variables instead of the config file. See the [Configuration Guide](Configuration-Guide) for details.

## Your First Commands

### 1. Verify connectivity

Start by checking that pvectl can reach your Proxmox cluster:

```
$ pvectl ping
OK - Connected to pve.example.com
```

If the connection fails, you will see an error message with the reason (timeout, connection refused, etc.) and pvectl will exit with code 4.

### 2. List cluster nodes

```
$ pvectl get nodes
NODE     STATUS    CPU   MEMORY         UPTIME
pve1     online    12%   16.2/31.9 GB   45d 12h
pve2     online     8%   12.8/31.9 GB   45d 12h
pve3     online    15%   22.1/63.8 GB   30d 6h
```

### 3. List virtual machines

```
$ pvectl get vms
VMID   NAME           STATUS    CPU   MEMORY        NODE
100    web-server     running     2   2.0/4.0 GB    pve1
101    db-primary     running     4   8.0/16.0 GB   pve2
102    monitoring     running     1   1.0/2.0 GB    pve1
103    dev-sandbox    stopped     0   0.0/4.0 GB    pve3
```

### 4. Get detailed information about a VM

```
$ pvectl describe vm 100
Name:         web-server
VMID:         100
Status:       running
Node:         pve1

CPU:
  Cores:      2
  Sockets:    1
  Type:       host

Memory:
  Current:    2048 MB
  Balloon:    1024 MB

Disks:
  scsi0:      local-lvm:vm-100-disk-0  (32G)
  scsi1:      local-lvm:vm-100-disk-1  (64G)

Network:
  net0:       virtio=AA:BB:CC:DD:EE:01, bridge=vmbr0

Snapshots:
  before-upgrade    2026-01-15 10:30:00
  weekly-backup     2026-02-01 03:00:00
```

### 5. Check resource usage

```
$ pvectl top nodes
NODE     CPU     MEMORY          DISK            UPTIME
pve1     12.3%   16.2/31.9 GB   120.5/450.0 GB  45d 12h
pve2      8.1%   12.8/31.9 GB    98.2/450.0 GB  45d 12h
pve3     15.7%   22.1/63.8 GB   210.3/900.0 GB  30d 6h
```

You can also view metrics for VMs and containers:

```
$ pvectl top vms
VMID   NAME           CPU     MEMORY        NODE
100    web-server     23.5%   1.8/4.0 GB    pve1
101    db-primary     45.2%   12.3/16.0 GB  pve2
102    monitoring      5.1%   0.8/2.0 GB    pve1
```

> **Note:** By default, `pvectl top vms` and `pvectl top containers` only show running resources. Use `--all` to include stopped ones.

## Output Formats

pvectl supports four output formats, controlled by the `-o` flag.

### Table (default)

The default format. Compact, human-readable columns:

```
$ pvectl get vms
VMID   NAME           STATUS    CPU   MEMORY        NODE
100    web-server     running     2   2.0/4.0 GB    pve1
101    db-primary     running     4   8.0/16.0 GB   pve2
```

### Wide

Extended table with additional columns (varies by resource type):

```
$ pvectl get vms -o wide
VMID   NAME         STATUS   CPU  MEMORY       NODE  UPTIME     TAGS       POOL
100    web-server   running    2  2.0/4.0 GB   pve1  12d 5h     web,prod   production
101    db-primary   running    4  8.0/16.0 GB  pve2  12d 5h     db,prod    production
```

### JSON

Machine-readable JSON, useful for scripting and piping to tools like `jq`:

```
$ pvectl get nodes -o json
[
  {
    "node": "pve1",
    "status": "online",
    "cpu": 0.123,
    "memory_used": 17394617549,
    "memory_total": 34254577664,
    "uptime": 3933120
  }
]
```

### YAML

YAML output, useful for configuration management tools:

```
$ pvectl get nodes -o yaml
---
- node: pve1
  status: online
  cpu: 0.123
  memory_used: 17394617549
  memory_total: 34254577664
  uptime: 3933120
```

## Watch Mode

Monitor resources in real time with the `-w` (or `--watch`) flag. The display auto-refreshes every 2 seconds (configurable):

```bash
# Watch cluster nodes (refreshes every 2 seconds)
pvectl get nodes -w

# Watch VMs with a 5-second refresh interval
pvectl get vms -w --watch-interval 5
```

Press `Ctrl+C` to stop watching.

Watch mode clears the screen on each refresh so you always see a clean, up-to-date view, similar to the `watch` Unix command.

## Getting Help

### General help

```bash
pvectl help
```

This shows all available commands with brief descriptions.

### Command-specific help

```bash
pvectl help get
pvectl help describe
pvectl help start
```

Each command includes usage examples, available flags, and notes.

### Version

```bash
pvectl --version
```

### Debug mode

If something is not working as expected, enable verbose output to see API requests and responses:

```bash
pvectl get nodes -v
```

For full stack traces on errors, set the `GLI_DEBUG` environment variable:

```bash
GLI_DEBUG=true pvectl get nodes
```

## Next Steps

Now that you have pvectl up and running, explore further:

- **[Configuration Guide](Configuration-Guide)** — Set up multiple clusters, switch contexts, use environment variables
- **[Command Reference](Command-Reference)** — Detailed documentation for every command and flag
- **[Selectors & Filtering](Selectors-and-Filtering)** — Filter VMs and containers by status, tags, and more with `-l`
- **[Workflows](Workflows)** — Common scenarios like deploying VMs, backup and restore, batch operations
