# چیت‌شیت ۲: ساختار کانفیگ، Core و Events Module

## سلسله‌مراتب Context

```
main
 ├── events { }
 ├── http {
 │     ├── map { }
 │     ├── upstream { }
 │     ├── server {
 │     │     └── location { }
 │     │           └── location (nested) { }
 │     └── server { ... }
 │   }
 ├── stream { }
 └── mail { }
```

## Core Module — Directiveهای سطح `main`

| Directive | پیش‌فرض | توضیح |
|---|---|---|
| `user user group;` | nobody | کاربر/گروه اجرای Worker Processها |
| `worker_processes N \| auto;` | 1 | تعداد Worker (معمولاً `auto` = تعداد CPU core) |
| `worker_rlimit_nofile N;` | — | حداکثر File Descriptor مجاز هر Worker (برای ترافیک بالا افزایش بده) |
| `worker_priority N;` | 0 | اولویت زمان‌بندی Worker در سطح OS (-20 تا 19) |
| `pid /path/nginx.pid;` | nginx.pid | مسیر فایل PID |
| `error_log path level;` | logs/error.log error | لاگ خطای سراسری؛ level: debug\|info\|notice\|warn\|error\|crit\|alert\|emerg |
| `include path/*.conf;` | — | بارگذاری فایل(های) دیگر |
| `daemon on\|off;` | on | اجرا در پس‌زمینه یا نه (off برای Docker) |
| `master_process on\|off;` | on | فعال بودن مدل Master/Worker |

## بلوک `events { }`

| Directive | پیش‌فرض | توضیح |
|---|---|---|
| `worker_connections N;` | 512 | حداکثر اتصال همزمان هر Worker |
| `multi_accept on\|off;` | off | پذیرش چند اتصال جدید همزمان به‌جای یکی‌یکی |
| `use method;` | خودکار | مکانیزم I/O سطح OS: `epoll` (لینوکس)، `kqueue` (BSD/Mac) |
| `accept_mutex on\|off;` | off | جلوگیری از Thundering Herd بین Workerها (در نسخه‌های جدید کمتر لازمه) |

**ظرفیت کلی سرور ≈ `worker_processes × worker_connections`**

## HTTP Core — Directiveهای پرکاربرد سطح `http`

| Directive | Context | توضیح |
|---|---|---|
| `include mime.types;` | http | نگاشت پسوند فایل به Content-Type |
| `default_type type;` | http, server, location | Content-Type پیش‌فرض (`application/octet-stream`) |
| `sendfile on\|off;` | http, server, location | ارسال فایل مستقیم از کرنل (کارایی بالاتر) |
| `tcp_nopush on\|off;` | http, server, location | ارسال Headerها در یک Packet (با sendfile) |
| `tcp_nodelay on\|off;` | http, server, location | غیرفعال کردن تاخیر Nagle، برای اتصالات کوتاه |
| `keepalive_timeout N;` | http, server, location | مدت باز نگه‌داشتن اتصال با کلاینت (پیش‌فرض 75s) |
| `keepalive_requests N;` | http, server, location | حداکثر درخواست روی یک اتصال Keepalive (پیش‌فرض 1000) |
| `server_tokens on\|off;` | http, server, location | ⚠️ نمایش نسخه Nginx در Header/صفحه خطا؛ برای Hardening `off` کن |
| `client_max_body_size N;` | http, server, location | حداکثر حجم بدنه درخواست (پیش‌فرض 1m) |
| `large_client_header_buffers N size;` | http, server | بافر برای Header های بزرگ (پیش‌فرض `4 8k`) |
| `types_hash_max_size N;` | http | بهینه‌سازی Hash Table نوع فایل |

## `server { }` — Directiveهای اصلی

| Directive | توضیح |
|---|---|
| `listen address:port [options];` | آدرس/پورت گوش‌دادن؛ options: `ssl`, `http2`, `default_server`, `backlog=N`, `reuseport` |
| `server_name name1 name2 ...;` | دامنه(ها)؛ پشتیبانی از wildcard (`*.example.com`) و regex (`~^www\d+\.`) |
| `root path;` | ریشه فایل‌ها (مسیر کامل location اضافه میشه) |
| `alias path;` | ریشه فایل‌ها (بخش location جایگزین میشه) |
| `index file1 file2;` | فایل پیش‌فرض هنگام درخواست پوشه |
| `error_page code ... uri;` | صفحه سفارشی خطا |
| `return code [text\|url];` | پاسخ فوری یا ریدایرکت |

## `location` — قوانین تطابق (اولویت)

| نوع | سینتکس | اولویت |
|---|---|---|
| تطابق دقیق | `location = /path` | ۱ (بالاترین) |
| پیشوندی متوقف‌کننده | `location ^~ /path/` | ۲ |
| Regex حساس به حروف | `location ~ pattern` | ۳ (به ترتیب نوشتاری) |
| Regex غیرحساس | `location ~* pattern` | ۳ (به ترتیب نوشتاری) |
| پیشوندی معمولی | `location /path` | ۴ (بهترین/طولانی‌ترین match) |

## `try_files` — سینتکس کامل

```nginx
try_files $uri $uri/ /fallback.php?$args;
try_files $uri $uri/ =404;
try_files $uri =404;
```
آخرین آرگومان همیشه fallback نهایی (کد خطا یا مسیر داخلی) است.

## `return` — کدهای رایج

```nginx
return 301 https://$host$request_uri;   # ریدایرکت دائمی
return 302 /new-path;                    # ریدایرکت موقت
return 200 "OK";                          # پاسخ مستقیم متنی
return 403;                               # فقط کد خطا
return 444;                               # (اختصاصی Nginx) بستن اتصال بدون پاسخ
```

## متغیرهای مکانی مهم

| متغیر | توضیح |
|---|---|
| `$document_root` | مقدار فعلی `root` |
| `$request_filename` | مسیر کامل فایل روی دیسک برای درخواست فعلی |
| `$realpath_root` | مسیر واقعی root بعد از resolve کردن symlink |

---

**فایل قبلی:** [۰۱ - نصب و CLI](./01-installation-cli-signals.md)
**فایل بعدی:** [۰۳ - Proxy، Upstream، Load Balancing](./03-proxy-upstream-loadbalancing.md)
