# چیت‌شیت ۱۱: اسکلت کامل یک nginx.conf نمونه (آماده کپی)

دو فایل کامل: یکی `nginx.conf` اصلی (سطح سیستم)، یکی فایل کانفیگ یک سایت نمونه در `sites-available` که تمام تکنیک‌های این چیت‌شیت رو با هم ترکیب می‌کنه. این‌ها رو می‌تونی مستقیم کپی و با مقادیر خودت (دامنه، پورت بکند، مسیر گواهی) جایگزین کنی.

---

## فایل ۱: `/etc/nginx/nginx.conf` (سطح اصلی سیستم)

```nginx
user www-data;
worker_processes auto;
worker_rlimit_nofile 65535;
pid /run/nginx.pid;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}

http {
    # --- تنظیمات پایه ---
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    charset utf-8;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    keepalive_requests 1000;
    types_hash_max_size 2048;

    # --- امنیت پایه ---
    server_tokens off;
    client_max_body_size 10m;
    client_body_timeout 10s;
    client_header_timeout 10s;
    send_timeout 10s;
    large_client_header_buffers 4 8k;

    # --- کارایی فایل ---
    open_file_cache max=10000 inactive=60s;
    open_file_cache_valid 80s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;

    # --- Gzip ---
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_min_length 256;
    gzip_types text/plain text/css application/json application/javascript
               text/xml application/xml image/svg+xml;

    # --- فرمت لاگ سفارشی ---
    log_format detailed '$remote_addr - $host [$time_local] "$request" '
                         '$status $body_bytes_sent "$http_referer" '
                         '"$http_user_agent" rt=$request_time '
                         'urt=$upstream_response_time cache=$upstream_cache_status';

    access_log /var/log/nginx/access.log detailed;
    error_log /var/log/nginx/error.log warn;

    # --- Cache Zone سراسری ---
    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=main_cache:10m
                      max_size=1g inactive=60m use_temp_path=off;

    # --- Rate Limiting سراسری ---
    limit_req_zone $binary_remote_addr zone=general_limit:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=login_limit:10m rate=1r/s;
    limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

    # --- SSL سراسری ---
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

---

## فایل ۲: `/etc/nginx/sites-available/example.com` (نمونه سایت کامل)

```nginx
# --- example Upstream با Load Balancing و Keepalive ---
upstream backend {
    zone backend_zone 64k;
    least_conn;
    server 127.0.0.1:8000 max_fails=3 fail_timeout=10s;
    server 127.0.0.1:8001 max_fails=3 fail_timeout=10s;
    keepalive 32;
}

# --- ریدایرکت HTTP به HTTPS + www به non-www ---
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;
    return 301 https://example.com$request_uri;
}

server {
    listen 443 ssl;
    server_name www.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    return 301 https://example.com$request_uri;
}

# --- سرور اصلی ---
server {
    listen 443 ssl;
    http2 on;
    server_name example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;

    root /var/www/example.com/html;
    index index.html;

    # --- Security Headers ---
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # --- بستن فایل‌های حساس ---
    location ~ /\. {
        deny all;
    }
    location ~* \.(bak|env|log|git)$ {
        deny all;
    }

    # --- فایل‌های استاتیک ---
    location /static/ {
        alias /var/www/example.com/static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # --- صفحه لاگین: محافظت سخت‌گیرانه ---
    location = /api/login {
        limit_req zone=login_limit burst=3 nodelay;
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # --- API با Rate Limit + Cache کوتاه‌مدت ---
    location /api/ {
        limit_req zone=general_limit burst=20 nodelay;
        limit_conn conn_limit 20;

        proxy_cache main_cache;
        proxy_cache_valid 200 30s;
        proxy_cache_bypass $cookie_session_id;
        proxy_no_cache $cookie_session_id;
        add_header X-Cache-Status $upstream_cache_status;

        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
    }

    # --- WebSocket ---
    location /ws/ {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 3600s;
    }

    # --- بقیه درخواست‌ها (SPA Fallback) ---
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

---

## چک‌لیست قبل از استفاده در Production

```
[ ] دامنه‌ها و مسیر گواهی SSL رو با مقادیر واقعی جایگزین کن
[ ] آدرس/پورت upstream رو با بکند واقعی جایگزین کن
[ ] nginx -t بزن (همیشه قبل از reload)
[ ] worker_rlimit_nofile رو با ulimit -n سیستم هماهنگ کن
[ ] client_max_body_size رو متناسب با نیاز واقعی آپلود تنظیم کن
[ ] مسیر پوشه کش (/var/cache/nginx) رو با mkdir + chown از قبل بساز
[ ] فایروال پورت‌های 80 و 443 رو باز کن (ufw allow 'Nginx Full')
[ ] گواهی SSL رو با certbot --nginx بگیر (یا mkcert برای تست محلی)
```

---



**فایل قبلی:** [۱۰ - Regex و تبدیل Apache](./10-regex-apache-migration.md)
**بازگشت به فهرست چیت‌شیت:** [00-index.md](./00-index.md)
