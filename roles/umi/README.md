---
namespace: odem
collection: services
role: umi
---

# `odem.services.umi`

Install the UMI Tools (`unattend_my_iso`) via the
[mps-services-umi](https://github.com/my-perfect-system/mps-services-umi)
installer repo: the role clones the repo, runs its `install.sh` when the
console script is absent (or `umi_force_install` is set), which puts the
OS tool packages in place and creates a **per-user venv** with the tool
installed editable.

- **Debian** — `python3` + venv/pip, `qemu-kvm`, `xorriso`, `mkisofs`,
  `cpio`, `squashfs-tools`, `isolinux`, `ovmf`, `swtpm`, `wimtools`,
  `dnsmasq`.
- **Fedora** — `python3` + pip, `qemu-kvm`, `xorriso`, `genisoimage`
  (Fedora ships no mkisofs), `cpio`, `squashfs-tools`, `syslinux`,
  `edk2-ovmf`, `swtpm`, `wimlib` (no wimtools package), `dnsmasq`.

The tool turns stock distro ISOs into fully unattended installs (answer
files, initramfs/squashfs patching, xorriso repack, QEMU/KVM boot with
managed networking). ISO/VM/network work itself always runs as the user
with sudo prompts — nothing is started by the installer.

## Default variables

| Variable | Default | Description |
|---|---|---|
| `umi_enable_packages` | `true` | Install the OS tool packages (per distro, via the installer) |
| `umi_enable_venv` | `true` | Create/update the per-user venv with the tool installed editable |
| `umi_force_install` | `false` | Run the installer even when the console script is present (upgrades) |
| `umi_venv_dir` | `{{ ansible_user_dir }}/.venvs/umi` | Per-user venv the installer creates |
| `umi_venv_bin` | `{{ umi_venv_dir }}/bin/unattend_my_iso` | Console script path (installed check) |
| `umi_repo_url` | `…/mps-services-umi.git` | Git URL of the installer repo |
| `umi_repo_dest` | `{{ user_default_repo_dir_mps }}/mps-services-umi` | Clone destination |
| `umi_repo_version` | `main` | Git ref of the installer repo |

## Dependencies

- `odem.os.user` (resolved lazily via the identity guard — see the
  collection conventions)

## Example usage

```yaml
- hosts: all
  become: true
  roles:
    - odem.services.umi
```

## Role metadata

- **Min Ansible version**: `2.16.0`
- **License**: GPL-3.0-or-later
- **Platforms**: Debian (trixie), Fedora (45)

## Related files

- [`meta/main.yml`](meta/main.yml) — galaxy_info + role dependencies
- [`meta/argument_specs.yml`](meta/argument_specs.yml) — variable spec (the source of the variable table above)
- [`defaults/main.yml`](defaults/main.yml) — variable defaults (the source of the default values above)
- [`mps-services-umi`](https://github.com/my-perfect-system/mps-services-umi) — the installer repo this role clones
