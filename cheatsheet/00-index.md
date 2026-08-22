# Nginx Cheat Sheet — چیت‌شیت کامل و حرفه‌ای

این چیت‌شیت، برخلاف بقیه کتابچه، **روایی نیست** — فشرده و رفرنس‌محوره: جدول Directiveها، سینتکس دقیق، پیش‌فرض‌ها، و مثال کوتاه. برای وقتی که مفهوم رو بلدی و فقط سینتکس دقیق یا یادآوری سریع لازم داری.

اگه با یه Directive یا ماژول آشنا نیستی، اول به فصل/سناریوی مرتبط در بدنه اصلی کتابچه (لینک شده کنار هر بخش) مراجعه کن.

## فهرست فایل‌ها

1. [نصب، CLI، و سیگنال‌ها](./01-installation-cli-signals.md)
2. [ساختار کانفیگ، Core و Events](./02-config-structure-core-events.md)
3. [ا Proxy، Upstream، و Load Balancing](./03-proxy-upstream-loadbalancing.md)
4. [ا SSL/TLS و امنیت (Hardening)](./04-ssl-security-hardening.md)
5. [ا Caching، Compression، Headers، Rewrite](./05-caching-compression-headers-rewrite.md)
6. [ا Logging، متغیرها، و map](./06-logging-variables-map.md)
7. [ا Stream، Mail، NJS، HTTP/2، و کدهای وضعیت](./07-stream-mail-njs-status-codes.md)
8. [ا Performance Tuning و Gotchas رایج](./08-performance-gotchas.md)
9. [دستورالعمل‌های آماده (Quick Recipes)](./09-recipes-quick-solutions.md)
10. [رفرنس Regex و تبدیل Apache به Nginx](./10-regex-apache-migration.md)
11. [اسکلت کامل یک nginx.conf نمونه، آماده کپی](./11-full-config-skeleton.md)

## علامت‌های استفاده‌شده در جداول

- `[پیش‌فرض: X]` یعنی اگه Directive رو ننویسی، مقدار پیش‌فرضش X هست.
- ا `Context: http, server, location` یعنی این Directive توی کدوم سطح‌ها قابل نوشتنه.
- علامت ⚠️ یعنی نکته مهم یا خطرناک.

---

**بازگشت به فهرست اصلی کتابچه:** [README.md](../README.md)
