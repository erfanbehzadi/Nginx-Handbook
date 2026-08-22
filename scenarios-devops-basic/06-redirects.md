# سناریو ۶: ریدایرکت HTTP به HTTPS و www به non-www

## هدف این سناریو

می‌خوایم دو تا مشکل رایج رو حل کنیم:
1. اطمینان از اینکه **هر** درخواستی که با HTTP میاد (نه HTTPS)، خودکار به نسخه امن (HTTPS) هدایت بشه.
2. تصمیم بگیریم که سایتمون همیشه با `www` نشون داده بشه یا همیشه بدون `www` — و نسخه دیگه رو خودکار به نسخه انتخابی ریدایرکت کنیم (این برای SEO و یکپارچگی مهمه؛ گوگل `www.mysite.com` و `mysite.com` رو دو تا آدرس متفاوت در نظر می‌گیره، مگر صریحاً بهش بگیم یکی از اونا نسخه اصلیه).

## پیش‌نیاز

- سناریوی ۵ (SSL) رو انجام داده باشی.

---

## قدم ۱: یادآوری مفهوم Redirect (301 در مقابل 302)

توی فصل ۱ با کد وضعیت `301`/`302` آشنا شدیم. یه یادآوری سریع چون اینجا مهمه:

- ا  **`301 Moved Permanently`**: می‌گه "این آدرس **همیشه** به آدرس جدید منتقل شده". مرورگرها و موتورهای جستجو این رو حفظ می‌کنن و دفعات بعد مستقیم میرن سراغ آدرس جدید. **این چیزیه که ما می‌خوایم.**
- ا **`302 Found`**: می‌گه "این آدرس **موقتاً** جای دیگه‌ای رفته". برای ریدایرکت‌های دائمی (مثل چیزی که الان داریم انجام می‌دیم) مناسب نیست.

## قدم ۲: نوشتن یه کانفیگ کامل و تمیز (به‌جای تکیه روی خروجی خودکار Certbot)

در سناریوی قبل دیدیم Certbot خودش یه بلوک ریدایرکت با `if` ساخت. حالا بیایید یه نسخه **دستی، تمیزتر، و کامل‌تر** بنویسیم که هر دو مشکل (HTTP→HTTPS و www→non-www) رو با هم حل کنه. فرض می‌کنیم می‌خوایم نسخه **بدون www** (`mysite.com`) نسخه اصلی باشه.

```bash
sudo nano /etc/nginx/sites-available/mysite.com
```
 بلوک ۱: گرفتن تمام ترافیک HTTP (پورت ۸۰) و ریدایرکت به HTTPS
```nginx

server {
    listen 80;
    listen [::]:80;
    server_name mysite.com www.mysite.com;

    return 301 https://mysite.com$request_uri;
}

```
بلوک ۲: گرفتن ترافیک HTTPS که با www اومده، ریدایرکت به نسخه بدون www
```nginx
server {
    listen 443 ssl;
    server_name www.mysite.com;

    ssl_certificate /etc/letsencrypt/live/mysite.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mysite.com/privkey.pem;

    return 301 https://mysite.com$request_uri;
}

```
بلوک ۳: سایت اصلی (نسخه نهایی که کاربر واقعاً می‌بینه)
```nginx 
server {
    listen 443 ssl;
    server_name mysite.com;

    ssl_certificate /etc/letsencrypt/live/mysite.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mysite.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparam.pem;

    root /var/www/mysite.com/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

بیایید هر بلوک رو توضیح بدیم:

### بلوک ۱: هر چیزی روی HTTP، بره روی HTTPS

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name mysite.com www.mysite.com;

    return 301 https://mysite.com$request_uri;
}
```

این بلوک، **هر دو حالت** (با www و بدون www) رو روی پورت ۸۰ می‌گیره و مستقیماً به نسخه HTTPS **بدون www** (که نسخه نهایی انتخابیمونه) ریدایرکت می‌کنه. توجه کن به `$request_uri` — این متغیر (که در فصل ۹ دیدیم) کل مسیر و Query String اصلی رو نگه می‌داره، تا کاربر اگه مثلاً `/products?id=5` رو خواسته بود، بعد از ریدایرکت هم دقیقاً همون صفحه رو ببینه، نه فقط صفحه اصلی.

### بلوک ۲: نسخه HTTPS با www، بره به نسخه HTTPS بدون www

```nginx
server {
    listen 443 ssl;
    server_name www.mysite.com;
    ssl_certificate ...;
    ssl_certificate_key ...;

    return 301 https://mysite.com$request_uri;
}
```

چرا این بلوک جدا لازمه؟ چون ممکنه یه کاربر مستقیماً `https://www.mysite.com` رو تایپ کنه (یعنی از همون اول با HTTPS اومده، پس بلوک ۱ که فقط پورت ۸۰ رو می‌گیره، اینو نمی‌گیره). این بلوک مطمئن میشه که حتی این حالت هم به نسخه نهایی (بدون www) هدایت بشه.

توجه کن این بلوک هم باید گواهی SSL معتبر داشته باشه (چون `listen 443 ssl` هست)، وگرنه مرورگر قبل از حتی رسیدن به مرحله ریدایرکت، خطای امنیتی گواهی نشون می‌ده.

### بلوک ۳: سایت واقعی

این همون بلوکیه که واقعاً محتوا رو نشون می‌ده — دقیقاً همون‌جوری که در سناریوهای قبلی داشتیم، فقط این بار فقط `server_name mysite.com;` (بدون www، چون www رو قبلاً به این ریدایرکت کردیم).

## قدم ۳: تست و اعمال

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## قدم ۴: تست کامل هر چهار حالت

باید هر چهار حالت زیر، در نهایت به `https://mysite.com` برسن:

```bash
curl -IL http://mysite.com
curl -IL http://www.mysite.com
curl -IL https://www.mysite.com
curl -IL https://mysite.com
```

توضیح فلگ‌های `curl`:
- ا **`-I`**: فقط Headerهای پاسخ رو نشون بده (نه کل بدنه HTML؛ برای این تست همین کافیه).
- ا **`-L`**: اگه پاسخ یه ریدایرکت بود، خودکار دنبالش کن (Follow Redirects) و نتیجه نهایی رو هم نشون بده.

توی خروجی، باید ببینی که سه حالت اول، یه `HTTP/1.1 301 Moved Permanently` نشون میدن (و بعدش، چون از `-L` استفاده کردیم، ادامه میده تا برسه به جواب نهایی `200 OK` از `https://mysite.com`).

---

## نکته مهم: چرا برای هر ترکیب (HTTP/HTTPS × www/non-www) یه بلوک SSL جدا لازمه؟

این نکته‌ای هست که خیلی از مبتدی‌ها رو گیج می‌کنه: چرا نمیشه فقط یه بلوک `server` با چند تا `server_name` نوشت و کارو تموم کرد؟ 

دلیلش اینه: Nginx برای اینکه اصلاً بتونه گواهی SSL رو درست ارائه بده، باید قبل از اینکه حتی بفهمه کاربر دنبال کدوم دامنه (`www` یا بدون `www`) هست، یه فرآیند فنی به اسم **SNI (Server Name Indication)** رو طی کنه که در سطح خیلی پایین‌تری (لایه TLS، قبل از HTTP) اتفاق میفته. برای همین معمولاً بهتره برای هر ترکیب دامنه/پروتکل که رفتار متفاوت (ریدایرکت در مقابل نمایش واقعی) دارن، بلوک `server` جدا تعریف کنی، نه اینکه با شرط داخل یه بلوک تصمیم بگیری. این رویکرد هم واضح‌تره، هم قابل‌اعتمادتر از استفاده از `if`.

---

## خلاصه این سناریو

- همیشه از `301` (نه `302`) برای ریدایرکت‌های دائمی استفاده کن.
- بهتره یه نسخه (با یا بدون `www`) رو به‌عنوان نسخه اصلی/نهایی انتخاب کنی و همه حالت‌های دیگه رو بهش ریدایرکت کنی.
- برای پوشش کامل، به بلوک‌های جدا برای: (HTTP+هر دو دامنه)، (HTTPS+www)، و (HTTPS+نسخه اصلی) نیاز داری.
- از `$request_uri` استفاده کن تا مسیر دقیق درخواست کاربر، بعد از ریدایرکت هم حفظ بشه.
- برای تست، `curl -IL` خیلی مفیده چون کل زنجیره ریدایرکت رو نشون می‌ده.

![se](./assets/6.png)

---

**سناریو قبلی:** [۰۵ - SSL با Let's Encrypt](./05-ssl-lets-encrypt.md)
**سناریو بعدی:** [۰۷ - Caching با proxy_cache](./07-caching.md)
