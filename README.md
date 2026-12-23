# کتابچه آموزش جامع Nginx 

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

راهنمای کامل Nginx برای دواپس‌ها، سیس‌ادمین‌ها، و برنامه‌نویس‌های بکند (Python/Go)، از مفاهیم پایه‌ای HTTP تا معماری‌های میکروسرویس، Docker، و اتوماسیون.

[English index / English project overview](./README.en.md) — The chapter content is currently in Persian.

این کتابچه فرض می‌کنه خواننده هیچ پیش‌زمینه‌ای از لینوکس، شبکه، یا کانفیگ سرور نداره؛ همه‌چیز از پایه‌ترین سطح توضیح داده شده و بعد قدم‌به‌قدم به سناریوهای واقعی و پیشرفته می‌رسه.

---

## بخش ۱: مفاهیم پایه

پیش‌نیاز مشترک همه بخش‌ها. اگه تازه‌کاری، از اینجا شروع کن.

1. [وب سرور چیست و HTTP چطور کار می‌کند](./01-web-server-http.md)
2. [ا Nginx چیست و چرا اینقدر معروفه؟](./02-what-is-nginx.md)
3. [نصب Nginx روی سرور](./03-installation.md)
4. [ساختار فایل‌ها و پوشه‌های Nginx](./04-file-structure.md)
5. [دستورات مدیریتی Nginx](./05-management-commands.md)
6. [آناتومی فایل کانفیگ (Directive و Context)](./06-config-anatomy.md)
7. [ا Virtual Host، Reverse Proxy، و لاگ‌ها](./07-vhost-proxy-logs.md)
8. [معماری داخلی Nginx (Master/Worker)](./08-architecture-deep-dive.md)
9. [متغیرهای Nginx (Variables)](./09-variables.md)
10. [ماژول‌های Nginx و نصب از سورس](./10-modules-source-install.md)

---

## بخش ۲: سناریوهای پایه دواپس/سیس‌ادمین

پیاده‌سازی عملی و قدم‌به‌قدم رایج‌ترین نیازهای یه سرور واقعی.

1. [اجرا کردن یک وبسایت استاتیک ساده](./scenarios-devops-basic/01-static-website.md)
2. [چند دامنه روی یک سرور (Virtual Hosting)](./scenarios-devops-basic/02-multiple-domains.md)
3. [ا Reverse Proxy برای یک اپلیکیشن](./scenarios-devops-basic/03-reverse-proxy-app.md)
4. [ا Load Balancing بین چند نمونه از یک اپ](./scenarios-devops-basic/04-load-balancing.md)
5. [نصب و کانفیگ SSL با Let's Encrypt (Certbot)](./scenarios-devops-basic/05-ssl-lets-encrypt.md)
6. [ریدایرکت HTTP به HTTPS و www به non-www](./scenarios-devops-basic/06-redirects.md)
7. [کش کردن پاسخ‌ها با proxy_cache](./scenarios-devops-basic/07-caching.md)
8. [ا Rate Limiting و محافظت اولیه از حملات](./scenarios-devops-basic/08-rate-limiting.md)
9. [فشرده‌سازی پاسخ‌ها با Gzip](./scenarios-devops-basic/09-gzip-compression.md)
10. [ا Security Headers پایه (HSTS، X-Frame-Options و...)](./scenarios-devops-basic/10-security-headers.md)
11. [مانیتورینگ ساده و عیب‌یابی خطاهای رایج (502، 504، 413)](./scenarios-devops-basic/11-monitoring-troubleshooting.md)
12. [لاگ پیشرفته: فرمت سفارشی و Syslog](./scenarios-devops-basic/12-advanced-logging.md)

---

## بخش ۳: سناریوهای پیشرفته دواپس/سیس‌ادمین

1. [ا Load Balancing برای TCP/UDP (ماژول Stream)](./scenarios-devops-advanced/01-tcp-udp-load-balancing.md)
2. [ا GeoIP و محدودیت دسترسی بر اساس کشور](./scenarios-devops-advanced/02-geoip.md)
3. [فعال‌سازی HTTP/2 (و آشنایی با HTTP/3)](./scenarios-devops-advanced/03-http2.md)
4. [ا Access Control و Basic Authentication](./scenarios-devops-advanced/04-access-control.md)
5. [تنظیم CORS در سطح Nginx](./scenarios-devops-advanced/05-cors.md)
6. [لینک‌های امن و منقضی‌شونده (Secure Link)](./scenarios-devops-advanced/06-secure-links.md)
7. [ماژول Rewrite و URL های زیبا](./scenarios-devops-advanced/07-rewrite-pretty-urls.md)
8. [ا Nginx به‌عنوان API Gateway ساده](./scenarios-devops-advanced/08-api-gateway.md)
9. [استفاده از Nginx با Docker](./scenarios-devops-advanced/09-docker.md)
10. [مقدمه‌ای بر اتوماسیون با Ansible](./scenarios-devops-advanced/10-ansible-intro.md)
11. [ا Case Study: دیپلوی کامل یک سایت وردپرسی](./scenarios-devops-advanced/11-case-study-wordpress.md)
12. [عیب‌یابی پیشرفته (اولویت Location، مشکلات if)](./scenarios-devops-advanced/12-advanced-troubleshooting.md)

---

## بخش ۴: سناریوهای برنامه‌نویس بکند (Python/Go)

مخصوص کسایی که اپلیکیشن Python یا Go می‌نویسن و می‌خوان بدونن Nginx دقیقاً چطور جلوی کدشون قرار می‌گیره.

1. [ا Reverse Proxy برای Python با Gunicorn (Django/Flask)](./scenarios-backend/01-python-gunicorn.md)
2. [ا Reverse Proxy برای اپلیکیشن Go](./scenarios-backend/02-go-reverse-proxy.md)
3. [سرو فایل‌های استاتیک و مدیا جدا از اپلیکیشن](./scenarios-backend/03-static-media-serving.md)
4. [تنظیم پشتیبانی از WebSocket](./scenarios-backend/04-websocket.md)
5. [مدیریت Timeout ها و بافرها](./scenarios-backend/05-timeouts-buffers.md)
6. [اجرای چند نسخه از اپ پشت Nginx (Blue-Green Deployment)](./scenarios-backend/06-multiple-instances-blue-green.md)
7. [ا FastCGI برای پایتون (روش جایگزین Gunicorn)](./scenarios-backend/07-fastcgi-python.md)
8. [پیکربندی gRPC با Nginx](./scenarios-backend/08-grpc-go.md)
9. [ا CORS از دید بکند: Nginx یا کد اپلیکیشن؟](./scenarios-backend/09-cors-backend-perspective.md)
10. [ا Containerize کردن اپلیکیشن با Docker Compose](./scenarios-backend/10-docker-compose-python-go.md)
11. [ا Case Study نهایی: API Gateway واقعی برای Python و Go](./scenarios-backend/11-final-case-study.md)

---

## بخش ۵: رفرنس ماژول‌به‌ماژول

برخلاف بخش‌های قبلی که سناریومحور بودن، این بخش به سبک **رفرنس فشرده** نوشته شده: هر ماژول مستندات رسمی nginx.org که در سناریوهای اصلی کتابچه بهش نپرداختیم، با کاربرد + جدول Directiveهای کلیدی + یه مثال کوتاه معرفی شده. برای تکمیل پوشش مستندات رسمی و دو کتاب مرجع (NGINX Cookbook و NGINX HTTP Server) اضافه شده.

1. [ماژول‌های تولید و تغییر محتوا (addition, sub_filter, image_filter, ssi و...)](./module-reference/01-content-modules.md)
2. [ماژول‌های کنترل دسترسی و تشخیص کلاینت (geo, referer, browser, userid, dav)](./module-reference/02-access-detection-modules.md)
3. [ا map و split_clients: تصمیم‌گیری و A/B Testing](./module-reference/03-map-split-clients.md)
4. [ا Upstream پیشرفته: Keepalive، Zone، و Resolve پویا](./module-reference/04-advanced-upstream.md)
5. [ماژول Mail Proxy (SMTP/IMAP/POP3)](./module-reference/05-mail-proxy-module.md)
6. [آشنایی با NJS (اسکریپت‌نویسی جاوااسکریپت داخل Nginx)](./module-reference/06-njs-scripting.md)
7. [ماژول‌های Stream پیشرفته: ssl_preread و proxy_protocol](./module-reference/07-advanced-stream-modules.md)
8. [ا Media Streaming: پخش ویدیو با MP4 و HLS](./module-reference/08-media-streaming.md)
9. [ماژول‌های Perl و XSLT](./module-reference/09-perl-xslt-modules.md)
10. [کامپایل عمیق از سورس (فلگ‌های کامل، ماژول‌های شخص‌ثالث، بسته‌بندی deb)](./module-reference/10-deep-source-compilation.md)

---

## چطور از این کتابچه استفاده کنم؟

- **اگه کاملاً تازه‌کاری**: از بخش ۱ به ترتیب شروع کن، بعد بخش ۲.
- **اگه دواپس/سیس‌ادمین هستی**: بعد از بخش ۱ و ۲، برو سراغ بخش ۳.
- **اگه برنامه‌نویس بکند هستی**: بعد از بخش ۱ (حتماً کامل بخونش) و حداقل سناریوهای ۱، ۳، ۵، ۷ از بخش ۲، می‌تونی مستقیم بری سراغ بخش ۴.
- **اگه فقط دنبال یه راه‌حل خاصی**: از فهرست بالا مستقیم به همون فایل برو؛ هر فایل ارجاعات لازم به فصل‌های پیش‌نیاز رو در متن خودش داره.
- **اگه دنبال یه ماژول خاص یا مفهومی هستی که در سناریوهای اصلی پیدا نکردی**: به بخش ۵ (رفرنس ماژول‌به‌ماژول) سر بزن.
