# رفرنس ماژول ۵: ماژول Mail Proxy (SMTP/IMAP/POP3)

## هدف این فایل

تا الان هرچی از Nginx دیدیم، حول HTTP/HTTPS یا TCP/UDP خام (ماژول `stream`) بود. Nginx یه قابلیت کمتر شناخته‌شده هم داره: میتونه به‌عنوان **Proxy برای پروتکل‌های ایمیل** (SMTP, IMAP, POP3) هم عمل کنه. این قابلیت رایج‌تر از HTTP نیست، ولی برای زیرساخت‌های ایمیل بزرگ (مثل ارائه‌دهنده‌های سرویس ایمیل) کاربرد واقعی داره.

## مفهوم: Nginx Mail Proxy دقیقاً چیکار می‌کنه؟

بر خلاف Reverse Proxy معمولی HTTP که مستقیم درخواست رو به بکند پاس می‌ده، ماژول Mail یه نقش خاص‌تر داره: **احراز هویت رو از یه سرور احراز هویت خارجی (HTTP) می‌گیره**، و بعد کاربر رو به سرور ایمیل واقعی (IMAP/POP3/SMTP) وصل می‌کنه. یعنی Nginx خودش صندوق پستی رو مدیریت نمی‌کنه؛ فقط لایه Proxy و احراز هویت جلوی سرورهای واقعی ایمیل (مثل Dovecot یا Postfix) قرار می‌گیره.

```
کلاینت ایمیل (Outlook/Thunderbird)
         |
         ↓ (IMAP/POP3/SMTP)

    Nginx Mail Proxy
         |   
         ↓ (چک احراز هویت، از طریق HTTP)

    سرور احراز هویت (بکند خودت، مثلاً Python/Go)
         |   
         ↓ (اگه تایید شد)

    سرور ایمیل واقعی (Dovecot/Postfix)
```

---

## قدم ۱: بلوک `mail` — کجا تعریف میشه؟

مشابه بلوک `stream` که در سناریوی پیشرفته ۱ دیدیم، `mail` هم **بیرون از `http`، هم‌سطحش** در `nginx.conf` تعریف میشه:

```nginx
mail {
    server_name mail.example.com;
    auth_http localhost:9000/auth-mail;

    server {
        listen 143;
        protocol imap;
    }

    server {
        listen 110;
        protocol pop3;
    }

    server {
        listen 25;
        protocol smtp;
    }
}
```

## قدم ۲: `auth_http` — قلب این ماژول

این مهم‌ترین Directive این ماژوله:

```nginx
auth_http localhost:9000/auth-mail;
```

وقتی یه کلاینت ایمیل (مثل Outlook) سعی می‌کنه با یوزرنیم/پسورد وصل بشه، Nginx **قبل از** وصل کردنش به سرور ایمیل واقعی، یه درخواست HTTP داخلی به این آدرس می‌فرسته و اطلاعات کاربر رو (در قالب Header های خاص) پاس می‌ده. اون سرور (که خودت با Python یا Go می‌نویسی) باید تصمیم بگیره کاربر مجازه یا نه، و اگه بله، **آدرس واقعی سرور ایمیل** رو برگردونه.

### مثال یه Endpoint احراز هویت ساده در Flask

```python
from flask import Flask, request, Response

app = Flask(__name__)

@app.route('/auth-mail')
def auth_mail():
    username = request.headers.get('Auth-User')
    password = request.headers.get('Auth-Pass')

    # اینجا منطق واقعی چک کردن کاربر در دیتابیس قرار می‌گیره
    if is_valid_user(username, password):
        return Response('', headers={
            'Auth-Status': 'OK',
            'Auth-Server': '192.168.1.100',
            'Auth-Port': '143'
        })
    else:
        return Response('', headers={
            'Auth-Status': 'Invalid login or password',
            'Auth-Wait': '3'
        })
```

- ا **`Auth-Status: OK`** + **`Auth-Server`** + **`Auth-Port`**: به Nginx می‌گه "این کاربر معتبره، حالا وصلش کن به این IP و پورت" (که همون سرور IMAP/POP3 واقعیه).
- ا **`Auth-Status: Invalid login...`**: رد شدن، همراه یه پیام که در کلاینت ایمیل کاربر نمایش داده میشه.
- ا **`Auth-Wait`**: چند ثانیه قبل از اجازه تلاش مجدد صبر کنه (محافظت در برابر Brute-Force، مشابه ایده Rate Limiting که در سناریوی ۸ بخش پایه دیدیم).

## قدم ۳: پروتکل SMTP — یه نکته اضافه

برای SMTP (که برای **فرستادن** ایمیل استفاده میشه، نه خوندنش)، معمولاً یه لایه امنیتی اضافه برای جلوگیری از Spam/Relay غیرمجاز لازمه:

```nginx
server {
    listen 25;
    protocol smtp;
    smtp_auth login plain;
}
```

ا `smtp_auth login plain;` مشخص می‌کنه کدوم روش‌های احراز هویت SMTP (که خودشون استانداردهای شناخته‌شده‌ای هستن) مجازن.

## قدم ۴: SSL/TLS برای Mail Proxy

دقیقاً مثل HTTP، پروتکل‌های ایمیل هم نسخه رمزنگاری‌شده دارن (IMAPS به‌جای IMAP، و...):

```nginx
server {
    listen 993 ssl;
    protocol imap;
    ssl_certificate /etc/letsencrypt/live/mail.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mail.example.com/privkey.pem;
}
```

می‌بینی که همون `ssl_certificate`/`ssl_certificate_key` که در سناریوی ۵ بخش پایه برای HTTPS استفاده کردیم، اینجا هم عیناً کار می‌کنه — چون این Directiveها متعلق به ماژول SSL هستن که مستقل از HTTP بودن یا نبودن، در سطح پایین‌تری کار می‌کنه.

---

## چه زمانی واقعاً به این ماژول نیاز داری؟

این ماژول برای اکثر پروژه‌های وب معمولی **کاربرد نداره**. سناریوهای واقعی که ازش استفاده می‌کنن:
- ارائه‌دهنده‌های سرویس ایمیل (مثل یه پلتفرم SaaS که خودش سرویس ایمیل هاست می‌کنه).
- زیرساخت‌های بزرگ که می‌خوان لایه احراز هویت ایمیل رو از منطق دیتابیس کاربرهای اصلی سیستم (که شاید در جای دیگه‌ای، مثلا یه سیستم SSO باشه) بگیرن، بدون اینکه سرور ایمیل واقعی (Dovecot/Postfix) مستقیم به اون دیتابیس دسترسی داشته باشه.

برای اکثر خواننده‌های این کتابچه (که دواپس یا برنامه‌نویس بکند وب هستن)، این فصل بیشتر جنبه **آشنایی و کامل کردن تصویر کلی از قابلیت‌های Nginx** داره، نه چیزی که در کار روزمره زیاد بهش برخورد کنی.

---

## خلاصه این فایل

- ماژول `mail`، Nginx رو به یه Proxy برای IMAP/POP3/SMTP تبدیل می‌کنه.
- ا Nginx خودش صندوق پستی مدیریت نمی‌کنه؛ فقط احراز هویت (از طریق `auth_http` به یه بکند سفارشی) و اتصال به سرور ایمیل واقعی رو مدیریت می‌کنه.
- ا `auth_http` قلب این ماژوله؛ بکندت باید Headerهای `Auth-Status`/`Auth-Server`/`Auth-Port` رو برگردونه.
- ا SSL/TLS دقیقاً با همون Directiveهای آشنای HTTP (`ssl_certificate` و...) پیکربندی میشه.
- کاربرد این ماژول محدود به زیرساخت‌های ایمیل تخصصیه، نه پروژه‌های وب معمولی.

---

**فایل قبلی:** [۰۴ - Upstream پیشرفته](./04-advanced-upstream.md)
**فایل بعدی:** [۰۶ - آشنایی با NJS (اسکریپت‌نویسی جاوااسکریپت داخل Nginx)](./06-njs-scripting.md)
