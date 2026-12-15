# DRM, Play Token, CORS & ACL

## 1. DRM & Key Rotation
- **HLS / LL-HLS:** `AES-128` (MPEG-TS) and `SAMPLE-AES-CBCS` (fMP4 LL-HLS) with time-based key URLs (`/keys/{app}/{stream}/{key_id}.key`).
- **MPEG-DASH:** `ClearKey` (`cenc`) with license endpoint `POST /<app>/<stream>/clearkey`.
- **Key Rotation:** Configure `frags_per_key` and `key_ttl_ms`, or trigger immediate rotation via `POST /api/v1/drm/rotate`.

## 2. Play Token (HMAC-SHA256)
When enabled in **DRM & Access ACL** (`play_token_config.json`), playback URLs require a valid HMAC-SHA256 token signed with `secret_key`.

- **Query format:**
  `/<app>/<stream>/index.m3u8?token=<hex>&exp=<unix_ms>`
- **Path format:**
  `/<app>/<token>/<exp>/<stream>/index.m3u8`

Options:
- `lock_format`: Bind token to a specific output format (`hls`, `llhls`, `dash`, `flv`).
- `bind_ip`: Bind token to client IP address.

### PHP Token Signing Example
```php
<?php
$secret = 'your-secret-key';
$app = 'live';
$stream = 'vtv1hd';
$format = 'hls'; // or '' if lock_format is disabled
$exp = (time() + 3600) * 1000;
$ip = ''; // client IP if bind_ip is enabled

$payload = "$app/$stream|$format|$exp|$ip";
$token = hash_hmac('sha256', $payload, $secret);
$url = "https://your-host/$app/$stream/index.m3u8?token=$token&exp=$exp";
```

## 3. CORS & Per-Stream ACL
- **CORS:** Empty `allowed_origins` defaults to `*`; specify origins to restrict `Access-Control-Allow-Origin`.
- **ACL:** Per-stream publish/play IP/key rules via `/api/v1/acl` (`acls.json`).
