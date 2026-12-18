---
namespace: odem
collection: services
role: docker
---

# `odem.services.docker`

Install the current Docker Engine via the
[mps-services-docker](https://github.com/my-perfect-system/mps-services-docker)
installer repo: the role clones the repo, runs its `install.sh` when no
engine is present (or `docker_force_install` is set), writes the daemon
config and starts the service.

- **Debian** — the installer adds the official Docker apt repository
  (`download.docker.com`) and installs `docker-ce`, `docker-ce-cli`,
  `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin`.
- **Fedora** — the installer uses the packaged `moby-engine` +
  `docker-compose` (Fedora 44/45 ship 29.x — current); when the packaged
  engine lags behind `MIN_ENGINE_VERSION` (in the repo's
  `install-fedora.sh`), the official Docker dnf repository is used
  instead. Fedora's `docker-compose` package ships the Compose v2 CLI plugin
  natively at `/usr/libexec/docker/cli-plugins/docker-compose` —
  `docker compose` works out of the box. (`/usr/bin/docker-compose` is
  only a re-exec shim; never link it into a plugin dir — exec loop.)

The engine is **never started by the installer** — service management
stays with this role (`docker_enable_service`).

By default the role writes `/etc/docker/daemon.json` pinning Docker to
the `overlay2` storage driver and the `/var/lib/docker` data root. The
`overlay2` driver is required for cAdvisor (and other
`/var/lib/docker/image/overlay2/...` readers) to resolve container layer
IDs on Docker 29.x, which otherwise defaults to the `overlayfs`
containerd snapshotter. Both the storage driver and the data root are
configurable via `docker_storage_driver` and `docker_data_root`.

## Default variables

| Variable | Default | Description |
|---|---|---|
| `docker_enable_service` | `true` | Start and enable the docker systemd service |
| `docker_enable_overlay2` | `true` | Write `/etc/docker/daemon.json` (storage driver + data root) |
| `docker_storage_driver` | `overlay2` | Docker storage driver (`overlay2` or `overlayfs`) |
| `docker_data_root` | `/var/lib/docker` | Docker data root directory (overlays, volumes, images) |
| `docker_service` | `docker` | systemd service name |
| `docker_force_install` | `false` | Run the installer even when an engine **and** the compose plugin are installed (upgrades) |
| `docker_repo_url` | `…/mps-services-docker.git` | Git URL of the installer repo |
| `docker_repo_dest` | `{{ user_default_repo_dir_mps }}/mps-services-docker` | Clone destination |
| `docker_repo_version` | `main` | Git ref of the installer repo |

## Dependencies

- `odem.os.user` (resolved lazily via the identity guard — see the
  collection conventions)

## Example usage

```yaml
- hosts: all
  become: true
  roles:
    - odem.services.docker
```

## Role metadata

- **Min Ansible version**: `2.16.0`
- **License**: GPL-3.0-or-later
- **Platforms**: Debian (trixie), Fedora (45)

## Related files

- [`meta/main.yml`](meta/main.yml) — galaxy_info + role dependencies
- [`meta/argument_specs.yml`](meta/argument_specs.yml) — variable spec (the source of the variable table above)
- [`defaults/main.yml`](defaults/main.yml) — variable defaults (the source of the default values above)
- [`mps-services-docker`](https://github.com/my-perfect-system/mps-services-docker) — the installer repo this role clones