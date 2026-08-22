# رفرنس ماژول ۱۰: کامپایل عمیق از سورس

## هدف این فایل

در فصل ۱۰ (بخش مفاهیم پایه)، یه آشنایی مقدماتی با کامپایل از سورس داشتیم. حالا که در طول این کتابچه چند بار به ماژول‌هایی برخوردیم که نیاز به کامپایل خاص دارن (مثل `nginx-rtmp-module` در فایل Media Streaming، یا فلگ `--with-debug` که در سناریوی عیب‌یابی پیشرفته دیدیم)، وقتشه این فرآیند رو کامل و دقیق ببینیم.

---

## قدم ۱: چرا و کِی واقعاً نیاز به این سطح از کنترل داری؟

قبل از شروع، یه یادآوری از فصل ۱۰: برای اکثر پروژه‌ها، `apt install nginx` کاملاً کافیه. کامپایل عمیق از سورس معمولاً فقط در این موارد لازم میشه:
- نیاز به یه ماژول شخص‌ثالث (مثل `nginx-rtmp-module` یا `ngx_brotli`) که در پکیج استاندارد Ubuntu موجود نیست.
- نیاز به فعال‌سازی فلگ‌های دیباگ (`--with-debug`) برای عیب‌یابی خیلی عمیق.
- نیاز به کنترل دقیق نسخه OpenSSL که Nginx باهاش کامپایل میشه (مثلاً برای پشتیبانی از پروتکل‌های TLS خیلی جدید که هنوز در نسخه سیستم‌عامل نیست).
- ساختن یه Image یا پکیج سفارشی سبک‌تر، با فقط ماژول‌هایی که واقعاً استفاده می‌کنی (برای کاهش سطح حمله امنیتی).

---

## قدم ۲: آماده‌سازی محیط کامپایل

```bash
sudo apt update
sudo apt install build-essential libpcre3-dev libpcre2-dev zlib1g-dev libssl-dev wget curl git -y
```

بذارید این پکیج‌ها رو کامل‌تر از فصل ۱۰ توضیح بدیم:
- ا **`build-essential`**: شامل کامپایلر `gcc`/`g++`، ابزار `make`، و کتابخونه‌های پایه C.
- ا **`libpcre3-dev` / `libpcre2-dev`**: برای پشتیبانی Regular Expression در `location`، `rewrite`، و `map` (که در فصل ۶، ۹، و فایل ۳ همین بخش رفرنس زیاد ازش استفاده کردیم).
- ا **`zlib1g-dev`**: برای Gzip Compression (سناریوی ۹ بخش پایه).
- ا **`libssl-dev`**: برای SSL/TLS (سناریوی ۵ بخش پایه).

## قدم ۳: دانلود سورس Nginx و ماژول‌های شخص‌ثالث

```bash
cd ~
wget http://nginx.org/download/nginx-1.25.3.tar.gz
tar -zxvf nginx-1.25.3.tar.gz

# مثال: دانلود یه ماژول شخص‌ثالث (که در فایل Media Streaming بهش اشاره کردیم)
git clone https://github.com/arut/nginx-rtmp-module.git

# مثال: ماژول Brotli Compression (جایگزین/تکمیل‌کننده Gzip که در فصل ۱۰ اشاره کردیم)
git clone --recursive https://github.com/google/ngx_brotli.git
```

نکته کلیدی: ماژول‌های شخص‌ثالث (برخلاف ماژول‌های رسمی مثل `mp4` یا `perl`) **در سورس اصلی Nginx نیستن**؛ باید سورسشون رو جدا دانلود کنی و موقع `configure`، مسیرشون رو معرفی کنی.

## قدم ۴: بررسی دقیق `./configure` — رفرنس کامل فلگ‌های پرکاربرد

```bash
cd nginx-1.25.3
./configure --help | less
```

این دستور، **صدها** گزینه رو نشون می‌ده. بیایید مهم‌ترین دسته‌بندی‌هاشون رو ببینیم:

### فلگ‌های مسیر نصب

```bash
--prefix=/etc/nginx
--sbin-path=/usr/sbin/nginx
--conf-path=/etc/nginx/nginx.conf
--error-log-path=/var/log/nginx/error.log
--http-log-path=/var/log/nginx/access.log
--pid-path=/var/run/nginx.pid
```

اگه این مسیرها رو دقیقاً مطابق چیزی که در فصل ۴ (ساختار فایل‌ها) دیدیم تنظیم کنی، نسخه کامپایل‌شده‌ات همون ساختار آشنای استاندارد Ubuntu رو خواهد داشت.

### فلگ‌های ماژول‌های رسمی (که در طول کتابچه دیدیم)

```bash
--with-http_ssl_module          # SSL/HTTPS (سناریوی ۵ بخش پایه)
--with-http_v2_module           # HTTP/2 (سناریوی پیشرفته ۳)
--with-http_v3_module           # HTTP/3 (سناریوی پیشرفته ۳)
--with-http_gzip_static_module  # gzip_static (سناریوی ۹ بخش پایه)
--with-http_stub_status_module  # stub_status (سناریوی ۱۱ بخش پایه)
--with-http_realip_module       # $remote_addr واقعی پشت Proxy Protocol (فایل ۷ همین بخش رفرنس)
--with-http_mp4_module          # پخش ویدیو MP4 (فایل ۸ همین بخش رفرنس)
--with-http_secure_link_module  # لینک امن (سناریوی پیشرفته ۶)
--with-http_geoip_module        # GeoIP نسخه قدیمی (سناریوی پیشرفته ۲؛ نسخه geoip2 معمولاً Dynamic هست)
--with-stream                   # ماژول stream برای TCP/UDP (سناریوی پیشرفته ۱)
--with-stream_ssl_module        # SSL برای stream
--with-stream_ssl_preread_module # (فایل ۷ همین بخش رفرنس)
--with-mail                     # ماژول Mail Proxy (فایل ۵ همین بخش رفرنس)
--with-mail_ssl_module          # SSL برای mail
--with-http_perl_module         # (فایل ۹ همین بخش رفرنس)
--with-http_xslt_module         # (فایل ۹ همین بخش رفرنس)
--with-debug                    # لاگ سطح debug (سناریوی عیب‌یابی پیشرفته)
```

### فلگ‌های ماژول‌های شخص‌ثالث (با `--add-module`)

```bash
--add-module=../nginx-rtmp-module
--add-module=../ngx_brotli
```

برخلاف `--with-...` (که ماژول‌های داخل خود سورس رسمی Nginx رو فعال می‌کنه)، `--add-module` مسیر یه پوشه سورس **خارجی** رو معرفی می‌کنه که باید از قبل دانلودش کرده باشی (طبق قدم ۳).

برای ماژول‌های Dynamic (که در فصل ۱۰ باهاشون آشنا شدیم و بدون نیاز به کامپایل مجدد کل Nginx، در زمان اجرا با `load_module` بارگذاری میشن):

```bash
--add-dynamic-module=../ngx_brotli
```

### فلگ کنترل نسخه OpenSSL

```bash
--with-openssl=../openssl-3.1.0
--with-openssl-opt=enable-tls1_3
```

این به Nginx می‌گه به‌جای استفاده از OpenSSL نصب‌شده روی سیستم‌عامل، خودش رو **مستقیم با یه نسخه خاص OpenSSL** (که جدا دانلود کردی) کامپایل کنه — برای وقتی که نیاز به قابلیت‌های خیلی جدید TLS داری که در نسخه سیستم‌عاملت هنوز نیست.

## قدم ۵: مثال یک `configure` کامل و واقعی

```bash
./configure \
    --prefix=/etc/nginx \
    --sbin-path=/usr/sbin/nginx \
    --conf-path=/etc/nginx/nginx.conf \
    --error-log-path=/var/log/nginx/error.log \
    --http-log-path=/var/log/nginx/access.log \
    --pid-path=/var/run/nginx.pid \
    --with-http_ssl_module \
    --with-http_v2_module \
    --with-http_gzip_static_module \
    --with-http_stub_status_module \
    --with-http_realip_module \
    --with-http_secure_link_module \
    --with-stream \
    --with-stream_ssl_module \
    --with-stream_ssl_preread_module \
    --with-pcre \
    --add-module=../nginx-rtmp-module

make
sudo make install
```

## قدم ۶: تایید ماژول‌های فعال بعد از کامپایل

دقیقاً همون دستوری که در فصل ۱۰ دیدیم، این بار روی نسخه کامپایل‌شده خودمون:

```bash
nginx -V
```

باید همه فلگ‌هایی که در `configure` دادیم رو، توی خروجی `configure arguments:` ببینیم.

---

## قدم ۷: تبدیل به یک پکیج `.deb` قابل‌نصب (برای مدیریت بهتر روی چند سرور)

اگه این نسخه سفارشی رو می‌خوای روی چندین سرور (نه فقط یکی) نصب کنی، ساختن یه پکیج `.deb` بهتر از تکرار دستی کامپایل روی هر سروره — چون این‌طوری می‌تونی از همون ابزار `apt` (فصل ۳) و حتی Ansible (سناریوی پیشرفته ۱۰) برای نصبش استفاده کنی.

```bash
sudo apt install checkinstall -y
sudo checkinstall --pkgname=nginx-custom --pkgversion=1.25.3 make install
```

ا `checkinstall` به‌جای `make install` مستقیم، فرآیند نصب رو زیر نظر می‌گیره و در نهایت یه فایل `.deb` تولید می‌کنه که می‌تونی با `dpkg -i nginx-custom_1.25.3.deb` روی هر سرور دیگه‌ای نصبش کنی — یا حتی به یه Task در Ansible Playbook (که در سناریوی پیشرفته ۱۰ دیدیم) اضافه کنی.

---

## خلاصه این فایل

- محیط کامپایل نیاز به `build-essential`, `libpcre-dev`, `zlib1g-dev`, `libssl-dev` داره.
- ماژول‌های رسمی با `--with-...` فعال میشن؛ ماژول‌های شخص‌ثالث با `--add-module` (Static) یا `--add-dynamic-module` (Dynamic، بدون نیاز به کامپایل مجدد Nginx اصلی).
- مسیرهای نصب (`--prefix`, `--conf-path` و...) رو می‌تونی مطابق ساختار استاندارد Ubuntu (فصل ۴) تنظیم کنی تا سازگاری حفظ بشه.
- برای کنترل نسخه TLS، می‌تونی OpenSSL رو هم مستقیم از سورس، همراه Nginx کامپایل کنی.
- برای مدیریت روی چند سرور، نسخه کامپایل‌شده رو با `checkinstall` به یه پکیج `.deb` تبدیل کن، نه تکرار دستی کامپایل.

---

با این فایل، **بخش ۵ (رفرنس ماژول‌به‌ماژول) کامل و جامع شد.**

**فایل قبلی:** [۰۹ - Perl و XSLT](./09-perl-xslt-modules.md)
**بازگشت به فهرست کامل:** [README اصلی کتابچه](../README.md)
