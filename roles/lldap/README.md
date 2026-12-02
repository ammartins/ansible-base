# lldap

[LLDAP](https://github.com/lldap/lldap) (lightweight LDAP + web UI) from the official release
tarball (pinned `0.6.3`, sha256-verified), SQLite backend, LDAPS on 636, web UI on loopback only,
nftables source guard, nightly DB backup. Play: `playbooks/lldap.yml` (host `myD2`).

## Ports / exposure

| Port | Bind | Reachable from |
|---|---|---|
| 636/tcp LDAPS | `0.0.0.0` | **only** `95.168.169.75` (myD1 **and** the K8s cluster, see below) + loopback; dropped for everyone else (IPv6 dropped entirely) |
| 3890/tcp plain LDAP | `127.0.0.1` | loopback only (0.6.x cannot disable it; 389 is never used) |
| 17170/tcp web UI | `127.0.0.1` | loopback only; use `ssh -L 17170:127.0.0.1:17170 MyD2-ops` then http://127.0.0.1:17170 |

K8s source address: verified 2026-12-02 with a throwaway pod: egress to the internet is
`95.168.169.75` (myD1; nodes 192.168.122.10/20/21/22 live on myD1's libvirt NAT, masquerade).
(`188.142.14.189` is the ansible controller's egress, NOT the cluster's.) This matches the existing
`exporter-guard` evidence. Add other sources via `lldap_allowed_sources`.

## Firewall mechanism

Dedicated nft table `inet lldap_guard` (priority -10, policy accept), exactly like `roles/exporter-guard`
(ufw is inactive on myD2; HAProxy 80/443, OpenSearch 9200/9300/5601, SSH 831 and `exporter_guard`
are untouched). Ruleset in `/etc/lldap-guard.nft`, validated with `nft -c`, loaded by `lldap-guard.service`
(ordered before `lldap.service`).

## Variables (`defaults/main.yml`)

| Variable | Default | Notes |
|---|---|---|
| `lldap_version` / `lldap_release_sha256` | `0.6.3` / pinned | bump both together |
| `lldap_base_dn` | `dc=example,dc=org` | **set per site before first run**; fixed after init |
| `lldap_admin_username` | `admin` | |
| `lldap_jwt_secret`, `lldap_key_seed`, `lldap_admin_password` | `""` | **required**, vault/`-e @file`; asserted (>=32/16/12 chars); written only to `/etc/lldap/lldap.env` 0600 |
| `lldap_ldaps_port` / `lldap_http_host` / `lldap_http_port` | `636` / `127.0.0.1` / `17170` | |
| `lldap_tls_mode` | `selfsigned` | or `provided` (`lldap_tls_cert_src`, `lldap_tls_key_src` from controller) |
| `lldap_tls_sans` | `["IP:95.168.174.67"]` | add `DNS:` names clients use |
| `lldap_tls_days` | `825` | |
| `lldap_allowed_sources` | loopback, `95.168.169.75` | |
| `lldap_guard_enabled` | `true` | |
| `lldap_backup_enabled` / `_retention_days` / `_oncalendar` | `true` / `14` / `02:30` | |

Do not commit secrets. Example vault file content (encrypt with `ansible-vault`):
`lldap_jwt_secret`, `lldap_key_seed`, `lldap_admin_password`.

## TLS issuance / renewal

Default is a private CA created on the host (CA key `/etc/lldap/ca-private/ca-key.pem`, root-only).
Clients must trust **`/etc/lldap/tls/ca.pem`** (copy it to myD1 / into a K8s ConfigMap).
Public Let's Encrypt was not reused: LE certs on myD2 are for `cloud.`/`opensearch.chilicongraphics.com`
and clients connect by IP. If a dedicated DNS name is added, issue an LE cert with certbot
and use `lldap_tls_mode: provided` (a certbot deploy hook can copy to `/etc/lldap/tls` and `systemctl restart lldap`).
Renewal (selfsigned): `rm /etc/lldap/tls/server.pem` then re-run the play (new leaf, same CA, same trust file).
Default validity 825 days, so calendar a renewal.

## Backup

`lldap-backup.timer` -> `/usr/local/sbin/lldap-backup.sh`: `sqlite3 .backup` (consistent) gzip to
`/var/backups/lldap/users-<UTC>.db.gz` (0700 dir), pruned after 14 days. Follow-up (not done): copy
off-host to myD1 (and back up `/etc/lldap/ca-private`, `lldap.env` secrets via vault).

## Dry run

`ansible-playbook -i hosts playbooks/lldap.yml --check --diff --limit myD2 -e @<vault file> --ask-vault-pass`
On a fresh host check mode cannot create dirs/users/units, so dependent tasks are `ignore_errors` in check mode only.

## Verification plan (after approved apply)

1. On myD2: `systemctl status lldap lldap-guard`; `ss -ltnp | grep -E ':636|:3890|:17170'` (17170/3890 on 127.0.0.1).
2. From myD1: `openssl s_client -connect 95.168.174.67:636 -CAfile ca.pem </dev/null` -> `Verify return code: 0`;
   `ldapsearch -H ldaps://95.168.174.67:636 -D uid=admin,ou=people,<base_dn> -W -b <base_dn>` (LDAPTLS_CACERT=ca.pem).
3. From a K8s pod: `kubectl run ldap-probe --rm -it --image=alpine/openssl --restart=Never -- s_client -connect 95.168.174.67:636 </dev/null` (shows cert chain; verify with the CA mounted).
4. Negative (unlisted source, e.g. the controller or any other host): `openssl s_client -connect 95.168.174.67:636` must hang/time out;
   `nc -zv -w5 95.168.174.67 17170` and `389` must fail. On myD2 `nft list table inet lldap_guard` counters rise.
5. Regression: HAProxy `curl -I https://cloud.chilicongraphics.com`, OpenSearch Dashboards, SSH 831 still OK; `exporter_guard` table unchanged.

## Rollback

`systemctl disable --now lldap lldap-guard lldap-backup.timer`; `nft delete table inet lldap_guard` (guard is
its own table, nothing else affected); remove `/etc/systemd/system/lldap*`, `/etc/lldap-guard.nft`, then optionally
`/opt/lldap`, `/etc/lldap`, `/var/lib/lldap`. Version rollback: repoint `/opt/lldap/current` to the previous
`<arch>-lldap` dir and restart (keep a DB backup first; schema migrations are one-way).
