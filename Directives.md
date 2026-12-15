# Directives & Migration from `arut/nginx-rtmp-module`

Unlike the legacy C `arut/nginx-rtmp-module` (which required editing `nginx.conf` and reloading NGINX for every stream rule), **nginx-rtmp-v2-kubo** uses minimal `nginx.conf` bootstrap directives and manages live runtime settings dynamically via the **Web Panel**, **REST API**, and JSON files inside `rtmp_rs_data_dir`.

---

## NGINX Configuration Directives (Main Context)

All directives are placed in the top-level (`main`) context of `nginx.conf` (before `http {}` or `events {}`):

| Directive | Alias | Default | Description |
|---|---|---|---|
| `rtmp_rs_rtmp_port` | `rtmp_rs_listen` | `0.0.0.0:1935` | RTMP / E-RTMP TCP listen port or `ip:port` |
| `rtmp_rs_web_port` | `rtmp_rs_http_listen` | `127.0.0.1:8080` | Control Plane, Web Panel, and HTTP playback (`HTTP-FLV`, `HLS`, `LL-HLS`, `DASH`, `DVR`) listen port or `ip:port` |
| `rtmp_rs_data_dir` | — | `/var/lib/ngx-rtmp-rs` | Directory for persistent JSON configs (`auth.json`, `dvr_config.json`, `hls_config.json`, `drm_config.json`, `relay_config.json`, `acls.json`, etc.), AES keys, and default DVR storage |

### Example `nginx.conf`
```nginx
worker_processes auto;

# Dynamic module only (omit if built with --add-module=):
load_module /usr/local/nginx/modules/libngx_rtmp_rs.so;

rtmp_rs_rtmp_port 1935;
rtmp_rs_web_port  8081;
rtmp_rs_data_dir  /var/lib/ngx-rtmp-rs;
```

> **Multi-worker note:** Only `ngx_worker == 0` binds the RTMP & HTTP listeners and runs the Rust Tokio engine, avoiding multi-worker port conflicts without needing `rtmp_auto_push`.

---

## Mapping from `arut/nginx-rtmp-module` Directives

| Legacy `arut/nginx-rtmp-module` | `nginx-rtmp-v2-kubo` Equivalent |
|---|---|
| `rtmp { server { listen 1935; } }` | `rtmp_rs_rtmp_port 1935;` (main context) |
| `application myapp { live on; }` | Any `<app>` name is accepted dynamically on publish/pull |
| `drop_idle_publisher` / `timeout` | **RTMP Watchdog & Logs** tab or `POST /api/v1/rtmp/config` (`connect_timeout_ms`, `idle_timeout_ms`) |
| `allow` / `deny` (publish/play) | **DRM & Access ACL** tab or `POST /api/v1/acl` (`acls.json`) |
| `pull rtmp://...;` | **Relay (Pull / Push)** tab or `POST /api/v1/relay/config` (`pulls`) |
| `push rtmp://...;` / `push_reconnect` | **Relay (Pull / Push)** tab or `POST /api/v1/relay/config` (`pushes`, `reconnect_ms`) |
| `hls on;` / `hls_fragment` / `hls_playlist_length` | Built-in zero-disk RAM ring; configure via `POST /api/v1/hls/config` (`hls_config.json`) |
| `hls_fragment_naming system;` | `time_based_naming: true` in `hls_config.json` |
| `hls_variant` | Automatic ABR grouping by suffix (`_1080p`, `_720p`, `_hd`, `_sd`, etc.) at `/<app>/<base>/master.m3u8` |
| `hls_keys` / `hls_fragments_per_key` | **DRM & Access ACL** tab or `POST /api/v1/drm` (`AES-128`, `SAMPLE-AES-CBCS`, `frags_per_key`, `key_ttl_ms`) |
| `dash on;` | Built-in `/<app>/<stream>/manifest.mpd` + `ClearKey` (`cenc`) |
| `record` / `record_path` | **DVR & Storage** tab or `POST /api/v1/dvr/config` (MKV + IDX + backup mirror + disk cache + Timeshift) |
| `rtmp_stat` / `rtmp_control` | Built-in Web Panel (`/panel`), SSE (`/api/v1/stats/sse`), and REST API (`/api/v1/*`) |
| `rtmp_auto_push` | Built-in single-engine multi-worker architecture (`ngx_worker == 0`) |
