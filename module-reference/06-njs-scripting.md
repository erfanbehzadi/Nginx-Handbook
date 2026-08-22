# رفرنس ماژول ۶: آشنایی با NJS (اسکریپت‌نویسی جاوااسکریپت داخل Nginx)

## هدف این فایل

تا الان هرچی منطق شرطی نوشتیم (با `if`, `map`, `split_clients`)، محدود به قابلیت‌های از پیش تعریف‌شده خود Nginx بود. گاهی این کافی نیست و به منطق واقعاً سفارشی نیاز داری. **NJS** (مخفف Nginx JavaScript) یه زیرپروژه رسمی خود تیم Nginx هست که یه زیرمجموعه از جاوااسکریپت رو مستقیم داخل کانفیگ Nginx قابل‌اجرا می‌کنه.

## چرا NJS، نه یه زبان اسکریپتی دیگه؟

ممکنه بپرسی چرا مستقیم Python یا یه زبان دیگه رو داخل Nginx اجرا نمی‌کنن. جواب: NJS به‌طور خاص برای **سازگاری کامل با مدل Event-Driven و غیرمسدودکننده (Non-blocking)** خود Nginx طراحی شده (یادته از فصل ۲ و ۸؟). اگه یه زبان عمومی با عملیات مسدودکننده (Blocking) داخل Nginx اجرا بشه، می‌تونه کل مدل کارایی بالای Nginx رو خراب کنه. NJS این محدودیت رو نداره چون دقیقاً برای همین محیط ساخته شده.

---

## قدم ۱: نصب ماژول NJS

```bash
sudo apt install libnginx-mod-http-js -y
```

## قدم ۲: بارگذاری ماژول و نوشتن اولین اسکریپت

```nginx
load_module modules/ngx_http_js_module.so;

http {
    js_path "/etc/nginx/njs/";
    js_import utils from utils.js;

    server {
        location /greet {
            js_content utils.greet;
        }
    }
}
```

```bash
sudo mkdir -p /etc/nginx/njs
sudo nano /etc/nginx/njs/utils.js
```

```javascript
function greet(r) {
    r.return(200, "سلام از NJS! متغیر Host شما: " + r.headersIn.Host);
}

export default { greet };
```

بذارید توضیح بدیم:
- ا **`js_import utils from utils.js;`**: فایل جاوااسکریپت رو import می‌کنه (شبیه import کردن یه ماژول در Node.js).
- ا **`js_content utils.greet;`**: می‌گه برای این `location`، به‌جای پردازش معمولی Nginx، تابع `greet` از فایل import‌شده رو اجرا کن.
- ا **`r`** (پارامتر تابع): یه شیء نماینده درخواست HTTPه — دقیقاً مثل شیء Request در Express.js یا Flask؛ از طریقش به Header ها (`r.headersIn`)، متغیرها (`r.variables`)، و متد `r.return()` برای فرستادن پاسخ دسترسی داری.

## قدم ۳: کاربرد رایج‌تر — منطق پیچیده که با `map` قابل بیان نیست

فرض کن می‌خوای بر اساس یه محاسبه پیچیده (نه فقط یه نگاشت ساده) تصمیم بگیری — مثلاً بررسی امضای دیجیتال یه Header سفارشی:

```javascript
function validateSignature(r) {
    const signature = r.headersIn['X-Signature'];
    const timestamp = r.headersIn['X-Timestamp'];
    const secret = "my-secret-key";

    const now = Math.floor(Date.now() / 1000);
    if (Math.abs(now - timestamp) > 300) {
        r.return(403, "درخواست منقضی شده");
        return;
    }

    const expected = computeHmac(timestamp + r.uri, secret);
    if (signature !== expected) {
        r.return(403, "امضای نامعتبر");
        return;
    }

    r.internalRedirect("@backend");
}

export default { validateSignature };
```

این دقیقاً همون نوع منطقیه که با `secure_link` (سناریوی پیشرفته ۶) یه نسخه محدودتر و از پیش تعریف‌شده‌اش رو دیدیم؛ با NJS می‌تونی فرمول کاملاً دلخواه خودت رو (نه فقط MD5 ساده) پیاده کنی.

## قدم ۴: NJS برای تغییر Header ها و بدنه درخواست/پاسخ

```javascript
function addCustomHeader(r) {
    r.headersOut['X-Powered-By'] = 'Nginx+NJS';
}

function filterResponseBody(r, data, flags) {
    // پردازش تدریجی بدنه پاسخ، قطعه‌قطعه (Streaming)
    r.sendBuffer(data.replace(/secret_word/g, '***'), flags);
}

export default { addCustomHeader, filterResponseBody };
```

این نوع پردازش (تغییر بدنه پاسخ به‌صورت Streaming) کاری هست که `sub_filter` (فایل ۱ همین بخش رفرنس) هم انجام می‌ده، ولی محدود به Find & Replace ساده‌ست؛ NJS اجازه منطق دلخواه (مثل Regex پیچیده، یا شرط‌های وابسته به موقعیت) رو می‌ده.

---

## قدم ۵: محدودیت‌های مهم NJS (که باید بدونی)

1. ا **NJS یه زیرمجموعه از جاوااسکریپته، نه کامل**: خیلی از قابلیت‌های جدید ES6+ یا کتابخونه‌های Node.js داخلش کار نمی‌کنن. مستندات رسمی NJS (که جدا از مستندات اصلی Nginx هست) دقیقاً مشخص می‌کنه چه بخشی از جاوااسکریپت پشتیبانی میشه.
2. **بدون I/O مسدودکننده**: نمی‌تونی مستقیم یه فایل بخونی یا یه کوئری دیتابیس مسدودکننده بزنی؛ برای درخواست‌های خارجی، باید از توابع async مخصوص NJS (مثل `ngx.fetch` که مشابه `fetch` مرورگره) استفاده کنی.
3. **کارایی کمتر از C**: چون NJS یه لایه تفسیرشده (Interpreted) روی هسته C نوشته‌شده Nginx هست، برای عملیات‌های خیلی سنگین و پرتکرار، کندتر از Directiveهای بومی Nginzه. برای منطق ساده (مثل چیزی که `map` هم می‌تونست انجام بده)، همیشه اول `map`/`split_clients` رو در نظر بگیر؛ NJS رو برای وقتی نگه دار که واقعاً به منطق برنامه‌نویسی واقعی نیاز داری.

---

## قدم ۶: مثال کاربردی نهایی — استفاده از NJS برای اعتبارسنجی JWT ساده

یکی از رایج‌ترین کاربردهای واقعی NJS (که در سناریوی پیشرفته ۸ با `auth_request` یه راه‌حل جایگزین‌ش رو دیدیم)، بررسی سبک توکن JWT، بدون نیاز به یه سرویس احراز هویت جدا:

```javascript
function verifyJWT(r) {
    const authHeader = r.headersIn['Authorization'];
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
        r.return(401, "توکن یافت نشد");
        return;
    }

    const token = authHeader.substring(7);
    const parts = token.split('.');
    if (parts.length !== 3) {
        r.return(401, "فرمت توکن نامعتبر");
        return;
    }

    // در پروژه واقعی، اینجا امضای توکن با کتابخونه رمزنگاری بررسی میشه
    r.internalRedirect("@backend");
}

export default { verifyJWT };
```

> برای اعتبارسنجی **کامل و امن** JWT (شامل بررسی امضای رمزنگاری‌شده)، معمولاً یا از قابلیت JWT در **NGINX Plus** استفاده میشه (که در سناریوی پیشرفته ۴ به‌عنوان محدودیت‌های نسخه رایگان اشاره کردیم)، یا همون الگوی `auth_request` به یه سرویس بکند واقعی (Python/Go) که در سناریوی پیشرفته ۸ دیدیم، ترجیح داده میشه — چون پیاده‌سازی صحیح و امن رمزنگاری JWT داخل NJS، پیچیدگی و ریسک قابل‌توجهی داره.

---

## خلاصه این فایل

- ا NJS اجازه می‌ده منطق جاوااسکریپت سفارشی، مستقیم داخل Nginx اجرا بشه — برای مواردی که `map`/`split_clients`/`if` کافی نیستن.
- نصب با `libnginx-mod-http-js`؛ فایل‌های `.js` جدا نوشته و با `js_import` بارگذاری میشن.
- کاربردهای رایج: منطق اعتبارسنجی سفارشی، تغییر Header/بدنه پاسخ به‌صورت پویا، محاسبات پیچیده‌تر از یه نگاشت ساده.
- محدودیت‌ها: زیرمجموعه‌ای از جاوااسکریپت (نه کامل)، بدون I/O مسدودکننده، کندتر از Directiveهای بومی برای عملیات سنگین.
- برای منطق ساده، همیشه اول `map` رو در نظر بگیر؛ NJS رو برای منطق واقعاً پیچیده نگه دار.

---

**فایل قبلی:** [۰۵ - ماژول Mail Proxy](./05-mail-proxy-module.md)
**فایل بعدی:** [۰۷ - ماژول‌های Stream پیشرفته: ssl_preread و proxy_protocol](./07-advanced-stream-modules.md)
