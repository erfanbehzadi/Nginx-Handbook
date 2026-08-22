# رفرنس ماژول ۳: `ngx_http_map_module` و `ngx_http_split_clients_module`

ماژول `map` رو در فصل ۹ و در سناریوهای GeoIP/CORS به‌صورت کاربردی زیاد دیدیم. اینجا رسمی و کامل جمع‌بندیش می‌کنیم، و کنارش یه ماژول خواهر معرفی می‌کنیم که دقیقاً برای A/B Testing ساخته شده.

---

## `ngx_http_map_module` — رفرنس کامل

**کاربرد:** ساختن یه متغیر جدید، که مقدارش بر اساس یه **نگاشت (Mapping)** از مقدار یه متغیر دیگه تعیین میشه. جایگزین امن‌تر و خواناتر برای اکثر موارد استفاده از `if`.

### سینتکس کامل

```nginx
map $source_variable $new_variable {
    default   value_if_no_match;
    pattern1  value1;
    pattern2  value2;
}
```

### قابلیت‌های پیشرفته‌تر که هنوز کامل ندیده بودیم

**تطابق با Regex** (با `~` یا `~*`، مثل `location`):

```nginx
map $http_user_agent $is_mobile {
    default 0;
    ~*android 1;
    ~*iphone  1;
}
```

**تطابق با Wildcard** (ستاره در ابتدا یا انتهای الگو):

```nginx
map $host $backend_pool {
    default          main_pool;
    *.staging.com    staging_pool;
    shop.example.com shop_pool;
}
```

**ترکیب چند نتیجه با `hostnames`** (بهینه‌سازی برای زمانی که کلید‌ها همه دامنه هستن):

```nginx
map $host $backend {
    hostnames;
    default         main_pool;
    www.example.com main_pool;
    *.example.com   wildcard_pool;
}
```

**استفاده از نتیجه یک `map` به‌عنوان ورودی `map` دیگه** (Chaining):

```nginx
map $http_x_forwarded_proto $real_scheme {
    default $scheme;
    https   https;
}

map $real_scheme $is_secure {
    https 1;
    http  0;
}
```

### Directive مهم: `map_hash_bucket_size` و `map_hash_max_size`

برای `map`های خیلی بزرگ (هزاران کلید)، ممکنه لازم بشه حافظه Hash Table رو دستی افزایش بدی:

```nginx
map_hash_max_size 4096;
map_hash_bucket_size 128;
```

این تنظیمات باید در سطح `http` باشن، نه داخل خود `map`.

---

## `ngx_http_split_clients_module` — تقسیم ترافیک برای A/B Testing

**کاربرد:** برخلاف `map` که بر اساس **محتوای** یه متغیر تصمیم می‌گیره، `split_clients` بر اساس یه **درصد از پیش تعیین‌شده و ثابت** (نه محتوای واقعی درخواست)، کاربرها رو به گروه‌های مختلف تقسیم می‌کنه — دقیقاً چیزی که برای A/B Testing لازمه.

### مثال: تقسیم ۵۰/۵۰ کاربرها بین دو نسخه از یک صفحه

```nginx
split_clients "${remote_addr}${http_user_agent}" $variant {
    50%     "A";
    50%     "B";
}

server {
    location / {
        add_header X-AB-Variant $variant;

        if ($variant = "A") {
            proxy_pass http://backend_version_a;
        }
        if ($variant = "B") {
            proxy_pass http://backend_version_b;
        }
    }
}
```

بذارید دقیق ببینیم چطور کار می‌کنه:

- ا **`"${remote_addr}${http_user_agent}"`**: یه رشته ورودی که از ترکیب IP و User-Agent کاربر ساخته میشه. Nginx این رشته رو با یه الگوریتم هش (MurmurHash2) پردازش می‌کنه تا یه عدد ثابت و **قابل‌تکرار** برای همون کاربر تولید کنه.
- ا **`50% "A"; 50% "B";`**: بر اساس اون عدد هش‌شده، دقیقاً ۵۰٪ کاربرها همیشه گروه "A" و ۵۰٪ دیگه همیشه گروه "B" میشن.

### چرا این بهتر از یه انتخاب تصادفی واقعی (Random) است؟

نکته کلیدی: چون ورودی هش (IP + User-Agent) برای یه کاربر مشخص **ثابت** می‌مونه، همون کاربر همیشه **همون گروه** رو می‌گیره (حداقل تا وقتی IP یا مرورگرش عوض نشه) — یعنی یه کاربر که امروز نسخه "A" رو دیده، فردا هم دوباره "A" رو می‌بینه، نه یه انتخاب تصادفی جدید هر بار. این برای آزمایش A/B واقعی حیاتیه؛ وگرنه تجربه کاربر ناپایدار میشه.

### مثال با درصدهای نامساوی و چند گروه

```nginx
split_clients "${remote_addr}" $ab_group {
    10%     "new_feature";
    20%     "beta_ui";
    *       "control";
}
```

`*` به‌جای درصد، یعنی "بقیه همه چیزی که باقی مونده" (اینجا ۷۰٪) — دقیقاً مثل `default` در `map`.

---

## مقایسه مستقیم: کجا `map`، کجا `split_clients`؟

| نیاز | ابزار مناسب |
|---|---|
| تصمیم بر اساس **محتوای واقعی** یه چیز (کشور، User-Agent، Header) | `map` |
| تقسیم **تصادفی ولی پایدار** کاربرها به گروه‌های آزمایشی، بدون رابطه با محتوای درخواست | `split_clients` |
| ترکیب هر دو (مثلاً فقط کاربرهای موبایل رو وارد A/B Test کن) | اول `map` برای فیلتر موبایل، بعد `split_clients` روی همون زیرمجموعه |

---

## خلاصه این فایل

- ا `map`: نگاشت مقدار یه متغیر به مقدار متغیر دیگه؛ پشتیبانی از Regex، Wildcard، و Chaining.
- ا `split_clients`: تقسیم پایدار و درصدی کاربرها به گروه‌های مختلف — دقیقاً برای A/B Testing طراحی شده.
- هر دو، جایگزین‌های امن‌تر و خواناتر از `if` پیچیده هستن (طبق هشدار فصل ۹).

---

**فایل قبلی:** [۰۲ - کنترل دسترسی و تشخیص کلاینت](./02-access-detection-modules.md)
**فایل بعدی:** [۰۴ - Upstream پیشرفته: Keepalive و Zone](./04-advanced-upstream.md)
