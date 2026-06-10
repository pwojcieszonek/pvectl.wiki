# Workflows

End-to-end guides for common pvectl scenarios. Each workflow provides numbered steps with commands and brief explanations.

> **Tip:** All commands assume a working pvectl configuration. See [Getting Started](Getting-Started) or [Workflow 7](#7-setting-up-multi-cluster-access) to set one up.

---

## 1. Deploying a New VM

1. **Check available storage and templates:**
   ```bash
   pvectl get storage
   pvectl get templates
   ```

2. **Create the VM** -- interactively or with flags:
   ```bash
   pvectl create vm --interactive
   ```
   ```bash
   pvectl create vm 100 --name web-server --cores 4 --memory 8192 \
     --disk storage=local-lvm,size=50G --net bridge=vmbr0 \
     --cdrom local:iso/debian-12.iso --ostype l26
   ```
   Omit the ID (`100`) to let Proxmox auto-assign. Use `--dry-run` to preview without creating.

3. **Start and verify:**
   ```bash
   pvectl start vm 100
   pvectl get vms                 # check STATUS column
   pvectl get vms -o wide         # extended details
   ```

4. **Connect to the console:**
   ```bash
   pvectl console vm 100          # disconnect with Ctrl+]
   ```

---

## 2. Deploying a Container

1. **Find OS templates:**
   ```bash
   pvectl get storage             # note storage with vztmpl content
   pvectl get templates
   ```

2. **Create the container:**
   ```bash
   pvectl create container 200 --hostname nginx \
     --ostemplate local:vztmpl/debian-12-standard_12.7-1_amd64.tar.zst \
     --rootfs storage=local-lvm,size=8G \
     --cores 2 --memory 2048 --net bridge=vmbr0,name=eth0,ip=dhcp
   ```
   Required flags: `--hostname`, `--ostemplate`, `--rootfs`. Use `--interactive` for a guided wizard.

3. **Start and verify:**
   ```bash
   pvectl start ct 200
   pvectl get containers
   ```

4. **Connect and monitor:**
   ```bash
   pvectl console ct 200
   pvectl top containers
   ```

---

## 3. Snapshot Before Upgrade

1. **Create a snapshot:**
   ```bash
   pvectl create snapshot before-upgrade --vmid 100
   ```
   For multiple VMs: `--vmid 100 --vmid 101 --yes`. Add `--vmstate` to save RAM state (QEMU only).

2. **Perform the upgrade** (outside pvectl -- SSH, Ansible, etc.).

3. **If success -- clean up the snapshot:**
   ```bash
   pvectl delete snapshot before-upgrade --vmid 100 --yes
   ```

4. **If failure -- rollback:**
   ```bash
   pvectl rollback snapshot 100 before-upgrade --yes
   ```
   All changes after the snapshot are lost. The VM is stopped during rollback.
   Add `--start` to automatically start the VM after rollback.

5. **Verify:**
   ```bash
   pvectl get snapshots --vmid 100
   pvectl describe vm 100
   ```

---

## 4. Backup and Restore

1. **Create a backup:**
   ```bash
   pvectl create backup 100 --storage nfs-backup
   ```
   Defaults: `snapshot` mode, `zstd` compression. Override with `--mode stop --compress gzip`.
   For multiple VMs: `pvectl create backup 100 101 102 --storage nfs-backup --yes`.
   Add `--notes "Pre-migration" --protected` to annotate and protect from deletion.

2. **List backups and note the VOLID:**
   ```bash
   pvectl get backups --storage nfs-backup
   ```

3. **Restore to a new VM:**
   ```bash
   pvectl restore backup nfs-backup:backup/vzdump-qemu-100-2026_01_15-12_00_00.vma.zst \
     --vmid 200 --yes
   ```
   Useful flags:
   - `--storage local-lvm` -- restore to specific storage
   - `--start` -- start immediately after restore
   - `--unique` -- regenerate MAC addresses and UUIDs (avoids conflicts with original)
   - `--force` -- overwrite an existing VM with the same VMID

---

## 5. Migrating VMs Between Nodes

1. **Check target node capacity:**
   ```bash
   pvectl top nodes
   ```

2. **Migrate a single VM:**
   ```bash
   pvectl migrate vm 100 --target pve2              # offline (VM stopped)
   pvectl migrate vm 100 --target pve2 --online     # live (zero downtime)
   ```
   Live migration requires shared storage or a configured migration network.

3. **Migrate to different storage:**
   ```bash
   pvectl migrate vm 100 --target pve2 --target-storage local-lvm
   ```

4. **Batch migration -- all VMs from a node:**
   ```bash
   pvectl migrate vm --all --node pve1 --target pve2 --yes
   ```

5. **Batch with selectors:**
   ```bash
   pvectl migrate vm --all --node pve1 --target pve2 -l tags=web --yes
   ```

6. **Migrate a container** (uses `--restart` for brief stop-migrate-start):
   ```bash
   pvectl migrate ct 200 --target pve2 --restart
   ```

7. **Verify:**
   ```bash
   pvectl get vms --node pve2
   ```

---

## 6. Batch Operations with Selectors

Use `-l key=value` to filter resources. Multiple selectors combine with AND logic. Batch operations (`--all`) require `--yes` or interactive confirmation.

```bash
-l status=running              # match running resources
-l tags=prod                   # match resources tagged "prod"
-l status=running -l tags=dev  # running AND tagged "dev"
```

**Stop all dev VMs:**
```bash
pvectl stop vm --all -l status=running -l tags=dev --yes
```

**Start all stopped VMs on a node:**
```bash
pvectl start vm --all --node pve1 -l status=stopped --yes
```

**Graceful shutdown of production containers:**
```bash
pvectl shutdown ct --all -l tags=prod --yes
```

**Snapshot all VMs/containers cluster-wide:**
```bash
pvectl create snapshot weekly-backup --yes
```

**Delete old snapshots from a specific VM:**
```bash
pvectl delete snapshot old-snapshot --vmid 100 --yes
pvectl delete snapshot --all --vmid 100 --yes       # delete ALL snapshots
```

**Migrate matching VMs:**
```bash
pvectl migrate vm --all -l tags=web --target pve2 --yes
```

Use `-o json` for programmatic output from any batch operation:
```bash
pvectl stop vm --all -l status=running --yes -o json
```

---

## 7. Setting Up Multi-Cluster Access

Configure pvectl for multiple Proxmox clusters with kubeconfig-style context switching.

1. **Add the production cluster:**
   ```bash
   pvectl config set-cluster production --server=https://pve-prod.example.com:8006
   pvectl config set-credentials admin-prod \
     --token-id=root@pam!pvectl --token-secret=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
   pvectl config set-context prod --cluster=production --user=admin-prod --default-node=pve1
   ```

2. **Add the staging cluster:**
   ```bash
   pvectl config set-cluster staging \
     --server=https://pve-staging.example.com:8006 --insecure-skip-tls-verify
   pvectl config set-credentials admin-staging \
     --token-id=root@pam!pvectl --token-secret=yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
   pvectl config set-context staging --cluster=staging --user=admin-staging
   ```

3. **Set the active context:**
   ```bash
   pvectl config use-context prod
   ```

4. **Switch between clusters:**
   ```bash
   pvectl config get-contexts          # list all contexts
   pvectl config use-context staging   # switch to staging
   pvectl ping                         # verify connectivity
   pvectl get nodes                    # run commands against staging
   ```

5. **Temporary override** (without switching):
   ```bash
   PVECTL_CONTEXT=staging pvectl get nodes
   ```

6. **View current configuration:**
   ```bash
   pvectl config view
   ```

---

## 8. GitOps-Style Configuration Management

Use `pull` and `apply` to manage VM/container/storage configurations as YAML manifest files — version-controlled, reviewable, and reproducible. (`push` remains as a backward-compatible alias of `apply`.)

1. **Export current configuration:**
   ```bash
   pvectl pull vm --all -f ./manifests/
   pvectl pull container --all -f ./manifests/
   ```
   This creates `vm-{vmid}.yaml` and `ct-{vmid}.yaml` files with structured, human-readable YAML.

   Alternatively, `get -o yaml` emits full kubectl-style objects as a multi-document stream:
   ```bash
   pvectl get vms -o yaml > vms.yaml
   ```
   The extra `status` section is informational and ignored by `apply`.

2. **Review and edit manifests** in your editor or IDE. Complex Proxmox values (network, disk, boot order) are parsed into structured YAML:
   ```yaml
   # manifests/vm-100.yaml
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
       memory:
         memory: 8192
     options:
       onboot: true
   ```

3. **Preview changes** before applying:
   ```bash
   pvectl apply vm -f ./manifests/ --dry-run
   ```

4. **Apply changes** with confirmation:
   ```bash
   pvectl apply vm -f ./manifests/
   ```
   Shows a colored diff and prompts `Apply N change(s)? [y/N]`.

5. **Automate with `--yes`** for CI/CD pipelines:
   ```bash
   pvectl apply -f ./manifests/ --yes
   ```

6. **Pipe directly** from pull or get into apply:
   ```bash
   pvectl pull vm 100 | pvectl apply --dry-run            # preview
   pvectl pull vm 100 | pvectl apply --yes                # apply immediately
   pvectl get vms -o yaml | pvectl apply -f - --dry-run   # round-trip from get
   ```

7. **Filter by type** when a directory contains mixed manifests:
   ```bash
   pvectl apply vm -f ./manifests/         # only VirtualMachine manifests
   pvectl apply container -f ./manifests/  # only Container manifests
   pvectl apply storage -f ./manifests/    # only Storage manifests
   pvectl apply -f ./manifests/            # all types
   ```

8. **Export selective resources** with selectors or specific IDs:
   ```bash
   pvectl pull vm -l tags=prod -f ./prod-manifests/
   pvectl pull vm 100 101 -f ./manifests/
   ```

9. **Manage storage pools declaratively** — `kind: Storage` manifests create and update cluster-wide storage configuration (identity is `metadata.name`, `spec.type` is immutable):
   ```yaml
   # manifests/backup-nfs.yaml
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
   ```bash
   pvectl apply -f manifests/backup-nfs.yaml
   pvectl get storage -o yaml          # export full objects
   pvectl delete storage backup-nfs --yes  # remove config (data stays on backend)
   ```

> **Tip:** Combine with git to track configuration changes over time. The manifest format is designed to produce clean diffs. The full schema reference lives at [docs/manifest-schema.md](https://github.com/pwojcieszonek/pvectl/blob/main/docs/manifest-schema.md).

---

## See Also

- [Command Reference](Command-Reference) -- detailed docs for every command and flag
- [Selectors & Filtering](Selectors-and-Filtering) -- full selector syntax and examples
- [Output Formats](Output-Formats) -- table, wide, JSON, YAML output modes
- [Configuration Guide](Configuration-Guide) -- authentication and multi-cluster details
- [Troubleshooting](Troubleshooting) -- common issues and solutions
