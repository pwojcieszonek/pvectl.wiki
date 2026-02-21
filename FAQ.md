# FAQ

## How is pvectl different from the Proxmox web UI?

pvectl provides a command-line interface to the Proxmox API, complementing the web UI with:

- **Automation** — shell scripts, CI/CD pipelines, cron jobs
- **Batch operations** — act on multiple resources with [selectors](Selectors-and-Filtering): `-l status=running`
- **Scripting** — pipe [JSON output](Output-Formats) to `jq` for programmatic processing
- **Multi-cluster** — switch between clusters like `kubectl config use-context`

## Can I use pvectl with multiple clusters?

Yes. pvectl uses kubeconfig-style contexts. Each context maps a cluster and user (credentials):

```bash
pvectl config get-contexts                    # list contexts
pvectl config use-context staging             # switch cluster
PVECTL_CONTEXT=production pvectl get nodes    # one-off override
```

See the [Configuration Guide](Configuration-Guide) for setup details.

## Does pvectl support Proxmox Backup Server (PBS)?

Currently, pvectl targets the **Proxmox VE (PVE) API** only. Backup operations (create, delete, restore) use PVE's built-in backup mechanism. Direct PBS integration is planned for a future release.

## How do I automate pvectl in scripts?

Use these features for automation:

- **`-o json`** — machine-readable output, pipe to `jq`
- **`--yes` (`-y`)** — skip confirmation prompts
- **Exit codes** — deterministic codes for error handling

```bash
#!/bin/bash
set -e
pvectl stop vm --all -l tags=staging --yes
RUNNING=$(pvectl get vms -o json | jq '[.[] | select(.status=="running")] | length')
echo "Running VMs: $RUNNING"
```

| Exit code | Meaning |
|-----------|---------|
| 0 | Success |
| 1 | General error |
| 2 | CLI usage error |
| 3 | Configuration error |
| 4 | API connection error |
| 5 | Resource not found |
| 6 | Permission denied |
| 130 | Interrupted (Ctrl+C) |

## Where are my credentials stored?

In `~/.pvectl/config` (YAML format, permissions `0600`). API token secrets are stored in plaintext -- treat it like `~/.kube/config`. Use `pvectl config view` to see the config with secrets masked.

For CI/CD, use environment variables (`PROXMOX_TOKEN_ID`, `PROXMOX_TOKEN_SECRET`) instead of storing secrets on disk.

## How do I upgrade pvectl?

```bash
gem update pvectl
```

With Bundler: update the version in your Gemfile and run `bundle update pvectl`.

## What Ruby version is required?

Ruby >= 3.0.0. Developed on Ruby 3.3 and tested against 3.0+.

## How do I report bugs?

Open an issue at [github.com/pwojcieszonek/pvectl/issues](https://github.com/pwojcieszonek/pvectl/issues). Include: pvectl version (`pvectl --version`), Ruby version, Proxmox VE version, the command and full error output. Use `GLI_DEBUG=true` for stack traces.

## Can I extend pvectl with custom commands?

Yes, via plugins:

1. **Gem-based** — name your gem `pvectl-plugin-*`, provide `pvectl_plugin/register.rb` that calls `Pvectl::PluginLoader.register_plugin(YourCommand)`
2. **Directory-based** — place `.rb` files in `~/.pvectl/plugins/` (loaded automatically)

Both types register commands via `.register(cli)`. See [Plugin Development](Plugin-Development) for details.
