# Component Settings
# تنظیمات کامپوننت

> **Video Source:** [Component Settings](https://www.youtube.com/watch?v=V2WkTjNFjvo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
> **منبع ویدیو:** [تنظیمات کامپوننت](https://www.youtube.com/watch?v=V2WkTjNFjvo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
---

## Introduction
## معرفی

[00:00:00](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h00m00s)

Once you've added your admin views to the component, JCB provides additional configuration areas known as **Component Settings**. This is where you manage **global configuration fields**, **custom admin menus**, **folders**, and **compiler integration**.
وقتی ویوهای ادمین را به کامپوننت' اضافه کردید، JCB بخش‌های پیکربندی بیشتری را ارائه می‌دهد که با نام **تنظیمات کامپوننت**. شناخته می‌شوند اینجا جایی است که **فیلدهای پیکربندی سراسری**، **منوهای ادمین سفارشی**، **پوشه‌ها**، و **یکپارچه‌سازی کامپایلر**. را مدیریت می‌کنید

Custom admin menus control the structure of backend menus, while the **component settings** area defines configuration options that apply globally across your component.
منوهای مدیریتی سفارشی ساختار منوهای بک‌اند را کنترل می‌کنند، در حالی که بخش **تنظیمات کامپوننت** گزینه‌های پیکربندی‌ای را تعریف می‌کند که در سراسر کامپوننت به‌صورت سراسری اعمال می‌شوند.

> If you need a refresher on everything a component bundles together, start with [Joomla Components in JCB](./Joomla-Components.md). It frames how these settings fit into the wider packaging process.
> اگر می‌خواهید مروری بر همه مواردی داشته باشید که یک کامپوننت در کنار هم قرار می‌دهد، با [کامپوننت‌های جوملا در JCB](./Joomla-Components.md) شروع کنید. این مطلب مشخص می‌کند که این تنظیمات چگونه در فرایند بسته‌بندی گسترده‌تر جای می‌گیرند.

---

## 1. Compiler Overview
## ۱. مرور کامپایلر

[00:00:51](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h00m51s)

JCB includes an internal **Compiler View**, which exists outside of the standard component structure.
This compiler view requires:
JCB شامل یک **ویوی کامپایلر** داخلی است، که خارج از ساختار استاندارد کامپوننت قرار دارد.
این ویوی کامپایلر به موارد زیر نیاز دارد:

* A **model**
* یک **مدل**
* A **controller**
* یک **کنترلر**
* A **view**
* یک **ویو**
* Helper and script files
* فایل‌های هلپر و اسکریپت

Inside the JCB infrastructure, there's a folder called **custom**. This is where you place files and folders that should be included in your component's compilation.
در زیرساخت JCB، there's پوشه‌ای به نام **custom**. اینجا جایی است که فایل‌ها و پوشه‌هایی را قرار می‌دهید که باید در کامپایل کامپوننت's. شما گنجانده شوند

> **Tip:** Do not remove default content in the `/custom` folder. JCB uses these files automatically during compilation depending on your setup.
> **نکته:** محتوای پیش‌فرض پوشه `/custom` را حذف نکنید. JCB بسته به پیکربندی شما هنگام کامپایل به‌طور خودکار از این فایل‌ها استفاده می‌کند.

[00:02:02](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h02m02s)
The compiler has its own **default files** and an **empty structure** that can be extended with custom logic, including controller and model integrations.
کامپایلر **فایل‌های پیش‌فرض** و یک **ساختار خالی** مخصوص به خود دارد که می‌توان آن را با منطق سفارشی، از جمله یکپارچه‌سازی کنترلر و مدل گسترش داد.

---

## 2. Adding Custom Files and Folders
## ۲. افزودن فایل‌ها و پوشه‌های سفارشی

[00:03:50](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h03m50s)

Custom files and folders allow you to import manually created content into your component at compile time.
فایل‌ها و پوشه‌های سفارشی به شما امکان می‌دهند محتوایی را که به‌صورت دستی ایجاد کرده‌اید هنگام کامپایل به کامپوننت خود وارد کنید.

**Steps:**
**مراحل:**

1. Place the files you want to include inside the `custom` folder.
1. فایل‌هایی را که می‌خواهید بگنجانید داخل پوشه `custom` قرار دهید.
2. Specify the file paths within the Component Settings.
2. مسیرهای فایل را در تنظیمات کامپوننت مشخص کنید.
3. Rename them properly using the correct naming convention.
3. با استفاده از قرارداد نام‌گذاری صحیح نام آن‌ها را به‌درستی تغییر دهید.
4. JCB will automatically:
4. JCB به‌طور خودکار:

   * Create necessary folders in the compiled component.
   * پوشه‌های لازم را در کامپوننت کامپایل‌شده ایجاد می‌کند.
   * Move your files into those folders.
   * فایل‌های شما را به آن پوشه‌ها منتقل می‌کند.

[00:04:16](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h04m16s)
The process ensures folder creation happens before file copying, maintaining structural integrity.
این فرایند تضمین می‌کند که پوشه پیش از کپی فایل‌ها ایجاد شود، و یکپارچگی ساختاری حفظ شود.

---

## 3. Creating Custom Admin Views
## ۳. ایجاد ویوهای ادمین سفارشی

[00:04:54](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h04m54s)

Use the **Custom Admin Menus** section to define new backend menu items not generated automatically by JCB.
از بخش **Custom Admin Menus** برای تعریف آیتم‌های منوی جدید ادمین استفاده کنید که JCB آن‌ها را به‌طور خودکار ایجاد نمی‌کند.

**Example Workflow:**
**گردش کار نمونه:**

1. Create a new custom admin menu named **"Compiler"**.
1. یک منوی ادمین سفارشی جدید با نام **"Compiler"** ایجاد کنید.
2. Set the **code name** to `compiler`.
2. **نام کد** را روی `compiler` تنظیم کنید.
3. Choose an appropriate **icon**.
3. یک **آیکون** مناسب انتخاب کنید.
4. Specify its placement, e.g., "before component".
4. محل قرارگیری آن را مشخص کنید، برای.مثال.، "پیش از کامپوننت".

[00:05:17](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h05m17s)
You can configure whether it appears as:
می‌توانید تعیین کنید که به‌صورت زیر نمایش داده شود:

* An admin menu
* یک منوی ادمین
* A dashboard item
* یک آیتم داشبورد
* A submenu
* یک زیرمنو

> **Pro Tip:** The compiler view itself can be included in the build through the custom file/folder import feature.
> **نکتهٔ حرفه‌ای:** خود ویوی کامپایلر را می‌توان از طریق قابلیت واردکردن فایل/پوشهٔ سفارشی در ساخت گنجاند.

---

## 4. Configuring Global Settings (Config Area)
## ۴. پیکربندی تنظیمات سراسری (ناحیهٔ پیکربندی)

[00:07:27](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h07m27s)

The **Config Area** in the Component Settings defines your **global configuration fields**, accessible under "Options" in the backend component menu.
**بخش پیکربندی** در تنظیمات کامپوننت **فیلدهای پیکربندی سراسری**، شما را تعریف می‌کند که از طریق "Options" در منوی کامپوننت بخش مدیریت در دسترس هستند.

### Example: Sermon Distributor Component
### مثال: کامپوننت Sermon Distributor

In the Sermon Distributor demo, the config section includes multiple **tabs and switches**, such as:
در نسخهٔ نمایشی Sermon Distributor، بخش پیکربندی شامل چندین **زبانه و کلید تغییر وضعیت** است، مانند:

* **Check-in Timer:** Automates periodic check-ins for records.
* **بررسی- در تایمر:** بررسی-های دوره‌ای برای رکوردها را خودکار می‌کند.
* **Version Control:** Enables or disables versioning and sets how many versions to retain.
* **کنترل نسخه:** نسخه‌بندی را فعال یا غیرفعال می‌کند و تعداد نسخه‌های نگه‌داری‌شده را تعیین می‌کند.

[00:09:07](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h09m07s)

---

## 5. Adding Contributors
## ۵. افزودن مشارکت‌کنندگان

[00:09:21](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h09m21s)

Within Component Settings, you can add a **Contributors** section for development credits.
در تنظیمات کامپوننت، می‌توانید بخشی برای **مشارکت‌کنندگان** اضافه کنید تا از توسعه‌دهندگان تقدیر شود.

* Add contributor fields or leave empty ones for later entries.
* فیلدهای مشارکت‌کننده را اضافه کنید یا فیلدهای خالی را برای ثبت‌های بعدی خالی بگذارید.
* Control visibility (backend/frontend).
* نمایان‌بودن را کنترل کنید (بک‌اند/فرانت‌اند).
* Define permissions automatically.
* مجوزها را به‌صورت خودکار تعریف کنید.

This is useful for documenting who helped develop the component.
این قابلیت برای مستندسازی افرادی که در توسعه کامپوننت کمک کرده‌اند مفید است.

---

## 6. Including UIkit
## ۶. گنجاندن UIkit

[00:10:33](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h10m33s)

You can enable **UIkit** integration directly within the component's settings.
When enabled, UIkit is included automatically throughout your component's admin and site views.
می‌توانید یکپارچه‌سازی **UIkit** را مستقیماً در تنظیمات' کامپوننت. فعال کنید
در صورت فعال‌بودن، UIkit به‌طور خودکار در سراسر ویوهای ادمین و سایت' کامپوننت. شما گنجانده می‌شود

---

## 7. Adding Fields to Config
## ۷. افزودن فیلدها به پیکربندی

[00:11:06](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h11m06s)

To add a new field to your component's configuration:
برای افزودن یک فیلد جدید به پیکربندی' کامپوننت: خود

1. Go to **Fields** in JCB.
1. در JCB به **فیلدها** بروید.
2. Create a new field (remember its **system name**).
2. یک فیلد جدید ایجاد کنید (نام **سیستمی** آن را به خاطر بسپارید).
3. Reference it in the Config tab using that same name.
3. آن را با استفاده از همان نام در زبانه Config ارجاع دهید.

> **Convention:** Fields grouped under the same tab name will appear together in the same configuration section.
> **قرارداد:** فیلدهایی که زیر نام زبانه یکسان گروه‌بندی شده‌اند در همان بخش پیکربندی کنار هم نمایش داده می‌شوند.

Example: The *Dropbox Update Method* fields in the demo component define settings like `local folder` and `download link`.
مثال: فیلدهای *Dropbox Update Method* در کامپوننت نمایشی تنظیماتی مانند `local folder` و `download link` را تعریف می‌کنند.

[00:12:56](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h12m56s)

---

## 8. Spacer HR Field
## ۸. فیلد جداکننده HR

[00:13:24](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h13m24s)

The **Spacer HR** field is a simple but useful feature for organizing your config layouts.
فیلد **Spacer HR** قابلیتی ساده اما مفید برای سازمان‌دهی لایه‌های پیکربندی شماست.

* Adds visual dividers between field groups.
* جداکننده‌های بصری میان گروه‌های فیلد اضافه می‌کند.
* Uses automatic naming increments to avoid conflicts.
* از افزایش خودکار نام‌گذاری برای جلوگیری از تداخل استفاده می‌کند.
* Can include **default values** that populate upon installation.
* می‌تواند شامل **مقادیر پیش‌فرض** باشد که هنگام نصب مقداردهی می‌شوند.

> Default values are stored in the database and loaded automatically during component installation.
> مقادیر پیش‌فرض در دیتابیس ذخیره می‌شوند و هنگام نصب کامپوننت به‌صورت خودکار بارگذاری می‌شوند.

---

## 9. Linking Config Tabs to Site Views
## ۹. پیوند دادن زبانه‌های پیکربندی به ویوهای سایت

[00:14:55](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h14m55s)

If a **Config Tab** name matches a **frontend view name**, JCB will automatically link them.
اگر نام یک **تب تنظیمات** با **نام ویوی فرانت‌اند** مطابقت داشته باشد، JCB آن‌ها را به‌طور خودکار به هم پیوند می‌دهد.

### Example:
### مثال:

* Config tab: `preachers`
* تب تنظیمات: `preachers`
* Site view: `preachers`
* ویوی سایت: `preachers`

This allows global settings to be overridden in specific menu items, similar to Joomla's built-in article settings.
این امکان می‌دهد تنظیمات سراسری در آیتم‌های منوی خاص بازنویسی شوند، مشابه تنظیمات داخلی مقاله'های جوملا-.

[00:17:07](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h17m07s)

---

## 10. How It Works in the Site View
## ۱۰. نحوه کار در ویوی سایت

[00:19:57](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h19m57s)

Each site view has a corresponding **`default.xml`** file that defines available parameters.
When a Config Tab matches the site view name, JCB automatically adds those parameters to the XML.
هر ویوی سایت یک فایل **`default.xml`** متناظر دارد که پارامترهای در دسترس را تعریف می‌کند.
وقتی یک تب تنظیمات با نام ویوی سایت مطابقت داشته باشد، JCB آن پارامترها را به‌طور خودکار به XML اضافه می‌کند.

If something doesn't appear as expected, inspect this file in your site view template.
اگر چیزی آن‌طور که انتظار می‌رود نمایش داده نمی‌شود'، این فایل را در قالب ویوی سایت خود بررسی کنید.

---

## 11. Quick Overview of Site View Creation
## ۱۱. مرور سریع ایجاد ویوی سایت

[00:20:45](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h20m45s)

When creating a site view:
هنگام ایجاد یک ویوی سایت:

* If you **set "Add as Menu" to Yes**, JCB will generate the `default.xml` file automatically.
* اگر **تنظیم "Add as Menu" روی Yes**، باشد JCB فایل `default.xml` را به‌طور خودکار تولید می‌کند.
* If set to **No**, the menu XML file will not exist.
* اگر روی **خیر** تنظیم شود، فایل XML منو وجود نخواهد داشت.

Setting tabs to the same name as your view ensures field mapping and unique configurations for each menu item.
تنظیم نام زبانه‌ها به نام ویوی شما نگاشت فیلدها و پیکربندی‌های منحصربه‌فرد برای هر آیتم منو را تضمین می‌کند.

---

## 12. Using Parameters in Code
## ۱۲. استفاده از پارامترها در کد

[00:21:50](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h21m50s)

In your component's PHP view files (`view.html.php`), parameters can be accessed via Joomla's `get()` methods.
در فایل‌های ویوی PHP' کامپوننت( شما `view.html.php`)، پارامترها از طریق متدهای 'جوملا`get()` قابل دسترسی هستند.

```php
$params = $this->state->get('params');
$displayType = $params->get('preachers_display', 'list');
```

This retrieves:
این موارد را دریافت می‌کند:

* Menu parameters
* پارامترهای منو
* Component parameters
* پارامترهای کامپوننت
* Global fallbacks (if menu is set to "Use Global")
* مقادیر پیش‌فرض سراسری (اگر منو روی "Use Global" تنظیم شده باشد)

> **Important:** Field names in config must be **unique**. Reused names can cause conflicts when retrieving params.
> **مهم:** نام فیلدها در تنظیمات باید **منحصربه‌فرد** باشند. استفادهٔ مجدد از نام‌ها هنگام دریافت پارامترها می‌تواند باعث تداخل شود.

---

## 13. Practical Example - Display Modes
## ۱۳. مثال کاربردی - حالت‌های نمایش

[00:25:59](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h25m59s)

In the Sermon Distributor example:
در مثال توزیع‌کننده موعظه:

* If `preacher_display = 1` → show **Table**
* اگر `preacher_display = 1` → نمایش **جدولی**
* If `preacher_display = 2` → show **Grid**
* اگر `preacher_display = 2` → نمایش **شبکه‌ای**
* Otherwise → show **List**
* در غیر این صورت → **فهرست** را نمایش دهید

These values are managed globally and accessed dynamically in the frontend view.
این مقادیر به‌صورت سراسری مدیریت می‌شوند و به‌طور پویا در ویوی فرانت‌اند قابل دسترسی هستند.

---

## 14. Advanced: MySQL Tweak
## ۱۴. پیشرفته: بهینه‌سازی MySQL

[00:28:44](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h28m44s)

JCB's **MySQL Tweak** feature lets you **exclude or modify dummy data** during export.
This is particularly useful if you manage **multiple versions** of the same extension at different pricing tiers.
قابلیت MySQL Tweak در JCB's **MySQL Tweak** به شما امکان می‌دهد **داده‌های ساختگی را حذف یا تغییر دهید** هنگام خروجی‌گرفتن.
این قابلیت به‌ویژه زمانی مفید است که **چندین نسخه** از یک افزونه را با سطوح قیمت‌گذاری متفاوت مدیریت می‌کنید.

You can control which data gets included when compiling each version.
می‌توانید کنترل کنید که هنگام ساخت هر نسخه کدام داده‌ها گنجانده شوند.

---

## Conclusion
## نتیجه‌گیری

[00:29:17](https://www.youtube.com/watch?v=V2WkTjNFjvo&t=00h29m17s)

In this tutorial, we explored:
در این آموزش، موارد زیر را بررسی کردیم:

* Custom admin menus and compiler inclusion
* منوهای ادمین سفارشی و گنجاندن در کامپایلر
* Adding custom files and folders
* افزودن فایل‌ها و پوشه‌های سفارشی
* Creating and linking config fields
* ایجاد و پیوند دادن فیلدهای پیکربندی
* Managing global parameters
* مدیریت پارامترهای سراسری
* Using conventions to link backend settings with frontend menus
* استفاده از قراردادها برای پیوند دادن تنظیمات بک‌اند با منوهای فرانت‌اند

Understanding these **component-level settings** allows you to create **powerful, flexible**, and **professionally structured** Joomla components.
درک این تنظیمات **در سطح- کامپوننت** به شما امکان می‌دهد کامپوننت‌های جوملای **قدرتمند، انعطاف‌پذیر**، و **با ساختاری حرفه‌ای** ایجاد کنید.

---
