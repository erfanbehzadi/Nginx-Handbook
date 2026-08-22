# چیت‌شیت ۴: SSL/TLS و امنیت (Hardening)

## `ngx_http_ssl_module` — Directiveهای پایه

| Directive | پیش‌فرض | توضیح |
|---|---|---|
| `ssl_certificate path;` | — | فایل گواهی (fullchain) |
| `ssl_certificate_key path;` | — | فایل کلید خصوصی |
| `ssl_protocols TLSv1.2 TLSv1.3;` | TLSv1 TLSv1.1 TLSv1.2 TLSv1.3 | ⚠️ نسخه‌های مجاز؛ همیشه فقط 1.2/1.3 رو بذار |
| `ssl_ciphers 'list';` | — | لیست الگوریتم‌های رمزنگاری مجاز |
| `ssl_prefer_server_ciphers on\|off;` | off | اولویت انتخاب Cipher با سرور، نه کلاینت |
| `ssl_session_cache shared:SSL:10m;` | none | کش Session برای اتصال مجدد سریع‌تر |
| `ssl_session_timeout time;` | 5m | مدت اعتبار Session کش‌شده |
| `ssl_session_tickets on\|off;` | on | ⚠️ برای Forward Secrecy کامل، `off` توصیه میشه |
| `ssl_dhparam path;` | — | پارامتر Diffie-Hellman برای Cipherهای DHE |

### کانفیگ سخت‌سازی‌شده پیشنهادی (Mozilla Intermediate)

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
ssl_prefer_server_ciphers off;
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 1d;
ssl_session_tickets off;
```

## OCSP Stapling

```nginx
ssl_stapling on;
ssl_stapling_verify on;
ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;
resolver 8.8.8.8 8.8.4.4 valid=300s;
resolver_timeout 5s;
```
به مرورگر اجازه می‌ده وضعیت ابطال گواهی (Revocation) رو بدون درخواست جداگانه به CA، از خود پاسخ Nginx بگیره — سریع‌تر و خصوصی‌تر.

## HSTS و Security Headers کامل

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy "default-src 'self'" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

## تست کیفیت SSL

```bash
# آنلاین:
# https://www.ssllabs.com/ssltest/

# محلی با testssl.sh:
git clone https://github.com/drwetter/testssl.sh.git
./testssl.sh/testssl.sh https://example.com
```

---

## Hardening عمومی — چک‌لیست

| Directive | توضیح |
|---|---|
| `server_tokens off;` | ⚠️ مخفی کردن نسخه Nginx از Header و صفحه خطا |
| `client_max_body_size 1m;` | محدود کردن حجم درخواست (پیش‌فرض کافی برای اکثر فرم‌ها) |
| `client_body_timeout 10s;` | ⚠️ جلوگیری از حملات Slowloris (ارسال بدنه خیلی کند) |
| `client_header_timeout 10s;` | مشابه بالا برای Header |
| `send_timeout 10s;` | مهلت ارسال پاسخ به کلاینت کند |
| `large_client_header_buffers 2 1k;` | جلوگیری از Header بیش از حد بزرگ |

### محدود کردن HTTP Methods

```nginx
location / {
    limit_except GET POST {
        deny all;
    }
}
```

### بستن فایل‌های حساس

```nginx
location ~ /\. {
    deny all;
}
location ~* \.(git|env|log|bak)$ {
    deny all;
}
```

### صفحات خطای سفارشی (به‌جای پیش‌فرض Nginx)

```nginx
error_page 404 /404.html;
error_page 500 502 503 504 /50x.html;
location = /404.html { internal; root /var/www/errors; }
location = /50x.html { internal; root /var/www/errors; }
```

---

## Rate Limiting و Connection Limiting — کامل

```nginx
# تعریف zone (سطح http)
limit_req_zone $binary_remote_addr zone=req_limit:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

# استفاده (سطح location)
limit_req zone=req_limit burst=20 nodelay;
limit_req_status 429;
limit_conn conn_limit 10;
limit_conn_status 429;
limit_rate 500k;           # محدودیت پهنای باند (بایت/ثانیه)
limit_rate_after 10m;      # این محدودیت فقط بعد از N بایت اول اعمال بشه
```

| پارامتر `limit_req` | توضیح |
|---|---|
| `burst=N` | تعداد درخواست اضافه مجاز در صف |
| `nodelay` | پردازش فوری صف (بدون تاخیر مصنوعی) |
| `delay=N` | (جایگزین nodelay) فقط N تای اول فوری، بقیه با تاخیر |

---

## Access Control و Authentication

```nginx
# IP-based
allow 192.168.1.0/24;
allow 10.0.0.1;
deny all;

# Basic Auth
auth_basic "Restricted";
auth_basic_user_file /etc/nginx/.htpasswd;

# Auth Subrequest (تفویض به سرویس خارجی)
auth_request /internal-auth-check;
auth_request_set $user_id $upstream_http_x_user_id;

# Secure/Expiring Link
secure_link $arg_md5,$arg_expires;
secure_link_md5 "$secure_link_expires$uri secret_key";
```

### ساخت فایل htpasswd

```bash
sudo apt install apache2-utils -y
sudo htpasswd -c /etc/nginx/.htpasswd username    # -c فقط برای اولین کاربر
```

---

**فایل قبلی:** [۰۳ - Proxy و Load Balancing](./03-proxy-upstream-loadbalancing.md)
**فایل بعدی:** [۰۵ - Caching، Compression، Headers، Rewrite](./05-caching-compression-headers-rewrite.md)
