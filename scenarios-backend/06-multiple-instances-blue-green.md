# سناریو بکند ۶: اجرای چند نسخه از اپلیکیشن پشت Nginx (Blue-Green ساده)

## هدف این سناریو

تا الان همیشه یه نسخه از اپلیکیشن (Python یا Go) رو اجرا کردیم. حالا می‌خوایم دو موضوع مرتبط رو ببینیم: چطور از الگوی Load Balancing (که در سناریوی ۴ بخش پایه یاد گرفتیم) برای **خود اپلیکیشن بکندمون** (نه یه مثال Node ساده) استفاده کنیم، و یه تکنیک دیپلوی مهم به اسم **Blue-Green Deployment** که به‌کمک همین Load Balancing امکان‌پذیر میشه.

## مشکلی که می‌خوایم حل کنیم

فرض کن می‌خوای نسخه جدیدی از اپلیکیشنت رو دیپلوی کنی. روش ساده و ساده‌لوحانه: سرویس فعلی رو متوقف کنی، کد جدید رو جایگزین کنی، سرویس رو دوباره روشن کنی. مشکل این روش: بین متوقف شدن نسخه قدیم و روشن شدن نسخه جدید، سایتت **از دسترس خارج میشه** (حتی اگه فقط چند ثانیه باشه). برای سایت‌های پرترافیک یا حساس، این غیرقابل‌قبوله.

ا **Blue-Green Deployment** این مشکل رو حل می‌کنه: همیشه **دو نسخه** از اپلیکیشن آماده داری (بهشون میگیم "Blue" و "Green")، ولی فقط یکیشون در هر لحظه فعاله. وقتی می‌خوای دیپلوی کنی، نسخه جدید رو روی محیط غیرفعال (مثلاً Green) نصب و تست می‌کنی، و وقتی مطمئن شدی سالمه، ترافیک رو **آنی** از Blue به Green سوییچ می‌کنی — بدون هیچ لحظه قطعی.

---

## قدم ۱: اجرای دو نسخه از اپلیکیشن Python روی پورت‌های مختلف

فرض کن از همون اپ Flask سناریوی ۱ استفاده می‌کنیم. دو تا Service جدا برای `systemd` می‌سازیم:

```bash
sudo nano /etc/systemd/system/flaskapp-blue.service
```

```ini
[Unit]
Description=Flask App - Blue Instance
After=network.target

[Service]
User=www-data
WorkingDirectory=/home/youruser/flask-demo
Environment="PATH=/home/youruser/flask-demo/venv/bin"
ExecStart=/home/youruser/flask-demo/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:8001 app:app
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo nano /etc/systemd/system/flaskapp-green.service
```

```ini
[Unit]
Description=Flask App - Green Instance
After=network.target

[Service]
User=www-data
WorkingDirectory=/home/youruser/flask-demo-green
Environment="PATH=/home/youruser/flask-demo-green/venv/bin"
ExecStart=/home/youruser/flask-demo-green/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:8002 app:app
Restart=always

[Install]
WantedBy=multi-user.target
```

توجه کن که هرکدوم، از یه **پوشه کاملاً جدا** (`flask-demo` و `flask-demo-green`) و یه **پورت متفاوت** (`8001` و `8002`) استفاده می‌کنن — این جداسازی کاملاً عمدیه، چون این دو نسخه باید بتونن کاملاً مستقل از هم، کد و وابستگی‌های متفاوت داشته باشن.

```bash
sudo systemctl daemon-reload
sudo systemctl start flaskapp-blue
sudo systemctl enable flaskapp-blue
sudo systemctl start flaskapp-green
sudo systemctl enable flaskapp-green
```

---

## قدم ۲: پیکربندی Nginx با `upstream` که به‌راحتی قابل سوییچ باشه

```bash
sudo nano /etc/nginx/sites-available/flaskapp.example.com
```

```nginx
upstream flaskapp_active {
    server 127.0.0.1:8001;  # الان Blue فعاله
    # server 127.0.0.1:8002;  # Green (غیرفعال، برای سوییچ بعدی آماده‌ست)
}

server {
    listen 80;
    server_name flaskapp.example.com;

    location / {
        proxy_pass http://flaskapp_active;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## قدم ۳: فرآیند دیپلوی با سوییچ Blue-Green

فرض کن الان **Blue (پورت ۸۰۰۱)** فعاله و می‌خوایم نسخه جدید کد رو دیپلوی کنیم.

### گام ۱: دیپلوی نسخه جدید روی Green (که الان غیرفعاله)

```bash
cd /home/youruser/flask-demo-green
git pull origin main
source venv/bin/activate
pip install -r requirements.txt
sudo systemctl restart flaskapp-green
```

چون Green هنوز داخل `upstream` کامنت شده (غیرفعاله)، این ری‌استارت **هیچ اثری روی کاربرهای واقعی نداره** — می‌تونی با خیال راحت این نسخه رو تست کنی.

### گام ۲: تست مستقیم نسخه جدید (قبل از قرار دادنش در معرض کاربر واقعی)

```bash
curl http://127.0.0.1:8002/health
```

مطمئن شو نسخه جدید سالمه و درست جواب می‌ده.

### گام ۳: سوییچ ترافیک از Blue به Green

```bash
sudo nano /etc/nginx/sites-available/flaskapp.example.com
```

```nginx
upstream flaskapp_active {
    server 127.0.0.1:8002;  # حالا Green فعاله
    # server 127.0.0.1:8001;  # Blue (نسخه قبلی، برای Rollback احتمالی نگه داشته شده)
}
```

```bash
sudo nginx -t
sudo systemctl reload nginx
```

یادته `reload` (نه `restart`) رو در فصل ۵ به‌عنوان روش بدون‌قطعی معرفی کردیم؟ دقیقاً همینجا اهمیتش مشخص میشه: این تغییر، **بدون هیچ لحظه قطعی**، ترافیک رو از نسخه قدیم به نسخه جدید منتقل می‌کنه.

### گام ۴: در صورت مشکل، Rollback فوری

اگه بعد از سوییچ متوجه شدی نسخه جدید مشکل داره، فقط کافیه دوباره کامنت‌ها رو برعکس کنی و `reload` بزنی — چون نسخه Blue (قدیمی) هنوز روشنه و آماده‌ست:

```nginx
upstream flaskapp_active {
    server 127.0.0.1:8001;  # برگشت فوری به Blue
}
```

این سرعت Rollback (که فقط چند ثانیه طول می‌کشه، چون فقط یه `reload` سادست، نه نیاز به دیپلوی مجدد) یکی از بزرگ‌ترین مزایای این الگوئه.

---

## قدم ۴: نسخه پیشرفته‌تر — انتقال تدریجی ترافیک (Canary-like) با `weight`

به‌جای سوییچ ناگهانی ۱۰۰٪ ترافیک، می‌تونی از تکنیک `weight` (که در سناریوی ۴ بخش پایه دیدیم) استفاده کنی تا ابتدا فقط بخش کوچیکی از ترافیک رو به نسخه جدید بفرستی، و اگه مشکلی ندید، تدریجاً افزایشش بدی:

```nginx
upstream flaskapp_active {
    server 127.0.0.1:8001 weight=9;  # ۹۰٪ ترافیک هنوز میره به Blue (قدیمی)
    server 127.0.0.1:8002 weight=1;  # فقط ۱۰٪ ترافیک به Green (جدید) میره — تست تدریجی
}
```

اگه بعد از چند ساعت/روز مشکلی مشاهده نکردی، تدریجاً وزن‌ها رو تغییر می‌دی تا کامل به Green منتقل بشی، و در نهایت Blue رو کامنت می‌کنی.

> این الگو (تست تدریجی روی بخش کوچیکی از کاربران واقعی) بهش **Canary Deployment** هم می‌گن. نسخه ساده‌ش رو همین‌جا با `weight` دیدیم؛ ابزارهای پیشرفته‌تر (مثل Kubernetes با Service Mesh) این کارو با کنترل خیلی دقیق‌تر (مثلاً بر اساس هدر کاربر، نه فقط درصد تصادفی) انجام می‌دن، که خارج از حوصله این کتابچه‌ست.

---

## خلاصه این سناریو

- ا Blue-Green Deployment: دو نسخه کامل از اپلیکیشن، هرکدوم روی پورت جدا؛ فقط یکی در هر لحظه فعاله.
- با کامنت/آنکامنت کردن خط `server` در `upstream` + `nginx -t` + `systemctl reload`، سوییچ بدون قطعی انجام میشه.
- ا Rollback فوری، چون نسخه قدیمی همچنان روشن و آماده باقی می‌مونه.
- با `weight`، می‌تونی به‌جای سوییچ کامل، ترافیک رو تدریجاً بین نسخه قدیم و جدید تقسیم کنی (Canary-like Deployment).
- این الگو نیاز به این داره که هر نسخه (پوشه پروژه، وابستگی‌ها) کاملاً مستقل از دیگری باشه.

---

**سناریو قبلی:** [۰۵ - Timeout ها و بافرها](./05-timeouts-buffers.md)
**سناریو بعدی:** [۰۷ - FastCGI برای پایتون (روش جایگزین)](./07-fastcgi-python.md)
