# سناریو ۴: Load Balancing بین چند نمونه از یک اپلیکیشن

## هدف این سناریو

فرض کن اپلیکیشنت ترافیک زیادی می‌گیره و یه نمونه (Instance) ازش کافی نیست. می‌خوایم **چند نسخه** از همون اپلیکیشن رو همزمان اجرا کنیم (روی پورت‌های مختلف)، و Nginx ترافیک ورودی رو بینشون **پخش** کنه.

## پیش‌نیاز

- درک کامل سناریوی ۳ (Reverse Proxy پایه).

---

## قدم ۱: اجرای چند نسخه از اپلیکیشن

از همون اپلیکیشن Node.js سناریوی قبل استفاده می‌کنیم، ولی این بار سه نسخه، روی سه پورت مختلف:

```bash
cd ~/demo-app
nano app.js
```

کمی تغییرش می‌دیم که بفهمیم کدوم نسخه داره جواب می‌ده (پورت رو از متغیر محیطی می‌گیریم):

```javascript
const http = require('http');

const PORT = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end(`سلام! این جواب از نمونه شماره ${PORT} اومده.\n`);
});

server.listen(PORT, '127.0.0.1', () => {
  console.log(`نمونه در حال اجرا روی پورت ${PORT}`);
});
```

حالا سه نسخه رو (در سه ترمینال جدا، یا در پس‌زمینه با `&`) اجرا می‌کنیم:

```bash
PORT=3001 node app.js &
PORT=3002 node app.js &
PORT=3003 node app.js &
```

علامت `&` در انتهای دستور یعنی: این دستور رو در **پس‌زمینه** اجرا کن و کنترل ترمینال رو بلافاصله به من برگردون (که بتونم دستور بعدی رو بزنم بدون اینکه منتظر بمونم).

می‌تونی چک کنی هر سه در حال اجران:

```bash
sudo ss -tulpn | grep node
```

باید سه خط ببینی، برای پورت‌های ۳۰۰۱، ۳۰۰۲، و ۳۰۰۳.

> در دنیای واقعی، به‌جای اجرای دستی با `&`، از ابزارهایی مثل `systemd` (سرویس‌های جدا برای هر نمونه) یا `pm2` (برای Node) یا Gunicorn با چند Worker (برای Python، که در بخش ۴ می‌بینیم) استفاده می‌کنیم که پایدارتر و قابل مدیریت‌ترن.

---

## قدم ۲: تعریف یک Upstream در Nginx

اینجا یه مفهوم جدید معرفی می‌کنیم: بلوک **`upstream`**. این بلوک، لیستی از سرورهای بکند رو تعریف می‌کنه که Nginx باید ترافیک رو بینشون تقسیم کنه.

```bash
sudo nano /etc/nginx/sites-available/myapp.example.com
```

```nginx
upstream myapp_backend {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
}

server {
    listen 80;
    listen [::]:80;

    server_name myapp.example.com;

    location / {
        proxy_pass http://myapp_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

نکات کلیدی:
- بلوک `upstream` باید **بیرون** از `server` تعریف بشه، ولی داخل `http` (یعنی هم‌سطح `server`). معمولاً بالای فایل می‌نویسیمش.
- بهش یه اسم دلخواه می‌دیم (اینجا `myapp_backend`).
- داخلش، لیست سرورهای بکند رو با Directive `server` (توجه: این `server` فرق داره با بلوک `server {}` که برای Virtual Host استفاده می‌شد؛ اینجا فقط یه Directive ساده‌ست) می‌نویسیم.
- توی `location`، به‌جای آدرس مستقیم (`http://127.0.0.1:3000`)، از اسم upstream استفاده می‌کنیم: `proxy_pass http://myapp_backend;`

## قدم ۳: تست و اعمال

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## قدم ۴: تست پخش بار

چند بار پشت سر هم درخواست بفرست:

```bash
curl http://myapp.example.com
curl http://myapp.example.com
curl http://myapp.example.com
curl http://myapp.example.com
curl http://myapp.example.com
curl http://myapp.example.com
```

باید ببینی که جواب‌ها بین "نمونه شماره 3001"، "3002"، و "3003" **به‌نوبت** تغییر می‌کنن. این یعنی Load Balancing داره کار می‌کنه!

---

## قدم ۵: روش‌های مختلف پخش بار (Load Balancing Methods)

به‌طور پیش‌فرض، Nginx از روشی به اسم **Round Robin** استفاده می‌کنه — یعنی دقیقاً به‌نوبت، یکی‌درمیون بین سرورها می‌چرخه (که همین رو الان دیدیم). اما روش‌های دیگه‌ای هم هست:

### ا `least_conn` — کمترین اتصال فعال

```nginx
upstream myapp_backend {
    least_conn;
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
}
```

به‌جای چرخش کورکورانه، Nginx می‌فرسته درخواست جدید رو به سروری که **کمترین تعداد اتصال باز فعلی** رو داره. این وقتی مفیده که بعضی درخواست‌ها ممکنه خیلی طول بکشن (پس یه سرور ممکنه مشغول‌تر از بقیه بشه، حتی اگه تعداد درخواست‌های کلیش کمتر باشه).

### ا `ip_hash` — همیشه یک کاربر رو به یک سرور مشخص بفرست

```nginx
upstream myapp_backend {
    ip_hash;
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
}
```

این روش، بر اساس IP کاربر، همیشه اون کاربر رو به **همون سرور مشخص** می‌فرسته (تا وقتی همون سرور در دسترسه). این برای مواقعی که اپلیکیشنت **Session** (نشست/جلسه ورود کاربر) رو توی حافظه محلی همون سرور نگه می‌داره (نه توی یه دیتابیس مشترک) مفیده — چون اگه کاربر هر بار به یه سرور متفاوت بره، ممکنه Session‌ش گم بشه. به این ویژگی میگن **Session Persistence** یا **Sticky Session**.

> **نکته حرفه‌ای:** راه‌حل بهتر و رایج‌تر از `ip_hash` برای مدیریت Session، اینه که اصلاً Session رو به یه Storage مشترک (مثل Redis) منتقل کنی که همه نمونه‌های اپلیکیشن بهش دسترسی دارن؛ اینطوری اصلاً نیازی به Sticky Session نداری و Load Balancing واقعاً متعادل باقی می‌مونه.

### وزن‌دهی متفاوت به سرورها (`weight`)

اگه یکی از سرورهات قوی‌تره (مثلاً CPU/RAM بیشتری داره)، می‌تونی بار بیشتری بهش بدی:

```nginx
upstream myapp_backend {
    server 127.0.0.1:3001 weight=3;
    server 127.0.0.1:3002 weight=1;
    server 127.0.0.1:3003 weight=1;
}
```

اینجا سرور `3001` تقریباً ۳ برابر بقیه درخواست دریافت می‌کنه.

---

## قدم ۶: چک سلامت سرورها (Passive Health Check)

چیزی که مهمه بدونی: اگه یکی از سرورهای بکند از کار بیفته (کرش کنه)، Nginx به‌طور خودکار (با تنظیمات پیش‌فرض) بعد از چند بار شکست در وصل شدن، اون سرور رو **موقتاً از چرخه Load Balancing حذف می‌کنه** و فقط ترافیک رو به سرورهای سالم می‌فرسته. این رفتار پیش‌فرض رو می‌تونی دقیق‌تر کنترل کنی:

```nginx
upstream myapp_backend {
    server 127.0.0.1:3001 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3002 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3003 max_fails=3 fail_timeout=30s;
}
```

- ا **`max_fails=3`**: بعد از ۳ بار شکست پشت‌سرهم، اون سرور رو موقتاً غیرفعال کن.
- ا **`fail_timeout=30s`**: به مدت ۳۰ ثانیه اون سرور رو کنار بذار، بعد دوباره امتحانش کن (شاید دوباره سالم شده باشه).

> این قابلیت به اسم **Passive Health Check** شناخته میشه (چون Nginx فقط بر اساس شکست‌های واقعی درخواست‌ها تشخیص می‌ده، نه اینکه فعالانه و مرتب سلامت سرورها رو چک کنه). چک سلامت *فعال* (Active Health Check) یه قابلیت پیشرفته‌تره که در نسخه تجاری Nginx Plus وجود داره.

---

## خلاصه این سناریو

- چند نمونه از اپلیکیشن رو روی پورت‌های مختلف اجرا می‌کنیم.
- با بلوک `upstream { server ...; server ...; }` لیست بکندها رو تعریف می‌کنیم.
- ا `proxy_pass http://اسم_upstream;` به‌جای آدرس مستقیم استفاده میشه.
- روش پیش‌فرض پخش بار: Round Robin. گزینه‌های دیگه: `least_conn`, `ip_hash`, و `weight`.
- با `max_fails` و `fail_timeout` می‌تونی رفتار Nginx در مواجهه با سرور از کار افتاده رو کنترل کنی.

![sc](./assets/4.png)

---

**سناریو قبلی:** [۰۳ - Reverse Proxy پایه](./03-reverse-proxy-app.md)
**سناریو بعدی:** [۰۵ - نصب و کانفیگ SSL با Let's Encrypt](./05-ssl-lets-encrypt.md)
