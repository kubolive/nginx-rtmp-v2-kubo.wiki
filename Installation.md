# Installation & Build

## Prerequisites
- **Rust** toolchain (`rustc` + `cargo` 1.75+)
- **C compiler & build tools** (`gcc`/`clang`, `make`)
- **NGINX dependencies** (`libpcre3-dev` / `pcre2`, `zlib1g-dev`, `libssl-dev`)

```bash
git clone https://github.com/kubolive/nginx-rtmp-v2-kubo.git /opt/nginx-rtmp-v2-kubo
```

---

## Option 1: NGINX `./configure --add-module=` (Static Build)
Builds `libngx_rtmp_rs.a` and links it directly into the `nginx` binary via [`config`](https://github.com/kubolive/nginx-rtmp-v2-kubo/blob/main/config):

```bash
cd /usr/local/src/nginx-1.26.2
./configure --prefix=/usr/local/nginx --with-http_ssl_module \
  --add-module=/opt/nginx-rtmp-v2-kubo
make -j$(nproc)
make install
```

---

## Option 2: NGINX `./configure --add-dynamic-module=`
Builds a dynamic module (`objs/ngx_rtmp_rs_module.so`) without relinking the main `nginx` binary:

```bash
cd /usr/local/src/nginx-1.26.2
./configure --prefix=/usr/local/nginx --with-http_ssl_module \
  --add-dynamic-module=/opt/nginx-rtmp-v2-kubo
make modules
cp objs/ngx_rtmp_rs_module.so /usr/local/nginx/modules/
```

---

## Option 3: Standalone Dynamic `.so` (`load_module`)
```bash
cd /opt/nginx-rtmp-v2-kubo
cargo build --release -p ngx-rtmp-ffi
cp target/release/libngx_rtmp_rs.so /usr/local/nginx/modules/
```

---

## `nginx.conf` Directives

Place in the **main** (top-level) context of `nginx.conf`:

```nginx
# Only needed for Option 2 or Option 3:
load_module /usr/local/nginx/modules/libngx_rtmp_rs.so;

rtmp_rs_rtmp_port 1935;          # or rtmp_rs_listen 0.0.0.0:1935;
rtmp_rs_web_port  8081;          # or rtmp_rs_http_listen 127.0.0.1:8081;
rtmp_rs_data_dir  /var/lib/ngx-rtmp-rs;
```

Open the Web Panel at `http://<server-ip>:8081/panel` (initial setup creates `auth.json` inside `rtmp_rs_data_dir`).
