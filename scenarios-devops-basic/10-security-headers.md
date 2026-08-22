# سناریو ۱۰: تنظیم Security Headers پایه (HSTS، X-Frame-Options و...)

## هدف این سناریو

می‌خوایم چند تا Header امنیتی مهم رو به پاسخ‌های سایتمون اضافه کنیم. این Headerها به مرورگر کاربر می‌گن چطور رفتار محافظتی‌تری داشته باشه — مثلاً جلوی حملات رایجی مثل Clickjacking یا XSS رو (تا حدی) بگیره.

## پیش‌نیاز

- سایتی که SSL روش فعاله (سناریوی ۵)، چون بعضی از این Headerها (مثل HSTS) فقط روی HTTPS معنی دارن.

---

## قدم ۱: آشنایی سریع با هر Header (قبل از پیاده‌سازی)

### ۱) `Strict-Transport-Security` (که به اختصار **HSTS** نامیده میشه)

می‌گه به مرورگر: "از این به بعد، **همیشه** فقط از HTTPS برای این دامنه استفاده کن، حتی اگه کاربر اشتباهی `http://` تایپ کنه". این جلوی یه نوع حمله به اسم SSL Stripping رو می‌گیره (که در اون یه مهاجم، ارتباط HTTPS رو به HTTP تنزل می‌ده تا بتونه ترافیک رو بشنوه).

### ۲) `X-Frame-Options`

می‌گه به مرورگر: "اجازه نده این صفحه داخل یه `<iframe>` توی یه سایت دیگه بارگذاری بشه". این جلوی حمله‌ای به اسم **Clickjacking** رو می‌گیره (که در اون یه سایت مخرب، سایت تو رو به‌صورت نامرئی داخل خودش می‌ذاره و کاربر رو فریب می‌ده روی چیزی کلیک کنه که فکر می‌کنه داره یه چیز دیگه می‌زنه).

### ۳) `X-Content-Type-Options`

می‌گه به مرورگر: "دقیقاً به همون `Content-Type` که من اعلام کردم اعتماد کن، خودت حدس نزن (Sniff نکن)". بدون این Header، بعضی مرورگرهای قدیمی‌تر سعی می‌کردن نوع فایل رو خودشون حدس بزنن که می‌تونست باعث اجرای ناخواسته کد بشه (مثلاً یه فایل که قراره فقط متن باشه، اشتباهی به‌عنوان HTML اجرا بشه).

### ۴) `Referrer-Policy`

کنترل می‌کنه چقدر اطلاعات درباره صفحه قبلی (که کاربر ازش لینک خورده) به سایت‌های دیگه فرستاده بشه — برای حفظ حریم خصوصی کاربر.

### ۵) `Content-Security-Policy` (به اختصار **CSP**)

پیچیده‌ترین و قدرتمندترین این Headerهاست. مشخص می‌کنه دقیقاً از کجاها (کدوم دامنه‌ها) اجازه داره اسکریپت، استایل، عکس و... بارگذاری بشه. این خیلی جلوی حملات **XSS (Cross-Site Scripting)** رو می‌گیره. چون تنظیمش بسته به ساختار دقیق هر سایت خیلی فرق می‌کنه (و اگه اشتباه تنظیم بشه، ممکنه بخشی از سایتت از کار بیفته)، اینجا فقط یه نمونه ساده نشون می‌دیم؛ تنظیم دقیقش نیاز به شناخت کامل منابع (فونت، اسکریپت، عکس) سایتت داره.

---

## قدم ۲: پیاده‌سازی

بریم سراغ فایل کانفیگ سایتمون:

```bash
sudo nano /etc/nginx/sites-available/mysite.com
```

داخل بلوک `server` که مربوط به نسخه HTTPS سایته (یادته از سناریوی ۶، اون بلوکیه که `listen 443 ssl;` داره):

```nginx
server {
    listen 443 ssl;
    server_name mysite.com;

    ssl_certificate /etc/letsencrypt/live/mysite.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mysite.com/privkey.pem;

    # --- Security Headers ---
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Content-Security-Policy "default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline';" always;

    root /var/www/mysite.com/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

بیایید هر خط رو با جزئیات ببینیم:

### ا `add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;`
- ا **`max-age=31536000`**: مدت زمان (به ثانیه) که مرورگر باید این قانون (فقط HTTPS) رو به خاطر بسپاره. `31536000` ثانیه دقیقاً برابر ۱ ساله.
- ا **`includeSubDomains`**: این قانون رو برای زیردامنه‌ها (مثل `api.mysite.com`) هم اعمال کن.
- ا **`always`**: در انتهای هر `add_header` که برای امنیت می‌ذاریم، بهتره `always` رو اضافه کنیم — این می‌گه این Header رو حتی برای پاسخ‌های خطا (مثل 404 یا 500) هم اضافه کن، نه فقط پاسخ‌های موفق (200). بدون `always`، رفتار پیش‌فرض Nginx اینه که فقط برای بعضی کدهای وضعیت این Header رو اضافه کنه.

> **هشدار مهم درباره HSTS:** بعد از فعال کردن HSTS، مرورگر برای مدت `max-age` تعیین‌شده، **حتماً** فقط سراغ HTTPS این دامنه می‌ره — حتی اگه بعداً بخوای موقتاً SSL رو غیرفعال کنی، کاربرهایی که قبلاً این Header رو دیدن، نمی‌تونن (تا پایان اون مدت) نسخه HTTP رو ببینن. برای همین توصیه میشه اول با یه `max-age` کوتاه (مثلاً چند دقیقه) تست کنی، و بعد از مطمئن شدن که همه‌چی درست کار می‌کنه، به یک سال افزایشش بدی.

### `add_header X-Frame-Options "SAMEORIGIN" always;`
مقدار `SAMEORIGIN` می‌گه: "این صفحه فقط می‌تونه داخل یه `iframe` که از **همون دامنه** خودمه بارگذاری بشه، نه هیچ دامنه دیگه‌ای". اگه اصلاً نمی‌خوای سایتت هیچ‌وقت داخل iframe بره، می‌تونی به‌جاش `DENY` بذاری.

### `add_header X-Content-Type-Options "nosniff" always;`
همیشه همین مقدار (`nosniff`) رو داره؛ گزینه دیگه‌ای نداره.

### `add_header Referrer-Policy "strict-origin-when-cross-origin" always;`
این یه مقدار متعادل و رایجه که هم حریم خصوصی رو تا حدی حفظ می‌کنه، هم اطلاعات لازم برای آنالیتیکس رو نگه می‌داره.

### `add_header Content-Security-Policy "..." always;`
مثالی که نوشتیم می‌گه:
- ا `default-src 'self'`: به‌طور پیش‌فرض، فقط از همین دامنه خودمون اجازه بارگذاری منابع داریم.
- ا `img-src 'self' data:`: عکس‌ها می‌تونن از همین دامنه، یا به‌صورت Base64 مستقیم داخل کد (`data:`) بیان.
- ا `style-src 'self' 'unsafe-inline'`: استایل‌ها از همین دامنه، یا حتی به‌صورت Inline (مستقیم داخل تگ HTML) مجازن.

> **نکته مهم:** این نمونه CSP خیلی ساده‌ست. اگه سایتت از CDNهای خارجی (مثل Google Fonts، فایل‌های jQuery از CDN، یا اسکریپت آنالیتیکس) استفاده می‌کنه، باید اون دامنه‌ها رو صریحاً به لیست‌های مربوطه اضافه کنی، وگرنه اون منابع بارگذاری نمیشن و سایتت خراب به‌نظر می‌رسه. توصیه میشه اول با ابزار Developer Tools مرورگر (تب Console) چک کنی که آیا CSP داره چیزی رو مسدود می‌کنه.

## قدم ۳: تست و اعمال

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## قدم ۴: تست کردن که Headerها اضافه شدن

```bash
curl -I https://mysite.com
```

باید توی خروجی، همه پنج Headeری که تعریف کردیم رو ببینی.

### روش بهتر: ابزار آنلاین تست امنیت

می‌تونی از سایت‌هایی مثل `securityheaders.com` استفاده کنی (آدرس سایتت رو بهش می‌دی و یه گزارش کامل با نمره‌دهی از وضعیت Security Headerهات بهت می‌ده). این ابزارها رایگان و خیلی مفیدن برای دیدن که آیا چیزی رو فراموش کردی یا نه.

---

## قدم ۵: انتقال به یه Snippet قابل استفاده مجدد (بهترین شیوه)

اگه چند تا سایت مختلف داری و می‌خوای همه‌شون همین Security Headerها رو داشته باشن، به‌جای کپی-پیست کردن توی هر فایل، یادته از فصل ۴ که پوشه `snippets` رو معرفی کردیم؟ این دقیقاً همون‌جاییه که باید استفاده بشه:

```bash
sudo nano /etc/nginx/snippets/security-headers.conf
```

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

و بعد، توی هر فایل کانفیگ سایتی که می‌خوای این Headerها رو داشته باشه، فقط یه خط اضافه می‌کنی:

```nginx
server {
    listen 443 ssl;
    server_name mysite.com;

    include snippets/security-headers.conf;

    # ... بقیه تنظیمات
}
```

این کار باعث میشه اگه بعداً بخوای یه Header رو تغییر بدی، فقط کافیه یه فایل (`security-headers.conf`) رو ویرایش کنی، نه اینکه بری سراغ تک‌تک فایل‌های همه سایت‌هات.

---

## خلاصه این سناریو

| Header | کارکرد |
|---|---|
| `Strict-Transport-Security` | اجبار به استفاده همیشگی از HTTPS |
| `X-Frame-Options` | جلوگیری از Clickjacking |
| `X-Content-Type-Options` | جلوگیری از حدس اشتباه نوع فایل توسط مرورگر |
| `Referrer-Policy` | کنترل اطلاعات ارسالی درباره صفحه قبلی |
| `Content-Security-Policy` | کنترل دقیق منابع مجاز برای بارگذاری (قوی‌ترین در برابر XSS) |

- همیشه `always` رو در انتهای `add_header` بذار تا حتی برای پاسخ‌های خطا هم اعمال بشه.
- برای استفاده مجدد بین چند سایت، از `snippets` استفاده کن.
- ا CSP رو با احتیاط تنظیم کن؛ ممکنه چیزی از سایتت رو مسدود کنه اگه دقیق تنظیم نشده باشه.

---

**سناریو قبلی:** [۰۹ - Gzip Compression](./09-gzip-compression.md)
**سناریو بعدی:** [۱۱ - مانیتورینگ و عیب‌یابی خطاهای رایج](./11-monitoring-troubleshooting.md)
