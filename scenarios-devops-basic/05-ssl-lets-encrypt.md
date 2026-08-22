# سناریو ۵: نصب و کانفیگ SSL با Let's Encrypt (Certbot)

## هدف این سناریو

می‌خوایم سایتمون (که تا الان فقط HTTP بوده) رو به **HTTPS** مجهز کنیم — یعنی دقیقاً همون گواهی SSL که در فصل ۱ بهش اشاره کردیم رو واقعاً بگیریم و نصب کنیم، به‌صورت **کاملاً رایگان**.

## پیش‌نیاز

- یه سایت با Nginx که از قبل کار می‌کنه (مثل سناریوی ۱ یا ۲).
- **یه دامنه واقعی** که DNSـش درست به IP سرور اشاره کنه. برای این سناریو، برخلاف سناریوهای قبلی، **نمی‌تونی** از `/etc/hosts` استفاده کنی — چون Let's Encrypt باید از طریق اینترنت واقعی بتونه دامنه‌ات رو ببینه تا مالکیتش رو تایید کنه.

---

## قدم ۱: Let's Encrypt و Certbot چی هستن؟

ا **Let's Encrypt** یه سازمان غیرانتفاعیه که گواهی‌های SSL **رایگان** صادر می‌کنه (قبلاً گرفتن گواهی SSL معمولاً هزینه‌بر بود). **Certbot** ابزاریه که این فرآیند گرفتن و نصب گواهی رو کاملاً خودکار می‌کنه — از جمله ویرایش خودکار فایل کانفیگ Nginx.

نحوه کارش خیلی خلاصه: Certbot از Let's Encrypt یه گواهی درخواست می‌کنه؛ Let's Encrypt یه چالش (Challenge) می‌فرسته که باید ثابت کنی واقعاً مالک اون دامنه هستی (معمولاً با گذاشتن یه فایل خاص روی سرورت که فقط مالک واقعی دامنه بهش دسترسی داره)؛ بعد از تایید، گواهی صادر میشه.

## قدم ۲: نصب Certbot

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx -y
```

- **`certbot`**: خود ابزار اصلی.
- **`python3-certbot-nginx`**: یه پلاگین (که با پایتون نوشته شده) که به Certbot اجازه می‌ده مستقیماً فایل‌های کانفیگ Nginx رو بشناسه و خودکار ویرایششون کنه.

## قدم ۳: اطمینان از اینکه سایت قبلش با HTTP کار می‌کنه

قبل از گرفتن SSL، باید مطمئن بشی که سایتت با HTTP معمولی (پورت ۸۰) در دسترسه (چون فرآیند تایید مالکیت دامنه از همین مسیر انجام میشه). فرض می‌کنیم از سناریوی ۱، یه فایل کانفیگ مثل این داری:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name mysite.com www.mysite.com;

    root /var/www/mysite.com/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

مطمئن شو `http://mysite.com` از بیرون (از مرورگر واقعی، نه با `/etc/hosts`) قابل بازه.

## قدم ۴: گرفتن و نصب گواهی SSL (به‌صورت کاملاً خودکار)

```bash
sudo certbot --nginx -d mysite.com -d www.mysite.com
```

- **`--nginx`**: به Certbot می‌گه از پلاگین Nginx استفاده کن (یعنی خودش کانفیگ رو هم پیدا و ویرایش کنه).
- **`-d mysite.com -d www.mysite.com`**: دامنه‌هایی که می‌خوای گواهی براشون صادر بشه (می‌تونی چندتا `-d` پشت‌سرهم بذاری).

بعد از اجرای این دستور، Certbot چند تا سوال می‌پرسه:
1. **ایمیلت رو می‌خواد** (برای اطلاع‌رسانی‌های مهم، مثل نزدیک شدن تاریخ انقضا).
2. **موافقت با قوانین** Let's Encrypt.
3. **آیا می‌خوای HTTP رو خودکار به HTTPS ریدایرکت کنه؟** — معمولاً باید "بله" رو انتخاب کنی (که در بخش بعد دقیق‌تر توضیح می‌دیم چرا).

اگه همه چیز موفق باشه، پیامی شبیه این می‌بینی:

```
Congratulations! You have successfully enabled HTTPS on
https://mysite.com and https://www.mysite.com
```

## قدم ۵: چه تغییری در فایل کانفیگ افتاد؟

بیایید ببینیم Certbot چیکار کرده. فایل کانفیگت رو دوباره باز کن:

```bash
sudo nano /etc/nginx/sites-available/mysite.com
```

حالا باید چیزی شبیه این ببینی (Certbot خودش این تغییرات رو اعمال کرده):

```nginx
server {
    server_name mysite.com www.mysite.com;

    root /var/www/mysite.com/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/mysite.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mysite.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparam.pem;
}

server {
    if ($host = www.mysite.com) {
        return 301 https://$host$request_uri;
    }

    if ($host = mysite.com) {
        return 301 https://$host$request_uri;
    }

    listen 80;
    listen [::]:80;
    server_name mysite.com www.mysite.com;
    return 404;
}
```

بیایید تیکه‌های جدید رو توضیح بدیم:

- **`listen 443 ssl;`**: علاوه بر پورت ۸۰ (که قبلاً داشتیم)، حالا روی پورت ۴۴۳ (پورت استاندارد HTTPS) هم گوش می‌ده، و مشخص می‌کنه این پورت با SSL کار کنه.
- **`ssl_certificate`**: مسیر فایل گواهی SSL (شامل کلید عمومی و زنجیره اعتماد).
- **`ssl_certificate_key`**: مسیر کلید خصوصی گواهی — این فایل باید کاملاً محرمانه بمونه.
- **بلوک `server` دوم**: این یه بلوک جدیده که Certbot خودش اضافه کرده، مخصوص ریدایرکت. هر درخواستی که با HTTP (پورت ۸۰) بیاد، با کد وضعیت `301` (ریدایرکت دائمی) به نسخه HTTPS همون آدرس فرستاده میشه.

> **نکته:** فایل‌های گواهی توی `/etc/letsencrypt/live/mysite.com/` ذخیره می‌شن. هیچ‌وقت نباید مستقیم این فایل‌ها رو دستی جابه‌جا یا ویرایش کنی؛ همیشه از طریق دستورات Certbot مدیریتشون کن.

## قدم ۶: تست نهایی

```bash
sudo nginx -t
sudo systemctl reload nginx
```

(معمولاً Certbot خودش این کارو انجام می‌ده، ولی چک کردنش ضرری نداره.)

حالا `https://mysite.com` رو باز کن. باید یه قفل کوچیک (🔒) کنار آدرس، توی مرورگرت ببینی — یعنی سایتت الان امنه.

---

## قدم ۷: تمدید خودکار گواهی (خیلی مهم!)

گواهی‌های Let's Encrypt فقط **۹۰ روز** اعتبار دارن (برخلاف گواهی‌های تجاری که معمولاً یک سال یا بیشترن). این عمداً کوتاهه تا امنیت کلی بالاتر بره. ولی خبر خوب اینه که Certbot خودش یه مکانیزم تمدید خودکار (Auto-Renewal) نصب می‌کنه.

بررسی کن که این مکانیزم فعاله:

```bash
sudo systemctl status certbot.timer
```

اگه `active` بود، یعنی به‌صورت خودکار (معمولاً روزی دو بار) چک می‌کنه که آیا گواهی‌هات به تاریخ انقضا نزدیک شدن (کمتر از ۳۰ روز مونده)، و اگه بله، خودکار تمدیدشون می‌کنه.

می‌تونی خودت هم فرآیند تمدید رو **بدون اینکه واقعاً چیزی تغییر کنه** تست کنی (Dry Run):

```bash
sudo certbot renew --dry-run
```

اگه این دستور بدون خطا تموم بشه، یعنی مکانیزم تمدید سالمه.

---

## نکته پیشرفته: چرا بلوک ریدایرکت به‌جای `if` از این روش استفاده کرده؟

یادته در فصل ۹ گفتیم استفاده از `if` توی `location` می‌تونه مشکل‌ساز باشه؟ خب، اینجا Certbot از `if` **بیرون** از `location` (مستقیم توی `server`) استفاده کرده که حالت امن‌تریه. با این حال، توی سناریوی بعدی (ریدایرکت HTTP به HTTPS)، یه روش تمیزتر و رایج‌تر رو هم نشونت می‌دیم که معمولاً به‌جای این روش پیشنهاد میشه.

---

## عیب‌یابی رایج

### خطای "Could not connect to X" یا "Challenge failed"

معمولاً یعنی:
1. دامنه هنوز درست به IP سرور اشاره نمی‌کنه (DNS Propagation ممکنه چند ساعت طول بکشه).
2. فایروال پورت ۸۰ رو بسته (فصل ۳ رو یادت باشه: `sudo ufw allow 'Nginx Full'`).
3. سایت با HTTP معمولی هم قبلش کار نمی‌کرده.

برای چک کردن اینکه دامنه درست تنظیم شده:

```bash
dig mysite.com +short
```

این باید IP سرورت رو برگردونه. اگه چیز دیگه‌ای یا هیچی برنگردوند، مشکل از تنظیمات DNS ـه، نه Nginx.

---

## خلاصه این سناریو

- نصب: `sudo apt install certbot python3-certbot-nginx -y`
- گرفتن و نصب خودکار گواهی: `sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com`
- Certbot خودش فایل کانفیگ رو ویرایش می‌کنه: پورت ۴۴۳ + مسیر گواهی‌ها + ریدایرکت خودکار.
- گواهی‌ها هر ۹۰ روز باید تمدید بشن؛ Certbot این کارو خودکار (با `certbot.timer`) انجام می‌ده.
- برای تست تمدید: `sudo certbot renew --dry-run`

---

**سناریو قبلی:** [۰۴ - Load Balancing](./04-load-balancing.md)
**سناریو بعدی:** [۰۶ - ریدایرکت HTTP به HTTPS و www به non-www](./06-redirects.md)



<br><br>
<br><br>

## جایگزین Let's Encrypt — گواهی SSL محلی و معتبر با mkcert

این مهم‌ترین بخش این فایله. سناریوی ۵ بخش پایه (Certbot) روی PC شخصی کار نمی‌کنه. راه‌حل استاندارد برای این مشکل، ابزاری به اسم mkcert هست.

## تفاوت با Let's Encrypt
- ا Let's Encrypt: یه گواهی که توسط یه مرجع صدور گواهی عمومی و شناخته‌شده امضا میشه؛ هر مرورگری در دنیا بهش اعتماد می‌کنه؛ ولی نیاز به دامنه واقعی و تایید از طریق اینترنت داره.
- ا mkcert: یه گواهی که توسط یه مرجع صدور گواهی محلی و ساختگی امضا میشه که خودت (با یه دستور ساده) به لیست گواهی‌های مورد اعتماد سیستم/مرورگرت اضافه می‌کنی. نتیجه: مرورگر خودت بدون هیچ هشدار امنیتی قبولش می‌کنه، ولی این گواهی فقط روی سیستم خودت معتبره (که برای تست لوکال  دقیقاً همون چیزیه که لازم داریم).


نصب mkcert

```bash
sudo apt install libnss3-tools -y
curl -JLO "https://dl.filippo.io/mkcert/latest?for=linux/amd64"
chmod +x mkcert-v*-linux-amd64
sudo mv mkcert-v*-linux-amd64 /usr/local/bin/mkcert
```


ساختن و نصب مرجع گواهی محلی (فقط یک‌بار لازمه)

```bash
mkcert -install
```
این دستور یه Certificate Authority (CA) محلی می‌سازه و به فروشگاه گواهی‌های سیستم و مرورگرهای نصب‌شده اضافه می‌کنه — از این لحظه، هر گواهی که با این CA امضا کنی، مرورگرت بدون هشدار قبولش می‌کنه.

صدور گواهی برای دامنه محلی‌مون

```bash
mkdir -p ~/local-certs && cd ~/local-certs
mkcert mtapp.example.com localhost 127.0.0.1 ::1
```


خروجی، دو فایل تولید می‌کنه:
``` text
myapp.example.com+3.pem       (گواهی)
myapp.example.com+3-key.pem   (کلید خصوصی)
```
استفاده در Nginx — دقیقاً جایگزین Certbot


کلید هارو به یک جای امن منتقل میکنیم :

```bash 
sudo mkdir -p /etc/nginx/local-ssl
sudo cp ~/local-certs/myapp.example.com+3.pem /etc/nginx/local-ssl/
sudo cp ~/local-certs/myapp.example.com+3-key.pem /etc/nginx/local-ssl/
```


``` nginx
server {
    listen 443 ssl;
    server_name myapp.example.com;

    ssl_certificate /etc/nginx/local-ssl/myapp.example.com+3.pem;
    ssl_certificate_key /etc/nginx/local-ssl/myapp.example.com+3-key.pem;

    root /var/www/myapp.example.com/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80;
    server_name myapp.example.com;
    return 301 https://$host$request_uri;
}
```

حالا https://myapp.example.com رو توی مرورگر باز کن — باید قفل سبز HTTPS رو ببینی، بدون هیچ هشدار امنیتی، دقیقاً مثل یه سایت واقعی. کل سناریوهای ۵ تا ۱۰ بخش پایه (SSL، Redirect، Caching، Rate Limiting، Gzip، Security Headers، HTTP/2) رو می‌تونی عیناً با این گواهی محلی، به‌جای گواهی Certbot، دنبال کنی.