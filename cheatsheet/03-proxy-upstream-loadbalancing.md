# چیت‌شیت ۳: Proxy، FastCGI/uWSGI/gRPC، Upstream و Load Balancing

## `ngx_http_proxy_module` — Directiveهای کامل

| Directive | پیش‌فرض | توضیح |
|---|---|---|
| `proxy_pass URL;` | — | آدرس بکند؛ `/` انتهایی = حذف پیشوند location |
| `proxy_set_header name value;` | — | تنظیم Header ارسالی به بکند |
| `proxy_http_version 1.0\|1.1;` | 1.0 | نسخه HTTP بین Nginx و بکند (برای Keepalive/WebSocket باید 1.1) |
| `proxy_connect_timeout time;` | 60s | مهلت برقراری اتصال به بکند |
| `proxy_send_timeout time;` | 60s | مهلت بین دو نوشتن پشت‌سرهم به بکند |
| `proxy_read_timeout time;` | 60s | مهلت بین دو خواندن پشت‌سرهم از بکند |
| `proxy_buffering on\|off;` | on | جمع‌آوری کامل پاسخ قبل از ارسال به کلاینت |
| `proxy_buffer_size size;` | 4k/8k | بافر مخصوص Header پاسخ |
| `proxy_buffers N size;` | 8 4k/8k | تعداد و حجم بافر بدنه پاسخ |
| `proxy_busy_buffers_size size;` | 8k/16k | حداکثر حجم در حال ارسال همزمان |
| `proxy_redirect default\|off\|from to;` | default | بازنویسی Header `Location`/`Refresh` در پاسخ |
| `proxy_cookie_domain off\|domain replacement;` | off | بازنویسی دامنه کوکی |
| `proxy_ssl_verify on\|off;` | off | تایید گواهی SSL بکند (وقتی upstream خودش HTTPS است) |
| `proxy_next_upstream error timeout http_502 ...;` | error timeout | در کدام شرایط سراغ upstream بعدی برود |
| `proxy_intercept_errors on\|off;` | off | استفاده از `error_page` سفارشی به‌جای خطای خام بکند |

### Header های استاندارد Reverse Proxy (همیشه این چهارتا رو بذار)

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

### الگوی WebSocket

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
# ...
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection $connection_upgrade;
```

---

## `ngx_http_fastcgi_module` — برای PHP-FPM

| Directive | توضیح |
|---|---|
| `fastcgi_pass unix:/path.sock;` یا `host:port;` | آدرس PHP-FPM |
| `fastcgi_index index.php;` | فایل پیش‌فرض |
| `fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;` | مسیر فایل PHP برای اجرا |
| `include fastcgi_params;` | بارگذاری پارامترهای استاندارد |
| `fastcgi_buffers N size;` | مشابه `proxy_buffers` |
| `fastcgi_read_timeout time;` | مشابه `proxy_read_timeout` |

## `ngx_http_uwsgi_module` / `ngx_http_scgi_module`

پروتکل‌های جایگزین FastCGI، عمدتاً برای Python (uWSGI):

```nginx
location / {
    uwsgi_pass unix:/tmp/myapp.sock;
    include uwsgi_params;
}
```

## `ngx_http_grpc_module`

```nginx
location / {
    grpc_pass grpc://backend;                 # یا grpcs:// برای TLS
}
error_page 502 = /error502grpc;
```
نیازمند `http2 on;` روی `listen`.

---

## `ngx_http_upstream_module` — کامل

### تعریف پایه

```nginx
upstream backend {
    server host:port [params];
    server unix:/path.sock;
}
```

### پارامترهای `server`

| پارامتر | توضیح |
|---|---|
| `weight=N` | وزن نسبی (پیش‌فرض 1) |
| `max_fails=N` | تعداد شکست مجاز قبل از غیرفعال‌سازی موقت (پیش‌فرض 1) |
| `fail_timeout=time` | مدت غیرفعالی بعد از max_fails (پیش‌فرض 10s) |
| `backup` | فقط وقتی همه سرورهای دیگر از کار افتادن فعال میشه |
| `down` | این سرور را دستی غیرفعال کن |
| `resolve` | آدرس را با DNS پویا Resolve کن (نیاز به `resolver` سراسری) |

### روش‌های Load Balancing

| روش | سینتکس | منطق |
|---|---|---|
| Round Robin | (پیش‌فرض، بدون Directive) | چرخشی مساوی |
| Least Connections | `least_conn;` | کمترین اتصال فعال |
| IP Hash | `ip_hash;` | همیشه یک IP → یک سرور (Sticky) |
| Generic Hash | `hash $key [consistent];` | بر اساس هر کلید دلخواه (مثلاً `$request_uri`) |
| Random | `random [two [method]];` | انتخاب تصادفی (اختیاری: بهترین از ۲ تصادفی) |
| Least Time (فقط Plus) | `least_time header\|last_byte;` | سریع‌ترین سرور |

### Directiveهای سطح upstream

```nginx
upstream backend {
    zone backend_zone 64k;   # حافظه مشترک بین Workerها
    keepalive 32;            # اتصالات باز نگه‌داشته‌شده به بکند
    server 127.0.0.1:8000;
    server 127.0.0.1:8001;
}
# نیاز به این دو خط در location برای فعال شدن واقعی keepalive:
proxy_http_version 1.1;
proxy_set_header Connection "";
```

### DNS پویا برای Upstream

```nginx
resolver 8.8.8.8 valid=30s;
upstream backend {
    zone backend_zone 64k;
    server backend.internal.example.com resolve;
}
```

---

**فایل قبلی:** [۰۲ - ساختار کانفیگ](./02-config-structure-core-events.md)
**فایل بعدی:** [۰۴ - SSL/TLS و امنیت](./04-ssl-security-hardening.md)
