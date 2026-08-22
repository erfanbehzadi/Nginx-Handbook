# چیت‌شیت ۶: Logging، متغیرهای Embedded، و map/split_clients/geo

## `ngx_http_log_module`

```nginx
log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                 '$status $body_bytes_sent "$http_referer" '
                 '"$http_user_agent"';

access_log /var/log/nginx/access.log main;
access_log /var/log/nginx/access.log main buffer=32k flush=5s;
access_log syslog:server=127.0.0.1:514,facility=local7,tag=nginx severity=info main;
access_log off;                              # غیرفعال‌سازی برای این location

error_log /var/log/nginx/error.log warn;
log_not_found off;                            # عدم لاگ خطای 404 برای این location
```

سطوح `error_log`: `debug` < `info` < `notice` < `warn` < `error` < `crit` < `alert` < `emerg`

---

## رفرنس کامل متغیرهای Embedded پرکاربرد

### درخواست و مسیر

| متغیر | توضیح |
|---|---|
| `$host` | دامنه از Header Host (یا server_name اگه نبود) |
| `$hostname` | نام میزبان سیستم‌عامل |
| `$request` | خط کامل درخواست (`GET /path HTTP/1.1`) |
| `$request_method` | متد HTTP |
| `$request_uri` | مسیر کامل اصلی + Query String (بدون تغییر توسط rewrite) |
| `$uri` | مسیر فعلی نرمال‌شده (ممکنه توسط rewrite/internal redirect تغییر کرده باشه) |
| `$document_uri` | مثل `$uri` |
| `$args` | کل Query String |
| `$arg_name` | مقدار یک پارامتر خاص از Query String (مثلاً `$arg_id`) |
| `$is_args` | `?` اگه Query String وجود داشته باشه، وگرنه رشته خالی |
| `$query_string` | مثل `$args` |
| `$scheme` | `http` یا `https` |
| `$request_time` | زمان کامل پردازش درخواست (ثانیه، اعشاری) |
| `$request_length` | حجم کل درخواست دریافتی (بایت) |
| `$request_completion` | `OK` اگه درخواست کامل دریافت شده باشه |
| `$request_id` | شناسه یکتای تصادفی هر درخواست (برای Trace کردن) |

### پاسخ

| متغیر | توضیح |
|---|---|
| `$status` | کد وضعیت پاسخ |
| `$body_bytes_sent` | حجم بدنه پاسخ ارسالی (بایت) |
| `$bytes_sent` | حجم کل پاسخ شامل Header |
| `$content_type` | مقدار Content-Type پاسخ |
| `$content_length` | مقدار Content-Length پاسخ |
| `$sent_http_name` | مقدار هر Header خروجی (مثلاً `$sent_http_cache_control`) |

### کلاینت و اتصال

| متغیر | توضیح |
|---|---|
| `$remote_addr` | IP کلاینت |
| `$remote_port` | پورت کلاینت |
| `$remote_user` | نام کاربر (از Basic Auth) |
| `$binary_remote_addr` | نسخه باینری فشرده IP (برای limit_req/limit_conn) |
| `$proxy_add_x_forwarded_for` | مقدار X-Forwarded-For + IP فعلی |
| `$http_name` | مقدار هر Header ورودی (مثلاً `$http_user_agent`, `$http_referer`, `$http_cookie`) |
| `$http_upgrade` | مقدار Header Upgrade (برای WebSocket) |
| `$cookie_name` | مقدار یک کوکی خاص (مثلاً `$cookie_session_id`) |
| `$connection` | شماره سریال اتصال |
| `$connection_requests` | تعداد درخواست روی اتصال Keepalive فعلی |
| `$ssl_protocol` | نسخه پروتکل SSL/TLS اتصال فعلی |
| `$ssl_cipher` | Cipher استفاده‌شده |
| `$ssl_client_verify` | نتیجه تایید گواهی کلاینت (mTLS) |

### زمان

| متغیر | توضیح |
|---|---|
| `$time_local` | زمان فعلی، فرمت لاگ استاندارد |
| `$time_iso8601` | زمان فعلی، فرمت ISO 8601 |
| `$msec` | زمان فعلی به میلی‌ثانیه (Unix timestamp) |

### سرور

| متغیر | توضیح |
|---|---|
| `$server_name` | نامی که در server_name مطابقت پیدا کرده |
| `$server_addr` | IP سروری که درخواست را پذیرفته |
| `$server_port` | پورت سرور |
| `$server_protocol` | نسخه پروتکل کلاینت (`HTTP/1.1`, `HTTP/2.0`) |
| `$nginx_version` | نسخه Nginx |
| `$pid` | Process ID مربوط به Worker پاسخ‌دهنده |

### Upstream (بعد از proxy_pass)

| متغیر | توضیح |
|---|---|
| `$upstream_addr` | آدرس سرور upstream که پاسخ داد |
| `$upstream_status` | کد وضعیت پاسخ upstream |
| `$upstream_response_time` | زمان کامل پاسخ‌دهی upstream |
| `$upstream_connect_time` | زمان برقراری اتصال به upstream |
| `$upstream_header_time` | زمان دریافت اولین بایت Header از upstream |
| `$upstream_cache_status` | HIT/MISS/EXPIRED/... |
| `$upstream_http_name` | مقدار یک Header خاص از پاسخ upstream (مثلاً `$upstream_http_x_user_id`) |

### Stream Module (TCP/UDP)

| متغیر | توضیح |
|---|---|
| `$protocol` | TCP یا UDP |
| `$bytes_sent` / `$bytes_received` | حجم داده رد و بدل‌شده |
| `$session_time` | مدت باز بودن اتصال |
| `$ssl_preread_server_name` | دامنه SNI (بدون رمزگشایی) |

---

## `ngx_http_map_module`

```nginx
map $source_var $new_var {
    default   value_default;
    exact_key value1;
    ~regex$   value2;      # حساس به حروف
    ~*regex$  value3;      # غیرحساس
    *.wild.com value4;     # wildcard دامنه
    hostnames;             # بهینه‌سازی برای کلیدهای دامنه‌ای
    include maps/extra.conf;
}
map_hash_max_size 4096;
map_hash_bucket_size 128;
```

## `ngx_http_split_clients_module` (A/B Testing)

```nginx
split_clients "${remote_addr}${http_user_agent}" $variant {
    10%     "beta";
    20%     "canary";
    *       "control";
}
```

## `ngx_http_geo_module` (دسته‌بندی دستی IP — متفاوت از GeoIP!)

```nginx
geo $client_type {
    default        outside;
    192.168.1.0/24 internal;
    10.0.0.0/8     internal;
}
```

## `ngx_http_geoip2_module` (تشخیص کشور واقعی)

```nginx
load_module modules/ngx_http_geoip2_module.so;
geoip2 /etc/nginx/geoip/GeoLite2-Country.mmdb {
    $geoip2_country_code country iso_code;
}
```

---

**فایل قبلی:** [۰۵ - Caching و Compression](./05-caching-compression-headers-rewrite.md)
**فایل بعدی:** [۰۷ - Stream، Mail، NJS، و کدهای وضعیت](./07-stream-mail-njs-status-codes.md)
