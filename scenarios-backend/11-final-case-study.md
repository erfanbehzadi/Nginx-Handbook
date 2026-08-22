# سناریو بکند ۱۱: Case Study نهایی — API Gateway واقعی برای Python و Go

## هدف این سناریو

این آخرین فایل کتابچه‌ست. دقیقاً مثل کیس‌استادی وردپرس که بخش ۳ رو جمع‌بندی کرد، اینجا می‌خوایم **همه چیزی که در بخش ۴ یاد گرفتیم** رو در یک پروژه واقعی و کامل کنار هم بذاریم: یه سیستم با دو میکروسرویس (یکی Python، یکی Go)، پشت یه Nginx واحد که نقش API Gateway رو بازی می‌کنه.


فرض سناریو: یه فروشگاه آنلاین داریم. **User Service** (پایتون) مسئول مدیریت کاربرها و احراز هویته؛ **Order Service** (Go، به‌خاطر نیاز به کارایی بالا برای پردازش هم‌زمان سفارش‌های زیاد) مسئول سفارش‌هاست.

---

## قدم ۱: ساختار پروژه

```bash
mkdir ~/shop-project && cd ~/shop-project
mkdir user-service order-service
```

فرض می‌کنیم `user-service` همون اپ Flask + Gunicorن سناریوی ۱ هست، و `order-service` همون اپ Go سناریوی ۲ — هرکدوم با `Dockerfile` مربوطه که در سناریوی ۱۰ نوشتیم.

## قدم ۲: `docker-compose.yml` کامل

```bash
nano docker-compose.yml
```

```yaml
version: "3.9"

services:
  user-service:
    build: ./user-service
    expose:
      - "8000"
    environment:
      - SECRET_KEY=${SECRET_KEY}
    restart: unless-stopped

  order-service:
    build: ./order-service
    expose:
      - "8080"
    restart: unless-stopped

  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro
    depends_on:
      - user-service
      - order-service
    restart: unless-stopped
```

این دقیقاً همون الگوی سناریوی ۱۰ هست، فقط با اسم‌های واقعی پروژه‌مون.

---

## قدم ۳: `nginx.conf` جامع — همه تکنیک‌های کتابچه کنار هم

```nginx
# --- Rate Limiting سراسری برای کل API (سناریوی ۸ بخش پایه) ---
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=20r/s;

# --- Cache Zone برای پاسخ‌های قابل کش (سناریوی ۷ بخش پایه) ---
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api_cache:10m max_size=500m inactive=30m use_temp_path=off;

# --- تعریف سرویس‌ها (سناریوی ۴ بخش پایه) ---
upstream user_service {
    server user-service:8000;
}

upstream order_service {
    server order-service:8080;
}

server {
    listen 80;
    server_name api.myshop.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.myshop.com;

    ssl_certificate /etc/letsencrypt/live/api.myshop.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.myshop.com/privkey.pem;

    # --- Security Headers (سناریوی ۱۰ بخش پایه) ---
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;

    # --- Gzip (سناریوی ۹ بخش پایه) ---
    gzip on;
    gzip_types application/json;

    # --- Rate Limiting در سطح Gateway ---
    limit_req zone=api_limit burst=40 nodelay;

    # --- CORS برای فرانت‌اند جدا (سناریوی پیشرفته ۵) ---
    if ($request_method = OPTIONS) {
        add_header Access-Control-Allow-Origin "https://myshop.com" always;
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Authorization, Content-Type" always;
        add_header Content-Length 0;
        return 204;
    }
    add_header Access-Control-Allow-Origin "https://myshop.com" always;

    # --- سرویس احراز هویت متمرکز (سناریوی پیشرفته ۸) ---
    location = /internal-auth-check {
        internal;
        proxy_pass http://user_service/auth/verify;
        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
        proxy_set_header Authorization $http_authorization;
    }

    # --- مسیرهای User Service (سناریوی بکند ۱) ---
    location /api/users/ {
        proxy_pass http://user_service/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # --- مسیرهای Order Service: نیاز به احراز هویت + کش کوتاه‌مدت ---
    location /api/orders/ {
        auth_request /internal-auth-check;
        auth_request_set $user_id $upstream_http_x_user_id;

        proxy_cache api_cache;
        proxy_cache_valid 200 30s;
        add_header X-Cache-Status $upstream_cache_status;

        proxy_pass http://order_service/;
        proxy_set_header Host $host;
        proxy_set_header X-User-Id $user_id;
        proxy_set_header X-Real-IP $remote_addr;

        # Order Service نیاز به Timeout بیشتر داره (سناریوی بکند ۵)
        proxy_read_timeout 30s;
    }

    # --- مسیر لاگین: محافظت سخت‌گیرانه‌تر (سناریوی ۸ بخش پایه) ---
    location = /api/users/login {
        limit_req zone=api_limit burst=3 nodelay;
        proxy_pass http://user_service/login;
        proxy_set_header Host $host;
    }
}
```

---

## قدم ۴: مرور اینکه چرا هر تکه اینجاست (جمع‌بندی کل مسیر یادگیری)

بیایید یه دور مروری بزنیم روی چیزهایی که این یک فایل کانفیگ، از **کل کتابچه**، در کنار هم استفاده کرده:

| تکه کد | از کدوم بخش کتابچه اومده |
|---|---|
| `upstream` + چند `server` | فصل ۶ (Context) + سناریوی ۴ بخش پایه (Load Balancing) |
| `listen 443 ssl; http2 on;` | سناریوی ۵ بخش پایه (SSL) + سناریوی پیشرفته ۳ (HTTP/2) |
| `limit_req_zone` / `limit_req` | سناریوی ۸ بخش پایه (Rate Limiting) |
| `proxy_cache_path` / `proxy_cache` | سناریوی ۷ بخش پایه (Caching) |
| `add_header Strict-Transport-Security` | سناریوی ۱۰ بخش پایه (Security Headers) |
| `gzip on;` | سناریوی ۹ بخش پایه (Gzip) |
| بلوک `if ($request_method = OPTIONS)` | سناریوی پیشرفته ۵ (CORS) + فصل ۹ (استفاده امن از `if`) |
| `auth_request` / `auth_request_set` | سناریوی پیشرفته ۸ (API Gateway) |
| `proxy_pass http://user_service/;` (با `/`) | سناریوی بکند ۱ و پیشرفته ۸ (نکته حذف پیشوند مسیر) |
| `proxy_read_timeout 30s;` روی مسیر خاص | سناریوی بکند ۵ (Timeout های هدفمند) |
| `user-service:8000` (اسم سرویس Docker) | سناریوی پیشرفته ۹ و بکند ۱۰ (Docker Compose) |

## قدم ۵: اجرا و تست نهایی

```bash
sudo nginx -t 2>/dev/null || docker compose config -q
docker compose up -d --build
```

(چون این بار Nginx خودش هم داخل Docker Compose است، تست کانفیگ رو می‌تونی از داخل Container هم انجام بدی:)

```bash
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
```

تست نهایی زنجیره کامل:

```bash

curl -X POST https://api.myshop.com/api/users/login \
  -H "Content-Type: application/json" \
  -d '{"username":"ali","password":"secret"}'

curl https://api.myshop.com/api/orders/ \
  -H "Authorization: Bearer TOKEN_HERE"
```

---

## مسیری که طی کردیم — جمع‌بندی کل کتابچه

از اولین سطر کتابچه («وقتی سایتی رو باز می‌کنی چه اتفاقی میفته؟») تا همین‌جا، این مسیر رو رفتیم:

1. **مفاهیم پایه (۱۰ فصل)**: از HTTP و پورت گرفته تا معماری Master/Worker و ماژول‌های Nginx — پایه‌ای که همه‌چیز روش ساخته شد.
2. **سناریوهای پایه دواپس (۱۲ سناریو)**: از سرو یه فایل استاتیک ساده، تا SSL، Load Balancing، Caching، Rate Limiting، و عیب‌یابی خطاهای رایج.
3. **سناریوهای پیشرفته دواپس (۱۲ سناریو)**: از TCP/UDP Load Balancing و GeoIP، تا Docker، Ansible، و یه کیس‌استادی کامل وردپرس.
4. **سناریوهای بکند Python/Go (۱۱ سناریو)**: از Gunicorn و سرور داخلی Go، تا WebSocket، gRPC، Blue-Green Deployment، و همین Case Study نهایی که همه‌چیز رو کنار هم گذاشت.

نکته پایانی مهم: Nginx یه ابزار **ترکیبی**ه — قدرت واقعیش نه در یاد گرفتن یه Directive به‌تنهایی، بلکه در دونستن **کدوم ترکیب از تکنیک‌ها، برای کدوم مسئله واقعی** مناسبه. همون‌طور که در این Case Study دیدیم، یه کانفیگ واقعی و حرفه‌ای، تقریباً همیشه ترکیبی از ده‌ها Directive مختلفه که هرکدوم یه مسئولیت مشخص دارن.

---

**سناریو قبلی:** [۱۰ - Docker Compose برای Python/Go](./10-docker-compose-python-go.md)
**بازگشت به ابتدای کتابچه:** [فصل ۱ - وب سرور و HTTP](../01-web-server-http.md)
