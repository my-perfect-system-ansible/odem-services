---
namespace: odem
collection: services
role: artex
---

# `odem.services.artex`

Install [ARTEX](https://github.com/BaaRai/ARTEX) — a self-hosted agent
platform — via its **all-Docker installer** (`install.sh`, option 1): the
role clones the third-party repo, builds the four images (console, runner,
per-task worker, egress proxy) and starts the docker compose stack
(console on `127.0.0.1:8787`, PostgreSQL 16, sandboxed agent runner).

The installer **runs inside a container** (the official `docker:cli` image
ships Compose v2 + buildx), so the host needs only a reachable Docker
socket — no compose plugin on the host. The checkout is mounted at its
identical absolute path, so the daemon resolves the compose bind mounts
(`./data`, `./keys`, `./skills`) against the real host checkout.

- **SELinux enforcing** (Fedora/RHEL): the role layers the repo's
  `docker-compose.selinux.yml` overlay after the install — `:z`/`:Z` labels
  labels on the bind mounts, or the `artex` container restart-loops on its
  isolation self-test.
- **State**: `data/`, `keys/`, `.env` (chmod `0640` by the role) in the
  checkout + the `artex_pgdata` volume. `.env` is gitignored upstream;
  re-runs reuse it (same `POSTGRES_PASSWORD`/`ARTEX_RUNNER_TOKEN`).
- **First run**: open the console, paste the one-time setup token
  (`docker compose logs artex | grep "Setup token"`), choose a password.
  The LLM API key may stay empty and be configured later in the UI.

## Default variables

| Variable | Default | Description |
|---|---|---|
| `artex_enable_install` | `true` | Build images + start the compose stack (clone/update runs regardless) |
| `artex_force_install` | `false` | Run the installer even when the console health endpoint answers (rebuilds/upgrades) |
| `artex_enable_selinux_overlay` | `true` | Deploy the docker-compose.override.yml on SELinux enforcing hosts (`:z` shared `data` + `:Z` private `keys`/`skills` + runner `label=disable`) |
| `artex_repo_url` | `https://github.com/BaaRai/ARTEX.git` | Git URL of the ARTEX repository |
| `artex_repo_dest` | `{{ user_default_repo_dir }}/github/BaaRai/ARTEX` | Clone destination (third-party org dir beside the mps tree) |
| `artex_repo_version` | `main` | Git ref of the ARTEX repository to track |
| `artex_install_image` | `docker:cli` | Container image the installer runs inside |
| `artex_install_container_setup` | `apk add --no-cache bash git` | git setup inside the install container (version stamp) |
| `artex_console_url` | `http://127.0.0.1:8787` | Console URL for the installed-check + result message |

## Dependencies

- `odem.os.user` (resolved lazily via the identity guard — see the
  collection conventions)

## Example usage

```yaml
- hosts: all
  become: true
  roles:
    - odem.services.artex
```

## Role metadata

- **Min Ansible version**: `2.16.0`
- **License**: GPL-3.0-or-later
- **Platforms**: Debian (trixie), Fedora (45)

## Related files

- [`meta/main.yml`](meta/main.yml) — galaxy_info + role dependencies
- [`meta/argument_specs.yml`](meta/argument_specs.yml) — variable spec (the source of the variable table above)
- [`defaults/main.yml`](defaults/main.yml) — variable defaults (the source of the default values above)
- [`BaaRai/ARTEX`](https://github.com/BaaRai/ARTEX) — the upstream repo this role clones
