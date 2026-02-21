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
NAME      VMID  STATUS   NODE   CPU  MEMORY
web-01    100   running  pve1   2    4096
web-02    101   running  pve1   2    4096
db-01     200   stopped  pve2   4    8192
```

Status colors: **running** = green, **stopped** = red, **paused** = yellow, unknown = dim gray.

## Wide (`-o wide`)

Extended table with additional columns (uptime, tags, PID, etc.) omitted from the default view.

```
$ pvectl get vms -o wide
NAME      VMID  STATUS   NODE   CPU  MEMORY  UPTIME   TAGS        PID
web-01    100   running  pve1   2    4096    3d 12h   prod;web    12345
db-01     200   stopped  pve2   4    8192    -        prod;db     -
```

For single-resource commands like `describe`, wide falls back to the standard vertical key-value layout.

## JSON (`-o json`)

Machine-readable JSON output. Collections render as arrays, single resources as objects. Pretty-printed.

```bash
$ pvectl get vms -o json
[
  {"name": "web-01", "vmid": 100, "status": "running", "node": "pve1"},
  {"name": "db-01", "vmid": 200, "status": "stopped", "node": "pve2"}
]
```

Ideal for scripting with `jq`:

```bash
# Names of running VMs
pvectl get vms -o json | jq '.[] | select(.status=="running") | .name'

# VMID list for a script
pvectl get vms -o json | jq -r '.[].vmid'
```

## YAML (`-o yaml`)

Config-file-style output. Nil values render as YAML null (`~`).

```
$ pvectl get vms -o yaml
---
- name: web-01
  vmid: 100
  status: running
  node: pve1
```

## Color Control & Piping

pvectl auto-detects TTY and enables colors accordingly. Override with `--color` (force on) or `--no-color` (force off). The `NO_COLOR` environment variable ([no-color.org](https://no-color.org/)) is also respected.

Priority: `--no-color` > `--color` > `NO_COLOR` env > TTY auto-detection.

> **Note:** JSON and YAML output never includes ANSI color codes. Colors only apply to table and wide formats.

When piping, colors are auto-disabled (stdout is not a TTY). Use `--color` with `less -R` to preserve them:

```bash
pvectl get vms --color | less -R            # force colors through pipe
pvectl get vms -o json | jq '.[] | .name'   # JSON for scripting
pvectl get vms -o yaml > snapshot.yaml      # YAML for config snapshots
```
