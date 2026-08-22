# سناریو پیشرفته ۱: Load Balancing برای TCP/UDP (ماژول Stream)

## هدف این سناریو

تا الان هرچی Load Balancing انجام دادیم (سناریوی ۴)، مخصوص ترافیک **HTTP** بود. اما بعضی سرویس‌ها اصلاً HTTP نیستن — مثلاً یه دیتابیس (MySQL, PostgreSQL, Redis)، یه سرور بازی، یا یه سرویس ایمیل. Nginx می‌تونه برای این نوع ترافیک هم Load Balancer باشه، با استفاده از یه ماژول جدا به اسم **`stream`**.

## تفاوت کلیدی با `http` block

بلوک `http` که تا الان کار کردیم، پروتکل HTTP رو **می‌فهمه** — یعنی می‌تونه به Header، مسیر (`location`)، Method و... نگاه کنه و بر اساسش تصمیم بگیره. اما بلوک **`stream`** در سطح پایین‌تری کار می‌کنه (در لایه TCP/UDP، نه HTTP) — یعنی فقط بسته‌های خام داده رو بین کلاینت و بکند رد و بدل می‌کنه، بدون اینکه بفهمه محتوای اون داده چیه (چون لازم نیست بفهمه).

---

## قدم ۱: کجا این بلوک رو تعریف کنیم؟

بر خلاف `http` که همیشه از قبل توی `nginx.conf` باز شده، ممکنه لازم باشه بلوک `stream` رو خودت اضافه کنی. مستقیم توی `nginx.conf`، **بیرون از** بلوک `http` (هم‌سطحش) اضافه‌ش می‌کنیم:

```bash
sudo nano /etc/nginx/nginx.conf
```

 این بیرون از بلوک http قرار می‌گیره، هم‌سطحش
```nginx
stream {
    include /etc/nginx/streams-enabled/*;
}

http {
    # ... تنظیمات موجود http
}
```

مشابه الگوی `sites-available`/`sites-enabled` که برای HTTP داشتیم، بیایید همون الگو رو برای Stream هم بسازیم:

```bash
sudo mkdir -p /etc/nginx/streams-available /etc/nginx/streams-enabled
```

---

## قدم ۲: مثال عملی — Load Balancing برای یک دیتابیس PostgreSQL

فرض کن سه تا سرور PostgreSQL داری (مثلاً یه Primary و دو تا Replica برای خوندن) و می‌خوای ترافیک خواندن رو بینشون پخش کنی. (این فقط یه مثال ؛ در عمل، Load Balancing دیتابیس معمولاً پیچیدگی‌های بیشتری داره،  Nginx Stream، )

```bash
sudo nano /etc/nginx/streams-available/postgres-lb
```

```nginx
upstream postgres_backend {
    server 10.0.0.11:5432;
    server 10.0.0.12:5432;
    server 10.0.0.13:5432;
}

server {
    listen 5432;
    proxy_pass postgres_backend;
    proxy_timeout 3s;
    proxy_connect_timeout 3s;
}
```

می‌بینی که خیلی شبیه چیزیه که برای HTTP Load Balancing دیدیم (سناریوی ۴)! بلوک `upstream` رو داریم، و `proxy_pass` رو داریم. تفاوت اصلی اینه که این بار **بیرون از `http`، داخل `stream`** تعریف شده، و به‌جای `location`، مستقیم توی `server` نوشتیم (چون مفهوم "مسیر" اصلاً در سطح TCP معنی نداره).

فعال‌سازی:

```bash
sudo ln -s /etc/nginx/streams-available/postgres-lb /etc/nginx/streams-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

حالا کلاینت‌ها به‌جای وصل شدن مستقیم به یکی از سه دیتابیس، به `nginx_server_ip:5432` وصل میشن، و Nginx خودش تصمیم می‌گیره کدوم دیتابیس واقعی رو ازش بخوان.

---

## قدم ۳: مثال UDP — Load Balancing برای یک سرویس DNS

برای UDP، فقط باید صریحاً بگیم که این پورت با پروتکل UDP کار می‌کنه (چون به‌طور پیش‌فرض، `listen` فرض می‌کنه TCP):

```nginx
upstream dns_backend {
    server 10.0.0.21:53;
    server 10.0.0.22:53;
}

server {
    listen 53 udp;
    proxy_pass dns_backend;
    proxy_timeout 1s;
}
```

فرق کلیدی اینجا فقط `listen 53 udp;` هست — کلمه `udp` صریحاً اضافه شده.

---

## قدم ۴: Health Check برای Stream (مشابه HTTP)

مثل سناریوی ۴ (HTTP Load Balancing)، اینجا هم می‌تونیم `max_fails` و `fail_timeout` استفاده کنیم:

```nginx
upstream postgres_backend {
    server 10.0.0.11:5432 max_fails=3 fail_timeout=10s;
    server 10.0.0.12:5432 max_fails=3 fail_timeout=10s;
    server 10.0.0.13:5432 max_fails=3 fail_timeout=10s;
}
```

---

## قدم ۵: لاگ کردن ترافیک Stream

مشابه `access_log` توی `http`، می‌تونیم برای `stream` هم لاگ تعریف کنیم:

```nginx
log_format stream_log '$remote_addr [$time_local] '
                       '$protocol $status $bytes_sent $bytes_received '
                       '$session_time "$upstream_addr"';

stream {
    access_log /var/log/nginx/stream-access.log stream_log;
    include /etc/nginx/streams-enabled/*;
}
```

متغیرهای جدید اینجا (که در `http` وجود نداشتن، مخصوص `stream` هستن):
- ا **`protocol$`**: ا TCP یا UDP.
- ا **`bytes_sent$` / `$bytes_received`**: حجم داده رد و بدل شده.
- ا **`session_time$`**: کل مدت زمانی که این اتصال باز بوده.
- ا **`upstream_addr$`**: کدوم سرور بکند این اتصال رو گرفته.

---

## قدم ۶: چه زمانی از Stream استفاده کنیم، چه زمانی از HTTP؟

| سناریو | ماژول مناسب |
|---|---|
| سایت وب، API، هر چیزی که پروتکلش HTTP/HTTPS هست | `http` |
| دیتابیس (MySQL, PostgreSQL, Redis, MongoDB) | `stream` (TCP) |
| DNS Server | `stream` (UDP) |
| سرور بازی، سرور ایمیل (SMTP/IMAP) با پروتکل سفارشی | `stream` |
| WebSocket | `http` (چون WebSocket روی HTTP شروع میشه؛ در بخش بکند این رو کامل می‌بینیم) |

---

## خلاصه این سناریو

- ماژول `stream` برای Load Balancing ترافیک **غیر-HTTP** (TCP/UDP خام) استفاده میشه.
- ساختارش شبیه `http` هست (`upstream` + `server` + `proxy_pass`)، ولی بیرون از بلوک `http` تعریف میشه.
- برای UDP، باید صریحاً `listen PORT udp;` بنویسی.
- ا `max_fails`/`fail_timeout` و لاگ‌گیری، مشابه HTTP Load Balancing قابل استفاده‌ست.
- این ابزار برای Load Balancing دیتابیس، DNS، یا هر سرویس دیگه‌ای که HTTP نیست، به کار میره.


![se](./assets/1.png)

---

**سناریو قبلی:** [بازگشت به سناریوهای پایه](../scenarios-devops-basic/12-advanced-logging.md)
**سناریو بعدی:** [۰۲ - GeoIP و محدودیت دسترسی بر اساس کشور](./02-geoip.md)
