# سناریو پیشرفته ۱۱: Case Study — دیپلوی کامل یک سایت وردپرسی پشت Nginx

## هدف این سناریو

این فصل با بقیه فرق داره: به‌جای یاد گرفتن یه قابلیت خاص Nginx، می‌خوایم **همه‌چیزی که تا الان یاد گرفتیم رو، در یک پروژه واقعی و کامل کنار هم بذاریم**. وردپرس رو انتخاب کردیم چون یه مثال عالی از "اپلیکیشن PHP که پشت Nginx اجرا میشه" هست — یه الگوی متفاوت از Reverse Proxy که در بخش ۴ (Python/Go) می‌بینیم، چون PHP به روش خودش با Nginx صحبت می‌کنه (از طریق FastCGI، نه HTTP معمولی).

## معماری نهایی که می‌سازیم
```text
┌─────────────┐
│   کاربر     │   (مرورگر / curl)
└──────┬──────┘
       │ HTTPS
       ▼
┌─────────────┐
│   Nginx     │ (SSL, Gzip, Cache, Security Headers, Rate Limit)
└──────┬──────┘
       │ FastCGI (از طریق Unix Socket)
       ▼
┌─────────────┐
│  PHP-FPM    │ (اجرای کد وردپرس)
└──────┬──────┘
       │ SQL (پرس‌وجو)
       ▼
┌───────────────┐
│ MySQL/MariaDB │ (دیتابیس)
└───────────────┘

```
---

## قدم ۱: نصب پیش‌نیازها

```bash
sudo apt update
sudo apt install nginx mysql-server php8.1-fpm php8.1-mysql php8.1-curl php8.1-gd php8.1-mbstring php8.1-xml php8.1-zip -y
```

- ا **`php8.1-fpm`**: PHP-FPM (FastCGI Process Manager) — این چیزیه که واقعاً کد PHP رو اجرا می‌کنه. مفهومش دقیقاً شبیه Gunicorn برای پایتونه (که در بخش ۴ می‌بینیم): یه پروسه جدا که کد اپلیکیشن رو اجرا می‌کنه و Nginx باهاش صحبت می‌کنه.
- بقیه پکیج‌ها، افزونه‌های PHP هستن که وردپرس بهشون نیاز داره (اتصال به MySQL، پردازش عکس، و...).

## قدم ۲: تنظیم دیتابیس

```bash
sudo mysql
```

داخل محیط MySQL:

```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

## قدم ۳: دانلود و آماده‌سازی وردپرس

```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
sudo mv wordpress /var/www/mysite.com
sudo chown -R www-data:www-data /var/www/mysite.com
sudo chmod -R 755 /var/www/mysite.com
```

(همون الگوی `chown`/`chmod` که در سناریوی ۱ بخش پایه یاد گرفتیم.)

## قدم ۴: تنظیم فایل کانفیگ وردپرس

```bash
cd /var/www/mysite.com
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```

اطلاعات دیتابیس رو با چیزی که بالا ساختیم جایگزین کن:

```php
define( 'DB_NAME', 'wordpress_db' );
define( 'DB_USER', 'wp_user' );
define( 'DB_PASSWORD', 'StrongPassword123!' );
```

---

## قدم ۵: پیکربندی کامل Nginx — اینجا همه‌چیز کنار هم میاد

```bash
sudo nano /etc/nginx/sites-available/mysite.com
```

```nginx
# --- Cache Zone (طبق سناریوی ۷) ---
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=wp_cache:10m max_size=1g inactive=60m use_temp_path=off;

# --- Rate Limiting برای صفحه لاگین (طبق سناریوی ۸) ---
limit_req_zone $binary_remote_addr zone=wp_login_limit:10m rate=1r/s;

server {
    listen 80;
    listen [::]:80;
    server_name mysite.com www.mysite.com;
    return 301 https://mysite.com$request_uri;
}

server {
    listen 443 ssl;
    server_name www.mysite.com;
    ssl_certificate /etc/letsencrypt/live/mysite.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mysite.com/privkey.pem;
    return 301 https://mysite.com$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name mysite.com;

    root /var/www/mysite.com;
    index index.php;

    ssl_certificate /etc/letsencrypt/live/mysite.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mysite.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;

    # --- Security Headers (طبق سناریوی ۱۰) ---
    include snippets/security-headers.conf;

    # --- Gzip (طبق سناریوی ۹) ---
    gzip on;
    gzip_types text/css application/javascript application/json;

    client_max_body_size 64M;

    # --- مسیر اصلی: تلاش برای فایل واقعی، وگرنه بفرست به index.php ---
    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # --- محافظت سخت‌گیرانه‌تر از صفحه لاگین (طبق سناریوی ۸ بخش پایه) ---
    location = /wp-login.php {
        limit_req zone=wp_login_limit burst=3 nodelay;
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    # --- اجرای فایل‌های PHP از طریق PHP-FPM ---
    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

        # کش کردن پاسخ صفحات (طبق سناریوی ۷)، فقط برای کاربرهای غیر-لاگین‌شده
        proxy_cache wp_cache;
        proxy_cache_valid 200 10m;
        proxy_cache_bypass $cookie_wordpress_logged_in;
        proxy_no_cache $cookie_wordpress_logged_in;
    }

    # --- کش کردن سنگین فایل‌های استاتیک (عکس، CSS، JS، فونت) ---
    location ~* \.(jpg|jpeg|png|gif|css|js|woff2?|svg|ico)$ {
        expires 30d;
        add_header Cache-Control "public, no-transform";
    }

    # --- بستن دسترسی به فایل‌های حساس ---
    location ~ /\.ht {
        deny all;
    }

    location = /xmlrpc.php {
        deny all;
    }
}
```

## قدم ۶: توضیح نکات جدید (چیزهایی که در سناریوهای قبلی ندیدیم)

### ا `fastcgi_pass` — چطور Nginx با PHP صحبت می‌کنه

```nginx
location ~ \.php$ {
    include fastcgi_params;
    fastcgi_pass unix:/run/php/php8.1-fpm.sock;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

برخلاف `proxy_pass` (که برای پروتکل HTTP معمولی استفاده میشه و در سناریوهای Python/Go می‌بینیمش)، PHP-FPM از یه پروتکل متفاوت به اسم **FastCGI** استفاده می‌کنه. نکات کلیدی:

- ا **`location ~ \.php$`**: این یه `location` با Regex هست (یادته از فصل ۶؟) — یعنی هر مسیری که به `.php` ختم بشه.
- ا **`fastcgi_pass unix:/run/php/php8.1-fpm.sock;`**: به‌جای وصل شدن به یه پورت شبکه‌ای (مثل `127.0.0.1:8000` که در Reverse Proxy معمولی دیدیم)، اینجا Nginx از طریق یه **Unix Socket** (یه فایل مخصوص روی دیسک که برای ارتباط بین پروسه‌های محلی استفاده میشه، سریع‌تر از شبکه TCP معمولیه) با PHP-FPM صحبت می‌کنه.
- ا **`fastcgi_param SCRIPT_FILENAME ...`**: به PHP-FPM می‌گه دقیقاً کدوم فایل PHP رو باید اجرا کنه.
- ا **`include fastcgi_params;`**: یه فایل آماده (که همراه نصب Nginx میاد) که مجموعه‌ای از تنظیمات پایه FastCGI رو شامل میشه — دقیقاً مثل الگوی `snippets` که در سناریوی ۱۰ دیدیم.

### کش کردن هوشمند بر اساس وضعیت لاگین

```nginx
proxy_cache_bypass $cookie_wordpress_logged_in;
proxy_no_cache $cookie_wordpress_logged_in;
```

این دقیقاً همون الگویی که در سناریوی ۷ (Caching) دیدیم: اگه کاربر یه کوکی به اسم `wordpress_logged_in_*` داره (یعنی وارد پنل مدیریت وردپرس شده)، نه از کش استفاده کن، نه براش کش کن — چون محتوای پنل مدیریت، مخصوص همون کاربره.

### بستن فایل‌های حساس

```nginx
location ~ /\.ht {
    deny all;
}
```

این یه قانون امنیتی رایج برای وردپرسه؛ جلوی دسترسی به فایل‌های سیستمی حساس (که با `.ht` شروع میشن) رو می‌گیره.

## قدم ۷: تست و اعمال

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl restart php8.1-fpm
```

## قدم ۸: مرحله نهایی — نصب گرافیکی وردپرس

حالا `https://mysite.com` رو باز کن. باید صفحه نصب معروف وردپرس (انتخاب زبان، اطلاعات سایت، ساخت کاربر ادمین) رو ببینی. این مرحله دیگه خارج از حوزه Nginz هست؛ فقط داخل مرورگر فرم‌ها رو پر می‌کنی.

---

## خلاصه این Case Study

توی این یک فایل کانفیگ، این تکنیک‌ها رو که در سناریوهای قبلی جدا-جدا یاد گرفتیم، همه با هم ترکیب کردیم:
- ا SSL + ریدایرکت HTTP→HTTPS و www→non-www (سناریوهای ۵، ۶)
- ا Security Headers از طریق Snippet (سناریوی ۱۰)
- ا Gzip Compression (سناریوی ۹)
- ا Caching هوشمند بر اساس کوکی (سناریوی ۷)
- ا Rate Limiting برای صفحه لاگین (سناریوی ۸)
- ا HTTP/2 (سناریوی پیشرفته ۳)
- ا `client_max_body_size` برای آپلود فایل (سناریوی ۱۱ بخش پایه)
- و یه مفهوم جدید مخصوص PHP: `fastcgi_pass`

این نشون می‌ده که یه کانفیگ واقعی و حرفه‌ای، معمولاً ترکیبی از **همه** این تکنیک‌هاست، نه استفاده از فقط یکی-دو تاشون به‌صورت مجزا.


 از نسخه php8.3-fpm استفاده کردیم .

![se](./assets/11_1.png)


و راه اندازی صفحه اول وبسایتمان 

![se](./assets/11_2.png)

---

**سناریو قبلی:** [۱۰ - Ansible](./10-ansible-intro.md)
**سناریو بعدی:** [۱۲ - عیب‌یابی پیشرفته](./12-advanced-troubleshooting.md)
