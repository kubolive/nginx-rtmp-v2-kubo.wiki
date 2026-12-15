# nginx-rtmp-v2-kubo (ngx-rtmp-rs)

**nginx-rtmp-v2-kubo** is a pure-Rust, multi-protocol live streaming media server & NGINX native module (`AGPL-3.0`, Copyright © 2026 Kubo Network).

## Architecture Overview

| Crate | Role |
|---|---|
| `ngx-rtmp-ffi` | NGINX `NGX_CORE_MODULE` C-ABI shim (`libngx_rtmp_rs.so` / `libngx_rtmp_rs.a`), multi-worker coordination (`ngx_worker == 0`), fail-fast TCP listeners, and graceful `exit_process` shutdown |
| `rtmp-protocol` | Sans-I/O RTMP & Enhanced RTMP (H.265/AV1/VP9) server + client session (`RtmpClientSession` for Pull & Push) |
| `media-pipeline` | B-frame DTS/PTS normalizer, zero-copy `Bytes` HTTP-FLV fan-out, MPEG-TS HLS, LL-HLS (`fMP4` + partial segments), MPEG-DASH (`ClearKey cenc`), ABR grouping, MKV+IDX DVR/Timeshift, and Relay config |
| `control-plane` | Embedded HTTP server, cookie/Basic auth (`auth.json`), SSE telemetry, REST API, Play Token & CORS, OTA updater, and lightweight Vanilla HTML5/CSS/JS Web Panel |

## Quick Links
- [[Installation]] — Build as static NGINX module (`--add-module=`), dynamic module (`--add-dynamic-module=`), or standalone `.so` (`load_module`)
- [[Protocols & Playback|Protocols-and-Playback]] — RTMP/E-RTMP, HTTP-FLV, HLS, LL-HLS, DASH, ABR, DVR
- [[Relay (Pull & Push)|Relay-Pull-Push]] — Pure-Rust remote ingest & restreaming
- [[DRM & Play Token|DRM-and-Play-Token]] — AES-128, ClearKey + Key Rotation, HMAC Play Token, ACL, CORS
- [[OTA Updates|OTA-Updates]] — Panel & CLI OTA with A/B slot swap and auto-rollback
- [[REST API Reference|REST-API]] — Complete `/api/v1/*` reference
