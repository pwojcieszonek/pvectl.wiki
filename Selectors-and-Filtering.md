# Selectors & Filtering

Selectors let you filter resources using kubectl-style expressions with the `-l` flag. Instead of listing individual VMIDs, you describe _which_ resources you want to act on by their attributes.

## Syntax

```
pvectl <command> <resource_type> -l <field><operator><value>
```

The `-l` flag (long form: `--selector`) accepts a selector string. You can pass multiple selectors — they are combined with AND logic (all conditions must match).

## Operators

| Operator | Name | Example | Description |
|----------|------|---------|-------------|
| `=` | Equals | `-l status=running` | Exact match |
| `!=` | Not equal | `-l status!=stopped` | Excludes matching resources |
| `=~` | Wildcard match | `-l name=~web-*` | Glob-style `*` matching |
| `in` | List match | `-l "status in (running,paused)"` | Matches any value in the list |

The `=~` operator converts `*` to a regex `.*`, anchored to start and end of the value. The `in` operator requires parentheses — quote the expression to prevent shell interpretation: `-l "status in (running,paused)"`.

## Supported Fields

Both VM and container selectors support the same four fields:

| Field | Description | Example values |
|-------|-------------|----------------|
| `status` | Resource status | `running`, `stopped`, `paused` |
| `name` | Resource name | `web-01`, `db-master` |
| `tags` | Proxmox tags | `prod`, `staging`, `backup` |
| `pool` | Resource pool | `production`, `dev` |

### Disk selectors

Physical disk selectors (`get disks`) support:

| Field | Description | Example values |
|-------|-------------|----------------|
| `type` | Disk type | `ssd`, `hdd`, `unknown` |
| `health` | SMART health | `PASSED`, `FAILED`, `UNKNOWN` |
| `used` | Usage status | `LVM`, `ZFS`, `ext4`, `partitions` |
| `node` | Node name | `pve1`, `pve2` |
| `gpt` | GPT partition table | `yes`, `no` |
| `mounted` | Currently mounted | `yes`, `no` |

```bash
pvectl get disks -l type=ssd                     # SSD disks only
pvectl get disks -l health=PASSED,node=pve1      # Healthy disks on pve1
pvectl get disks -l gpt=yes,mounted=yes          # Mounted GPT disks
```

### Tags behavior

Tags in Proxmox are stored as semicolon-separated strings (e.g., `prod;web;critical`). Selectors match against individual tags — `-l tags=prod` matches any resource that has `prod` among its tags, not just resources where the entire tag string equals `prod`.

## Combining Selectors

Multiple conditions use AND logic — all must match. You can combine within one flag (comma-separated) or across multiple `-l` flags — both are equivalent:

```bash
pvectl stop vm -l status=running,tags=prod     # comma-separated
pvectl stop vm -l status=running -l tags=prod  # multiple flags (same result)
```

## Commands Supporting Selectors

Selectors work with commands that operate on multiple resources using the `--all` flag:

| Command group | Commands |
|---------------|----------|
| **Lifecycle** | `start`, `stop`, `shutdown`, `restart`, `reset`, `suspend`, `resume` |
| **Migration** | `migrate vm`, `migrate ct` |
| **Deletion** | `delete vm`, `delete ct` |

When using selectors, you do not need to specify resource IDs — the command fetches all resources and filters them. Combine with `--all` and optionally `--node` to narrow scope.

## Examples

```bash
# Stop all running VMs
pvectl stop vm --all -l status=running

# Restart containers tagged "staging"
pvectl restart ct --all -l tags=staging

# Migrate VMs matching a name pattern to another node
pvectl migrate vm -l name=~web-* --target pve2

# Stop VMs that are either running or paused
pvectl stop vm --all -l "status in (running,paused)"

# Find all production VMs that are NOT running
pvectl stop vm --all -l tags=prod -l status!=running

# Combine node filter with selector
pvectl shutdown vm --all --node pve1 -l tags=dev --yes
```

> **Tip:** Use `--yes` (`-y`) to skip the confirmation prompt when operating on multiple resources in scripts.
