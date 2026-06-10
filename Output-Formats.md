# Output Formats

pvectl supports four output formats, controlled by the global `-o` (or `--output`) flag. The default format is `table`.

```
pvectl <command> <resource_type> -o <FORMAT>
```

Available formats: `table`, `wide`, `json`, `yaml`.

## Table (default)

Aligned columns with color-coded status values. Clean, borderless layout similar to `kubectl`.

```
$ pvectl get vms
NAME      VMID  STATUS   NODE   CPU     MEMORY
web-01    100   running  pve1   12%/4   2.1/4.0 GB
web-02    101   running  pve1   8%/2    1.5/4.0 GB
db-01     200   stopped  pve2   -/4     -/8.0 GB
```

Status colors: **running** = green, **stopped** = red, **paused** = yellow, unknown = dim gray.

## Wide (`-o wide`)

Extended table with additional columns (uptime, template, tags, disk, HA, etc.) omitted from the default view.

```
$ pvectl get vms -o wide
NAME      VMID  STATUS   NODE   CPU     MEMORY      UPTIME   TEMPLATE  TAGS       DISK       IP  AGENT  HA       BACKUP
web-01    100   running  pve1   12%/4   2.1/4.0 GB  3d 12h   -         prod, web  15/50 GB   -   -      ignored  -
db-01     200   stopped  pve2   -/4     -/8.0 GB    -        -         prod, db   18/50 GB   -   -      -        -
```

For single-resource commands like `describe`, wide falls back to the standard vertical key-value layout.

## JSON (`-o json`)

Machine-readable JSON output. Collections render as arrays, single resources as objects. Pretty-printed.

For **VMs, containers, and storage pools**, JSON output is an array of full kubectl-style objects (`apiVersion`/`kind`/`metadata`/`spec`/`status`):

```bash
$ pvectl get vms -o json
[
  {
    "apiVersion": "pvectl/v1",
    "kind": "VirtualMachine",
    "metadata": {"vmid": 100, "name": "web-01", "node": "pve1", "status": "running"},
    "spec": {"hardware": {"cpu": {"cores": 4}}},
    "status": {"phase": "running"}
  }
]
```

Other resource types render as flat key-value objects:

```bash
$ pvectl get nodes -o json
[
  {"name": "pve1", "status": "online", "cpu": "12%/16", "memory": "24.1/64.0 GB"}
]
```

Ideal for scripting with `jq`:

```bash
# Names of running VMs
pvectl get vms -o json | jq -r '.[] | select(.status.phase=="running") | .metadata.name'

# VMID list for a script
pvectl get vms -o json | jq -r '.[].metadata.vmid'
```

## YAML (`-o yaml`)

Config-file-style output. Nil values render as YAML null (`~`).

For **VMs, containers, and storage pools**, YAML output is a multi-document stream (`---` separated) of full kubectl-style objects that pipes directly into `pvectl apply -f -`. The `status` section is informational and ignored by `apply`:

```
$ pvectl get vms -o yaml
---
apiVersion: pvectl/v1
kind: VirtualMachine
metadata:
  vmid: 100
  name: web-01
  node: pve1
  status: running
spec:
  hardware:
    cpu:
      cores: 4
status:
  phase: running
```

Other resource types render as a flat list:

```
$ pvectl get nodes -o yaml
---
- name: pve1
  status: online
```

## Color Control & Piping

pvectl auto-detects TTY and enables colors accordingly. Override with `--color` (force on) or `--no-color` (force off). The `NO_COLOR` environment variable ([no-color.org](https://no-color.org/)) is also respected.

Priority: `--no-color` > `--color` > `NO_COLOR` env > TTY auto-detection.

> **Note:** JSON and YAML output never includes ANSI color codes. Colors only apply to table and wide formats.

When piping, colors are auto-disabled (stdout is not a TTY). Use `--color` with `less -R` to preserve them:

```bash
pvectl get vms --color | less -R                     # force colors through pipe
pvectl get vms -o json | jq -r '.[].metadata.name'   # JSON for scripting
pvectl get vms -o yaml > snapshot.yaml               # YAML manifests for apply -f
pvectl get vms -o yaml | pvectl apply -f - --dry-run # round-trip into apply
```
