# چیت‌شیت ۱۰: رفرنس Regex و تبدیل Apache به Nginx

## رفرنس Regex برای `location` و `rewrite` (PCRE)

Nginx از کتابخونه PCRE (Perl Compatible Regular Expressions) استفاده می‌کنه. الگوهای پرکاربرد:

| الگو | معنی | مثال |
|---|---|---|
| `^` | ابتدای رشته | `^/api` |
| `$` | انتهای رشته | `\.php$` |
| `.` | هر کاراکتر | `a.c` می‌خوره به `abc`, `axc` |
| `*` | صفر یا بیشتر تکرار قبلی | `a*` |
| `+` | یک یا بیشتر تکرار | `\d+` (یک یا چند رقم) |
| `?` | صفر یا یک تکرار (اختیاری) | `colou?r` |
| `\d` | هر رقم | `\d{4}` (دقیقاً ۴ رقم) |
| `\w` | حرف/رقم/آندرلاین | `\w+` |
| `\s` | فاصله خالی | — |
| `[abc]` | یکی از این کاراکترها | `[a-zA-Z0-9-]` |
| `[^abc]` | هر چیزی غیر از این کاراکترها | `[^/]+` (هر چیزی به‌جز `/`) |
| `(...)` | گروه (قابل ارجاع با `$1`, `$2`) | `(\d+)` |
| `(?:...)` | گروه بدون ارجاع (Non-capturing) | `(?:jpg|png)` |
| `(?<name>...)` | گروه با نام (در `server_name`) | `(?<tenant>[^.]+)` |
| `\|` | یا (OR) | `\.(jpg\|png\|gif)$` |
| `{n,m}` | بین n تا m بار تکرار | `\d{2,4}` |

### ⚠️ محدودیت مهم PCRE در Nginx

- ا **Lookbehind** (`(?<=...)`, `(?<!...)`) در نسخه‌های قدیمی‌تر PCRE (که هنوز روی بعضی سیستم‌ها نصبه) پشتیبانی محدودی داره؛ همیشه قبل از تکیه بهش، با `nginx -t` تست کن.
- ا Nginx **Greedy Matching** پیش‌فرض PCRE رو داره — یعنی `.*` تا حد امکان بیشترین چیز رو می‌گیره؛ برای غیر-حریصانه از `.*?` استفاده کن.

### مثال‌های ترکیبی پرکاربرد

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ { }     # چند پسوند فایل، غیرحساس به حروف
location ~ ^/user/(\d+)/profile$ { }                  # عدد در مسیر
location ~* ^/api/v[0-9]+/                            # نسخه‌بندی API
server_name ~^(?<sub>.+)\.example\.com$;               # استخراج زیردامنه
if ($request_uri ~* "\.\.(/|$)") { return 403; }       # جلوگیری از Path Traversal
```

---

## جدول تبدیل سریع: Apache به Nginx

| Apache (`.htaccess` / httpd.conf) | معادل Nginx |
|---|---|
| `<Directory>` | `location` |
| `<VirtualHost *:80>` | `server { listen 80; }` |
| `ServerName example.com` | `server_name example.com;` |
| `DocumentRoot /var/www/html` | `root /var/www/html;` |
| `DirectoryIndex index.html` | `index index.html;` |
| `Redirect 301 /old /new` | `return 301 /new;` (در `location = /old`) |
| `RewriteEngine On` + `RewriteRule` | `rewrite regex replacement flag;` |
| `RewriteCond` | معمولاً با `map` یا `if` جایگزین میشه (کاملاً یکسان نیست) |
| `<FilesMatch "\.php$">` + `SetHandler` | `location ~ \.php$ { fastcgi_pass ...; }` |
| `AllowOverride All` | مفهومی معادل نداره (Nginx فایل `.htaccess` رو نمی‌خونه؛ باید مستقیم در کانفیگ اصلی بنویسی) |
| `Order Allow,Deny` + `Allow from` | `allow`/`deny` (با ترتیب معکوس منطقی — دقت کن) |
| `AuthType Basic` + `AuthUserFile` | `auth_basic` + `auth_basic_user_file` |
| `ProxyPass /api http://backend/` | `location /api { proxy_pass http://backend/; }` |
| `ProxyPassReverse` | خودکار انجام میشه (یا `proxy_redirect` برای کنترل دقیق) |
| `Header set X-Frame-Options SAMEORIGIN` | `add_header X-Frame-Options SAMEORIGIN always;` |
| `ErrorDocument 404 /404.html` | `error_page 404 /404.html;` |
| `LimitRequestBody 10485760` | `client_max_body_size 10m;` |
| `mod_deflate` (`AddOutputFilterByType DEFLATE`) | `gzip on; gzip_types ...;` |
| `mod_expires` (`ExpiresByType`) | `expires 30d;` |
| `mod_rewrite` Flag `[L]` | `rewrite ... last;` یا `break;` |
| `mod_rewrite` Flag `[R=301]` | `rewrite ... permanent;` یا `return 301 ...;` |
| `mod_rewrite` Flag `[NC]` | استفاده از `~*` به‌جای `~` |
| `KeepAlive On` + `KeepAliveTimeout` | `keepalive_timeout N;` (پیش‌فرض فعال) |
| `MaxClients` / `MaxRequestWorkers` | `worker_processes` × `worker_connections` |
| `.htaccess` به‌طور کلی | **وجود نداره** — همه تنظیمات باید در فایل کانفیگ اصلی Nginx (و بعد از هر تغییر، `reload`) باشن |

### تفاوت مفهومی مهم: بدون `.htaccess`

بزرگ‌ترین تفاوت معماری: در Apache، هر پوشه می‌تونه فایل `.htaccess` مخصوص خودش داشته باشه که Apache در **هر درخواست** دوباره می‌خونتش (سربار کارایی، ولی انعطاف بالا برای هاست‌های اشتراکی). Nginx عمداً این قابلیت رو نداره — تمام تنظیمات مرکزی و در فایل‌های کانفیگ اصلی هستن، که فقط موقع `reload` خونده میشن، نه هر درخواست (همین یکی از دلایل اصلی سرعت بالاتر Nginz).

---

**فایل قبلی:** [۰۹ - Quick Recipes](./09-recipes-quick-solutions.md)
**فایل بعدی:** [۱۱ - اسکلت کامل یک nginx.conf نمونه](./11-full-config-skeleton.md)
