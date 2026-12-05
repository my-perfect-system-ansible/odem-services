# AGENTS.md — odem-services

Service deployment and configuration — system-level service roles
(e.g. OpenVPN server configuration sourced from the `mps-services-openvpn`
config repo).

## Galaxy

- **namespace**: `odem`
- **name**: `services`
- **version**: `0.4.4`
- **dependencies**: `odem.os >=0.1.0`, `ansible.posix >=1.0.0`, `community.docker`

## Roles

| Role | Description | Complexity |
|---|---|---|
| `odem.services.docker` | Install latest Docker Engine from the official Docker apt repo (GPG key + `stable` repo + docker-ce + compose/buildx plugins), render `/etc/docker/daemon.json` (storage driver + data root), and notify `Restart docker` on change so a data-root switch fully applies. | 1 |
| `odem.services.openvpn` | Clone `mps-services-openvpn`, render `.env`, generate PKI + a single TAP network (stat-gated), render an own `docker-compose.yml` (server-only, port-driven), `docker compose up`. Requires `odem.services.docker`. | 2 |
| `odem.services.monitoring` | Clone `mps-services-monitoring`, render `.env`, materialize gitignored config files from `.example` twins, run `setup.sh`, `docker compose up` the Prometheus/Loki/Grafana stack. Optional Wazuh SIEM (`5.0.0-beta5` images) via `monitoring_enable_wazuh` (compose profile `wazuh`): runs `scripts/wazuh-setup.sh` (vendored cert tool → TLS certificates, plus `vm.max_map_count`), credentials via env vars, state in Docker named volumes. Requires `odem.services.docker`. | 2 |
| `odem.services.umi` | Clone `mps-services-umi`, run its `install.sh` when the per-user console script is absent (or `umi_force_install`): OS tool packages (qemu/xorriso/mkisofs|genisoimage/squashfs-tools/cpio/ovmf/swtpm/wimtools|wimlib/dnsmasq) + a per-user venv (`~/.venvs/umi`) with the UMI Tools (`unattend_my_iso`) installed editable. Nothing is started by the installer — ISO/VM/network work runs as the user with sudo prompts. | 1 |

## Conventions

- Follows the cross-collection conventions documented in
  `../playbook-example/AGENTS.md` (task naming, toggle pattern,
  install/facts/configure sub-steps).
- Roles will be system-level unless noted; per-user roles opt in via
  `user_roles.services_<x>` keys.
- `changelogs/` intentionally absent — added at first release.
