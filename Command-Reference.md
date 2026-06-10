# Command Reference

Quick reference for all pvectl commands. Run `pvectl help <command>` for full details.

**Syntax:** `pvectl <command> <resource_type> [ID...] [--flags]`

## Global Flags

| Flag | Short | Description | Default |
|------|-------|-------------|---------|
| `--output FORMAT` | `-o` | Output format: `table`, `json`, `yaml`, `wide` | `table` |
| `--verbose` | `-v` | Verbose output for debugging | off |
| `--config FILE` | `-c` | Path to configuration file | `~/.pvectl/config` |
| `--[no-]color` | | Force or disable colored output | auto (TTY) |

## Addressing resources by name

All VM and container commands accept a **VMID or a name** as the resource identifier.

- A **numeric argument** is matched against VMIDs first; if no VMID matches, it falls back to a name search.
- A **non-numeric argument** is always matched by name.

**Ambiguity rules:**

| Command type | Behaviour when name matches multiple resources |
|---|---|
| **Multi-target** (`start`, `stop`, `shutdown`, `restart`, `reset`, `suspend`, `resume`, `delete`) | Acts on **all** matches — a confirmation prompt lists every affected VMID before proceeding |
| **Single-target** (`clone`, `console`, `set`, `edit`) | **Errors** with an ambiguity message — use a VMID to disambiguate |
| **describe** `vm`/`container` | Outputs a full description block for **every** matching resource |

```bash
pvectl start vm web                   # start VM named "web"
pvectl stop ct db                     # stop container named "db"
pvectl describe vm web-prod           # describe every VM named "web-prod"
pvectl clone vm web --name web-clone  # clone by name (errors if ambiguous)
pvectl set vm web memory=4096         # set by name (errors if ambiguous)
```

**Name uniqueness:** VM and container names must be unique across the entire
cluster. `create`, `clone`, and renames via `set`/`edit` fail immediately if
the requested name is already used by any VM or container:

```
a VM or container named 'web' already exists (VMID 100 on pve1)
```

There is no `--force` override. `restore` does not enforce this check
(restoring a backup is intentionally permissive).

## Information

### get -- List resources

| Resource | Aliases | | Resource | Aliases |
|----------|---------|---|----------|---------|
| `nodes` | `node` | | `snapshots` | `snap` |
| `vms` | `vm` | | `backups` | `backup` |
| `containers` | `ct`, `cts` | | `templates` | `template` |
| `storage` | `stor` | | `tasks` | `task` |
| `disks` | `disk` | | `dns` | _(none)_ |
| `volumes` | `volume`, `vol` | | `hosts` | _(none)_ |
| `subscription` | `subscriptions`, `sub` | | `time` | _(none)_ |

| Flag | Description |
|------|-------------|
| `--node NODE` | Filter by node |
| `--vmid VMID` | Filter by VM/CT ID (repeatable) |
| `--storage STORAGE` | Filter by storage (backups) |
| `-w`, `--watch` | Auto-refresh mode |
| `--watch-interval SEC` | Refresh interval (default: 2) |
| `--limit N` | Max entries (default: 50, tasks) |
| `--since`, `--until` | Time range (YYYY-MM-DD or epoch, tasks) |
| `--type TYPE` | Task type filter |
| `--status STATUS` | Status filter (tasks) |
| `--all-nodes` | Search all nodes (tasks) |

```bash
pvectl get vms -l status=running             # Running VMs only
pvectl get containers --node pve1 -o json    # JSON output
pvectl get nodes -w --watch-interval 5       # Watch mode
pvectl get tasks --type vzdump --since 2026-01-01
pvectl get disks                             # Physical disks on all nodes
pvectl get disks --node pve1                 # Disks on specific node
pvectl get disks -l type=ssd,health=PASSED   # Filter by type and health
pvectl get disks -o wide                     # Extended columns (serial, vendor, WWN)
pvectl get dns --node pve1                   # Per-node DNS resolver settings
pvectl get hosts --node pve1                 # Per-node /etc/hosts contents
pvectl get services                          # systemd services on all online nodes
pvectl get services --node pve1              # systemd services on a specific node
pvectl get subscription                      # Subscription status across cluster (key masked)
pvectl get subscription --node pve1 -o wide  # Reveal full license key for one node
pvectl get time                              # Time and timezone for all online nodes
pvectl get time --node pve1                  # Time and timezone for a specific node
pvectl get vms -o yaml > vms.yaml            # Export full kubectl-style objects
pvectl get vms -o yaml | pvectl apply -f - --dry-run  # Round-trip into apply
```

> **Note:** `dns` and `hosts` are singleton resources per node — `--node NODE` is required.

> **Subscription:** the license key is masked by default (`pveXY-****1234`). Use `-o wide`, `-o json`, or `-o yaml` to retrieve the full key — those formats are opt-in, so revealing the key is always an explicit user choice.

> **Full objects:** for `vms`, `containers`, and `storage`, `-o yaml` and `-o json` emit full kubectl-style objects (`apiVersion`/`kind`/`metadata`/`spec`/`status`). YAML lists are multi-document streams (`---` separated) that pipe directly into `pvectl apply -f -`. The `status` section is informational and ignored by `apply`. Other resource types keep the flat key-value output.

See also: [Selectors & Filtering](Selectors-and-Filtering), [Output Formats](Output-Formats)

### describe -- Detailed resource info

```
pvectl describe RESOURCE_TYPE NAME [--node NODE] [--vmid VMID]
```

Types: `node NAME`, `vm VMID|NAME`, `container VMID|NAME`, `storage NAME`, `snapshot NAME`

```bash
pvectl describe node pve1
pvectl describe vm 100
pvectl describe vm web-prod          # by name — all matching VMs are shown
pvectl describe container db         # by name — all matching containers are shown
pvectl describe snapshot before-upgrade --vmid 100
```

### top -- Resource usage metrics

Types: `nodes`, `vms`, `containers`. Flags: `--sort-by FIELD` (cpu/memory/disk/netin/netout/name/node), `--all` (include stopped).

```bash
pvectl top nodes
pvectl top vms --sort-by cpu
```

### logs -- Task history, syslog, journal

| Type | ID | Source |
|------|-----|--------|
| `vm`, `container` | VMID | Task history |
| `node` | NAME | Syslog (or `--journal`) |
| `task` | UPID | Task detail log |

Flags: `--limit N`, `--since`/`--until`, `--type`, `--status`, `--service` (syslog), `--journal` (node), `--all-nodes` (VM/CT).

```bash
pvectl logs node pve1 --journal
pvectl logs vm 100 --all-nodes --type vzdump
pvectl logs task UPID:pve1:000ABC:...
```

### ping -- Connectivity check

Exit code 0 = connected, 4 = error.

```bash
pvectl ping              # Simple check
pvectl ping -o wide      # With latency
```

## Lifecycle

All lifecycle commands support: `--timeout SEC`, `--async`, `--wait`, `--all` (`-A`), `--node` (`-n`), `--yes` (`-y`), `--fail-fast`, `-l SELECTOR`. See [Selectors](Selectors-and-Filtering).

| Command | Description | Resource types |
|---------|-------------|----------------|
| **start** | Start VMs or containers | `vm`, `ct` |
| **stop** | Hard stop (power off) | `vm`, `ct` |
| **shutdown** | Graceful ACPI shutdown | `vm`, `ct` |
| **restart** | Reboot | `vm`, `ct` |
| **reset** | Hard reset (reset button) | `vm` only |
| **suspend** | Hibernate (save memory to disk) | `vm` only |
| **resume** | Resume from hibernation | `vm` only |

```bash
pvectl start vm 100
pvectl start vm web                          # by name — all matching VMs started
pvectl stop ct 200 201
pvectl stop ct db                            # by name
pvectl shutdown vm --all --node pve1 -l status=running --yes
pvectl restart vm 100 --wait --timeout 120
pvectl reset vm 100 101 102
pvectl suspend vm 100
pvectl resume vm 100
```

> **Name addressing:** A numeric argument is matched against VMIDs first; a non-numeric argument matches by name. Multi-target lifecycle commands act on every matching resource and prompt for confirmation when more than one resource matches. See [Addressing resources by name](#addressing-resources-by-name).

## CRUD

### create -- Create resources

```
pvectl create vm [ID] [--flags]          pvectl create snapshot NAME [--flags]
pvectl create container [ID] [--flags]   pvectl create backup ID... [--flags]
```

**VM/container:** `--name`, `--hostname` (CT), `--ostemplate` (CT), `--rootfs` (CT), `--node`, `--cores`, `--memory`, `--disk` (repeatable), `--net` (repeatable), `--tags`, `--pool`, `--interactive`, `--dry-run`, `--start`

**Backup:** `--storage` (required), `--mode` (snapshot/suspend/stop), `--compress` (zstd/gzip/lzo/0), `--protected`

**Snapshot:** `--vmid` (repeatable; cluster-wide if omitted), `--vmstate`, `--description`

```bash
pvectl create vm 100 --name web --cores 4 --memory 8192 --disk storage=local-lvm,size=50G
pvectl create container 200 --hostname nginx --ostemplate local:vztmpl/debian-12.tar.zst --rootfs storage=local-lvm,size=8G
pvectl create backup 100 --storage nfs-backup --mode snapshot
pvectl create snapshot before-upgrade --vmid 100 --vmid 101
```

### delete -- Delete resources

```
pvectl delete vm|container ID... [--flags]
pvectl delete snapshot NAME [--flags]
pvectl delete backup VOLID... [--flags]
pvectl delete storage NAME... [--flags]
```

Flags: `--yes` (`-y`, required), `--force` (`-f`, stop first), `--keep-disks`, `--purge`, `--all` (`-A`), `--node` (`-n`), `-l SELECTOR`.

Snapshot: `--vmid` (repeatable), `--all` (delete ALL snapshots instead of by name).

```bash
pvectl delete vm 100 --yes
pvectl delete vm 100 --force --keep-disks --yes
pvectl delete snapshot before-upgrade --vmid 100 --yes
pvectl delete snapshot --all --vmid 100 --yes
pvectl delete backup local:backup/vzdump-qemu-100-2026_01_01.vma.zst --yes
pvectl delete storage backup-nfs --yes
```

> **Note:** `delete storage` removes only the cluster-wide storage pool configuration entry — it does **not** wipe data on the underlying storage backend. Like all destructive operations, it requires `--yes` or interactive confirmation.

### clone -- Clone VM or container

Flags: `--name` (`-n`), `--newid`, `--target` (`-t`), `--storage` (`-s`), `--linked`, `--pool` (`-p`), `--cores`, `--memory`, `--yes` (`-y`).

```bash
pvectl clone vm 100 --name web-clone
pvectl clone vm 100 --target pve2 --linked --name thin-clone
pvectl clone ct 200 --name db-clone --memory 4096
```

### migrate -- Migrate to another node

Flags: `--target` (`-t`, required), `--online`, `--restart` (CT only), `--target-storage`, `--all` (`-A`), `--node` (`-n`), `--timeout` (default: 600), `--yes` (`-y`).

```bash
pvectl migrate vm 100 --target pve2 --online
pvectl migrate vm --all --node pve1 --target pve2 --yes
pvectl migrate ct 200 --target pve2 --restart
```

### feature -- Query whether a feature is available

Checks whether a Proxmox feature (`clone`, `snapshot`, `copy`) is available
for a VM or container. Availability depends on the storage type backing the
disks, current snapshot state, and other server-side conditions.

Exit code is `0` when the feature is available, `1` when unavailable, `5`
when the resource is not found, and `2` on invalid usage.

Flags: `--snapname` (snapshot name, required for some checks), `-o json|yaml` (machine-readable output).

```bash
pvectl feature vm 100 clone
pvectl feature ct 200 snapshot --snapname pre-upgrade
pvectl feature vm 100 copy
pvectl feature vm 100 clone -o json
```

Supported features (per Proxmox API): `clone`, `snapshot`, `copy`.

For VMs the API also returns the list of cluster nodes capable of hosting
the resource after the feature is applied; it is shown under a `nodes:`
line in plain output and in the `nodes` array in JSON/YAML output. The LXC
endpoint does not return this list.

### move disk -- Move disk/volume to another storage on the same node

Relocates a single VM disk or container volume to a different storage on
the same node. Source is kept as an unused entry by default; pass
`--delete-source` to remove it after a successful copy.

Async by default — the returned task UPID can be tracked with `pvectl get
tasks` or `pvectl logs task <upid>`. Use `--wait` to block until the move
completes (with optional `--timeout`).

Flags: `--target` (`-t`, required), `--format` (`-f`, VM only: `raw`, `qcow2`, `vmdk`), `--delete-source`, `--bandwidth` (`-b`, KiB/s), `--wait`, `--timeout` (default: 600), `--yes` (`-y`).

```bash
pvectl move disk vm 100 scsi0 --target storage2
pvectl move disk vm 100 scsi0 --target storage2 --format qcow2 --delete-source
pvectl move disk ct 200 rootfs --target storage2
pvectl move disk ct 200 mp0 --target storage2 --bandwidth 10240
pvectl move disk vm 100 scsi0 --target storage2 --wait
```

Notes:
- `--format` is rejected for containers — the LXC `move_volume` API does
  not accept a format parameter.
- `--bandwidth` is in KiB/s, matching the Proxmox API directly.

### edit -- Edit configuration

Open a resource configuration in your text editor. Flags: `--editor CMD` (default: `$EDITOR` or `vi`), `--dry-run`.

Supported resource types: `vm`, `container` (`ct`), `node`, `volume`, `dns`, `hosts`.

```bash
pvectl edit vm 100
pvectl edit container 200 --editor nano
pvectl edit node pve1
pvectl edit volume vm 100 scsi0
pvectl edit dns pve1
pvectl edit hosts pve1
pvectl edit vm 100 --dry-run
```

For `dns`, the node name is given as a positional argument. Editable
fields are `search` (required), `dns1`, `dns2`, `dns3`.

For `hosts`, the node name is given as a positional argument. The file
is edited as raw text — pvectl does not parse or validate the contents.
Proxmox requires the `pvelocalhost` entry to remain present; removing it
will be rejected with an error from the server. The original file digest
is sent with the update for optimistic concurrency control — if the file
was modified on the server in the meantime, Proxmox returns a digest
mismatch error.

### set -- Set resource properties (non-interactive)

Set configuration properties without opening an editor. Accepts `key=value` pairs as arguments.

Supported resource types: `vm`, `container` (`ct`), `node`, `volume`.

Flags: `--dry-run`, `--yes` (`-y`, skip confirmation for volume resize), `--node` (`-n`).

```bash
pvectl set vm 100 memory=4096 cores=2
pvectl set container 200 hostname=web01
pvectl set node pve1 description="Production node"
pvectl set node pve1 timezone=Europe/Warsaw
pvectl set volume vm 100 scsi0 size=+10G
pvectl set volume vm 100 scsi0 cache=writeback
pvectl set vm 100 memory=8192 --dry-run
```

> **Timezone:** `timezone=` on a node is routed to the dedicated `PUT /nodes/{node}/time` endpoint rather than the standard node config. Use IANA names (see `/usr/share/zoneinfo/zone.tab` on the node).

> **Note:** Volume resize (`size=`) is irreversible. A confirmation prompt is shown unless `--yes` is specified.

### template -- Convert to template (irreversible)

Flags: `--yes` (`-y`), `--force` (`-f`, stop first), `--disk DISK` (VM only, e.g., `scsi0`).

```bash
pvectl template vm 100 --yes
pvectl template vm 100 --force --yes
pvectl template ct 200 --yes
```

### unlink disk vm -- Remove disk(s) from VM config

Removes one or more disks from a VM configuration. By default, the disk entry
is converted to `unused[n]` in the VM config — the underlying volume is
preserved and can be re-attached later. With `--force`, the underlying volume
is physically deleted.

Multiple disks can be removed at once via a comma-separated list.

Flags: `--yes` (`-y`, skip confirmation), `--force` (physically delete the
underlying volume).

```bash
# Soft unlink — keeps the volume as unused0
pvectl unlink disk vm 100 scsi1

# Unlink multiple disks at once
pvectl unlink disk vm 100 scsi1,virtio0

# Permanently delete the underlying volume
pvectl unlink disk vm 100 scsi1 --force --yes
```

VM only — LXC containers are not supported by the Proxmox `/unlink` endpoint.

## Manifest Management

### pull -- Export configuration as YAML manifest

```
pvectl pull RESOURCE_TYPE [ID...] [--flags]
```

Exports resource configuration from the cluster as kubectl-like YAML manifest files with `apiVersion`, `kind`, `metadata`, and `spec` sections.

Types: `vm` (`vms`), `container` (`containers`, `ct`).

| Flag | Description |
|------|-------------|
| `-f FILE/DIR` | Output file (single resource) or directory (multiple) |
| `-l SELECTOR` | Filter by selector (repeatable) |
| `--all` | Pull all resources of given type |
| `--node NODE` | Limit to specific node |

Without `-f`, YAML is printed to stdout (pipe-friendly). With `--all` or `-l`, `-f` must point to a directory (path ending with `/` or existing directory).

File naming convention: `vm-{vmid}.yaml`, `ct-{vmid}.yaml`.

```bash
pvectl pull vm 100                        # stdout
pvectl pull vm 100 -f vm-100.yaml         # single file
pvectl pull vm 100 101 102 -f ./manifests/ # directory
pvectl pull vm --all -f ./manifests/       # all VMs
pvectl pull vm -l tags=prod -f ./manifests/ # by selector
pvectl pull container 200                  # container
pvectl pull vm --all --node pve1 -f ./manifests/  # specific node
```

**Manifest format:**

```yaml
apiVersion: pvectl/v1
kind: VirtualMachine
metadata:
  vmid: 100
  name: web-server
  node: pve1
spec:
  hardware:
    cpu:
      cores: 4
      sockets: 1
    memory:
      memory: 8192
    disks:
      scsi0:
        storage: local-lvm
        size: 50G
        format: raw
    network:
      net0:
        model: virtio
        bridge: vmbr0
        macaddr: "AA:BB:CC:DD:EE:FF"
  options:
    onboot: true
    boot:
      order:
        - scsi0
        - net0
```

Complex Proxmox values (network, disk, boot order, agent, startup) are parsed into structured YAML — not left as raw strings.

See also: apply, edit, get

### apply -- Apply YAML manifests to cluster

```
pvectl apply [RESOURCE_TYPE] -f FILE|DIR|- [--flags]
pvectl get vms -o yaml | pvectl apply -f - [--yes|--dry-run]
```

Applies resource configuration from YAML manifest files, kubectl-style: creates resources that don't exist, updates those that do. Shows a colored diff and asks for confirmation before applying. `push` remains as a backward-compatible alias.

Supported kinds: `VirtualMachine`, `Container`, `Storage`.

Without `-f`, reads YAML from **stdin** (pipe-friendly); `-f -` reads stdin explicitly. The resource type argument is optional — if omitted, the `kind` field in each manifest determines the type. Multi-document YAML streams (`---` separated) are supported; each document is applied independently.

| Flag | Description |
|------|-------------|
| `-f`, `--file` | YAML file, directory, or `-` for stdin (repeatable) |
| `--yes` (`-y`) | Auto-confirm without prompting |
| `--dry-run` | Show diff without applying changes |

```bash
pvectl apply -f vm-100.yaml               # single file
pvectl apply -f ./manifests/              # directory (*.yaml, *.yml)
pvectl apply vm -f vm-100.yaml --dry-run  # filter by type, preview only
pvectl apply -f vm-100.yaml --yes         # skip confirmation (CI/CD)
pvectl apply -f vm-new.yaml               # no vmid -> auto-assign
pvectl apply -f nfs-backup.yaml           # kind: Storage
pvectl apply storage -f nfs-backup.yaml --dry-run
pvectl get vms -o yaml | pvectl apply -f - --dry-run  # round-trip from get
pvectl pull vm 100 | pvectl apply --yes   # pipe from pull
```

> **Note:** Stdin mode requires `--yes` or `--dry-run` (interactive confirmation is not available when reading from pipe).

**Update behavior:** Fetches current configuration, computes a diff, and shows what will change before applying. Readonly keys (e.g., `digest`, `vmid`, `template`) are automatically excluded from the diff. Disk size changes are detected automatically and use the Proxmox resize API (not config PUT which only updates metadata). The `status` section emitted by `get -o yaml` is informational and ignored on apply.

**Create behavior:** When the VMID doesn't exist on the cluster, the resource is created. The manifest must include `metadata.node` to specify where to create it. If `metadata.vmid` is omitted, a new VMID is auto-assigned from the cluster via `/cluster/nextid` API and the source YAML file is updated with the assigned ID (single-document files only). Creating a Container requires `spec.general.ostemplate` — a create-only field that is ignored on update (so re-applying the same manifest stays idempotent). VM and container names must be unique cluster-wide; creating a guest with a name already in use fails with a clear error.

**Storage manifests:** Storage pools are a full manifest kind. Identity is `metadata.name` (storage pools are cluster-wide — `metadata.node` is not used), and `spec.type` is immutable after creation. Type-specific required fields are validated before any API call:

| `spec.type` | Required fields |
|-------------|-----------------|
| `dir` | `path` |
| `nfs` | `server`, `export` |
| `cifs` | `server`, `share` |
| `lvm` | `vgname` |
| `lvmthin` | `vgname`, `thinpool` |
| `zfspool` | `pool` |

```yaml
apiVersion: pvectl/v1
kind: Storage
metadata:
  name: backup-nfs
spec:
  type: nfs
  server: 10.0.0.5
  export: /srv/backup
  content: [backup]
```

> **Note:** Secret fields (passwords, encryption keys) are deliberately not representable in Storage manifests.

Manifest format reference: [docs/manifest-schema.md](https://github.com/pwojcieszonek/pvectl/blob/main/docs/manifest-schema.md) (generated by `rake docs:schema`).

See also: pull, get, edit, create, delete

## Snapshots & Backups

### rollback -- Rollback to snapshot

All changes since the snapshot are lost. Flags: `--yes` (`-y`, required), `--start`, `--timeout`, `--async`.

```bash
pvectl rollback snapshot 100 before-upgrade --yes
pvectl rollback snapshot 100 before-upgrade --yes --start
```

### restore -- Restore from backup

Flags: `--vmid` (required), `--storage`, `--force` (overwrite), `--start`, `--unique` (regenerate MACs/UUIDs), `--yes` (`-y`, required).

```bash
pvectl restore backup local:backup/vzdump-qemu-100-2026_01_01.vma.zst --vmid 200 --yes
pvectl restore backup local:backup/vzdump-qemu-100-2026_01_01.vma.zst --vmid 100 --force --yes
```

## Node Operations

### service -- Manage systemd services on Proxmox nodes

```
pvectl service <start|stop|restart|reload> SERVICE_NAME [--node NODE] [--yes]
```

Wraps the Proxmox `/nodes/{node}/services` API. Subcommands:

| Subcommand | Description | Confirmation |
|------------|-------------|--------------|
| `start`    | Start a stopped service | none |
| `stop`     | Stop a running service | required (`--yes` or prompt) |
| `restart`  | Hard restart a service | required (`--yes` or prompt) |
| `reload`   | Reload (graceful; falls back to restart) | none |

`--node` defaults to the context `default-node`.

```bash
pvectl service restart pveproxy --node pve1 --yes
pvectl service start cron                                # default-node from config
pvectl service stop pve-firewall --node pve1             # prompts before stopping
pvectl service reload syslog --node pve1
```

> **Warning:** restarting `pveproxy` or `pvedaemon` may momentarily disconnect the current API session. Restarting `corosync` or `pve-cluster` can disrupt cluster membership and quorum — only run these when you understand the impact.

Operations are asynchronous; the response includes the Proxmox task UPID. Inspect with `pvectl get tasks` and `pvectl logs task UPID`.

### apt -- Manage APT packages on Proxmox nodes

```
pvectl apt <list|update|changelog|versions> [PACKAGE] [--node NODE] [flags]
```

Wraps the Proxmox `/nodes/{node}/apt` API. Subcommands:

| Subcommand | Description | Flags |
|------------|-------------|-------|
| `list`      | List packages with a pending APT update | — |
| `update`    | Refresh the package index (`apt-get update`) | `--notify`, `--quiet` |
| `changelog` | Show the changelog for a package | `--version` |
| `versions`  | Show installed Proxmox-relevant package versions | — |

`--node` defaults to the context `default-node`.

```bash
pvectl apt list --node pve1                              # pending updates
pvectl apt update --node pve1 --quiet                    # refresh index quietly
pvectl apt changelog pve-manager --node pve1             # latest changelog
pvectl apt changelog pve-manager --node pve1 --version 8.2.4-1
pvectl apt versions --node pve1 -o wide                  # parity with pveversion -v
```

> **Note:** Proxmox does NOT expose `apt upgrade` over the API for security reasons. To install updates you must SSH to the node and run `apt full-upgrade` manually.

`apt update` is asynchronous; the response includes the Proxmox task UPID. Inspect with `pvectl get tasks` and `pvectl logs task UPID`.

### wakeonlan -- Wake a node via WoL

```
pvectl wakeonlan node NODE
```

Sends a Wake-on-LAN magic packet to a cluster node via `POST /nodes/{node}/wakeonlan`. The target node must have its MAC address registered in the cluster configuration beforehand (via `pvecm` or the Proxmox web UI). The Proxmox API returns the MAC address used for the packet on success — pvectl surfaces it in the result output.

```bash
pvectl wakeonlan node pve3                # send WoL to pve3
pvectl wakeonlan node pve3 -o json        # JSON output for scripting
```

> **Note:** The packet is dispatched by another online node in the cluster — at least one node must be reachable.

### get node-capabilities -- Show supported QEMU CPU models and machine types

```
pvectl get node-capabilities [--node NODE]
pvectl get caps [--node NODE]
```

Lists what a node supports via `/nodes/{node}/capabilities/qemu/cpu` and `/nodes/{node}/capabilities/qemu/machines`. Each row is one capability — either a CPU model (with vendor and a "custom" marker for user-defined models) or a machine type (q35 or i440fx, with the QEMU version in wide output).

When `--node` is omitted, pvectl walks online nodes and aggregates results; unreachable nodes are silently skipped.

```bash
pvectl get node-capabilities --node pve1
pvectl get caps --node pve1 -o wide          # adds VERSION column
pvectl get caps -o json                      # all online nodes
```

## Disk Operations

Volume resize and configuration changes are handled by the `set volume` and `edit volume` commands. See [set](#set----set-resource-properties-non-interactive) and [edit](#edit----edit-configuration) above.

```bash
pvectl set volume vm 100 scsi0 size=+10G         # Resize
pvectl set volume vm 100 scsi0 cache=writeback    # Change config
pvectl edit volume vm 100 scsi0                   # Interactive editor
```

## Interactive

### console -- Terminal session via WebSocket

Flags: `--node` (`-n`), `--user`, `--password`. Requires session auth (username/password). Disconnect: `Ctrl+]`.

```bash
pvectl console vm 100
pvectl console ct 200
```

### sendkey vm -- Send a QEMU monitor key event

Sends a single key sequence to a running VM through the QEMU monitor. The key string follows QEMU's qcode format (e.g., `ctrl-alt-delete`, `ret`, `esc`, `ctrl-alt-f1`) and is forwarded verbatim to the Proxmox API. VM-only -- LXC containers do not have a QEMU monitor.

Flags: `--node` (`-n`) -- node hosting the VM (used to disambiguate lookup).

```bash
pvectl sendkey vm 100 ctrl-alt-delete    # Reboot signal
pvectl sendkey vm 100 ret                # Press Enter
pvectl sendkey vm 100 esc                # Press Escape
pvectl sendkey vm 100 ctrl-alt-f1        # Switch Linux VT 1
pvectl sendkey vm 100 ret --node pve1    # Resolve via explicit node
```

The VM must be running -- the command exits with an error before issuing the API call when the VM is stopped. For sustained typing use `console vm` instead.

## Cloud-Init

Cloud-init management for QEMU VMs. LXC containers are not supported (cloud-init is a VM-only feature in Proxmox).

### cloudinit regenerate -- Rebuild cloud-init ISO

Rebuilds the cloud-init configuration drive (ISO) for a VM from the current Proxmox configuration. Required after editing cloud-init keys (`ciuser`, `cipassword`, `sshkeys`, `ipconfig0`, etc.) so the changes are picked up on the next guest boot.

Flags: `--node` (`-n`) -- source node (skips VMID lookup).

```bash
pvectl cloudinit regenerate vm 100
pvectl cloudinit regenerate vm 100 --node pve2
```

### cloudinit pending -- Show pending cloud-init changes

Lists cloud-init configuration entries that differ from those currently embedded in the active ISO. Use to preview what `regenerate` will apply.

Columns: `KEY`, `CURRENT`, `PENDING`, `ACTION` (`update`, `delete`, or `-`).

```bash
pvectl cloudinit pending vm 100
pvectl cloudinit pending vm 100 -o json
```

### cloudinit dump -- Print generated cloud-init YAML

Prints the auto-generated cloud-init configuration. `TYPE` selects which document:

- `user` -- user-data (`#cloud-config` YAML)
- `network` -- network-config
- `meta` -- meta-data (instance-id, hostname)

Output is raw text -- `-o json/yaml` is ignored for this subcommand.

```bash
pvectl cloudinit dump vm 100 user
pvectl cloudinit dump vm 100 network
pvectl cloudinit dump vm 100 meta > meta-data.yml
```

## Configuration

All subcommands under `pvectl config`. See [Configuration Guide](Configuration-Guide).

| Subcommand | Description |
|------------|-------------|
| `config view` | Display config (secrets masked) |
| `config get-contexts` | List all contexts (active marked `*`) |
| `config use-context NAME` | Switch active context |
| `config set-context NAME` | Create/modify context (`--cluster`, `--user`, `--default-node`) |
| `config set-cluster NAME` | Create/modify cluster (`--server`, `--certificate-authority`, `--insecure-skip-tls-verify`) |
| `config set-credentials NAME` | Create/modify credentials (`--token-id`, `--token-secret`, `--username`, `--password`) |

```bash
pvectl config view
pvectl config get-contexts
pvectl config use-context production
pvectl config set-cluster prod --server=https://pve.example.com:8006
pvectl config set-credentials admin --token-id=root@pam!pvectl --token-secret=xxx
pvectl config set-context prod --cluster=prod --user=admin
```

## Exit Codes

| Code | Meaning | | Code | Meaning |
|------|---------|-|------|---------|
| 0 | Success | | 4 | Connection error |
| 1 | General error | | 5 | Resource not found |
| 2 | Usage error | | 6 | Permission denied |
| 3 | Config error | | 130 | Interrupted (Ctrl+C) |

## See Also

- [Getting Started](Getting-Started) -- Installation and first commands
- [Configuration Guide](Configuration-Guide) -- Multi-cluster config, auth, env vars
- [Selectors & Filtering](Selectors-and-Filtering) -- Filter with `-l status=running,tags=prod`
- [Output Formats](Output-Formats) -- Table, wide, JSON, YAML
- [Workflows](Workflows) -- Common scenarios and batch operations
- [Troubleshooting](Troubleshooting) -- Debug mode, common issues
