# Troubleshooting

This page covers common issues, error codes, and debugging techniques for pvectl.

## Exit Codes

pvectl uses structured exit codes to indicate what went wrong. You can check the exit code after any command with `echo $?`.

| Code | Meaning | What to Do |
|------|---------|------------|
| 0 | Success | Nothing -- the operation completed successfully. |
| 1 | General error | Read the error message. Enable debug mode for a full stack trace (see below). |
| 2 | Usage / argument error | Check command syntax with `pvectl help <command>`. Verify flags and arguments. |
| 3 | Configuration error | Verify your config file: `pvectl config view`. Check for typos in context, cluster, or user names. |
| 4 | Connection error | Check server URL, network connectivity, port 8006, firewall rules, and SSL settings. |
| 5 | Resource not found | Verify the resource exists: `pvectl get <type>`. Check that the VMID/CTID is correct. |
| 6 | Permission denied | Check API token permissions in the Proxmox web UI. Verify the token has access to the resource. |
| 130 | Interrupted (Ctrl+C) | Normal -- you cancelled the operation. No action needed. |

### Using Exit Codes in Scripts

```bash
pvectl get nodes
case $? in
  0) echo "OK" ;;
  3) echo "Fix your config" ;;
  4) echo "Cannot reach cluster" ;;
  *) echo "Something went wrong (code $?)" ;;
esac
```

## Connection Issues

### SSL Certificate Errors

**Symptom:** `SSL_connect returned=1 errno=0 state=error: certificate verify failed`

**Causes and fixes:**

1. **Self-signed certificate** -- If your Proxmox server uses a self-signed cert, either:
   - Set `insecure-skip-tls-verify: true` in your config file for the cluster entry
   - Set the environment variable: `PROXMOX_VERIFY_SSL=false`

2. **Custom CA** -- If you use a private CA, ensure the CA certificate is in your system's trust store.

### Connection Timeout

**Symptom:** Operation hangs and then fails with a timeout error (exit code 4).

**Fixes:**

- Increase the timeout: `export PROXMOX_TIMEOUT=60` (default is 30 seconds).
- Verify the server URL and port: `curl -k https://your-server:8006/api2/json/version`.
- Check if the Proxmox API service is running: `systemctl status pveproxy` on the server.

### Connection Refused

**Symptom:** `Connection refused - connect(2) for "host" port 8006`

**Checklist:** Verify the server URL in your config (no trailing slash, correct hostname). Confirm port 8006 is open (`nc -zv your-server 8006`). Check firewall rules. Verify `pveproxy` is running: `systemctl status pveproxy`.

## Authentication Issues

### 401 Unauthorized with API Token

**Symptom:** `401 Unauthorized` or `permission denied` when using an API token.

**Checklist:**

1. **Token ID format** -- Must be `user@realm!tokenname` (e.g., `root@pam!pvectl`). A common mistake is omitting the realm or the `!` separator.
2. **Token secret** -- Verify the secret matches what was generated in Proxmox. Secrets are shown only once during creation.
3. **Token privileges** -- In the Proxmox web UI, go to Datacenter > Permissions > API Tokens and verify:
   - The token exists and is not expired.
   - "Privilege Separation" is configured correctly. If enabled, the token needs its own ACL entries. If disabled, it inherits the user's permissions.
4. **ACL entries** -- Ensure the user (or token, if privilege-separated) has the required permissions on the target path (e.g., `/vms/100`, `/nodes/pve1`, `/storage/local`).

### Token vs Password Authentication

The `console` command (interactive terminal access) **requires password authentication** -- API tokens do not support WebSocket-based console sessions. For all other commands, API tokens are recommended.

If you need console access, configure a user with password:

```bash
export PROXMOX_USER="root@pam"
export PROXMOX_PASSWORD="your-password"
pvectl console vm 100
```

## Configuration Issues

### "Config not found" or "No configuration file"

**Symptom:** pvectl reports that no configuration was found (exit code 3).

**Fixes:**

- Run any command (e.g., `pvectl get nodes`) to trigger the interactive setup wizard.
- Or set environment variables to bypass the config file entirely:

```bash
export PROXMOX_HOST="https://pve.example.com:8006"
export PROXMOX_TOKEN_ID="root@pam!pvectl"
export PROXMOX_TOKEN_SECRET="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

### "Context not found"

**Symptom:** `Context 'xyz' not found in configuration` (exit code 3).

**Fixes:**

- List available contexts: `pvectl config get-contexts`.
- Switch to an existing context: `pvectl config use-context <name>`.
- Override via environment variable: `export PVECTL_CONTEXT=<name>`.

### "Cluster not found" / "User not found"

The context references a cluster or user entry that does not exist in the config. Open `~/.pvectl/config` and verify that `cluster` and `user` fields match existing entries.

## Debug Mode

pvectl offers two levels of diagnostics:

- **Verbose flag (`-v`)** -- extra output about what pvectl is doing: `pvectl get vms -v`
- **GLI debug mode** -- full Ruby stack traces on errors: `GLI_DEBUG=true pvectl get vms`
- **Combined** -- maximum diagnostic output: `GLI_DEBUG=true pvectl get vms -v`

For plugin issues specifically, `GLI_DEBUG=true pvectl help` shows full backtraces of plugin load failures (otherwise only a one-line warning is printed).

## Common Error Messages

| Error Message | Cause | Fix |
|---------------|-------|-----|
| `Unknown command 'xyz'` | Typo or command does not exist. | Run `pvectl help` to see available commands. |
| `Unknown resource type 'xyz'` | Resource type not recognized by the command. | Check supported types: `pvectl help get`. |
| `VMID required` or `missing argument` | Command expects a VMID/CTID but none was provided. | Add the ID: `pvectl start vm 100`. |
| `Connection refused` | Server unreachable. | See [Connection Issues](#connection-issues) above. |
| `401 Unauthorized` | Invalid or insufficient credentials. | See [Authentication Issues](#authentication-issues) above. |
| `500 Internal Server Error` | Server-side Proxmox error. | Check Proxmox syslog: `journalctl -u pveproxy` on the server. |
| `timeout` | API request took too long. | Increase timeout: `export PROXMOX_TIMEOUT=120`. |
| `Config not found` | No config file and no env vars set. | Run any command to start the setup wizard, or set env vars. |
| `duplicate flag` | Same flag passed more than once. | Remove the duplicate flag from your command. |

## Getting More Help

- **Command help:** `pvectl help <command>` -- shows syntax, flags, and examples for any command.
- **GitHub Issues:** Report bugs or request features at the [GitHub repository](https://github.com/pwojcieszonek/pvectl/issues).
- **Proxmox API Docs:** [https://pve.proxmox.com/pve-docs/api-viewer/](https://pve.proxmox.com/pve-docs/api-viewer/) -- useful for understanding API behavior behind pvectl commands.
