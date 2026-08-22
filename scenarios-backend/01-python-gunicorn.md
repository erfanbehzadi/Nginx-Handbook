# سناریو بکند ۱: Reverse Proxy برای اپلیکیشن Python با Gunicorn (Django/Flask)

## هدف این سناریو

توی سناریوی ۳ بخش پایه، مفهوم کلی Reverse Proxy رو با یه مثال Node.js دیدیم. حالا می‌خوایم دقیقاً همین کارو، این بار با یه اپلیکیشن **Python واقعی** (Flask، که برای مثال ساده‌تره؛ همین اصول عیناً برای Django هم صدق می‌کنه) و با ابزار درست برای Production یعنی **Gunicorn** انجام بدیم.

## چرا نمی‌تونیم مستقیم اپ Flask/Django رو اجرا کنیم؟

اگه یادت باشه در فصل ۲ اشاره کردیم: خود Flask یا Django، یه سرور توسعه (Development Server) داخلی دارن (همون چیزی که با `python manage.py runserver` یا `app.run()` اجرا میشه). این سرور:
- فقط یه درخواست رو در یک لحظه پردازش می‌کنه (Single-threaded به‌طور پیش‌فرض؛ خیلی کند زیر بار واقعی).
- هیچ مکانیزم امنیتی یا کارایی برای محیط Production نداره.
- خود مستندات رسمی Flask و Django صریحاً هشدار می‌دن که این سرور **فقط برای توسعه** است، نه برای استفاده واقعی.

ا **Gunicorn** (مخفف Green Unicorn) یه **WSGI Server** هست — یعنی می‌تونه اپلیکیشن‌های Python که با استاندارد WSGI نوشته شدن (که تقریباً همه فریمورک‌های اصلی پایتون، از جمله Flask و Django، ازش پیروی می‌کنن) رو به‌صورت واقعی، با چندین Worker موازی، در Production اجرا کنه.

---

## قدم ۱: ساختن یک اپلیکیشن Flask ساده

```bash
mkdir ~/flask-demo && cd ~/flask-demo
python3 -m venv venv
source venv/bin/activate
pip install flask gunicorn
```

- ا **`python3 -m venv venv`**: یه محیط مجازی (Virtual Environment) می‌سازه — یه پوشه ایزوله که پکیج‌های پایتون این پروژه، جدا از بقیه سیستم نصب میشن. این یه شیوه استاندارد و توصیه‌شده برای هر پروژه پایتونه.
- ا **`source venv/bin/activate`**: این محیط مجازی رو فعال می‌کنه (بعد از این، هر `pip install` فقط داخل همین پوشه نصب میشه).
- ا **`pip install flask gunicorn`**: نصب فریمورک Flask و خود Gunicorn.

```bash
nano app.py
```

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return 'سلام از Flask! این پاسخ از طریق Gunicorn و Nginx به شما رسیده.'

@app.route('/health')
def health():
    return {'status': 'ok'}
```

## قدم ۲: اجرای اپلیکیشن با Gunicorn (به‌جای سرور توسعه Flask)

```bash
gunicorn --workers 3 --bind 127.0.0.1:8000 app:app
```

بذارید این دستور رو باز کنیم:
- ا **`--workers 3`**: سه تا Worker Process موازی اجرا کن (مشابه مفهوم Worker که در فصل ۸ برای خود Nginx دیدیم — اینجا Gunicorn هم از همون فلسفه پیروی می‌کنه: چند پروسه مستقل، هرکدوم می‌تونن یه درخواست رو همزمان پردازش کنن).
- ا **`--bind 127.0.0.1:8000`**: روی این آدرس و پورت گوش بده (فقط از داخل سرور در دسترس، دقیقاً همون معماری امن که قبلاً بارها دیدیم).
- ا **`app:app`**: به فرمت `فایل:متغیر` — یعنی از فایل `app.py`، متغیری به اسم `app` (که همون Flask instance ماست) رو پیدا کن و اجراش کن.

> **قانون سرانگشتی برای تعداد Worker:** یه فرمول رایج و توصیه‌شده `(2 × تعداد هسته‌های CPU) + 1` هست. مثلاً برای یه سرور ۲ هسته‌ای، حدود ۵ تا Worker منطقیه. این فقط یه نقطه شروعه؛ برای پروژه‌های واقعی باید بر اساس تست بار (Load Testing) واقعی تنظیمش کنی.

## قدم ۳: نکته حیاتی — نگه داشتن Gunicorn روشن با `systemd`

توی سناریوی ۳ بخش پایه اشاره کردیم که اجرای دستی (`node app.js &`) برای Production مناسب نیست. حالا بیایید درست انجامش بدیم: با ساختن یه **Service** برای `systemd` (همون سیستمی که در فصل ۵ باهاش Nginx رو مدیریت می‌کردیم)، Gunicorn هم همیشه در پس‌زمینه اجرا می‌مونه، و حتی اگه کرش کنه یا سرور ری‌استارت بشه، خودکار دوباره روشن میشه.

```bash
sudo nano /etc/systemd/system/flask-demo.service
```

```ini
[Unit]
Description=Gunicorn instance for Flask Demo App
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/home/youruser/flask-demo
Environment="PATH=/home/youruser/flask-demo/venv/bin"
ExecStart=/home/youruser/flask-demo/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:8000 app:app

Restart=always

[Install]
WantedBy=multi-user.target
```

بذارید بخش‌های کلیدی رو توضیح بدیم:
- ا **`After=network.target`**: فقط بعد از اینکه شبکه سرور آماده شد، این سرویس رو اجرا کن.
- ا **`User=www-data`**: با همون کاربر کم‌دسترسی که Nginx هم باهاش کار می‌کنه اجرا بشه (اصل حداقل دسترسی؛ می‌تونی یه کاربر اختصاصی جدا هم برای اپلیکیشنت بسازی، ولی `www-data` برای شروع کافیه).
- ا **`WorkingDirectory`** و **`Environment="PATH=..."`**: مسیر پروژه و مسیر محیط مجازی رو مشخص می‌کنه که Gunicorn دقیقاً از همون `venv` که پکیج‌ها رو توش نصب کردیم استفاده کنه.
- ا **`Restart=always`**: اگه این پروسه به هر دلیلی (کرش، خطا) متوقف بشه، `systemd` خودکار دوباره روشنش می‌کنه.

فعال‌سازی و روشن کردن سرویس:

```bash
sudo systemctl daemon-reload
sudo systemctl start flask-demo
sudo systemctl enable flask-demo
sudo systemctl status flask-demo
```

- **`daemon-reload`**: چون یه فایل سرویس جدید ساختیم، به `systemd` می‌گیم لیست سرویس‌هاش رو دوباره بخونه.
- **`enable`**: با هر بار روشن شدن سرور، این سرویس هم خودکار روشن بشه (دقیقاً مثل کاری که برای خود Nginx در فصل ۵ کردیم).

---

## قدم ۴: پیکربندی Nginx

حالا که Gunicorn به‌صورت پایدار روی `127.0.0.1:8000` در حال اجراست، کانفیگ Nginx تقریباً همون چیزیه که در سناریوی ۳ بخش پایه دیدیم:

```bash
sudo nano /etc/nginx/sites-available/flaskapp.example.com
```

```nginx
server {
    listen 80;
    server_name flaskapp.example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/flaskapp.example.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## قدم ۵: نکته مهم برای Django (تفاوت جزئی با Flask)

اگه به‌جای Flask، از Django استفاده می‌کنی، تنظیمات Gunicorn تقریباً یکسانه، فقط بخش `app:app` فرق می‌کنه — معمولاً باید به فایل `wsgi.py` پروژه‌ات اشاره کنی:

```bash
gunicorn --workers 3 --bind 127.0.0.1:8000 myproject.wsgi:application
```

که `myproject` اسم پوشه اصلی پروژه Django‌ته و `wsgi:application` یعنی از فایل `myproject/wsgi.py`، متغیر `application` رو اجرا کن (که خود Django به‌طور خودکار موقع ساختن پروژه، این فایل رو براتون می‌سازه).

همچنین برای Django، یه نکته اضافه لازمه: باید تنظیمات `ALLOWED_HOSTS` توی فایل `settings.py` پروژه رو، شامل دامنه واقعیت کنی:

```python
ALLOWED_HOSTS = ['flaskapp.example.com', 'www.flaskapp.example.com']
```

این یه محافظت امنیتی خود Django هست (مستقل از Nginx) که جلوی حملات HTTP Host Header Injection رو می‌گیره.

---

## قدم ۶: uWSGI به‌عنوان جایگزین Gunicorn (فقط آشنایی اسمی)

ا **uWSGI** یه ابزار مشابه Gunicorn هست، با قابلیت‌های بیشتر ولی پیکربندی کمی پیچیده‌تر. خیلی از پروژه‌های Django قدیمی‌تر از uWSGI استفاده می‌کردن؛ امروزه Gunicorn به‌خاطر سادگیش محبوب‌تره. اگه با یه پروژه قدیمی‌تر روبه‌رو شدی که از uWSGI استفاده می‌کنه، مفهوم کلیش دقیقاً همینه که یاد گرفتیم (یه WSGI Server که Nginx باهاش Reverse Proxy می‌کنه)، فقط جزئیات دستورات فرق می‌کنه.

---

## خلاصه این سناریو

- هیچ‌وقت سرور توسعه داخلی Flask/Django (`runserver`/`app.run()`) رو در Production استفاده نکن؛ از **Gunicorn** استفاده کن.
- ا Gunicorn رو با `systemd` (نه اجرای دستی) اجرا کن تا پایدار و قابل مدیریت باشه؛ `Restart=always` تضمین می‌کنه در صورت کرش، خودکار دوباره بالا بیاد.
- کانفیگ Nginx دقیقاً همون الگوی Reverse Proxy معمولیه که در سناریوی ۳ بخش پایه دیدیم.
- برای Django، حتماً `ALLOWED_HOSTS` رو در `settings.py` تنظیم کن.



![se](./assets/1.png)

---

**سناریو قبلی:** [بازگشت به سناریوهای پیشرفته دواپس](../scenarios-devops-advanced/12-advanced-troubleshooting.md)
**سناریو بعدی:** [۰۲ - Reverse Proxy برای اپ Go](./02-go-reverse-proxy.md)
