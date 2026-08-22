# سناریو پیشرفته ۹: استفاده از Nginx با Docker

## هدف این سناریو

می‌خوایم یاد بگیریم چطور Nginx رو، همراه با یه اپلیکیشن بکند، داخل **Docker** اجرا کنیم. این برای پروژه‌های مدرن خیلی رایجه چون استقرار (Deployment) رو قابل‌پیش‌بینی‌تر و قابل‌تکرارتر می‌کنه — روی هر سروری که Docker نصب باشه، دقیقاً همون رفتار رو داری.

## مفهوم سریع: Docker چیه؟

اگه کاملاً باهاش غریبه‌ای، **Docker** یه ابزاره که بهت اجازه می‌ده یه اپلیکیشن رو، همراه با تمام وابستگی‌هاش (کتابخونه‌ها، تنظیمات سیستم‌عامل مورد نیاز)، داخل یه بسته مستقل و ایزوله به اسم **Container (کانتینر)** بسته‌بندی کنی. این کانتینر روی هر سیستمی که Docker نصب باشه، دقیقاً یکسان اجرا میشه — دیگه مشکل معروف "روی سیستم من کار می‌کرد!" رو نداری.

---

## قدم ۱: نوشتن یک Dockerfile برای Nginx

فرض کن می‌خوایم Nginx رو با یه سایت استاتیک ساده، داخل یه Container بسته‌بندی کنیم:

```bash
mkdir ~/nginx-docker-demo && cd ~/nginx-docker-demo
mkdir html
```
```bash
 nano ~/nginx-docker-demo/html/index.html

```
```html

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>تست داکر</title>
</head>
<body>
    <h1>سلام از داخل Docker!</h1>
</body>
</html>
```
حالا یه فایل به اسم `Dockerfile` (بدون پسوند) می‌سازیم:

```bash
nano Dockerfile
```

```dockerfile
FROM nginx:1.25-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY html /usr/share/nginx/html

EXPOSE 80
```

بذارید هر خط رو توضیح بدیم:

- ا **`FROM nginx:1.25-alpine`**: به‌جای اینکه از صفر یه سیستم‌عامل بسازیم، از یه **Image پایه** آماده استفاده می‌کنیم که خود تیم Nginx رسماً منتشر کرده و از قبل Nginx نسخه ۱.۲۵ روش نصبه. `alpine` یعنی این Image بر پایه یه توزیع لینوکس خیلی سبک (Alpine Linux) ساخته شده — که حجم نهایی Image رو خیلی کوچیک‌تر می‌کنه.
- ا **`COPY nginx.conf /etc/nginx/conf.d/default.conf`**: فایل کانفیگ سفارشی خودمون رو، به جای فایل کانفیگ پیش‌فرض داخل Image، کپی می‌کنیم.
- ا **`COPY html /usr/share/nginx/html`**: فایل‌های سایت رو به مسیر پیش‌فرضی که Image رسمی Nginx برای فایل‌های استاتیک استفاده می‌کنه، کپی می‌کنیم.
- ا **`EXPOSE 80`**: می‌گه این Container، پورت ۸۰ رو برای دنیای بیرون در نظر داره (این بیشتر یه مستندسازیه؛ برای واقعاً در دسترس بودن، موقع اجرا هم باید پورت رو map کنیم که در ادامه می‌بینیم).

حالا فایل `nginx.conf` که در بالا بهش اشاره کردیم:

```bash
nano nginx.conf
```

```nginx
server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```


سپس ساختار جدید را با tree . چک کنید. باید به این شکل باشد:

```text
.
├── Dockerfile
├── html
│   └── index.html
└── nginx.conf
```




## قدم ۲: ساختن Image و اجرای Container

```bash
docker build -t my-nginx-site .
docker run -d -p 8080:80 --name my-site-container my-nginx-site
```

- ا **`docker build -t my-nginx-site .`**: از روی `Dockerfile` توی همین پوشه (`.`)، یه Image بساز و بهش اسم (`-t` یعنی tag) `my-nginx-site` بده.
- ا **`docker run -d -p 8080:80 --name my-site-container my-nginx-site`**:
  - ا **`-d`**: در پس‌زمینه اجرا کن (Detached).
  - ا **`-p 8080:80`**: پورت ۸۰۸۰ روی کامپیوتر/سرور خودت رو به پورت ۸۰ **داخل** Container وصل کن (این همون Port Mapping هست).
  - ا **`--name my-site-container`**: یه اسم دلخواه برای این Container.
  - ا **`my-nginx-site`**: کدوم Image رو اجرا کن.

حالا اگه `http://localhost:8080` (یا IP سرور:۸۰۸۰) رو باز کنی، باید سایتت رو ببینی.

![se](./assets/9.png)

---

## قدم ۳: معماری رایج‌تر — Nginx + اپلیکیشن بکند، هرکدوم در Container جدا

توی پروژه‌های واقعی، معمولاً **Nginx و اپلیکیشن بکند، هرکدوم در Container جدا** اجرا میشن (نه هردو با هم در یه Container، که یه ضدالگو محسوب میشه — هر Container باید یه مسئولیت داشته باشه). برای مدیریت چند Container که باید با هم کار کنن، از **Docker Compose** استفاده می‌کنیم.

فرض کن یه اپلیکیشن Python (Django با Gunicorn، که در بخش ۴ کامل می‌بینیمش) داریم که خودش هم Dockerize شده. یه فایل به اسم `docker-compose.yml` می‌سازیم:

```bash
nano docker-compose.yml
```

```yaml
version: "3.9"

services:
  backend:
    build: ./backend
    expose:
      - "8000"
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/mydb

  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - backend
```

بذارید توضیح بدیم:

- ا **`services:`**: لیست همه Containerهایی که این پروژه بهشون نیاز داره.
- ا **`backend:`**: سرویس اپلیکیشن بکند؛ `build: ./backend` یعنی از یه `Dockerfile` که توی پوشه `backend/` هست، Image بساز.
- ا **`expose: "8000"`**: پورت ۸۰۰۰ رو فقط **بین Containerها** در دسترس بذار (برخلاف `ports` که به بیرون هم باز می‌کنه)؛ یعنی از بیرون Docker، این پورت اصلاً قابل دسترسی نیست — دقیقاً همون معماری امنی که در فصل ۲ و سناریوی ۳ روش تاکید کردیم: بکند نباید مستقیماً در معرض اینترنت باشه.
- ا **`nginx:`**: سرویس Nginx؛ از Image رسمی استفاده می‌کنه، فایل کانفیگ محلی رو با `volumes` داخلش map می‌کنه، و پورت ۸۰ رو (این بار واقعاً) به بیرون باز می‌کنه (`ports: "80:80"`).
- ا **`depends_on: - backend`**: می‌گه قبل از روشن کردن Nginx، اول Container بکند رو روشن کن (هرچند این فقط ترتیب روشن شدن رو تضمین می‌کنه، نه اینکه بکند واقعاً کاملاً آماده باشه — برای این منظور دقیق‌تر، ابزارهای Health Check لازمه که بحث پیشرفته‌تریه).

### نکته کلیدی: نحوه ارتباط Nginx با بکند داخل Docker

توی فایل کانفیگ Nginx، به‌جای `127.0.0.1:8000` (که در سناریوهای قبلی، وقتی همه‌چیز روی یه سرور مستقیم اجرا می‌شد استفاده کردیم)، حالا باید از **اسم سرویس** که در `docker-compose.yml` تعریف کردیم استفاده کنیم:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://backend:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

این کار می‌کنه چون Docker Compose، به‌صورت خودکار یه شبکه داخلی می‌سازه که توش، Containerها می‌تونن با **اسم سرویسشون** (نه IP) همدیگه رو پیدا کنن — Docker خودش این نام‌گذاری رو مدیریت می‌کنه (شبیه یه DNS داخلی مخصوص Docker).

## قدم ۴: اجرای کل پروژه

```bash
docker compose up -d
```

این دستور، هر دو Container (backend و nginx) رو می‌سازه (اگه لازم باشه) و اجرا می‌کنه.

برای دیدن لاگ‌ها:

```bash
docker compose logs -f nginx
```

برای متوقف کردن همه چیز:

```bash
docker compose down
```

---

## قدم ۵: نکته درباره SSL در محیط Docker

معمولاً برای SSL (Let's Encrypt) در محیط Docker، دو رویکرد رایجه:
1. **گرفتن گواهی خارج از Docker** (روی خود سرور میزبان، طبق سناریوی ۵) و بعد، فقط فایل‌های گواهی رو با `volumes` به داخل Container Nginx map کردن.
2. استفاده از یه ابزار تخصصی‌تر مثل `nginx-proxy` همراه با `acme-companion` که کل فرآیند گرفتن و تمدید گواهی رو هم داخل خود Docker خودکار می‌کنن (این یه راه‌حل پیشرفته‌تره که برای پروژه‌های بزرگ‌تر با چند دامنه مناسبه).

برای شروع، رویکرد اول ساده‌تره:

```yaml
services:
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro
```

اینجا مسیر واقعی `/etc/letsencrypt` روی سرور میزبان (که Certbot طبق سناریوی ۵ توش گواهی‌ها رو نگه می‌داره) رو، فقط-خواندنی (`ro`) به داخل Container map می‌کنیم.

---

## خلاصه این سناریو

- با `Dockerfile`، Nginx و فایل‌های سایتت رو داخل یه Image بسته‌بندی می‌کنی.
- معماری رایج و درست: هر سرویس (Nginx، بکند، دیتابیس) در Container **جدا**، نه همه با هم در یکی.
- با `docker-compose.yml`، چند Container رو با هم تعریف و مدیریت می‌کنی.
- بکند باید فقط با `expose` (نه `ports`) در دسترس باشه — یعنی فقط بین Containerها، نه از بیرون.
- ا Nginx با **اسم سرویس** (نه IP یا `127.0.0.1`) به بکند وصل میشه، چون Docker یه DNS داخلی برای این کار داره.
- برای SSL، معمولاً گواهی رو خارج از Docker می‌گیری و با `volumes` به داخل Container map می‌کنی.

---

**سناریو قبلی:** [۰۸ - API Gateway](./08-api-gateway.md)
**سناریو بعدی:** [۱۰ - مقدمه اتوماسیون با Ansible](./10-ansible-intro.md)
