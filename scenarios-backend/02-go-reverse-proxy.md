# سناریو بکند ۲: Reverse Proxy برای اپلیکیشن Go

## هدف این سناریو

حالا سراغ Go می‌ریم. تفاوت کلیدی که در فصل ۲ اشاره کردیم رو اینجا عملاً می‌بینیم: بر خلاف Python که نیاز به یه لایه واسط جدا (Gunicorn) داشت، **زبان Go خودش یه سرور HTTP داخلی، بسیار بهینه و آماده Production داره** (پکیج استاندارد `net/http`) — پس نیازی به هیچ ابزار واسط اضافه‌ای نداریم؛ مستقیم برنامه Go رو اجرا می‌کنیم و Nginx جلوش می‌شینه.

---

## قدم ۱: ساختن یک اپلیکیشن Go ساده

فرض می‌کنیم Go روی سرورت نصبه (`sudo apt install golang-go -y` اگه نداری).

```bash
mkdir ~/go-demo && cd ~/go-demo
nano main.go
```

```go
package main

import (
	"encoding/json"
	"log"
	"net/http"
)

func homeHandler(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "text/plain; charset=utf-8")
	w.Write([]byte("سلام از Go! این پاسخ مستقیماً از سرور داخلی Go می‌آید.\n"))
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]string{"status": "ok"})
}

func main() {
	http.HandleFunc("/", homeHandler)
	http.HandleFunc("/health", healthHandler)

	log.Println("سرور روی پورت 8080 در حال اجراست")
	log.Fatal(http.ListenAndServe("127.0.0.1:8080", nil))
}
```

نکته کلیدی همینجاست: `http.ListenAndServe("127.0.0.1:8080", nil)` — این یه خط، **کل چیزی** هست که برای داشتن یه سرور HTTP کامل، با پشتیبانی از هزاران اتصال همزمان (به‌خاطر مدل Goroutine در Go که هر درخواست رو در یه Goroutine سبک‌وزن جدا پردازش می‌کنه)، نیاز داریم. هیچ Gunicorn یا ابزار واسط دیگه‌ای لازم نیست.

## قدم ۲: کامپایل و اجرا

```bash
go build -o goapp main.go
./goapp
```

ا `go build` سورس کد رو به یه فایل اجرایی باینری (`goapp`) تبدیل می‌کنه — این یکی از مزیت‌های بزرگ Go: خروجی نهایی، یه فایل اجرایی مستقل و کوچیکه که هیچ نیازی به نصب runtime جداگانه (مثل چیزی که Python یا Node نیاز دارن) روی سرور مقصد نداره.

می‌تونی مستقیم از سرورت تستش کنی:

```bash
curl http://127.0.0.1:8080
```

## قدم ۳: نگه داشتن اپلیکیشن Go روشن با `systemd`

دقیقاً مثل کاری که برای Gunicorn (سناریوی قبل) کردیم، اینجا هم به یه Service نیاز داریم:

```bash
sudo nano /etc/systemd/system/goapp.service
```

```ini
[Unit]
Description=Go Demo Application
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/home/youruser/go-demo
ExecStart=/home/youruser/go-demo/goapp

Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start goapp
sudo systemctl enable goapp
```

توجه کن که اینجا برخلاف Gunicorn، دیگه نیازی به مشخص کردن `--workers` یا هیچ فلگ خاصی نیست — چون خود مدل همزمانی Go (Goroutine) این کارو خودکار و به بهترین شکل انجام می‌ده، بدون نیاز به تنظیم دستی تعداد Workerها.

---

## قدم ۴: پیکربندی Nginx

```bash
sudo nano /etc/nginx/sites-available/goapp.example.com
```

```nginx
server {
    listen 80;
    server_name goapp.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/goapp.example.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

الگو دقیقاً همون چیزیه که در فصل ۷ و سناریوهای قبلی بارها دیدیم — این یکی از نکات جالب Nginxه: از دید Nginx، فرقی نمی‌کنه بکندت با چه زبانی نوشته شده؛ چون همه از پروتکل استاندارد HTTP صحبت می‌کنن، همون الگوی `proxy_pass` + چهار `proxy_set_header` همیشه کار می‌کنه.

---

## قدم ۵: پس اگه Nginx لازم نیست کار خاصی برای Go انجام بده، چرا اصلاً جلوش می‌ذاریمش؟

این یه سوال منطقیه، چون گفتیم Go خودش یه سرور HTTP کامل و بهینه داره. دلایل اصلی که همچنان Nginx رو جلوی Go می‌ذاریم (که دقیقاً همون دلایلی هستن که در فصل ۲ برای Reverse Proxy به‌طور کلی گفتیم):

1. **مدیریت متمرکز SSL**: نمی‌خوای منطق گرفتن/تمدید گواهی Let's Encrypt رو داخل کد Go خودت پیاده کنی (هرچند از نظر فنی امکانش هست، ولی معمولاً بهتره این مسئولیت از کد اپلیکیشن جدا باشه).
2. ا **Virtual Hosting**: اگه چند تا سایت/سرویس روی همون سرور داری، Nginx می‌تونه همه‌شون رو (چه Go، چه Python، چه استاتیک) مدیریت کنه.
3. ا **Load Balancing بین چند نمونه**: اگه بعداً بخوای چند نمونه از اپ Go رو اجرا کنی (سناریوی بعدی همین بخش رو ببین)، Nginx این کارو مدیریت می‌کنه.
4. ا **Caching، Rate Limiting، Gzip، Security Headers**: همه این قابلیت‌هایی که در طول کتابچه یاد گرفتیم، در سطح Nginx متمرکز میشن، به‌جای اینکه در کد هر اپلیکیشن (چه Python، چه Go) جدا-جدا پیاده‌سازی بشن.
5. **سرو فایل استاتیک بهینه‌تر**: (که در سناریوی بعدی همین بخش دقیق می‌بینیم) Nginx برای سرو فایل‌های استاتیک، بهینه‌تر از سرور داخلی Goئه.

---

## خلاصه این سناریو

- ا Go نیازی به لایه واسط (مثل Gunicorn برای Python) نداره؛ سرور HTTP داخلیش (`net/http`) برای Production آماده و بهینه‌ست.
- کامپایل با `go build`، خروجی یه فایل اجرایی مستقل و قابل‌انتقاله.
- برای پایداری، از `systemd` استفاده کن (دقیقاً مثل هر سرویس دیگه‌ای).
- کانفیگ Nginx، دقیقاً همون الگوی استاندارد `proxy_pass` است — از دید Nginx، زبان بکند اهمیتی نداره.
- ا Nginx همچنان جلوی Go می‌مونه، نه برای رفع ضعف Go، بلکه برای تمرکز مسئولیت‌های SSL، Virtual Hosting، Caching، Load Balancing و... در یک لایه مشترک.


![se](./assets/2.png)

---

**سناریو قبلی:** [۰۱ - Python با Gunicorn](./01-python-gunicorn.md)
**سناریو بعدی:** [۰۳ - سرو فایل‌های استاتیک/مدیا جدا از اپ](./03-static-media-serving.md)
