# Protocols, URLs & Supported Codecs

## Supported Codecs

| Media | Codec | E-RTMP / RTMP | HTTP-FLV | HLS (TS) | HLS (fMP4) / LL-HLS | MPEG-DASH |
|---|---|---|---|---|---|---|
| **Video** | H.264 (AVC) | Yes | Yes | Yes | Yes | Yes |
| **Video** | H.265 (HEVC) | Yes (E-RTMP) | Yes | — | Yes | Yes |
| **Video** | AV1 | Yes (E-RTMP) | Yes | — | Yes | Yes |
| **Video** | VP9 | Yes (E-RTMP) | Yes | — | Yes | Yes |
| **Audio** | AAC | Yes | Yes | Yes (ADTS `0x0F`) | Yes (`mp4a` / `esds`) | Yes |
| **Audio** | Opus | Yes (E-RTMP) | Yes | — | Yes (`Opus` / `dOps`) | Yes |
| **Audio** | MP3 | Yes | Yes | Yes (`0x03`) | — | — |
| **Audio** | **AC-3 (Dolby Digital)** | Yes (E-RTMP `ac-3`) | Yes | Yes (`0x81`) | Yes (`ac-3` / `dac3`) | Yes |
| **Audio** | **E-AC-3 (Dolby Digital Plus)** | Yes (E-RTMP `ec-3`) | Yes | Yes (`0x87`) | Yes (`ec-3` / `dec3`) | Yes |

> **Note on AC-3 / E-AC-3:** Audio is passed through untouched. Playback works natively on Smart TVs, Apple TV / Safari, Android TV / ExoPlayer, and VLC (desktop Chrome/Firefox do not decode Dolby natively).

---

## Ingest (RTMP / Enhanced RTMP)
Push with OBS, FFmpeg, or any RTMP/E-RTMP encoder:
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
| **HLS (Standard fMP4)** | `http://<host>:<web_port>/<app>/<stream>/playlist.m3u8` | HLS v7 fMP4 (`init.mp4` + full `.m4s` segments, no partial segments/blocking reload) |
| **LL-HLS (fMP4)** | `http://<host>:<web_port>/<app>/<stream>/master_ll.m3u8` | Blocking playlist reload (`_HLS_msn`, `_HLS_part`) + `SAMPLE-AES-CBCS` |
| **MPEG-DASH** | `http://<host>:<web_port>/<app>/<stream>/manifest.mpd` | `SegmentTimeline` + optional `ClearKey` (`cenc`) |
| **ABR Master** | `http://<host>:<web_port>/<app>/<base>/master.m3u8` | Auto-groups `_1080p`, `_720p`, `_480p`, `_360p`, `_hd`, `_sd`, `_high`, `_low`, etc., with live FPS/bitrate/resolution |
| **DVR VOD Range** | `http://<host>:<web_port>/dvr/<app>/<stream>/index_<start>_<stop>.m3u8` | Instant HLS VOD synthesized from MKV+IDX archive |
| **DVR Timeshift** | `http://<host>:<web_port>/timeshift/<app>/<stream>/index_<offset_sec>.m3u8` | Live sliding window shifted back by `<offset_sec>` seconds (e.g. `index_60.m3u8`) |
