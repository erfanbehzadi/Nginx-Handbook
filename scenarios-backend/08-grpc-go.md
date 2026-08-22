# سناریو بکند ۸: پیکربندی gRPC با Nginx (مهم برای Go)

## هدف این سناریو

ا **gRPC** یه فریمورک ارتباطی مدرن و پرسرعته که خیلی توی دنیای Go و میکروسرویس‌ها محبوبه (هرچند در پایتون هم قابل استفاده‌ست). می‌خوایم یاد بگیریم چرا gRPC با HTTP معمولی که تا الان proxy کردیم فرق داره، و چطور Nginx رو براش تنظیم کنیم.

## مفهوم سریع: gRPC چیه و چرا فرق داره؟

ا gRPC (که توسط گوگل ساخته شده) روی **HTTP/2** بنا شده (که در سناریوی پیشرفته ۳ باهاش آشنا شدیم)، و به‌جای فرمت‌های متنی مثل JSON، از یه فرمت باینری فشرده به اسم **Protocol Buffers (Protobuf)** برای رد و بدل کردن داده استفاده می‌کنه. این باعث میشه gRPC:
- خیلی سریع‌تر و کم‌حجم‌تر از REST API معمولی با JSON باشه.
- از قابلیت‌های HTTP/2 (مثل Multiplexing که در سناریوی پیشرفته ۳ دیدیم) به‌طور کامل استفاده کنه.
- از **Streaming دوطرفه** پشتیبانی کنه (شبیه مفهومی که در WebSocket دیدیم، ولی با یه مکانیزم متفاوت).

چون gRPC عمیقاً به HTTP/2 وابسته‌ست (نه یه ویژگی اختیاری مثل چیزی که برای سایت‌های معمولی دیدیم)، Nginx به یه ماژول و Directive مخصوص برای proxy کردنش نیاز داره: **`grpc_pass`** (به‌جای `proxy_pass` معمولی).

---

## قدم ۱: پیش‌نیاز — نسخه Nginx

پشتیبانی از gRPC از نسخه **۱.۱۳.۱۰** به بعد Nginx اضافه شده. با `nginx -v` (فصل ۳) مطمئن شو نسخه‌ات جدیدتره (تقریباً تمام نصب‌های امروزی Ubuntu این شرط رو دارن).

## قدم ۲: یک سرویس gRPC ساده در Go (فرض بر وجودش)

فرض می‌کنیم یه سرویس gRPC در Go داری که (طبق الگوی معمول gRPC) روی یه پورت، مثلاً `50051`، در حال گوش دادنه. (نوشتن کامل یه سرویس gRPC از صفر، شامل تعریف فایل `.proto` و تولید کد، خودش یه بحث جدای برنامه‌نویسیه که خارج از حوصله این کتابچه‌ست؛ اینجا تمرکز ما فقط روی تنظیم Nginx جلوی یه سرویس gRPC موجوده.)

فرض کن سرویس Go‌ت این‌طور اجرا میشه:

```bash
./grpc-server  # روی 127.0.0.1:50051 گوش می‌ده
```

## قدم ۳: پیکربندی Nginx برای gRPC

```bash
sudo nano /etc/nginx/sites-available/grpc.example.com
```

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name grpc.example.com;

    ssl_certificate /etc/letsencrypt/live/grpc.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/grpc.example.com/privkey.pem;

    location / {
        grpc_pass grpc://127.0.0.1:50051;
        error_page 502 = /error502grpc;
    }

    location = /error502grpc {
        internal;
        default_type application/grpc;
        add_header grpc-status 14;
        add_header grpc-message "unavailable";
        return 204;
    }
}
```

بذارید نکات جدید رو توضیح بدیم:

### `http2 on;` — اجباری، نه اختیاری

برخلاف سایت‌های معمولی که HTTP/2 یه بهبود کارایی اختیاریه (سناریوی پیشرفته ۳)، برای gRPC **اجباریه** — چون خود پروتکل gRPC روی HTTP/2 تعریف شده و بدونش اصلاً کار نمی‌کنه.

### `grpc_pass grpc://127.0.0.1:50051;`

به‌جای `proxy_pass http://...`، از `grpc_pass grpc://...` استفاده می‌کنیم. این Directive مخصوص، به Nginx می‌گه این ارتباط رو با پروتکل gRPC (نه HTTP معمولی) به بکند پاس بده، تا فریم‌های خاص HTTP/2 که gRPC نیاز داره درست منتقل بشن.

> اگه بکند gRPCت خودش با SSL کار می‌کنه (که کمتر رایجه، چون معمولاً SSL Termination رو به Nginx می‌سپاریم)، به‌جاش می‌نویسی: `grpc_pass grpcs://127.0.0.1:50051;`

### مدیریت خطای 502 برای gRPC (بخش پیشرفته)

```nginx
error_page 502 = /error502grpc;

location = /error502grpc {
    internal;
    default_type application/grpc;
    add_header grpc-status 14;
    add_header grpc-message "unavailable";
    return 204;
}
```

این بخش یه نکته ظریفه: توی HTTP معمولی، وقتی بکند در دسترس نیست، Nginx یه صفحه خطای HTML ساده (502) برمی‌گردونه. اما کلاینت‌های gRPC، به‌جای صفحه HTML، **انتظار یه فرمت پاسخ خاص gRPC** (با Header هایی مثل `grpc-status` و `grpc-message`) رو دارن. این بلوک، وقتی خطای 502 پیش میاد (یعنی همون معماری Health Check که در فصل ۷ و سناریوهای عیب‌یابی دیدیم، ولی این بار پاسخ رو به فرمت درست gRPC ترجمه می‌کنیم)، به‌جای صفحه HTML، یه پاسخ استاندارد gRPC (کد وضعیت ۱۴ که در استاندارد gRPC یعنی "UNAVAILABLE") برمی‌گردونه که کلاینت‌های gRPC بتونن درستش رو تفسیر کنن.

## قدم ۴: تست و اعمال

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## قدم ۵: تست کردن با ابزار `grpcurl`

چون gRPC از فرمت باینری استفاده می‌کنه، نمی‌تونی مثل REST API با `curl` معمولی تستش کنی. ابزار مخصوصی به اسم `grpcurl` برای این کار طراحی شده:

```bash
sudo apt install -y golang-go
go install github.com/fullstorydev/grpcurl/cmd/grpcurl@latest
```

```bash
grpcurl grpc.example.com:443 list
```

این دستور، لیست سرویس‌های gRPC که پشت این آدرس در دسترس هستن رو نشون می‌ده — اگه جواب گرفتی، یعنی Nginx داره درست ترافیک رو به سرویس Go پاس می‌ده.

---

## قدم ۶: Load Balancing برای gRPC (ترکیب با سناریوی ۴ بخش پایه)

اگه چند نمونه از سرویس gRPC داری، همون الگوی `upstream` که در سناریوی ۴ بخش پایه یاد گرفتیم، عیناً برای gRPC هم کار می‌کنه، فقط `proxy_pass` رو به `grpc_pass` تغییر می‌دیم:

```nginx
upstream grpc_backend {
    server 127.0.0.1:50051;
    server 127.0.0.1:50052;
    server 127.0.0.1:50053;
}

server {
    listen 443 ssl;
    http2 on;
    server_name grpc.example.com;

    location / {
        grpc_pass grpc://grpc_backend;
    }
}
```

---

## خلاصه این سناریو

- ا gRPC روی HTTP/2 بنا شده و از Protocol Buffers (فرمت باینری) به‌جای JSON استفاده می‌کنه — سریع‌تر، ولی نیاز به تنظیمات مخصوص داره.
- به‌جای `proxy_pass`، از `grpc_pass grpc://...` استفاده کن.
- ا `http2 on;` برای gRPC اجباریه، نه اختیاری.
- برای مدیریت درست خطاها، یه صفحه خطای 502 مخصوص gRPC (با Header های `grpc-status`/`grpc-message`) تعریف کن.
- برای تست، از `grpcurl` استفاده کن، نه `curl` معمولی.
- ا Load Balancing برای gRPC، دقیقاً همون الگوی `upstream` است که برای HTTP معمولی دیدیم.

---

**سناریو قبلی:** [۰۷ - FastCGI برای پایتون](./07-fastcgi-python.md)
**سناریو بعدی:** [۰۹ - CORS از دید بکند](./09-cors-backend-perspective.md)
