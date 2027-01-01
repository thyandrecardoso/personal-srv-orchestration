# Home Server Orchestration (Synology DSM)

Docker Compose stack (`docker-compose-dsm.yml`) running personal cloud storage, media streaming & automated media management, split-horizon DNS, wildcard TLS routing, and encrypted deduplicated backups on a **Synology DS920+** (`x86_64`).

Examples below assume a NAS on `bond0` with static IPv4 `192.168.1.200` on `192.168.1.0/24`; adjust `extra_hosts` and `lan-443` in [`docker-compose-dsm.yml`](docker-compose-dsm.yml) if your LAN subnet or interface differs. Detailed service-level notes live inline in `docker-compose-dsm.yml`.

---

## Stack Overview

| Area | Services | Reachability |
| :--- | :--- | :--- |
| **Personal Cloud** | `nextcloud` + `nextcloud-cron` (`./nextcloud-fpm-tuning`) + `nginx-nextcloud-fpm-front` (`./nginx-nextcloud-fpm-front-x86`), `postgres` (18), `redis` (8) | **Public + LAN** (`nextcloud` HTTP front only; `postgres` & `redis` are internal) |
| **Streaming & Requests** | `jellyfin` (Intel Quick Sync hardware transcoding), `seerr` (Jellyfin sign-in -> internal `*arr` APIs) | **Public + LAN** |
| **Media Admin UIs** | `sonarr`, `radarr`, `bazarr`, `prowlarr`, `recyclarr`, `cleanuparr`, `maintainerr`, `transmission` (Web UI) | **LAN-only** (`transmission` also publishes `:51413` TCP/UDP for BitTorrent peers) |
| **Internal Media Helpers** | `flaresolverr` (internal HTTP API for Prowlarr) | **Internal only** |
| **Edge, DNS & Ops** | `traefik` (v3.8), `adguardhome` (DNS `:53` + DHCPv4 `:67`), `lan-443` (`iptables-legacy` NAT), `vm-swappiness` (host kernel swap tuning), `ddns-updater`, `speedtest` | **LAN-only** Web UIs (`ddns-updater`, `lan-443` & `vm-swappiness` have no UI) |
| **Backups** | `postgres-backup` (daily `pg_dumpall`) + `backrest` (encrypted, `zstd`-compressed Restic snapshots) | **LAN-only** (`backrest` Web UI) |

---

## How DNS, Routing & Wildcard TLS Work

Every client uses the **same `https://<sub>.<BASE_DOMAIN>` URLs** on home Wi-Fi/Ethernet and over the internet — even when the ISP router lacks NAT loopback — while keeping admin services off the public entrypoint:

```text
Internet client ──► Public CNAME ──► Dynamic DNS (WAN IPv4:443)
  ──► Router Port Forward (WAN TCP 443 -> 192.168.1.200:4443)
  ──► Traefik `websecure` entrypoint (ONLY `nextcloud`, `jellyfin`, `seerr`; all else 404)

Home LAN client ──► AdGuard Home DNS (`*.<BASE_DOMAIN>` -> 192.168.1.200)
  ──► 192.168.1.200:443 ──► `lan-443` PREROUTING REDIRECT (:443 -> :4444)
  ──► Traefik `lan` entrypoint (serves BOTH public and LAN-only services over LAN)
```

- **Split-horizon DNS & DHCPv4 (`adguardhome`):** Without router NAT loopback, LAN clients resolving the public WAN IP cannot reach forwarded ports. When an ISP router also locks custom LAN DNS settings while its own DHCP server is active, `adguardhome` (`network_mode: host` on `bond0`) takes over LAN DHCPv4 and DNS, rewriting `*.<BASE_DOMAIN>` to `192.168.1.200` (IPv4 only). LAN-only subdomains never need public DNS records.
- **Port-level WAN vs. LAN split (`lan-443` + `traefik`):** Synology DSM's built-in nginx already binds host port `:443`, preventing Traefik from binding `443:443`. `lan-443` installs an `iptables-legacy` `PREROUTING` rule on `bond0` redirecting `192.168.1.0/24 -> 192.168.1.200:443` (TCP) to `:4444` *before* DSM's socket sees the packet. Forwarding WAN TCP `:443` only to `:4443` (`websecure`) isolates WAN traffic even if Docker's bridge proxy rewrites source IPs — provided the router and NAS firewall block direct WAN access to `:4444` (including over IPv6).
- **Wildcard TLS (`traefik` + Dynadot DNS-01):** Traefik requests a single **Let's Encrypt wildcard certificate (`*.<BASE_DOMAIN>`)** via **ACME DNS-01** (`dynadot`), stores it in `${DATA_VOLUME_BASE_PATH}/traefik/letsencrypt/acme.json`, and renews it automatically ~30 days before expiry. Attaching TLS to both `websecure` and `lan` gives every router valid HTTPS automatically, including LAN-only services.
- **Nextcloud PHP-FPM, OPcache & Postgres tuning (`./nextcloud-fpm-tuning/` + `postgres`):** Stock `nextcloud:fpm-alpine` limits PHP-FPM to `pm.max_children=5` (`1` min spare worker) and `opcache.max_accelerated_files=10000`, queueing HTTP/2 requests and overflowing on Nextcloud's 30k+ PHP scripts. Read-only mounts in `./nextcloud-fpm-tuning/` raise OPcache (`256M`, `65407` files, `64M` JIT), APCu (`128M`), and PHP-FPM concurrency (`max_children=16`, `3–8` warm spare workers for a 4-core Celeron J4125), while `postgres` runs with `512MB` `shared_buffers`, `16MB` `work_mem`, and `shm_size: 256m`.
- **Hardware transcoding (`jellyfin`):** Passes the DS920+ Celeron J4125 render node (`/dev/dri/renderD128`) into `jellyfin` (`user: 0:0`, `no-new-privileges:true`, without `privileged: true`) for **Intel Quick Sync (QSV / VA-API)** hardware decoding, OpenCL/VPP HDR tone-mapping, and H.264/HEVC encoding, with HLS transcode segments buffered in a 4 GiB RAM `tmpfs` (`/config/transcodes`).
- **Consistent backups (`postgres-backup` + `backrest`):** `postgres-backup` runs `pg_dumpall` daily at `02:30` into `${DATA_VOLUME_BASE_PATH}/postgres_backups`. Backrest's backup schedule (e.g. `03:00`) and path exclusions (excluding media libraries, live `/userdata/postgres`, and caches) are configured in the Backrest UI (`config.json`).
- **Host swap tuning (`vm-swappiness`):** Synology DSM defaults to `vm.swappiness=60` while placing `/dev/md1` swap on RAID-1 across spinning HDDs (uncached by M.2 NVMe SSD caches), causing large file caches (backups, torrents, media streams) to swap out idle container heaps even with ample free RAM, and DSM OS updates overwrite `/etc/sysctl.conf`. `vm-swappiness` bind-mounts `/proc/sys/vm/swappiness` (`network_mode: none`, `cap_drop: [ALL]`, `no-new-privileges:true`) to enforce `vm.swappiness=10` on boot and across DSM updates — keeping swap active as an OOM safety net (unlike `0` on Linux 4.4) — and restores `60` on stop.

---

## External Prerequisites & First-Time Setup

1. **Synology DSM (`192.168.1.200` static IPv4 on `bond0`):**
   - **Container Manager** installed; DSM `DHCP Server` and `DNS Server` packages stopped so `:53` and `:67` are free.
   - **User Home Service** enabled (`Control Panel -> User & Group -> Advanced`) on a non-media storage volume with ample free space so `~/personal-srv-orchestration` lives off DSM's small OS partition and survives DSM updates. Run `git config core.fileMode false` once inside the NAS checkout so DSM's inherited `homes` ACLs (`0755`) do not produce Git mode diffs.
   - **Environment & host paths:** Copy `.env.example` to `.env` and fill in all values. Pre-create all bind-mounted directories under `DATA_VOLUME_BASE_PATH` and `LOCAL_BACKUP_REPO_PATH` (`dockerd` on DSM does not auto-create missing bind sources; set `1000:1000` ownership on `media_services/seerr/config`, `media_services/maintainerr/data`, and `media_services/recyclarr/config`), and ensure `/run/xtables.lock` exists as a regular file (`sudo touch /run/xtables.lock` if missing).
2. **ISP Router & Firewall (`192.168.1.1`):**
   - Port-forward WAN **TCP `443`** -> `192.168.1.200:4443` (and optionally `51413` TCP/UDP -> `192.168.1.200:51413` for Transmission). Never forward `:4444`, and ensure inbound WAN IPv4/IPv6 traffic to `:4444` is blocked.
   - On first start, open AdGuard Home's setup wizard at `http://192.168.1.200:3000`, set its Admin UI port to `:8083`, add the wildcard DNS rewrite (`*.<BASE_DOMAIN> -> 192.168.1.200`), and switch DHCPv4 over cleanly (disable router DHCPv4 as you enable AdGuard DHCPv4 so two DHCP servers are not active at once).
3. **Dynadot & Dynamic DNS:**
   - Place a valid `ddns-updater` config at `${DATA_VOLUME_BASE_PATH}/noip/config/config.json`.
   - Create public `CNAME` records in Dynadot for `NEXTCLOUD_HOST`, `JELLYFIN_HOST`, and `SEERR_HOST` pointing to your Dynamic DNS hostname, and set Dynadot API Production & Secret keys in `.env`.

---

## Day-to-Day Usage

```sh
cd ~/personal-srv-orchestration
git pull
sudo docker compose -f docker-compose-dsm.yml pull
sudo docker compose -f docker-compose-dsm.yml up -d --build
```

- **Sync TRaSH-Guides profiles to Sonarr/Radarr (`recyclarr` v9):** Copy [`recyclarr_config.yml`](recyclarr_config.yml) to `${DATA_VOLUME_BASE_PATH}/media_services/recyclarr/config/recyclarr.yml` (owned by `1000:1000`), create `secrets.yml` (`sonarr_url`, `sonarr_api_key`, `radarr_url`, `radarr_api_key`), and match `Custom 1080p/4k` to your Sonarr/Radarr profile names. `recyclarr` syncs daily at midnight (`TZ`) and exposes a LAN-only Web UI (`RECYCLARR_HOST`), or trigger a manual sync via:
  ```sh
  sudo docker exec recyclarr recyclarr sync
  ```
- **Rotate PostgreSQL passwords** (`POSTGRES_PASSWORD` in `.env` only initializes an empty cluster):
  - **Superuser / backup role (`POSTGRES_USER`):** Update `.env`, run `sudo docker exec -it postgres psql -U postgres -c "\password <role>"`, and recreate `postgres-backup` (`sudo docker compose -f docker-compose-dsm.yml up -d postgres-backup`).
  - **Nextcloud DB role (`dbuser` in Nextcloud's `config/config.php`):** Rotate with `\password <dbuser>` in `psql` and update `dbpassword` in `${DATA_VOLUME_BASE_PATH}/nextcloud/config/config.php`.
