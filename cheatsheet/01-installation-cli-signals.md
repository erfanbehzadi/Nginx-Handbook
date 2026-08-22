# چیت‌شیت ۱: نصب، CLI، و سیگنال‌ها

## نصب

```bash
sudo apt update && sudo apt install nginx -y          # Ubuntu/Debian
sudo dnf install nginx -y                              # CentOS/RHEL/Fedora
sudo apt install nginx-extras -y                        # با ماژول‌های اضافه/debug
```

## دستورات CLI باینری `nginx`

| دستور | کاربرد |
|---|---|
| `nginx -v` | نمایش نسخه |
| `nginx -V` | نسخه + همه فلگ‌های compile + ماژول‌ها |
| `nginx -t` | تست سینتکس کانفیگ |
| `nginx -T` | تست + چاپ کل کانفیگ نهایی (همه include ها ترکیب‌شده) |
| `nginx -s reload` | ارسال سیگنال reload (بدون قطعی) |
| `nginx -s reopen` | باز کردن مجدد فایل‌های لاگ (بعد از logrotate) |
| `nginx -s stop` | توقف فوری (Fast Shutdown) |
| `nginx -s quit` | توقف مهلت‌دار (Graceful Shutdown) |
| `nginx -c /path/to/nginx.conf` | اجرا با فایل کانفیگ سفارشی |
| `nginx -g "directive;"` | override یه Directive از خط فرمان |

## دستورات `systemctl`

| دستور | کاربرد |
|---|---|
| `systemctl start\|stop\|restart\|reload nginx` | مدیریت سرویس |
| `systemctl status nginx` | وضعیت فعلی |
| `systemctl enable\|disable nginx` | فعال/غیرفعال‌سازی اجرای خودکار در بوت |
| `journalctl -u nginx -f` | لاگ زنده سرویس (سطح systemd) |

## سیگنال‌های خام Master Process

ا `systemctl reload/restart` در پس‌زمینه این سیگنال‌ها رو به Master Process می‌فرسته (`kill -SIGNAL $(cat /var/run/nginx.pid)`):

| سیگنال | کاربرد |
|---|---|
| `TERM`, `INT` | توقف فوری (Fast Shutdown) |
| `QUIT` | توقف مهلت‌دار — منتظر می‌مونه درخواست‌های در حال پردازش تموم بشن |
| `HUP` | بارگذاری مجدد کانفیگ (معادل `reload`) — Workerهای جدید با کانفیگ جدید ساخته میشن، قدیمی‌ها به‌آرامی خاموش میشن |
| `USR1` | باز کردن مجدد فایل‌های لاگ — برای بعد از `logrotate`، بدون نیاز به ری‌استارت کامل |
| `USR2` | **Binary Upgrade** — آپگرید خود فایل اجرایی Nginx بدون قطعی سرویس (مراحل کامل پایین) |
| `WINCH` | خاموش کردن تدریجی Workerهای قدیمی، بدون خاموش کردن Master (بخشی از فرآیند Binary Upgrade) |

### فرآیند کامل Binary Upgrade (آپگرید بدون قطعی خود Nginx)

```bash
# ۱. file  اجرایی جدید Nginx رو جایگزین قدیمی کن (بدون ری‌استارت)
sudo cp /usr/sbin/nginx /usr/sbin/nginx.old
# نصب نسخه جدید (apt upgrade یا کامپایل جدید) در همون مسیر

# ۲. به Master قدیمی بگو باینری جدید رو لود کنه (یه Master جدید کنارش می‌سازه)
sudo kill -USR2 $(cat /var/run/nginx.pid)

# ۳. حالا دو تا Master داری (قدیمی + جدید)؛ به Workerهای قدیمی بگو تدریجاً خاموش بشن
sudo kill -WINCH $(cat /var/run/nginx.pid.oldbin)

# ۴. اگه همه‌چیز سالم بود، Master قدیمی رو کامل ببند
sudo kill -QUIT $(cat /var/run/nginx.pid.oldbin)

# در صورت مشکل، Rollback فوری:
sudo kill -HUP $(cat /var/run/nginx.pid.oldbin)
sudo kill -QUIT $(cat /var/run/nginx.pid)
```

⚠️ این روش، پیشرفته‌ترین سطح Zero-Downtime Upgrade در Nginzه — کل فایل اجرایی عوض میشه بدون از دست دادن هیچ اتصال فعال.

## دستورات پرکاربرد عیب‌یابی سریع

```bash
sudo ss -tulpn | grep nginx              # پورت‌هایی که Nginx گوش می‌ده
ps aux | grep nginx                       # پروسه‌های Master/Worker
sudo tail -f /var/log/nginx/error.log     # لاگ زنده خطا
sudo tail -f /var/log/nginx/access.log    # لاگ زنده دسترسی
curl -I http://localhost                  # تست سریع Header
curl -IL http://localhost                 # تست + دنبال کردن ریدایرکت‌ها
nproc                                     # تعداد هسته CPU (برای worker_processes)
dig example.com +short                    # چک DNS
```

---

**فایل بعدی:** [۰۲ - ساختار کانفیگ](./02-config-structure-core-events.md)
