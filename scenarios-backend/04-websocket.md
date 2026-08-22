# سناریو بکند ۴: تنظیم پشتیبانی از WebSocket

## هدف این سناریو

اگه اپلیکیشنت قابلیت‌های Real-time داره (مثل چت زنده، اعلان‌های لحظه‌ای، داشبورد آنلاین)، احتمالاً از **WebSocket** استفاده می‌کنه. می‌خوایم یاد بگیریم چرا WebSocket با Reverse Proxy معمولی که تا الان دیدیم فرق داره، و چطور Nginx رو براش درست تنظیم کنیم.

## مفهوم سریع: WebSocket چیه و چرا با HTTP معمولی فرق داره؟

توی مدل معمولی HTTP که در فصل ۱ دیدیم، ارتباط همیشه به این شکله: کاربر درخواست می‌فرسته، سرور جواب می‌ده، **اتصال بسته میشه**. برای هر تعامل جدید، باید یه درخواست جدید بفرستی.

ا **WebSocket** این الگو رو می‌شکنه: یه اتصال HTTP معمولی شروع میشه، ولی بعد یه فرآیندی به اسم **"Upgrade"** اتفاق میفته که این اتصال رو از HTTP معمولی به یه کانال ارتباطی **دوطرفه و همیشه-باز** (Full-Duplex) تبدیل می‌کنه. از این لحظه، هم سرور هم کلاینت می‌تونن **در هر لحظه** بدون اینکه منتظر درخواست جدید باشن، برای هم پیام بفرستن — دقیقاً چیزی که برای چت زنده یا اعلان‌های لحظه‌ای لازمه.

---

## قدم ۱: چرا Reverse Proxy معمولی WebSocket رو خراب می‌کنه؟

به‌طور پیش‌فرض، Nginx (مثل هر Reverse Proxی معمولی) فرض می‌کنه هر اتصال، یه چرخه ساده "درخواست → پاسخ → بسته شدن" هست. اگه بدون تنظیمات اضافه سعی کنی WebSocket رو proxy کنی، اتصال درست برقرار نمیشه یا خیلی زود قطع میشه — چون Nginx نمی‌دونه باید این اتصال رو **باز نگه داره** و اجازه بده ترافیک دوطرفه از هر دو سمت (نه فقط سمت کلاینت) عبور کنه.

## قدم ۲: پیکربندی صحیح

فرض کن یه اپلیکیشن (فرقی نداره Python با کتابخونه‌ای مثل `websockets` یا Django Channels، یا Go با یه کتابخونه مثل Gorilla WebSocket) داری که هم مسیرهای HTTP معمولی و هم یه مسیر WebSocket (مثلاً `/ws/`) داره:

```bash
sudo nano /etc/nginx/sites-available/realtime.example.com
```

```nginx
server {
    listen 80;
    server_name realtime.example.com;

    # مسیرهای HTTP معمولی
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # مسیر مخصوص WebSocket
    location /ws/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

بذارید تک‌تک این Directiveهای جدید رو دقیق توضیح بدیم:

### `proxy_http_version 1.1;`

به‌طور پیش‌فرض، Nginx وقتی به بکند وصل میشه از HTTP/1.0 استفاده می‌کنه (که مربوط به سازگاری تاریخیه). ولی مکانیزم Upgrade که WebSocket بهش نیاز داره، فقط در **HTTP/1.1** تعریف شده. پس این خط اجباریه.

### `proxy_set_header Upgrade $http_upgrade;`

وقتی کلاینت (مرورگر) می‌خواد یه اتصال WebSocket شروع کنه، یه Header به اسم `Upgrade: websocket` می‌فرسته که می‌گه "می‌خوام این اتصال رو از HTTP معمولی به WebSocket ارتقا بدم". ما این Header رو (که به‌عنوان متغیر `$http_upgrade` در دسترسمونه، طبق الگوی `$http_` که در فصل ۹ دیدیم) عیناً به بکند پاس می‌دیم تا بکند هم بفهمه این یه درخواست WebSocket هست.

### `proxy_set_header Connection "upgrade";`

ا Header همراه `Upgrade` که تایید می‌کنه این یه درخواست ارتقای اتصاله. برخلاف `Upgrade` که مقدارش رو مستقیم از کلاینت گرفتیم، اینجا مستقیم مقدار ثابت `"upgrade"` رو می‌نویسیم چون این همیشه همینه.

### `proxy_read_timeout 3600s;` و `proxy_send_timeout 3600s;`

یادته از سناریوی ۱۱ بخش پایه (خطای 504) گفتیم مقدار پیش‌فرض Timeout معمولاً ۶۰ ثانیه‌ست؟ برای WebSocket این مشکل‌سازه چون یه اتصال WebSocket ممکنه **ساعت‌ها** باز بمونه (مثلاً یه کاربر که چت باز گذاشته ولی چیزی نمی‌فرسته). اگه Timeout رو افزایش ندیم، Nginx بعد از ۶۰ ثانیه بی‌فعالیتی، اتصال رو خودکار قطع می‌کنه. اینجا این مقدار رو به ۱ ساعت (۳۶۰۰ ثانیه) افزایش دادیم؛ بسته به نیاز پروژه‌ات می‌تونی این عدد رو بازم بیشتر یا کمتر کنی.

---

## قدم ۳: نسخه کامل‌تر — استفاده از `map` برای پشتیبانی همزمان از HTTP معمولی و WebSocket در یک location

یه الگوی رایج‌تر و تمیزتر (به‌جای تعریف دستی `Connection: upgrade` که فقط برای WebSocket درست کار می‌کنه، ولی برای درخواست‌های HTTP معمولی که به همون مسیر میان مشکل‌ساز میشه)، استفاده از `map` هست:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name realtime.example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
    }
}
```

این `map` می‌گه: اگه Header `Upgrade` توسط کلاینت فرستاده شده بود (یعنی این یه درخواست WebSocket واقعیه)، مقدار `Connection` رو `upgrade` بذار؛ اگه خالی بود (یه درخواست HTTP معمولیه)، مقدار `Connection` رو `close` بذار (رفتار عادی HTTP). این باعث میشه بتونی **همون یه `location`** رو هم برای درخواست‌های معمولی، هم برای WebSocket استفاده کنی، بدون نیاز به مسیرهای جدا.

---

## قدم ۴: تست و اعمال

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## قدم ۵: تست کردن اتصال WebSocket

ساده‌ترین راه تست، از کنسول جاوااسکریپت مرورگر:

```javascript
const socket = new WebSocket('wss://realtime.example.com/ws/');

socket.onopen = () => console.log('اتصال برقرار شد!');
socket.onmessage = (event) => console.log('پیام دریافت شد:', event.data);
socket.onerror = (error) => console.log('خطا:', error);
```

اگه توی Console پیام "اتصال برقرار شد!" رو دیدی، یعنی Nginx داره درست ارتقای اتصال رو مدیریت می‌کنه.

> توجه کن که برای HTTPS، آدرس WebSocket با `wss://` (نه `ws://`) شروع میشه — دقیقاً مثل رابطه `http://` و `https://`.

---

## خلاصه این سناریو

- ا WebSocket نیاز به **Upgrade** اتصال از HTTP معمولی به یه کانال دوطرفه دائمی داره.
- سه Directive کلیدی: `proxy_http_version 1.1;`, `proxy_set_header Upgrade $http_upgrade;`, `proxy_set_header Connection "upgrade";`
- ا Timeout رو حتماً افزایش بده (`proxy_read_timeout`, `proxy_send_timeout`) چون اتصالات WebSocket ممکنه طولانی باز بمونن.
- برای پشتیبانی همزمان HTTP معمولی و WebSocket در یک `location`، از `map` روی `$http_upgrade` استفاده کن.


![se](./assets/4.png)

---

**سناریو قبلی:** [۰۳ - سرو فایل استاتیک/مدیا](./03-static-media-serving.md)
**سناریو بعدی:** [۰۵ - مدیریت Timeout ها و بافرها](./05-timeouts-buffers.md)
