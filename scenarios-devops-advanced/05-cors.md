# سناریو پیشرفته ۵: تنظیم CORS در سطح Nginx

## هدف این سناریو

می‌خوایم یاد بگیریم **CORS** چیه، چرا اصلاً مرورگرها همچین محدودیتی دارن، و چطور می‌تونیم اون رو در سطح Nginx (به‌جای کد اپلیکیشن) به‌درستی تنظیم کنیم. این سناریو برای وقتیه که فرانت‌اند (مثلاً یه اپ React که روی `app.example.com` هست) می‌خواد با یه API (روی `api.example.com`) صحبت کنه — یعنی **دامنه‌های متفاوت**.

---

## قدم ۱: CORS چیه و چرا وجود داره؟

ا **CORS** مخفف **Cross-Origin Resource Sharing** هست. مرورگرها به‌طور پیش‌فرض، یه قانون امنیتی به اسم **Same-Origin Policy** دارن: یه صفحه وب که از دامنه A بارگذاری شده، **نمی‌تونه** به‌صورت خودکار (با جاوااسکریپت، از طریق `fetch` یا `XMLHttpRequest`) به دامنه B درخواست بفرسته و جوابش رو بخونه — مگراینکه دامنه B صریحاً اجازه بده.

این قانون برای امنیته: بدون اون، یه سایت مخرب می‌تونست از طرف تو، بدون اطلاعت، به بانکت یا ایمیلت درخواست بفرسته (چون مرورگرت کوکی‌های ورودی تو رو خودکار می‌فرسته).

ا **CORS** دقیقاً مکانیزمیه که به دامنه B اجازه می‌ده صریحاً بگه: "من به دامنه A اجازه می‌دم به من درخواست بده".

### چه زمانی به این سناریو نیاز داری؟

اگه فرانت‌اند و بکندت روی **همون دامنه** هستن (مثلاً هر دو زیر `example.com`، یا Nginx جلوی هردو هست و مسیرها رو تفکیک می‌کنه مثل `/api/`)، اصلاً به CORS نیاز نداری، چون از دید مرورگر، همه‌چیز از یه دامنه میاد. CORS **فقط** وقتی لازمه که فرانت و بکند واقعاً روی **دامنه‌های متفاوت** (یا حتی پورت‌های متفاوت روی همون دامنه) هستن.

---

## قدم ۲: نحوه کار CORS — دو نوع درخواست

### درخواست‌های ساده (Simple Requests)

برای درخواست‌های ساده (مثل `GET` بدون Header سفارشی)، مرورگر مستقیم درخواست رو می‌فرسته، و فقط بعد از گرفتن جواب، چک می‌کنه که آیا Header مناسب (`Access-Control-Allow-Origin`) توی پاسخ هست یا نه. اگه نبود، مرورگر جواب رو **از کد جاوااسکریپت مخفی می‌کنه** (هرچند خود درخواست واقعاً به سرور رسیده و پردازش شده — این نکته مهمیه: CORS جلوی *رسیدن* درخواست به سرور رو نمی‌گیره، فقط جلوی *خوندن جواب* توسط کد جاوااسکریپت رو).

### درخواست‌های Preflight (پیش‌بررسی)

برای درخواست‌های پیچیده‌تر (مثل `POST` با `Content-Type: application/json`، یا هر درخواستی با Header سفارشی مثل `Authorization`)، مرورگر **قبل از** فرستادن درخواست اصلی، یه درخواست جداگانه با متد `OPTIONS` می‌فرسته که می‌پرسه: "آیا اجازه دارم این نوع درخواست رو بفرستم؟" این رو **Preflight Request** می‌گن. فقط اگه جواب این preflight مثبت باشه، مرورگر درخواست اصلی رو می‌فرسته.

---

## قدم ۳: پیاده‌سازی در Nginx

فرض کن API روی `api.example.com` هست و باید به فرانت‌اند روی `app.example.com` اجازه دسترسی بدیم:

```bash
sudo nano /etc/nginx/sites-available/api.example.com
```

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    location / {
        # پاسخ به درخواست Preflight (متد OPTIONS)
        if ($request_method = OPTIONS) {
            add_header Access-Control-Allow-Origin "https://app.example.com" always;
            add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
            add_header Access-Control-Allow-Headers "Authorization, Content-Type" always;
            add_header Access-Control-Max-Age 86400;
            add_header Content-Length 0;
            add_header Content-Type text/plain;
            return 204;
        }

        # Headerهای CORS برای درخواست‌های واقعی (غیر از Preflight)
        add_header Access-Control-Allow-Origin "https://app.example.com" always;
        add_header Access-Control-Allow-Credentials "true" always;

        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
    }
}
```

بیایید هر بخش رو توضیح بدیم:

### مدیریت درخواست Preflight

```nginx
if ($request_method = OPTIONS) {
    ...
    return 204;
}
```

وقتی مرورگر درخواست Preflight (`OPTIONS`) می‌فرسته، ما **اصلاً اون رو به بکند پاس نمی‌دیم** — چون بکند لازم نیست چیزی درباره‌ش بدونه؛ فقط باید بهش جواب مثبت بدیم. `return 204` یعنی "موفق، ولی محتوایی برای برگردوندن نیست" (کد ۲۰۴ دقیقاً برای همین موقعیت‌ها طراحی شده).

> **یادآوری از فصل ۹:** استفاده از `if` توی `location` باید با احتیاط باشه. اینجا استفاده‌مون امنه چون فقط داره یه شرط ساده (متد درخواست) رو چک می‌کنه و مستقیم `return` می‌کنه، که یکی از موارد "امن" استفاده از `if`ه که در مستندات رسمی هم توصیه شده.

### ا Headerهای CORS (توضیح تک‌تک)

- ا **`Access-Control-Allow-Origin "https://app.example.com"`**: می‌گه فقط این دامنه خاص اجازه داره درخواست بده. (می‌تونی `*` هم بذاری که یعنی "هر دامنه‌ای اجازه داره"، ولی این توصیه **نمیشه** مگه API‌ت کاملاً عمومی و بدون هیچ داده حساسه، چون امنیت رو پایین میاره.)
- ا **`Access-Control-Allow-Methods`**: کدوم متدهای HTTP مجازن.
- ا **`Access-Control-Allow-Headers`**: کدوم Headerهای سفارشی، فرانت‌اند مجازه بفرسته (مثل `Authorization` برای توکن‌های احراز هویت).
- ا **`Access-Control-Max-Age 86400`**: نتیجه این Preflight رو تا ۲۴ ساعت (۸۶۴۰۰ ثانیه) کش کن — یعنی مرورگر لازم نیست هر بار قبل از هر درخواست، دوباره Preflight بفرسته.
- ا **`Access-Control-Allow-Credentials "true"`**: اگه فرانت‌اند نیاز داره کوکی یا اطلاعات احراز هویت رو همراه درخواست بفرسته (`credentials: 'include'` در کد جاوااسکریپت)، این Header لازمه. **نکته مهم:** وقتی این مقدار `true` هست، **نمی‌تونی** از `Access-Control-Allow-Origin: *` استفاده کنی؛ باید حتماً یه دامنه مشخص بنویسی (این یه محدودیت امنیتی خود استاندارد CORSه).

## قدم ۴: تست و اعمال

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## قدم ۵: تست کردن CORS

### تست با curl (شبیه‌سازی Preflight)

```bash
curl -X OPTIONS https://api.example.com/users \
  -H "Origin: https://app.example.com" \
  -H "Access-Control-Request-Method: POST" \
  -i
```

باید توی خروجی، کد `204` و Headerهای `Access-Control-*` رو ببینی.

### تست از داخل مرورگر

از کنسول جاوااسکریپت مرورگر (F12 → Console)، وقتی روی `app.example.com` هستی:

```javascript
fetch('https://api.example.com/users')
  .then(res => res.json())
  .then(data => console.log(data));
```

اگه CORS درست تنظیم شده باشه، جواب رو بدون خطا می‌بینی. اگه اشتباه باشه، توی Console یه خطای قرمز مشابه این می‌بینی: `"has been blocked by CORS policy"`.

---

## قدم ۶: ساختن یک نسخه پویا‌تر با چند دامنه مجاز

اگه چند تا فرانت‌اند مختلف داری (مثلاً یه نسخه Production و یه نسخه Staging)، می‌تونی از `map` (که در فصل ۹ دیدیم) استفاده کنی:

```nginx
map $http_origin $cors_origin {
    default "";
    "https://app.example.com" $http_origin;
    "https://staging.example.com" $http_origin;
}

server {
    location / {
        add_header Access-Control-Allow-Origin $cors_origin always;
        # ...
    }
}
```

اینجا `$http_origin` (متغیری که از فصل ۹ می‌دونیم، محتوای Header `Origin` که مرورگر خودکار می‌فرسته رو نگه می‌داره) رو چک می‌کنیم؛ اگه توی لیست مجازها بود، همون مقدار رو برمی‌گردونیم؛ در غیر این صورت، رشته خالی (که یعنی هیچ دامنه‌ای مجاز نیست).

---

## خلاصه این سناریو

- ا CORS فقط وقتی لازمه که فرانت‌اند و بکند روی دامنه‌های (یا پورت‌های) متفاوت باشن.
- درخواست‌های پیچیده (POST با JSON، یا Header سفارشی مثل Authorization)، اول یه درخواست `OPTIONS` (Preflight) می‌فرستن که باید جداگانه جوابش بدیم.
- ا Headerهای کلیدی: `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, `Access-Control-Allow-Credentials`.
- اگه از Credential (کوکی/توکن) استفاده می‌کنی، نمی‌تونی `Allow-Origin: *` بذاری؛ باید دامنه مشخص باشه.
- برای چند دامنه مجاز، از `map` روی `$http_origin` استفاده کن.

---

**سناریو قبلی:** [۰۴ - Access Control](./04-access-control.md)
**سناریو بعدی:** [۰۶ - Secure/Expiring Link](./06-secure-links.md)
