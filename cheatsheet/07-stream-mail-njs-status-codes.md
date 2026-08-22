# چیت‌شیت ۷: Stream، Mail، NJS، HTTP/2/3، و کدهای وضعیت HTTP

## `ngx_stream_module` — TCP/UDP Load Balancing

```nginx
stream {
    upstream backend {
        server 10.0.0.11:5432;
        server 10.0.0.12:5432;
    }

    server {
        listen 5432;
        proxy_pass backend;
        proxy_timeout 3s;
        proxy_connect_timeout 3s;
    }

    server {
        listen 53 udp;
        proxy_pass dns_backend;
    }
}
```

| Directive مخصوص stream | توضیح |
|---|---|
| `proxy_timeout` | مهلت بی‌فعالیتی کل اتصال proxy‌شده |
| `proxy_protocol on;` | افزودن Header اطلاعات IP واقعی برای لایه بعد |
| `ssl_preread on;` | خواندن SNI بدون رمزگشایی کامل (برای Routing) |
| `preread_buffer_size` | حجم بافر برای ssl_preread |

---

## `mail` Module — Proxy برای SMTP/IMAP/POP3

```nginx
mail {
    server_name mail.example.com;
    auth_http localhost:9000/auth-mail;

    server {
        listen 143;
        protocol imap;
    }
    server {
        listen 993 ssl;
        protocol imap;
        ssl_certificate /path/fullchain.pem;
        ssl_certificate_key /path/privkey.pem;
    }
    server {
        listen 25;
        protocol smtp;
        smtp_auth login plain;
    }
}
```

ا Header های بین Nginx و سرور `auth_http`: `Auth-User`, `Auth-Pass` (ورودی) → `Auth-Status`, `Auth-Server`, `Auth-Port`, `Auth-Wait` (خروجی)

---

## NJS — سینتکس سریع

```nginx
load_module modules/ngx_http_js_module.so;
js_path "/etc/nginx/njs/";
js_import utils from utils.js;

location /x {
    js_content utils.handler;
}
```

```javascript
function handler(r) {
    r.headersOut['X-Custom'] = 'value';
    r.return(200, r.headersIn.Host);
}
export default { handler };
```

| API پرکاربرد NJS | توضیح |
|---|---|
| `r.headersIn` / `r.headersOut` | Header ورودی/خروجی |
| `r.variables.name` | دسترسی به متغیرهای Nginx |
| `r.return(code, body)` | ارسال پاسخ |
| `r.internalRedirect(uri)` | ریدایرکت داخلی |
| `r.subrequest(uri, callback)` | درخواست داخلی موازی |
| `ngx.fetch(url)` | درخواست HTTP خارجی (async) |

---

## HTTP/2 و HTTP/3

```nginx
server {
    listen 443 ssl;
    http2 on;                                    # نسخه‌های جدید Nginx (1.25.1+)
    # listen 443 ssl http2;                       # سینتکس نسخه‌های قدیمی‌تر

    listen 443 quic reuseport;                    # HTTP/3 (نیاز به کامپایل با v3_module)
    http3 on;
    add_header Alt-Svc 'h3=":443"; ma=86400';
}
```

---

## رفرنس کامل کدهای وضعیت HTTP

### 2xx — موفقیت

| کد | معنی |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content (پاسخ موفق بدون بدنه؛ رایج برای Preflight CORS) |
| 206 | Partial Content (پاسخ به Range Request، مثل Seek ویدیو) |

### 3xx — ریدایرکت

| کد | معنی |
|---|---|
| 301 | Moved Permanently (ریدایرکت دائمی، SEO-friendly) |
| 302 | Found (ریدایرکت موقت) |
| 304 | Not Modified (کش مرورگر هنوز معتبره) |
| 307 | Temporary Redirect (مثل 302 ولی متد HTTP حفظ میشه) |
| 308 | Permanent Redirect (مثل 301 ولی متد حفظ میشه) |

### 4xx — خطای کلاینت

| کد | معنی | علت رایج در Nginx |
|---|---|---|
| 400 | Bad Request | درخواست فرمت نامعتبر |
| 401 | Unauthorized | نیاز به احراز هویت (auth_basic ناموفق) |
| 403 | Forbidden | مشکل Permission، `deny all`، یا فایل index نبود |
| 404 | Not Found | فایل/مسیر پیدا نشد |
| 405 | Method Not Allowed | `limit_except` رد کرده |
| 408 | Request Timeout | کلاینت درخواست را کامل نفرستاد |
| 413 | Request Entity Too Large | حجم درخواست بیش از `client_max_body_size` |
| 414 | URI Too Large | مسیر URL خیلی طولانی |
| 429 | Too Many Requests | `limit_req`/`limit_conn` رد کرده |
| 431 | Request Header Fields Too Large | Header بیش از `large_client_header_buffers` |

### 5xx — خطای سرور

| کد | معنی | علت رایج در Nginx |
|---|---|---|
| 500 | Internal Server Error | خطای داخلی بکند |
| 502 | Bad Gateway | Nginx نتوانست به بکند وصل شود (بکند خاموش/پورت اشتباه) |
| 503 | Service Unavailable | بکند در دسترس نیست یا Rate Limit با کد پیش‌فرض |
| 504 | Gateway Timeout | بکند در مهلت مقرر پاسخ نداد |
| 508 | Loop Detected | حلقه بی‌نهایت در rewrite/redirect |

### کدهای اختصاصی Nginx (غیر-استاندارد HTTP)

| کد | معنی |
|---|---|
| 444 | بستن اتصال بدون هیچ پاسخ (برای ترافیک ناخواسته) |
| 494 | Request Header Too Large |
| 495 | SSL Certificate Error |
| 496 | SSL Certificate Required |
| 497 | HTTP به سرور HTTPS فرستاده شده |
| 499 | Client Closed Request (کلاینت قبل از پاسخ قطع کرد) |

---

با این فایل، بخش پایه‌ای چیت‌شیت (نصب تا HTTP status codes) به پایان رسید — چهار فایل بعدی (Performance/Gotchas، Recipes، Regex/Apache، و اسکلت کامل نمونه) عمق بیشتری اضافه می‌کنن.

---

**فایل قبلی:** [۰۶ - Logging و متغیرها](./06-logging-variables-map.md)
**فایل بعدی:** [۰۸ - Performance Tuning و Gotchas](./08-performance-gotchas.md)
**بازگشت به فهرست چیت‌شیت:** [00-index.md](./00-index.md)
