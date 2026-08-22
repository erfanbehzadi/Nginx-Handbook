# رفرنس ماژول ۴: `ngx_http_upstream_module` — قابلیت‌های پیشرفته

بلوک `upstream` رو در سناریوی ۴ بخش پایه یاد گرفتیم (`server`, `weight`, `max_fails`, `fail_timeout`). این فایل، Directiveهای پیشرفته‌تر همین ماژول رو معرفی می‌کنه که در مستندات رسمی هست ولی در سناریوهای اصلی بهشون نپرداختیم.

---

## `keepalive` — نگه‌داشتن اتصالات باز به بکند

**مشکلی که حل می‌کنه:** به‌طور پیش‌فرض، برای هر درخواست از Nginx به بکند، یه اتصال TCP **جدید** باز میشه و بعد از پاسخ، بسته میشه. باز و بسته کردن مکرر اتصال، یه سربار (Overhead) واقعیه — مخصوصاً زیر بار سنگین.

ا `keepalive` به Nginx می‌گه یه تعداد مشخص اتصال به هر سرور بکند رو **باز نگه دار** و برای درخواست‌های بعدی دوباره استفاده کن، به‌جای باز کردن اتصال جدید هر بار.

```nginx
upstream backend {
    server 127.0.0.1:8000;
    server 127.0.0.1:8001;

    keepalive 32;
}

server {
    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

نکات مهم:
- ا **`keepalive 32;`**: حداکثر ۳۲ اتصال بیکار (Idle) به هر Worker Process، برای هر سرور بکند، نگه داشته بشه.
- ا **`proxy_http_version 1.1;`**: Keepalive بین Nginx و بکند فقط با HTTP/1.1 کار می‌کنه (یادته این Directive رو در سناریوی WebSocket هم دیدیم؟ همون دلیل فنی).
- ا **`proxy_set_header Connection "";`**: باید صریحاً Header پیش‌فرض `Connection: close` که Nginx معمولاً به بکند می‌فرسته رو خالی کنیم، وگرنه بکند فکر می‌کنه باید اتصال رو ببنده و کل مزیت Keepalive از بین می‌ره.

> این تنظیم، خصوصاً برای بکندهایی که با Gunicorn یا Go اجرا میشن و ترافیک بالایی دارن، می‌تونه تفاوت کارایی محسوسی ایجاد کنه.

---

## `zone` — به‌اشتراک‌گذاری وضعیت Upstream بین Worker Process ها

**مشکلی که حل می‌کنه:** یادته از فصل ۸ که Nginx چند تا Worker Process مجزا داره؟ به‌طور پیش‌فرض، هر Worker، اطلاعات وضعیت upstream (مثل اینکه کدوم سرور بکند الان "سالم" یا "خراب" علامت خورده، طبق `max_fails`) رو **جدا و مستقل از بقیه Workerها** نگه می‌داره.

با `zone`، یه بخش حافظه **مشترک** بین همه Workerها تعریف می‌کنی، که باعث میشه اطلاعات سلامت سرورهای upstream، بین همه Workerها همگام و یکسان باشه.

```nginx
upstream backend {
    zone backend_zone 64k;

    server 127.0.0.1:8000;
    server 127.0.0.1:8001;
}
```

- ا **`zone backend_zone 64k;`**: یه فضای حافظه مشترک به اسم `backend_zone`، با حجم ۶۴ کیلوبایت (که برای چند ده سرور upstream کافیه).

> در نسخه رایگان Nginx، این Directive بیشتر برای همگام‌سازی وضعیت Passive Health Check بین Workerها کاربرد داره. قابلیت‌های پیشرفته‌تر مرتبط با `zone` (مثل Dynamic Reconfiguration بدون reload، یا Zone Sync بین چند سرور Nginx مختلف) در NGINX Plus هستن.

---

## `least_time` — روش Load Balancing بر اساس سریع‌ترین پاسخ

در سناریوی ۴ بخش پایه، `round_robin` (پیش‌فرض)، `least_conn`، و `ip_hash` رو دیدیم. یه روش دیگه هم هست:

```nginx
upstream backend {
    least_time header;
    server 127.0.0.1:8000;
    server 127.0.0.1:8001;
}
```

- ا **`least_time header;`**: درخواست جدید رو به سروری بفرست که **کمترین میانگین زمان** برای دریافت اولین بایت از Header پاسخش رو داشته (یعنی سریع‌ترین سرور، نه لزوماً کم‌مشغول‌ترین).
- گزینه جایگزین: `least_time last_byte;` که کل زمان دریافت **کامل** پاسخ رو در نظر می‌گیره، نه فقط شروع Header.

> **نکته:** `least_time` فقط در **NGINX Plus** در دسترسه، نه نسخه رایگان. برای نسخه رایگان، `least_conn` نزدیک‌ترین جایگزینه.

---

## `resolver` و DNS پویا برای Upstream

**مشکلی که حل می‌کنه:** به‌طور پیش‌فرض، وقتی توی `upstream`، یه آدرس `server` رو با اسم دامنه (نه IP مستقیم) می‌نویسی، Nginx فقط **یه بار**، موقع Startup (یا Reload)، اون دامنه رو Resolve می‌کنه. اگه IP پشت اون دامنه بعداً عوض بشه (مثلاً در محیط‌های Cloud/Kubernetes که IP‌ها پویا هستن)، Nginx متوجه نمیشه، مگه اینکه دستی `reload` بزنی.

```nginx
resolver 8.8.8.8 valid=30s;

upstream backend {
    zone backend_zone 64k;
    server backend.internal.example.com resolve;
}
```

- ا **`resolver 8.8.8.8 valid=30s;`**: از این DNS Server استفاده کن، و نتیجه رو حداکثر ۳۰ ثانیه کش کن.
- ا **`resolve`**: به Nginx می‌گه این آدرس رو **پویا** (Dynamic) نگه دار — یعنی هر ۳۰ ثانیه دوباره چک کن ببین IP عوض شده یا نه، بدون نیاز به Reload دستی.

> این ترکیب (`resolver` + `resolve`) خصوصاً برای محیط‌های Docker/Kubernetes که IP سرویس‌ها ممکنه با هر دیپلوی مجدد عوض بشه، خیلی کاربردیه — چون یادته در سناریوی Docker (بخش پیشرفته ۹) اسم سرویس رو استفاده کردیم؛ این Directive دقیقاً همون مکانیزم داخلی رو قابل کنترل‌تر می‌کنه.

---

## `backup` — سرور پشتیبان (فقط وقتی همه بقیه از کار افتادن)

```nginx
upstream backend {
    server 127.0.0.1:8000;
    server 127.0.0.1:8001;
    server 192.168.1.50:8000 backup;
}
```

سروری که با `backup` علامت‌گذاری شده، **فقط** وقتی همه سرورهای دیگه (غیر-backup) در دسترس نباشن، وارد چرخه Load Balancing میشه. کاربرد رایج: یه سرور جداگانه (شاید حتی روی زیرساخت دیگه‌ای) که فقط برای شرایط اضطراری آماده نگه داشته میشه.

---

## خلاصه این فایل

| Directive | کاربرد |
|---|---|
| `keepalive N;` | نگه‌داشتن اتصالات باز به بکند برای کارایی بهتر (نیاز به `proxy_http_version 1.1;` و خالی کردن `Connection`) |
| `zone name size;` | اشتراک‌گذاری وضعیت سلامت upstream بین Worker Process ها |
| `least_time` | Load Balancing بر اساس سریع‌ترین سرور (فقط NGINX Plus) |
| `resolver` + `resolve` | Resolve پویای DNS برای upstream ها، بدون نیاز به Reload دستی |
| `backup` | سرور پشتیبان که فقط در شرایط اضطراری فعال میشه |

---

**فایل قبلی:** [۰۳ - map و split_clients](./03-map-split-clients.md)
**فایل بعدی:** [۰۵ - ماژول Mail Proxy (SMTP/IMAP/POP3)](./05-mail-proxy-module.md)
