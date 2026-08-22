# سناریو بکند ۱۰: Containerize کردن اپلیکیشن بکند با Docker Compose

## هدف این سناریو

توی سناریوی پیشرفته ۹ (بخش دواپس)، مفهوم کلی Docker Compose رو با یه بکند فرضی دیدیم. حالا می‌خوایم این کارو **دقیقاً** با اپلیکیشن‌های واقعی Python و Go که در همین بخش ساختیم انجام بدیم — یعنی یه `Dockerfile` واقعی برای هرکدوم بنویسیم.

---

## قدم ۱: Dockerfile برای اپلیکیشن Python (Flask + Gunicorn)

```bash
cd ~/flask-demo
nano Dockerfile
```

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["gunicorn", "--workers", "3", "--bind", "0.0.0.0:8000", "app:app"]
```

بذارید نکات مهم رو توضیح بدیم:

- ا **`FROM python:3.11-slim`**: از یه Image پایه پایتون استفاده می‌کنیم. `slim` یعنی نسخه سبک‌تر (بدون خیلی از ابزارهای اضافه‌ای که در Image کامل هست) — حجم نهایی رو کوچیک‌تر می‌کنه.
- ا **`WORKDIR /app`**: پوشه‌ای که از این به بعد، همه دستورات داخل Container، نسبت بهش اجرا میشن.
- ا **`COPY requirements.txt .` قبل از `COPY . .`**: این ترتیب **عمداً** انتخاب شده! Docker هر خط `Dockerfile` رو به‌صورت یه Layer جدا کش می‌کنه. با کپی کردن `requirements.txt` **قبل از** بقیه کد، اگه فقط کدت عوض بشه (نه وابستگی‌ها)، Docker می‌تونه از کش استفاده کنه و مرحله `pip install` (که معمولاً کندترین بخشه) رو دوباره اجرا نکنه — این باعث میشه ساخت مجدد Image بعد از هر تغییر کد، **خیلی سریع‌تر** بشه.
- ا **`CMD [...]`**: دستوری که وقتی Container اجرا میشه، بلافاصله اجرا میشه — همون دستور Gunicorn که در سناریوی ۱ همین بخش دستی می‌زدیم.

نیازی نیست فایل `requirements.txt` رو دستی بنویسی؛ می‌تونی از محیط مجازی موجودت بسازیش:

```bash
pip freeze > requirements.txt
```

---

## قدم ۲: Dockerfile برای اپلیکیشن Go (چندمرحله‌ای، برای کوچیک‌ترین حجم ممکن)

```bash
cd ~/go-demo
nano Dockerfile
```

```dockerfile

FROM golang:1.21 AS builder

WORKDIR /app
COPY go.mod ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o goapp main.go

FROM alpine:latest

WORKDIR /app
COPY --from=builder /app/goapp .

EXPOSE 8080
CMD ["./goapp"]
```

این الگو به اسم **Multi-stage Build** شناخته میشه — یه تکنیک خیلی رایج و مهم برای Go:

- **مرحله اول (`builder`)**: از یه Image کامل Go (که شامل کل toolchain کامپایلره و حجمش زیاده) استفاده می‌کنیم تا کد رو کامپایل کنیم.
- **مرحله دوم**: از یه Image خیلی سبک (`alpine`) شروع می‌کنیم و **فقط فایل اجرایی نهایی** (که از مرحله اول ساخته شده) رو کپی می‌کنیم — نه کل toolchain کامپایلر، نه سورس کد.

نتیجه: Image نهایی Go می‌تونه به کمتر از **۲۰ مگابایت** برسه (در مقابل Image پایتون که معمولاً چند صد مگابایته) — این یکی از مزیت‌های بزرگ Go برای محیط‌های Containerized محسوب میشه.

---

## قدم ۳: ساختن Docker Compose کامل با هر دو سرویس + Nginx

```bash
mkdir ~/fullstack-demo && cd ~/fullstack-demo
mkdir python-service go-service
# فرض کن Dockerfile و کد هرکدوم رو داخل پوشه مربوطه کپی کردیم
```

```bash
nano docker-compose.yml
```

```yaml
version: "3.9"

services:
  python-service:
    build: ./python-service
    expose:
      - "8000"
    restart: unless-stopped

  go-service:
    build: ./go-service
    expose:
      - "8080"
    restart: unless-stopped

  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - python-service
      - go-service
    restart: unless-stopped
```

- ا **`restart: unless-stopped`**: مشابه `Restart=always` که در `systemd` دیدیم — اگه Container کرش کنه یا سرور ری‌استارت بشه، خودکار دوباره روشن میشه (مگراینکه خودت صریحاً متوقفش کرده باشی).

## قدم ۴: فایل کانفیگ Nginx برای هدایت به هر دو سرویس

```bash
nano nginx.conf
```

```nginx
server {
    listen 80;
    server_name _;

    location /python-api/ {
        proxy_pass http://python-service:8000/;
        proxy_set_header Host $host;
    }

    location /go-api/ {
        proxy_pass http://go-service:8080/;
        proxy_set_header Host $host;
    }
}
```

دقیقاً همون الگوی API Gateway که در سناریوی پیشرفته ۸ دیدیم، این بار با اسم‌های سرویس Docker (`python-service`, `go-service`) به‌جای `127.0.0.1`.

## قدم ۵: اجرای کل پروژه

```bash
docker compose up -d --build
```

ا `--build` می‌گه قبل از اجرا، مطمئن شو Imageها با آخرین نسخه Dockerfile ساخته شدن (برای دفعه اول یا بعد از هر تغییر کد، این فلگ رو اضافه کن).

بررسی که همه سرویس‌ها سالمن:

```bash
docker compose ps
```

تست کردن:

```bash
curl http://localhost/python-api/health
curl http://localhost/go-api/health
```

---

## قدم ۶: مدیریت متغیرهای محیطی (Environment Variables) به‌درستی

توی محیط Container، معمولاً تنظیمات حساس (مثل رمز دیتابیس) رو با متغیر محیطی پاس می‌دیم، نه اینکه مستقیم توی کد بنویسیم:

```yaml
services:
  python-service:
    build: ./python-service
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/mydb
      - SECRET_KEY=${SECRET_KEY}
    expose:
      - "8000"
```

`${SECRET_KEY}` یعنی این مقدار رو از یه فایل جدا به اسم `.env` (که کنار `docker-compose.yml` می‌ذاری و **هرگز** نباید وارد Git بشه) بخون:

```bash
nano .env
```

```
SECRET_KEY=a-very-secret-random-string
```

---

## خلاصه این سناریو

- برای Python: `Dockerfile` ساده با `pip install` + `CMD` که Gunicorn رو اجرا می‌کنه؛ ترتیب `COPY` برای بهینه‌سازی کش مهمه.
- برای Go: از **Multi-stage Build** استفاده کن تا Image نهایی فقط شامل فایل اجرایی باشه، نه کل toolchain — حجم نهایی خیلی کوچیک‌تر میشه.
- ا Nginx با اسم سرویس‌ها (نه IP) به بکندهای Containerized وصل میشه.
- برای اطلاعات حساس، از فایل `.env` و متغیر محیطی استفاده کن، نه نوشتن مستقیم در کد یا `docker-compose.yml`.

---

**سناریو قبلی:** [۰۹ - CORS از دید بکند](./09-cors-backend-perspective.md)
**سناریو بعدی (و آخرین سناریوی کتابچه):** [۱۱ - Case Study نهایی: API Gateway برای Python + Go](./11-final-case-study.md)
