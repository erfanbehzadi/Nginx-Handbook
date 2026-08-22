# سناریو پیشرفته ۱۰: مقدمه‌ای بر اتوماسیون کانفیگ Nginx با Ansible

## هدف این سناریو

تا الان، هر تنظیمی که روی Nginx انجام دادیم، **دستی** بود — با SSH وصل شدیم، فایل رو ویرایش کردیم، `reload` زدیم. این روش برای یک سرور خوبه، ولی اگه ۱۰ تا یا ۱۰۰ تا سرور داشته باشی که باید همشون کانفیگ مشابهی داشته باشن، دستی انجام دادن این کار هم وقت‌گیره، هم مستعد خطای انسانیه. **Ansible** ابزاریه که این فرآیند رو خودکار می‌کنه.

## مفهوم سریع: Ansible چطور کار می‌کنه؟

ا Ansible یه ابزار **Configuration Management** هست. تو یه فایل متنی (به فرمت YAML) می‌نویسی که "می‌خوام سرور در این وضعیت باشه" (مثلاً: Nginx نصب باشه، این فایل کانفیگ با این محتوا وجود داشته باشه، این سرویس روشن باشه)، و Ansible از طریق SSH به سرور(ها) وصل میشه و این وضعیت رو **اعمال** می‌کنه — بدون نیاز به نصب هیچ نرم‌افزار اضافه‌ای روی خود سرورهای مقصد (برخلاف بعضی ابزارهای مشابه که نیاز به Agent دارن).

---

## قدم ۱: نصب Ansible (روی کامپیوتر خودت یا یه سرور مدیریتی، نه روی سرورهای مقصد)

```bash
sudo apt update
sudo apt install ansible -y
```

## قدم ۲: تعریف لیست سرورها (Inventory)

```bash
mkdir ~/ansible-nginx && cd ~/ansible-nginx
nano inventory.ini
```

```ini
[webservers]
server1 ansible_host=192.168.253.184 ansible_user=root
server2 ansible_host=192.168.253.185 ansible_user=root

```

این فایل می‌گه: یه گروه از سرورها به اسم `webservers` داریم، شامل سه تا سرور با این IPها. `ansible_user` مشخص می‌کنه با کدوم کاربر SSH بزنه.

## قدم ۳: تست اتصال

```bash
ansible webservers -i inventory.ini -m ping
```

- **`-i inventory.ini`**: از این فایل به‌عنوان لیست سرورها استفاده کن.
- **`-m ping`**: از یه Module آماده به اسم `ping` استفاده کن (که فقط چک می‌کنه آیا می‌تونه به سرور SSH بزنه و پاسخ بگیره، نه ping شبکه‌ای معمولی).

اگه همه‌چیز درست باشه، برای هر سرور یه پاسخ سبزرنگ `SUCCESS` می‌بینی.

---

## قدم ۴: نوشتن یک Playbook برای نصب و کانفیگ Nginx

ا **Playbook** فایلیه که مراحل مورد نیاز رو به ترتیب تعریف می‌کنه.

```bash
nano install-nginx.yml
```

```yaml
---
- name: نصب و پیکربندی پایه Nginx
  hosts: webservers
  become: true

  tasks:
    - name: به‌روزرسانی لیست پکیج‌ها
      apt:
        update_cache: yes

    - name: نصب Nginx
      apt:
        name: nginx
        state: present

    - name: کپی فایل کانفیگ سایت
      template:
        src: templates/site.conf.j2
        dest: /etc/nginx/sites-available/mysite.com

    - name: فعال‌سازی سایت (symlink)
      file:
        src: /etc/nginx/sites-available/mysite.com
        dest: /etc/nginx/sites-enabled/mysite.com
        state: link

    - name: تست کانفیگ Nginx
      command: nginx -t
      changed_when: false

    - name: باز کردن پورت‌های فایروال
      ufw:
        rule: allow
        name: "Nginx Full"

    - name: reload کردن Nginx
      service:
        name: nginx
        state: reloaded
```

بذارید ساختار کلی رو توضیح بدیم:

- ا **`hosts: webservers`**: این Playbook روی کدوم گروه از `inventory.ini` اجرا بشه.
- ا **`become: true`**: یعنی دستورات با سطح دسترسی بالا (`sudo`) اجرا بشن.
- ا **`tasks:`**: لیست مراحل، به ترتیب از بالا به پایین.
- هر Task از یه **Module** آماده Ansible استفاده می‌کنه (`apt`, `template`, `file`, `command`, `ufw`, `service`) — این‌ها معادل دستوراتی هستن که ما دستی زدیم (`apt install`, ویرایش فایل، `ln -s`, `nginx -t`, `ufw allow`, `systemctl reload`)، ولی Ansible خودش تضمین می‌کنه این کار **Idempotent** باشه — یعنی اگه Playbook رو چند بار اجرا کنی، نتیجه همیشه یکسانه (مثلاً اگه Nginx از قبل نصب بود، دوباره نصبش نمی‌کنه، فقط تایید می‌کنه که نصبه).

## قدم ۵: استفاده از Template برای فایل کانفیگ

نکته جالب اینجاست: به‌جای یه فایل کانفیگ ثابت، از یه **Template** (با فرمت Jinja2، پسوند `.j2`) استفاده کردیم که می‌تونه بین سرورهای مختلف، مقادیر متفاوتی داشته باشه:

```bash
mkdir templates
nano templates/site.conf.j2
```

```nginx
server {
    listen 80;
    server_name {{ domain_name }};

    root /var/www/{{ domain_name }}/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

ا `{{ domain_name }}` یه **متغیر Jinja2** هست (شبیه مفهوم متغیر Nginx که در فصل ۹ دیدیم، ولی این مال Ansible/Jinja2 هست، نه Nginx — دو تا سیستم کاملاً متفاوت که فقط تصادفاً هر دو از `{{ }}`/`$` برای متغیر استفاده می‌کنن). مقدار این متغیر رو می‌تونیم برای هر سرور جدا تعریف کنیم:

```ini
[webservers]
server1 ansible_host=192.168.253.184 ansible_user=root domain_name=site1.com
server2 ansible_host=192.168.253.185 ansible_user=root domain_name=site2.com
```

با این تنظیم، وقتی Ansible روی `server1` اجرا میشه، `{{ domain_name }}` با `site1.com` جایگزین میشه؛ روی `server2`، با `site2.com`.

## قدم ۶: اجرای Playbook

```bash
ansible-playbook -i inventory.ini install-nginx.yml
```

Ansible به ترتیب، هر Task رو روی **همه سرورهای گروه `webservers`** (به‌صورت موازی، نه یکی‌یکی) اجرا می‌کنه و نتیجه هر مرحله رو نشون می‌ده:

```
TASK [نصب Nginx] ***********************************
changed: [server1]
changed: [server2]
ok: [server3]
```

- **`changed`**: این Task واقعاً یه تغییری روی سرور ایجاد کرد (مثلاً چیزی که قبلاً نبود، نصب شد).
- **`ok`**: هیچ تغییری لازم نبود (مثلاً چون از قبل دقیقاً همون‌طوری بود که Playbook می‌خواست) — این همون ویژگی Idempotent هست.

---

## قدم ۷: چرا این روش بهتر از اسکریپت‌های bash ساده‌ست؟

ممکنه فکر کنی می‌شد همین کارو با یه اسکریپت bash ساده هم انجام داد. تفاوت‌های کلیدی:

1. ا **Idempotency**: اگه یه اسکریپت bash رو دوبار اجرا کنی، ممکنه خطا بده (مثلاً چون سعی می‌کنه یه symlink که از قبل هست رو دوباره بسازه). Ansible خودش این حالت‌ها رو مدیریت می‌کنه.
2. **گزارش‌دهی واضح**: می‌بینی دقیقاً کدوم مرحله روی کدوم سرور چه تغییری ایجاد کرد.
3. **اجرای موازی**: به‌جای زدن دستور به هر سرور جدا-جدا، همه سرورها همزمان پردازش میشن.
4. **مستندسازی خودکار**: خود Playbook، مستندات دقیقی از "این سرورها باید دقیقاً چه وضعیتی داشته باشن" هست — یعنی هر کسی که این فایل رو بخونه، می‌فهمه معماری دقیقاً چطوریه، بدون نیاز به دستور دستی زدن و حدس زدن.

---

## خلاصه این سناریو

- ا Ansible با فایل `inventory.ini` (لیست سرورها) و `Playbook` (لیست مراحل)، فرآیند نصب/کانفیگ Nginx رو خودکار می‌کنه.
- هر مرحله (Task) از یه Module آماده استفاده می‌کنه (`apt`, `template`, `service` و...).
- با `Template` (فایل `.j2`)، می‌تونی کانفیگ‌های متفاوت برای سرورهای مختلف، از یه فایل واحد بسازی.
- مزیت اصلی نسبت به اسکریپت دستی: Idempotency (اجرای تکراری بی‌خطر)، گزارش‌دهی واضح، اجرای موازی روی چندین سرور.
- این فقط یه مقدمه ساده بود؛ Ansible قابلیت‌های خیلی بیشتری (Roles, Handlers, Vault برای رمزها و...) داره که برای پروژه‌های بزرگ‌تر به کار میان.



![se](./assets/10.png)
---

**سناریو قبلی:** [۰۹ - Docker](./09-docker.md)
**سناریو بعدی:** [۱۱ - Case Study: دیپلوی کامل یک سایت وردپرسی](./11-case-study-wordpress.md)
