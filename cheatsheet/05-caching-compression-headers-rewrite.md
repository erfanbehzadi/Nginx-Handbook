# چیت‌شیت ۵: Caching، Compression، Headers، Rewrite و ماژول‌های محتوا

## `ngx_http_proxy_module` — Caching کامل

```nginx
# block  http
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=my_cache:10m
                  max_size=1g inactive=60m use_temp_path=off;

# block location
proxy_cache my_cache;
proxy_cache_valid 200 10m;
proxy_cache_valid 404 1m;
proxy_cache_valid any 5m;
proxy_cache_key "$scheme$request_method$host$request_uri";
proxy_cache_bypass $cookie_nocache $arg_nocache;
proxy_no_cache $cookie_nocache;
proxy_cache_use_stale error timeout updating http_500 http_502;
proxy_cache_lock on;
add_header X-Cache-Status $upstream_cache_status;
```

| Directive | توضیح |
|---|---|
| `proxy_cache_valid [codes] time;` | مدت کش برای کد وضعیت مشخص |
| `proxy_cache_key` | کلید یکتای کش (پیش‌فرض شامل scheme+method+host+uri) |
| `proxy_cache_bypass` | اگه مقدار غیر-خالی بود، از کش رد شو |
| `proxy_no_cache` | اگه مقدار غیر-خالی بود، این پاسخ رو کش نکن |
| `proxy_cache_use_stale` | در صورت خطای بکند، پاسخ کش قدیمی (Stale) رو تحویل بده |
| `proxy_cache_lock on;` | فقط یک درخواست همزمان، بکند رو برای پر کردن کش صدا بزنه |

مقادیر `$upstream_cache_status`: `MISS`, `HIT`, `EXPIRED`, `STALE`, `UPDATING`, `BYPASS`

### پاک کردن دستی کش

```bash
sudo rm -rf /var/cache/nginx/*
sudo systemctl reload nginx
```

---

## `ngx_http_gzip_module` — کامل

```nginx
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 6;
gzip_min_length 256;
gzip_disable "msie6";
gzip_types text/plain text/css application/json application/javascript
           text/xml application/xml image/svg+xml;
```

| Directive | پیش‌فرض | توضیح |
|---|---|---|
| `gzip_comp_level 1-9;` | 1 | سطح فشرده‌سازی (6 تعادل خوب) |
| `gzip_proxied` | off | فشرده‌سازی پاسخ‌های proxy‌شده |
| `gzip_static on;` | off | سرو فایل `.gz` از پیش‌ساخته، به‌جای فشرده‌سازی زنده |

### Brotli (جایگزین/تکمیل Gzip، نیاز به ماژول شخص‌ثالث)

```nginx
brotli on;
brotli_comp_level 6;
brotli_types text/plain text/css application/json application/javascript;
```

---

## Headers و Expires

```nginx
add_header Header-Name "value" [always];
expires 30d;                          # هم‌زمان Expires و Cache-Control: max-age تنظیم می‌کنه
expires -1;                           # عدم کش (گذشته)
expires epoch;                        # تاریخ ۱۹۷۰ (همیشه منقضی)

location ~* \.(jpg|css|js)$ {
    expires 30d;
    add_header Cache-Control "public, immutable";
}
```

ا ⚠️ `add_header` **به ارث نمی‌رسه** اگه در یه location داخلی دوباره `add_header` استفاده بشه — کل لیست باید در همون سطح تکرار بشه.

---

## `ngx_http_rewrite_module`

```nginx
rewrite regex replacement [flag];
```

| Flag | رفتار |
|---|---|
| (خالی) یا `break` | تغییر داخلی، بدون اطلاع مرورگر؛ همون location ادامه پیدا می‌کنه |
| `last` | تغییر داخلی؛ از اول همه location ها دوباره بررسی میشن |
| `redirect` | ریدایرکت موقت ۳۰۲ به مرورگر |
| `permanent` | ریدایرکت دائمی ۳۰۱ به مرورگر |

```nginx
rewrite ^/product/(\d+)$ /product.php?id=$1 last;
rewrite ^/old-blog/(.*)$ /blog/$1 permanent;
rewrite_log on;    # لاگ دیباگ فرآیند rewrite (نیاز به کامپایل با debug)
```

### `if` — فقط این دو حالت امن است

```nginx
if ($request_method = OPTIONS) { return 204; }
if (!-f $request_filename) { rewrite ^ /index.php last; }
```

عملگرهای تست فایل: `-f` (فایل هست)، `!-f` (نیست)، `-d` (پوشه هست)، `-e` (وجود دارد)، `-x` (قابل اجراست)

---

## ماژول‌های تغییر محتوا (خلاصه)

```nginx
sub_filter 'old-text' 'new-text';        # جایگزینی متن در HTML
sub_filter_once off;
sub_filter_types application/json;        # اعمال روی نوع‌های دیگر (پیش‌فرض فقط text/html)

autoindex on;                             # لیست خودکار فایل‌های پوشه
autoindex_exact_size off;
autoindex_format html|xml|json|jsonp;

image_filter resize 200 200;              # تغییر سایز تصویر Live
image_filter crop 200 200;
image_filter rotate 90;
image_filter_jpeg_quality 85;

add_before_body /header.html;             # افزودن محتوا قبل/بعد از بدنه
add_after_body /footer.html;

mp4;                                      # پخش تدریجی MP4 با قابلیت Seek
mp4_buffer_size 1m;
mp4_max_buffer_size 5m;
```

---

**فایل قبلی:** [۰۴ - SSL/TLS و امنیت](./04-ssl-security-hardening.md)
**فایل بعدی:** [۰۶ - Logging، متغیرها، و map](./06-logging-variables-map.md)
