# REST API Reference

All `/api/v1/*` endpoints (except initial setup & login) require a valid `kr_session` cookie or `Authorization: Basic ...` header.

## Auth & Session
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/setup/status` | Check whether initial admin user exists |
| `POST` | `/api/v1/setup/init` | Create initial admin user (locks after setup) |
| `POST` | `/api/v1/login` | Authenticate and set `kr_session` cookie |
| `POST` | `/api/v1/logout` | Clear current session |
| `GET` | `/api/v1/session` | Validate current session |
| `POST` | `/api/v1/account` | Update username / password in `auth.json` |

## Telemetry & Streams
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/stats/sse` | 1-second Server-Sent Events telemetry stream |
| `GET` | `/api/v1/status` | Server overview (`active_streams`, `ingress_bps`, `egress_bps`, `uptime_sec`) |
| `GET` | `/api/v1/streams` | List active streams with codec, resolution, FPS, bitrate, DVR bounds |
| `POST` | `/api/v1/streams/kick` | Disconnect active publisher `{ "stream": "app/name" }` |

## Relay (Pull & Push)
| Method | Endpoint | Description |
|---|---|---|
| `GET` / `POST` | `/api/v1/relay/config` | Read or update `{ "pulls": [...], "pushes": [...] }` (`relay_config.json`) |
| `GET` | `/api/v1/relay/status` | Live connection status, errors, and bytes transferred per relay |

## DVR, HLS, DRM, Token, CORS, RTMP & ACL
| Method | Endpoint | Description |
|---|---|---|
| `GET` / `POST` | `/api/v1/dvr/config` | Configure `enabled`, `primary_dir`, `backup_dir`, `cache_dir`, `cache_max_mb`, `retention_hours`, `max_disk_gb`, `timeshift_window_gops` |
| `GET` / `POST` | `/api/v1/hls/config` | Configure `target_segment_ms`, `part_target_ms`, `window_size`, `time_based_naming` |
| `GET` / `POST` | `/api/v1/drm` | Configure `enabled`, `clearkey_enabled`, `frags_per_key`, `key_ttl_ms`, `sign_key_uri`, `storage_mode` |
| `POST` | `/api/v1/drm/rotate` | Immediately rotate HLS & ClearKey keys |
| `GET` / `POST` | `/api/v1/token/config` | Configure Play Token `{ "enabled", "secret_key", "lock_format", "bind_ip" }` |
| `POST` | `/api/v1/token/sign` | Generate signed test URLs `{ "app", "stream", "format", "ttl_sec" }` |
| `GET` / `POST` | `/api/v1/cors/config` | Configure `allowed_origins` (empty = `*`) |
| `GET` / `POST` | `/api/v1/rtmp/config` | Configure `connect_timeout_ms`, `idle_timeout_ms` |
| `GET` / `POST` | `/api/v1/acl` | Manage per-stream publish/play ACL rules |

## NGINX & OTA System
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/nginx/logs` | Tail NGINX `error.log` |
| `POST` | `/api/v1/nginx/validate` | Run `nginx -t` |
| `POST` | `/api/v1/nginx/reload` | Send `SIGHUP` to NGINX master PID |
| `GET` | `/api/v1/system/update/check` | Check latest GitHub release & changelog |
| `POST` | `/api/v1/system/update/apply` | Trigger A/B slot OTA update |
| `GET` | `/api/v1/system/update/status` | Poll OTA build & slot swap log |
