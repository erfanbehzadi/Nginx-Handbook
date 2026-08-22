# چیت‌شیت ۸: Performance Tuning و Gotchas رایج

## Directiveهای کارایی سطح فایل (I/O)

```nginx
open_file_cache max=10000 inactive=60s;
open_file_cache_valid 80s;
open_file_cache_min_uses 2;
open_file_cache_errors on;
```

| Directive | توضیح |
|---|---|
| `open_file_cache max=N inactive=time;` | حداکثر N فایل رو تا `inactive` ثانیه بدون استفاده، در کش File Descriptor نگه دار |
| `open_file_cache_valid time;` | هر چند وقت یک‌بار، اعتبار اطلاعات کش‌شده (تغییر کرده یا نه) رو دوباره چک کن |
| `open_file_cache_min_uses N;` | حداقل تعداد استفاده در بازه `inactive` که باعث بمونه فایل تو کش |
| `open_file_cache_errors on;` | خطاهای "فایل پیدا نشد" رو هم کش کن (برای درخواست‌های تکراری به فایل ناموجود) |

```nginx
aio on;                    # I/O غیرمسدودکننده سطح فایل (لینوکس: aio, یا aio threads;)
aio threads;                # با Thread Pool (برای دیسک‌های سنگین، همراه sendfile)
directio 4m;                 # فایل‌های بزرگ‌تر از این حجم، بدون کش سیستم‌عامل خونده بشن (جلوگیری از پر شدن Page Cache با فایل حجیم یکبار‌مصرف)
sendfile_max_chunk 512k;     # جلوگیری از گرسنگی سایر اتصالات هنگام ارسال فایل حجیم توسط یک Worker
output_buffers 2 32k;         # بافر خواندن از دیسک برای پاسخ‌های غیر-proxy
```

> **قانون سرانگشتی:** `directio` برای فایل‌های خیلی بزرگ (مثل ویدیوهایی که فقط یک‌بار خونده میشن، سناریوی MP4/HLS در بخش رفرنس) مفیده؛ برای فایل‌های کوچیک و پرتکرار (CSS/JS)، `open_file_cache` مهم‌تره چون این‌ها بارها از کش سیستم‌عامل سود می‌برن.

## Worker و اتصال

```nginx
worker_rlimit_nofile 65535;
events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}
```

ا ⚠️ `worker_rlimit_nofile` باید هم‌راستا با محدودیت واقعی سیستم‌عامل (`ulimit -n`) باشه، وگرنه بی‌اثره:

```bash
ulimit -n                                    # چک مقدار فعلی
sudo nano /etc/security/limits.conf
# nginx  soft  nofile  65535
# nginx  hard  nofile  65535
```

## تنظیمات سطح کرنل (سیستم‌عامل، نه Nginx)

```bash
sudo nano /etc/sysctl.conf
```

```ini
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.ip_local_port_range = 1024 65535
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15
```

```bash
sudo sysctl -p
```

| تنظیم | توضیح |
|---|---|
| `net.core.somaxconn` | حداکثر طول صف اتصالات در انتظار پذیرش (باید با `listen ... backlog=N;` هم‌راستا باشه) |
| `tcp_tw_reuse` | استفاده مجدد از سوکت‌های در وضعیت TIME_WAIT (برای سرورهای با ترافیک کوتاه‌مدت زیاد) |

---

## Gotchas — تله‌های رایج که باید بدونی

### ۱. ا `proxy_pass` با URI، داخل `location` که Regex است — ممنوع

```nginx
# ❌ خطای Configuration:
location ~ ^/api/(.*)$ {
    proxy_pass http://backend/v1/$1;
}

# ✅ درست: یا بدون URI (کل مسیر اصلی حفظ میشه)
location ~ ^/api/(.*)$ {
    proxy_pass http://backend;
}

# ✅ یا با rewrite قبلش، بعد proxy_pass بدون URI
location ~ ^/api/(.*)$ {
    rewrite ^/api/(.*)$ /v1/$1 break;
    proxy_pass http://backend;
}
```
وقتی `location` با `~` یا `~*` (Regex) تعریف شده، Nginx نمی‌تونه به‌طور خودکار بفهمه چه بخشی از URI باید در proxy_pass جایگزین بشه؛ برای همین اضافه کردن بخش مسیر به‌صورت مستقیم در این حالت، خطای صریح configuration میده.

### ۲. ا `add_header` ارث‌بری نمی‌شه اگه override بشه

```nginx
server {
    add_header X-Frame-Options "SAMEORIGIN";

    location /api/ {
        add_header X-Custom "value";
        # ⚠️ X-Frame-Options اینجا دیگه اعمال نمیشه!
        # باید هر دو رو اینجا دوباره بنویسی:
        add_header X-Frame-Options "SAMEORIGIN";
        add_header X-Custom "value";
    }
}
```
قانون Nginx: اگه یه `location` حتی یک `add_header` جدید تعریف کنه، **کل** لیست Header های سطح بالاتر نادیده گرفته میشه — باید همه رو دوباره در همون `location` بنویسی. همین قانون برای `proxy_set_header` هم صادقه.

### ۳. تفاوت `root` و `alias` (رایج‌ترین اشتباه مبتدی)

```nginx
# با root: مسیر location به آخر اضافه میشه
location /static/ {
    root /var/www/app/static/;   # فایل واقعی: /var/www/app/static/static/... ❌ (تکراری!)
}

# با alias: بخش location جایگزین میشه
location /static/ {
    alias /var/www/app/static/;  # فایل واقعی: /var/www/app/static/... ✅
}
```

### ۴. ترتیب `listen` با `default_server`

اگه چند `server` روی یه پورت مشترک هستن ولی هیچ‌کدوم `default_server` نداره، **اولین** بلوکی که Nginx در فایل‌های include شده پیدا کنه (نه لزوماً چیزی که انتظار داری)، پیش‌فرض میشه. همیشه صریح `default_server` رو مشخص کن اگه رفتار پیش‌فرض برات مهمه.

### ۵. ا `if` داخل `location` با چند شرط — رفتار غیرقابل پیش‌بینی

```nginx
# ⚠️ ممکنه رفتار غیرمنتظره داشته باشه:
location / {
    if ($arg_a) { set $x 1; }
    if ($arg_b) { set $x "${x}2"; }
}
```
به‌جای این، از `map` استفاده کن (چیت‌شیت ۶).

### ۶. کش شدن DNS در `proxy_pass` با آدرس مستقیم

```nginx
# ⚠️ فقط یک‌بار موقع startup/reload، دامنه Resolve میشه:
location / {
    proxy_pass http://backend.internal.example.com;
}

# ✅ برای Resolve پویا (مثلاً در Docker/Kubernetes):
resolver 127.0.0.11 valid=10s;
set $backend "backend.internal.example.com";
location / {
    proxy_pass http://$backend;   # استفاده از متغیر، Nginx رو مجبور به Resolve در هر درخواست می‌کنه
}
```

### ۷. ا `client_max_body_size` باید هم در Nginx هم در بکند تنظیم بشه

تنظیم این مقدار در Nginx فقط جلوی رد شدن درخواست از سمت Nginx رو می‌گیره؛ اگه فریمورک بکند (مثل Django `DATA_UPLOAD_MAX_MEMORY_SIZE`) محدودیت کمتری داشته باشه، همچنان رد میشه.

---

**فایل قبلی:** [۰۷ - Stream، Mail، NJS، کدهای وضعیت](./07-stream-mail-njs-status-codes.md)
**فایل بعدی:** [۰۹ - دستورالعمل‌های آماده (Quick Recipes)](./09-recipes-quick-solutions.md)
