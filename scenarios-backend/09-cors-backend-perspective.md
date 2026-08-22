# سناریو بکند ۹: CORS — در Nginx تنظیمش کنیم یا در کد اپلیکیشن؟

## هدف این سناریو

توی سناریوی پیشرفته ۵ (بخش دواپس)، مکانیزم کامل CORS رو در سطح Nginx یاد گرفتیم. این فصل کوتاه، مخصوص برنامه‌نویس‌های بکنده: می‌خوایم ببینیم Flask/Django و Go چطور خودشون CORS رو مدیریت می‌کنن، و **کجا** بهتره این منطق پیاده بشه — در Nginx یا در کد اپلیکیشن؟

اگه با مفهوم CORS آشنا نیستی، اول سناریوی پیشرفته ۵ (بخش دواپس/سیس‌ادمین) رو بخون؛ اینجا فرض می‌کنیم اون مفاهیم رو بلدی.

---

## قدم ۱: مدیریت CORS در کد Flask

```bash
pip install flask-cors
```

```python
from flask import Flask
from flask_cors import CORS

app = Flask(__name__)
CORS(app, origins=["https://app.example.com"], supports_credentials=True)
```

فقط با این دو خط، کتابخونه `flask-cors` خودش تمام Headerهای لازم (`Access-Control-Allow-Origin` و...) و مدیریت درخواست‌های Preflight (`OPTIONS`) رو خودکار انجام می‌ده.

## قدم ۲: مدیریت CORS در کد Django

```bash
pip install django-cors-headers
```

توی `settings.py`:

```python
INSTALLED_APPS = [
    # ...
    'corsheaders',
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    # ... باید نزدیک بالای لیست باشه
]

CORS_ALLOWED_ORIGINS = [
    "https://app.example.com",
]

CORS_ALLOW_CREDENTIALS = True
```

## قدم ۳: مدیریت CORS در Go

توی Go، معمولاً از یه کتابخونه Middleware مثل `rs/cors` استفاده می‌کنیم:

```go
import "github.com/rs/cors"

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/api/users", usersHandler)

	c := cors.New(cors.Options{
		AllowedOrigins:   []string{"https://app.example.com"},
		AllowCredentials: true,
		AllowedMethods:   []string{"GET", "POST", "PUT", "DELETE"},
	})

	handler := c.Handler(mux)
	http.ListenAndServe("127.0.0.1:8080", handler)
}
```

---

## قدم ۴: پس کجا باید CORS رو تنظیم کنیم — Nginx یا کد اپلیکیشن؟

این یه سوال رایجه که جواب قطعی "همیشه اینجا" نداره، ولی چند تا قاعده کلی کمک می‌کنه تصمیم بگیری:

### وقتی در Nginx تنظیمش کن:

- وقتی چند اپلیکیشن بکند مختلف (مثلاً چند میکروسرویس پشت یه API Gateway، طبق سناریوی پیشرفته ۸) داری و می‌خوای منطق CORS **یکبار، متمرکز** تعریف بشه، نه در هر سرویس جدا.
- وقتی می‌خوای تیم دواپس بتونه بدون نیاز به تغییر و دیپلوی مجدد کد اپلیکیشن، دامنه‌های مجاز CORS رو تغییر بده.
- وقتی بکندت یه اپلیکیشن ساده‌ست که خودش زیرساخت Middleware قدرتمندی برای این کار نداره.

### وقتی در کد اپلیکیشن تنظیمش کن:

- وقتی منطق مجاز بودن دامنه‌ها **پیچیده و وابسته به داده** است (مثلاً هر مشتری در یه سیستم چندمستأجری (Multi-tenant) دامنه اختصاصی خودش رو داره که از دیتابیس خونده میشه) — این نوع منطق پویا، طبیعتاً در کد اپلیکیشن راحت‌تر از Nginx (که یه ابزار پیکربندی، نه یه زبان برنامه‌نویسی کامله) قابل پیاده‌سازیه.
- وقتی می‌خوای از کتابخونه‌های تست‌شده و نگهداری‌شده جامعه (مثل `flask-cors`) استفاده کنی که خودشون edge caseهای مختلف رو به‌خوبی پوشش می‌دن.
- وقتی تیم توسعه‌دهنده، بدون نیاز به دسترسی و دانش Nginx، می‌خواد مستقل بتونه CORS رو مدیریت کنه.

### قانون طلایی: هرگز هر دو رو همزمان فعال نکن

اگه هم Nginx و هم کد اپلیکیشن، همزمان Header های CORS اضافه کنن، ممکنه Header ها **تکراری** بشن (مثلاً دو تا `Access-Control-Allow-Origin` مختلف در یه پاسخ) که باعث میشه مرورگر پاسخ رو **رد کنه**، حتی اگه هر دو مقدار به‌تنهایی درست بودن. همیشه **فقط یک لایه** (یا Nginx، یا کد اپلیکیشن) رو مسئول CORS کن، نه هر دو.

---

## خلاصه این سناریو

- کتابخونه‌های آماده (`flask-cors`, `django-cors-headers`, `rs/cors` برای Go) کار CORS رو در سطح کد اپلیکیشن ساده می‌کنن.
- برای معماری میکروسرویس/API Gateway با منطق ساده و یکسان، CORS در Nginx (سناریوی پیشرفته ۵) منطقی‌تره.
- برای منطق پویا و وابسته به داده (مثل چندمستأجری)، CORS در کد اپلیکیشن بهتره.
- هرگز هر دو رو همزمان فعال نکن — Header های تکراری باعث رد شدن پاسخ توسط مرورگر میشه.

---

**سناریو قبلی:** [۰۸ - gRPC](./08-grpc-go.md)
**سناریو بعدی:** [۱۰ - Containerize کردن اپ بکند با Docker Compose](./10-docker-compose-python-go.md)
