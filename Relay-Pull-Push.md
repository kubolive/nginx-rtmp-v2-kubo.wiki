# Relay (RTMP Pull & Push)

**nginx-rtmp-v2-kubo** includes a pure-Rust RTMP & **RTMPS (TLS)** relay engine (no external `ffmpeg` process required), configurable via the Web Panel (**Relay (Pull / Push)** tab) or `/api/v1/relay/config`, and persisted to `<data_dir>/relay_config.json`.

- **`rtmp://` vs `rtmps://`:** Automatically detected from the URL prefix (`rtmp://` defaults to port `1935`; `rtmps://` uses `tokio-rustls` + `webpki-roots` and defaults to port `443` — works directly with Facebook Live `rtmps://live-api-s.facebook.com:443/rtmp/...`).

## 1. RTMP Pull (Remote Ingest)
Pulls a remote `rtmp://host[:port]/app/stream` source into a local `/<app>/<stream>` pipeline so it can be served via HTTP-FLV, HLS, LL-HLS, DASH, and recorded to DVR.
- Automatic reconnect with configurable `reconnect_ms` (default `3000`).

## 2. RTMP Push (Restream)
Automatically pushes local published streams to one or more remote RTMP targets (e.g. YouTube, Facebook, Twitch, or backup edge servers).
- Supports exact stream matching (`app: "live"`, `stream: "vtv1hd"`) or wildcard (`app: "live"`, `stream: "*"`) to restream all streams in an application.
- Automatically sends cached video/audio sequence headers before forwarding live media packets.

## Example `relay_config.json`
```json
{
  "pulls": [
    {
      "id": "pull_1",
      "enabled": true,
      "app": "live",
      "stream": "origin_ch1",
      "source_url": "rtmp://origin.example.com:1935/live/ch1",
      "reconnect_ms": 3000
    }
  ],
  "pushes": [
    {
      "id": "push_1",
      "enabled": true,
      "app": "live",
      "stream": "origin_ch1",
      "target_url": "rtmp://a.rtmp.youtube.com/live2/YOUR_STREAM_KEY",
      "reconnect_ms": 3000
    }
  ]
}
```
