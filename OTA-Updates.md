# OTA Updates (A/B Slot & Auto-Rollback)

Both the Web Panel (**RTMP Watchdog & Logs -> Software Update**) and [`update.sh`](https://github.com/kubolive/nginx-rtmp-v2-kubo/blob/main/update.sh) support **A/B Slot OTA updates with automatic rollback**.

## How It Works
1. **Standby Build (Live Slot Untouched):**
   - While building, the active NGINX process continues serving live streams and the Control Plane normally.
   - `update.sh` / `run_ota_update` inspects `nginx -V` automatically:
     - **Static `--add-module=` build:** Locates `NGINX_SRC_DIR` (or `/usr/local/src/nginx-<ver>`, downloading from `nginx.org` if missing), re-runs `./configure <original flags>`, compiles `make -j$(nproc)`, and validates with `objs/nginx -t`.
     - **Dynamic `load_module` build:** Runs `cargo build --release -p ngx-rtmp-ffi`.
2. **A/B Slot Staging (`/var/lib/nginx-rtmp-rs/slots/`):**
   - Saves the currently running binary/module to `*.slot_prev`.
   - Stages the verified new build to `*.slot_next`.
3. **Atomic Switch & Auto-Rollback:**
   - Stops the service (`nginx-rtmp` or `nginx`), atomically swaps `slot_next` into place, and starts the service.
   - If `systemctl is-active` fails after 2 seconds, it automatically restores `slot_prev` and restarts the previous working version.

## CLI Usage
```bash
curl -sSL https://raw.githubusercontent.com/kubolive/nginx-rtmp-v2-kubo/main/update.sh | bash
```

Optional environment variables: `NGX_RTMP_RS_DIR`, `NGINX_BIN`, `NGINX_SRC_DIR`, `NGX_RTMP_RS_SERVICE`, `NGX_RTMP_RS_MODULE`, `NGX_SLOT_DIR`.
