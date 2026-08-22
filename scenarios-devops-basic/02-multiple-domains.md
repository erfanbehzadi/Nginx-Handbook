# سناریو ۲: راه‌اندازی چند دامنه روی یک سرور (Virtual Hosting)

## هدف این سناریو

می‌خوایم روی **همون یه سرور**، دو تا سایت کاملاً مستقل و جدا از هم اجرا کنیم: `shop.example.com` و `blog.example.com`. این مفهومی که در فصل ۷ (Virtual Host) دیدیم رو حالا عملاً پیاده می‌کنیم.

## پیش‌نیاز

- سناریوی ۱ رو انجام داده باشی (یا حداقل مفهومش رو بلد باشی).
- دو تا دامنه (یا برای تست، دو خط توی `/etc/hosts` مثل سناریوی قبل).

---

## قدم ۱: ساختن پوشه برای هر سایت

```bash
sudo mkdir -p /var/www/shop.example.com/html
sudo mkdir -p /var/www/blog.example.com/html
```

## قدم ۲: ساختن یه فایل نمونه برای هرکدوم (که بتونیم تفکیکشون کنیم)

```bash
echo "<h1>این سایت فروشگاهه (Shop)</h1>" | sudo tee /var/www/shop.example.com/html/index.html
echo "<h1>این سایت وبلاگه (Blog)</h1>" | sudo tee /var/www/blog.example.com/html/index.html
```

> **نکته درباره `tee`:** چون داریم با `sudo` کار می‌کنیم ولی می‌خوایم خروجی یه دستور رو مستقیم داخل فایل بنویسیم، معمولاً `echo "..." > file` با `sudo` مشکل داره (چون ریدایرکت `>` قبل از اعمال `sudo` روی خود شل اجرا میشه). `tee` این مشکل رو حل می‌کنه: خروجی `echo` رو می‌گیره و با دسترسی `sudo` داخل فایل می‌نویسه.

## قدم ۳: تنظیم مالکیت

```bash
sudo chown -R www-data:www-data /var/www/shop.example.com /var/www/blog.example.com
```

## قدم ۴: ساختن دو فایل کانفیگ جدا

اینجا نکته کلیدی همین‌جاست: **هر سایت، فایل کانفیگ خودش رو داره.** این باعث میشه کاملاً مستقل و قابل مدیریت جدا از هم باشن.

```bash
sudo nano /etc/nginx/sites-available/shop.example.com
```

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name shop.example.com;

    root /var/www/shop.example.com/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

حالا فایل دوم:

```bash
sudo nano /etc/nginx/sites-available/blog.example.com
```

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name blog.example.com;

    root /var/www/blog.example.com/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

می‌بینی که این دو فایل تقریباً یکسانن، فقط `server_name` و `root` فرق می‌کنن. Nginx بر اساس Header `Host` که کاربر می‌فرسته (که در فصل ۷ توضیح دادیم)، تصمیم می‌گیره کدوم فایل باید جواب بده.

## قدم ۵: فعال‌سازی هر دو سایت

```bash
sudo ln -s /etc/nginx/sites-available/shop.example.com /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/blog.example.com /etc/nginx/sites-enabled/
```

## قدم ۶: تست و اعمال

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## قدم ۷: تست نهایی

اگه از `/etc/hosts` برای تست محلی استفاده می‌کنی، هر دو خط رو اضافه کن:

```
YOUR_SERVER_IP shop.example.com
YOUR_SERVER_IP blog.example.com
```

حالا اگه `http://shop.example.com` رو باز کنی، باید "این سایت فروشگاهه" رو ببینی، و `http://blog.example.com` باید "این سایت وبلاگه" رو نشون بده — با اینکه هر دو دقیقاً از یه IP و یه سرور Nginx سرو می‌شن.

---

## نکته پیشرفته: دیدن لیست همه سایت‌های فعال

هروقت خواستی ببینی چه سایت‌هایی الان فعالن روی سرورت:

```bash
ls -la /etc/nginx/sites-enabled/
```

هر خطی که می‌بینی (به‌جز `.` و `..`)، یه سایت فعاله. اگه بخوای موقتاً یکی رو غیرفعال کنی، بدون اینکه تنظیماتش رو پاک کنی:

```bash
sudo rm /etc/nginx/sites-enabled/blog.example.com
sudo systemctl reload nginx
```

(فقط لینک از `sites-enabled` حذف میشه؛ فایل اصلی توی `sites-available` دست‌نخورده می‌مونه.)

---

## نکته مهم: چی میشه اگه دو سایت `server_name` تکراری داشته باشن؟

اگه اشتباهی دو تا فایل کانفیگ مختلف، `server_name` یکسان داشته باشن (مثلاً هردو `shop.example.com`)، Nginx معمولاً یه هشدار (warning) موقع `nginx -t` نشون می‌ده و **فقط اولین بلوکی که پیدا کنه** (بر اساس ترتیب بارگذاری فایل‌ها) رو استفاده می‌کنه. این یه خطای رایجه که وقتی سایتت رفتار عجیبی نشون می‌ده (انگار کانفیگ درستی که نوشتی اصلاً اعمال نمیشه)، باید بهش شک کنی.

---

## خلاصه این سناریو

- هر سایت، فایل کانفیگ جدا (`server` بلوک جدا) توی `sites-available` می‌گیره.
- ا Nginx بر اساس `server_name` و Header `Host` درخواست، تصمیم می‌گیره کدوم بلوک اجرا بشه.
- می‌تونی هر تعداد سایت که بخوای، روی همون یه Nginx و همون یه سرور، مستقل از هم اجرا کنی.
- برای غیرفعال کردن موقت یه سایت، فقط لینکش رو از `sites-enabled` حذف کن (نه فایل اصلی رو).

---

**سناریو قبلی:** [۰۱ - سایت استاتیک ساده](./01-static-website.md)
**سناریو بعدی:** [۰۳ - Reverse Proxy برای یک اپلیکیشن](./03-reverse-proxy-app.md)
