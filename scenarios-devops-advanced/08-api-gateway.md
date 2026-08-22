# سناریو پیشرفته ۸: Nginx به‌عنوان API Gateway ساده

## هدف این سناریو

فرض کن معماریت به سمت **میکروسرویس** رفته — یعنی به‌جای یه اپلیکیشن بزرگ و یکپارچه (Monolith)، چند تا سرویس کوچیک‌تر و مستقل داری (مثلاً یه سرویس مدیریت کاربرها، یه سرویس سفارش‌ها، یه سرویس پرداخت). می‌خوایم Nginx رو طوری تنظیم کنیم که به‌عنوان **یک نقطه ورودی واحد** (Single Entry Point) عمل کنه و بر اساس مسیر URL، درخواست‌ها رو به سرویس درست هدایت کنه. به این الگو **API Gateway** می‌گن.

## پیش‌نیاز

- درک کامل Reverse Proxy (فصل ۷ و سناریوی ۳).
- درک `location` و اولویت‌بندیشون (فصل ۶).

---

## قدم ۱: معماری فرضی این سناریو

فرض کن این سه میکروسرویس رو داری، هرکدوم روی یه پورت داخلی جدا:

| سرویس | پورت داخلی | مسیر عمومی |
|---|---|---|
| User Service (مدیریت کاربر) | `8001` | `/api/users/` |
| Order Service (سفارش‌ها) | `8002` | `/api/orders/` |
| Payment Service (پرداخت) | `8003` | `/api/payments/` |

کاربر یا فرانت‌اند فقط یه دامنه واحد می‌بینه (`api.example.com`)، و **نمی‌دونه** (و نباید بدونه) که پشت صحنه چند سرویس مجزا داره جواب می‌ده.

## قدم ۲: پیکربندی پایه Gateway

```bash
sudo nano /etc/nginx/sites-available/api.example.com
```

```nginx
upstream user_service {
    server 127.0.0.1:8001;
}

upstream order_service {
    server 127.0.0.1:8002;
}

upstream payment_service {
    server 127.0.0.1:8003;
}

server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    location /api/users/ {
        proxy_pass http://user_service/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/orders/ {
        proxy_pass http://order_service/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/payments/ {
        proxy_pass http://payment_service/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### نکته مهم و ظریف: علامت `/` انتهای `proxy_pass`

دقت کن به این تفاوت: `proxy_pass http://user_service/;` (با یه `/` در انتها). این یه نکته حیاتیه که خیلی از مبتدی‌ها اشتباه می‌کنن:

- اگه `proxy_pass` **با** `/` در انتها تموم بشه، Nginx مسیر `location` رو از ابتدای مسیری که به بکند می‌فرسته **حذف** می‌کنه. یعنی درخواست به `/api/users/profile` تبدیل میشه به `/profile` (چون `/api/users/` حذف شد) وقتی به بکند می‌رسه.
- اگه `proxy_pass` **بدون** `/` باشه (`proxy_pass http://user_service;`)، Nginx مسیر کامل اصلی رو دست‌نخورده نگه می‌داره، یعنی بکند دقیقاً `/api/users/profile` رو می‌بینه.

این تفاوت خیلی مهمه چون تعیین می‌کنه اپلیکیشن بکندت باید مسیرهاش رو با پیشوند `/api/users/` تعریف کنه یا بدون اون. توی این سناریو، چون هر سرویس رو مستقل توسعه دادیم و منطقی نیست که مثلاً User Service خودش بدونه قراره پشت مسیر `/api/users/` باشه، از حذف پیشوند (یعنی گذاشتن `/` در انتها) استفاده کردیم.

---

## قدم ۳: اضافه کردن Rate Limiting سراسری برای کل Gateway

چون همه ترافیک از یه نقطه عبور می‌کنه، منطقیه که محافظت‌های سراسری (مثل Rate Limiting که در سناریوی ۸ بخش پایه دیدیم) رو همینجا، در سطح Gateway اعمال کنیم — به‌جای اینکه هر میکروسرویس مجبور باشه خودش این منطق رو پیاده کنه:

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=20r/s;

server {
    listen 443 ssl;
    server_name api.example.com;

    location /api/ {
        limit_req zone=api_limit burst=40 nodelay;
        # ... بقیه location های داخلی همچنان مسیرهای دقیق‌تر رو مدیریت می‌کنن
    }

    location /api/users/ {
        proxy_pass http://user_service/;
    }

    # ...
}
```

## قدم ۴: احراز هویت متمرکز (Centralized Authentication) با `auth_request`

یکی از قدرتمندترین قابلیت‌های Nginx برای API Gateway، ماژول **`auth_request`** هست. به‌جای اینکه هر میکروسرویس، خودش منطق چک کردن توکن احراز هویت رو پیاده کنه (که یعنی تکرار کد در همه سرویس‌ها)، می‌تونیم این کارو **یک‌بار، در سطح Nginx** انجام بدیم.

منطق کار: قبل از پاس دادن درخواست به سرویس اصلی، Nginx یه درخواست داخلی به یه سرویس احراز هویت جدا می‌فرسته. اگه اون سرویس جواب `200` بده (یعنی توکن معتبره)، Nginx اجازه ادامه می‌ده؛ اگه `401`/`403` بده، همون کد رو مستقیم به کاربر برمی‌گردونه، بدون اینکه اصلاً درخواست به سرویس اصلی برسه.

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    location = /internal-auth-check {
        internal;
        proxy_pass http://127.0.0.1:9000/verify-token;
        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
        proxy_set_header X-Original-URI $request_uri;
        proxy_set_header Authorization $http_authorization;
    }

    location /api/orders/ {
        auth_request /internal-auth-check;

        proxy_pass http://order_service/;
        proxy_set_header Host $host;
    }
}
```



- ا **`location = /internal-auth-check { internal; ... }`**: یه مسیر داخلی که فقط از **داخل خود Nginx** قابل فراخوانیه (کلمه `internal;` این رو تضمین می‌کنه — یعنی اگه یه کاربر مستقیم سعی کنه به این آدرس درخواست بده، Nginx ردش می‌کنه). این مسیر، درخواست رو به یه سرویس فرضی احراز هویت (روی پورت ۹۰۰۰) پاس می‌ده.
- ا **`proxy_pass_request_body off;` و `proxy_set_header Content-Length "";`**: چون فقط می‌خوایم توکن رو چک کنیم، نیازی به فرستادن بدنه اصلی درخواست به سرویس احراز هویت نیست؛ این خطوط اون رو حذف می‌کنن (بهینه‌سازی).
- ا **`proxy_set_header Authorization $http_authorization;`**: Header احراز هویت اصلی کاربر (که معمولاً شامل توکن JWT یا مشابهشه) رو به سرویس احراز هویت پاس می‌ده تا بتونه چکش کنه.
- ا **`auth_request /internal-auth-check;`** توی `location /api/orders/`: قبل از اینکه Nginx اجازه بده این location اجرا بشه، اول این چک احراز هویت رو انجام بده.

با این الگو، سرویس Order اصلاً لازم نیست منطق اعتبارسنجی توکن رو خودش پیاده کنه — Nginx این کارو متمرکز، یه‌بار برای همه سرویس‌ها، انجام می‌ده.

---

## قدم ۵: افزودن هدر شناسایی کاربر بعد از احراز هویت موفق

گاهی سرویس احراز هویت، اطلاعاتی (مثل شناسه کاربر) رو برمی‌گردونه که می‌خوایم به سرویس نهایی هم پاس بدیم:

```nginx
location /api/orders/ {
    auth_request /internal-auth-check;
    auth_request_set $user_id $upstream_http_x_user_id;

    proxy_set_header X-User-Id $user_id;
    proxy_pass http://order_service/;
}
```

- ا **`auth_request_set $user_id $upstream_http_x_user_id;`**: مقدار Header ای به اسم `X-User-Id` که سرویس احراز هویت **در پاسخش** برگردونده رو، توی یه متغیر جدید (`$user_id`) ذخیره کن.
- بعد این متغیر رو با `proxy_set_header X-User-Id $user_id;` به سرویس اصلی (Order Service) پاس می‌دیم — که دیگه لازم نیست خودش توکن رو دوباره تفسیر کنه؛ فقط می‌دونه این درخواست از طرف کدوم کاربره.

---

## خلاصه این سناریو

- ا Nginx می‌تونه به‌عنوان **یک نقطه ورودی واحد** جلوی چند میکروسرویس عمل کنه؛ هر `location` به یه سرویس متفاوت پاس داده میشه.
- توجه به `/` در انتهای `proxy_pass` حیاتیه — تعیین می‌کنه پیشوند مسیر حذف بشه یا نه.
- ا Rate Limiting و محافظت‌های عمومی رو می‌تونی متمرکز، در سطح Gateway اعمال کنی.
- با `auth_request`، احراز هویت رو یک‌بار (نه در هر سرویس جدا) پیاده‌سازی می‌کنی.
- ا `auth_request_set` اجازه می‌ده اطلاعات (مثل شناسه کاربر) از سرویس احراز هویت به سرویس اصلی منتقل بشه.

![se](./assets/8.png)

---

**سناریو قبلی:** [۰۷ - Rewrite و URL های زیبا](./07-rewrite-pretty-urls.md)
**سناریو بعدی:** [۰۹ - Nginx و Docker](./09-docker.md)
