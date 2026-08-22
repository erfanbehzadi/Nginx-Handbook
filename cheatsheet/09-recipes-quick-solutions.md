# چیت‌شیت ۹: دستورالعمل‌های آماده (Quick Recipes)

الگوهای کامل و کپی‌پیست‌شدنی برای نیازهای فوق‌رایج. هرکدوم مستقل و قابل استفاده مستقیمه.

## مسدود کردن ربات‌های بد بر اساس User-Agent

```nginx
map $http_user_agent $is_bad_bot {
    default 0;
    ~*AhrefsBot 1;
    ~*SemrushBot 1;
    ~*MJ12bot 1;
    ~*(curl|wget|python-requests)$ 1;
}

server {
    if ($is_bad_bot) {
        return 403;
    }
}
```

## حالت Maintenance Mode (نمایش صفحه تعمیرات به همه، به‌جز IP خودت)

```nginx
geo $maintenance_bypass {
    default 0;
    203.0.113.5 1;    # IP خودت
}

server {
    error_page 503 /maintenance.html;

    location / {
        if ($maintenance_bypass = 0) {
            return 503;
        }
        proxy_pass http://backend;
    }

    location = /maintenance.html {
        root /var/www/maintenance;
        internal;
    }
}
```

## جلوگیری از Hotlinking تصاویر

```nginx
location ~* \.(jpg|jpeg|png|gif|webp)$ {
    valid_referers none blocked mysite.com *.mysite.com;
    if ($invalid_referer) {
        return 403;
    }
}
```

## Single Page Application (React/Vue/Angular) — Fallback به index.html

```nginx
location / {
    root /var/www/spa/dist;
    try_files $uri $uri/ /index.html;
}

location /assets/ {
    root /var/www/spa/dist;
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

## ریدایرکت همه HTTP به HTTPS (کوتاه‌ترین حالت ممکن)

```nginx
server {
    listen 80 default_server;
    server_name _;
    return 301 https://$host$request_uri;
}
```

## CORS Preflight در یک بلوک (نسخه فشرده)

```nginx
location /api/ {
    add_header Access-Control-Allow-Origin "https://app.example.com" always;
    if ($request_method = OPTIONS) {
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Authorization, Content-Type" always;
        return 204;
    }
    proxy_pass http://backend;
}
```

## محدود کردن دسترسی به پنل ادمین فقط از IP داخلی

```nginx
location /admin {
    allow 10.0.0.0/8;
    allow 192.168.0.0/16;
    deny all;
    proxy_pass http://backend;
}
```

## غیرفعال کردن دسترسی به فایل‌های Backup/Config افشا‌شده

```nginx
location ~* \.(bak|backup|old|orig|save|swp|env|git|config)$ {
    deny all;
    return 404;
}
```

## هدایت یک زیرمسیر به یک سرویس دیگه (Micro-Frontend / Path-based Routing)

```nginx
location /blog/ {
    proxy_pass http://blog_backend/;
}
location /shop/ {
    proxy_pass http://shop_backend/;
}
location / {
    proxy_pass http://main_backend;
}
```

## ست کردن Cache-Control متفاوت برای HTML در مقابل Asset ها

```nginx
location ~* \.html$ {
    add_header Cache-Control "no-cache";
}
location ~* \.(css|js|jpg|png|woff2)$ {
    add_header Cache-Control "public, max-age=31536000, immutable";
}
```

## ریدایرکت دامنه قدیمی به جدید (با حفظ کامل مسیر)

```nginx
server {
    listen 80;
    listen 443 ssl;
    server_name old-domain.com www.old-domain.com;
    ssl_certificate /etc/letsencrypt/live/old-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/old-domain.com/privkey.pem;
    return 301 https://new-domain.com$request_uri;
}
```

## غیرفعال کردن Cache مرورگر برای API (همیشه تازه)

```nginx
location /api/ {
    add_header Cache-Control "no-store, no-cache, must-revalidate";
    add_header Pragma "no-cache";
    proxy_pass http://backend;
}
```

## استخراج زیردامنه به‌عنوان متغیر (برای Multi-tenant SaaS)

```nginx
server_name ~^(?<tenant>[^.]+)\.myapp\.com$;

location / {
    proxy_pass http://backend;
    proxy_set_header X-Tenant $tenant;
}
```

## محدود کردن آپلود فقط برای یک مسیر خاص (بقیه سایت همچنان محدود بمونه)

```nginx
server {
    client_max_body_size 1m;   # پیش‌فرض کل سایت

    location /upload/ {
        client_max_body_size 50m;
        proxy_pass http://backend;
    }
}
```

## بستن اتصال فوری برای درخواست‌های بدون Host معتبر (ضد اسکن خودکار)

```nginx
server {
    listen 80 default_server;
    server_name _;
    return 444;
}
```

---

**فایل قبلی:** [۰۸ - Performance و Gotchas](./08-performance-gotchas.md)
**فایل بعدی:** [۱۰ - رفرنس Regex و تبدیل Apache به Nginx](./10-regex-apache-migration.md)
