# Protocols & Playback URLs

## Ingest (RTMP / Enhanced RTMP)
Push with OBS, FFmpeg, or any RTMP/E-RTMP encoder (supports H.264, H.265/HEVC, AV1, AAC, Opus, MP3):
```text
rtmp://<host>:1935/<app>/<stream>
```
Example:
```bash
ffmpeg -re -i input.mp4 -c copy -f flv rtmp://127.0.0.1:1935/live/vtv1hd
```

---

## Playback Endpoints

| Protocol | URL | Notes |
|---|---|---|
| **HTTP-FLV** | `http://<host>:<web_port>/<app>/<stream>.flv` | Zero-copy `Bytes` GOP burst + live stream |
| **HLS (MPEG-TS)** | `http://<host>:<web_port>/<app>/<stream>/index.m3u8` | Configurable segment duration, window size, and time-based naming |
| **LL-HLS (fMP4)** | `http://<host>:<web_port>/<app>/<stream>/master_ll.m3u8` | Blocking playlist reload (`_HLS_msn`, `_HLS_part`) + `SAMPLE-AES-CBCS` |
| **MPEG-DASH** | `http://<host>:<web_port>/<app>/<stream>/manifest.mpd` | `SegmentTimeline` + optional `ClearKey` (`cenc`) |
| **ABR Master** | `http://<host>:<web_port>/<app>/<base>/master.m3u8` | Auto-groups `_1080p`, `_720p`, `_480p`, `_360p`, `_hd`, `_sd`, `_high`, `_low`, etc., with live FPS/bitrate/resolution |
| **DVR VOD Range** | `http://<host>:<web_port>/dvr/<app>/<stream>/index_<start>_<stop>.m3u8` | Instant HLS VOD synthesized from MKV+IDX archive |
| **DVR Timeshift** | `http://<host>:<web_port>/dvr/<app>/<stream>/timeshift_<offset>.m3u8` | Live sliding window shifted back by `<offset>` seconds |
