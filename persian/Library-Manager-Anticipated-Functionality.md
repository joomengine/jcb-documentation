# Library Manager - Anticipated Functionality
# مدیریت‌کنندهٔ کتابخانه - قابلیت‌های مورد انتظار

## Overview
## مرور

[00:00:00](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

The **Library Manager** is a forthcoming feature in Joomla Component Builder (JCB), designed to dynamically handle external and internal library integrations such as Bootstrap, UIkit, and FooTable. This tutorial outlines the **anticipated structure and behavior** of the Library Manager, how developers will configure libraries, and how they will interact with component options.
**مدیریت‌کنندهٔ کتابخانه** قابلیتی آتی در جوملا کامپوننت بیلدر (JCB)، است که برای مدیریت پویای یکپارچه‌سازی کتابخانه‌های خارجی و داخلی مانند Bootstrap،، UIkit و FooTable. طراحی شده است این آموزش **ساختار و رفتار مورد انتظار** مدیریت‌کنندهٔ کتابخانه را شرح می‌دهد،، اینکه توسعه‌دهندگان چگونه کتابخانه‌ها را پیکربندی خواهند کرد و چگونه با گزینه‌های کامپوننت تعامل خواهند داشت.

The feature is currently under development. The user interface (UI) has been prototyped, and its foundational principles are being refined before compiler integration.
این قابلیت در حال حاضر در دست توسعه است. رابط کاربری (UI) نمونه‌سازی شده است، و اصول بنیادین آن پیش از یکپارچه‌سازی کامپایلر در حال اصلاح هستند.

---

## 1. Introduction to Library Configuration
## ۱. معرفی پیکربندی کتابخانه

[00:00:34](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m34s)

Each library in JCB, such as **Bootstrap**, is represented as an entity that connects to multiple snippets and cannot have its base name changed once added to the **Community Snippets Repository**.
هر کتابخانه در JCB، مانند **Bootstrap**، به‌صورت موجودیتی نمایش داده می‌شود که به چندین قطعه‌کد متصل است و پس از افزودن به **مخزن قطعه‌کدهای انجمن**. نام پایهٔ آن قابل تغییر نیست

* Once a library becomes part of the community repository, its name becomes **immutable** to prevent inconsistencies.
* وقتی یک کتابخانه بخشی از مخزن جامعه می‌شود، نام آن **تغییرناپذیر** می‌شود تا از ناسازگاری‌ها جلوگیری شود.
* Even if you edit the name and click "Save," it will automatically revert to the original.
* حتی اگر نام را ویرایش کنید و روی "ذخیره، کلیک کنید" به‌طور خودکار به مقدار اصلی برمی‌گردد.

This ensures that shared libraries remain consistent across developers' environments.
این کار تضمین می‌کند که کتابخانه‌های اشتراکی در محیط‌های توسعه‌دهندگان سازگار باقی بمانند'.

---

## 2. Adding External Library Resources
## ۲. افزودن منابع کتابخانه خارجی

[00:01:46](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m46s)

For example, the **Bootstrap 4** library uses these external URLs by default:
برای مثال، کتابخانه **Bootstrap 4** به‌طور پیش‌فرض از این URLهای خارجی استفاده می‌کند:

```text
https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-alpha.6/js/bootstrap.min.js
https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-alpha.6/css/bootstrap.min.css
```

The "Always Add" option ensures these assets are automatically included wherever the library is applied.
گزینه "همیشه اضافه شود" تضمین می‌کند که این منابع به‌طور خودکار در هر جایی که کتابخانه اعمال شود گنجانده شوند.

In the future, when **Joomla 4** is released, developers may prefer using **native Joomla libraries** through its internal API instead of remote URLs. To accommodate this, a **Custom Script** option has been introduced.
در آینده، با انتشار **جوملا 4**، توسعه‌دهندگان ممکن است استفاده از **کتابخانه‌های بومی جوملا** را از طریق API داخلی آن به‌جای URLهای راه دور ترجیح دهند. برای فراهم‌کردن این امکان، گزینهٔ **اسکریپت سفارشی** معرفی شده است.

---

## 3. Two Key Functions: `prepareDocument` and `setDocument`
## ۳. دو تابع کلیدی: `prepareDocument` و `setDocument`

[00:02:30](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m30s)

There are two main functions responsible for adding libraries to views:
دو تابع اصلی مسئول افزودن کتابخانه‌ها به ویوها هستند:

1. **`prepareDocument()`** - Uses the document variable directly to attach scripts and styles.
1. **`prepareDocument()`** - از متغیر سند به‌طور مستقیم برای پیوست‌کردن اسکریپت‌ها و استایل‌ها استفاده می‌کند.
2. **`setDocument()`** - Uses a global document variable, depending on class inheritance.
2. **`setDocument()`** - بسته به وراثت کلاس، از یک متغیر سراسری سند استفاده می‌کند.

When using the **Custom Script** option, you can target these methods to add the required assets dynamically.
هنگام استفاده از گزینهٔ **اسکریپت سفارشی**، می‌توانید این متدها را برای افزودن پویای دارایی‌های موردنیاز هدف قرار دهید.

---

## 4. Conditional Library Loading
## ۴. بارگذاری شرطی کتابخانه

[00:03:39](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m39s)

The **Conditional Option** introduces a dynamic approach to file inclusion:
**گزینهٔ شرطی** رویکردی پویا برای افزودن فایل معرفی می‌کند:

* You can set rules such as **Include** or **Exclude** based on field conditions.
* می‌توانید بر اساس شرایط فیلد قوانینی مانند **شامل شود** یا **مستثنا شود** تنظیم کنید.
* The conditional logic mirrors JCB's **field conditional system**, using **Isolate** or **Chain** logic.
* منطق شرطیِ JCB' **سیستم شرطی فیلد** را، با استفاده از منطق **Isolate** یا **Chain** بازتاب می‌دهد.
* Conditions rely on **config fields**, which are pre-created in your component.
* شرط‌ها به فیلدهای **پیکربندی**، متکی هستند که از پیش در کامپوننت شما ایجاد شده‌اند-.

For example, linking a radio field named `Bootstrap v4` allows toggling whether Bootstrap assets should be included.
برای نمونه، پیوند دادن یک فیلد رادیویی با نام `Bootstrap v4` امکان تغییر وضعیت افزودن دارایی‌های Bootstrap را فراهم می‌کند.

---

## 5. Linking Option Fields
## ۵. پیوند دادن فیلدهای گزینه‌ای

[00:05:40](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m40s)

When selecting an **Option Field**, such as a Yes/No toggle:
هنگام انتخاب یک **فیلد گزینه‌ای**، مانند یک کلید روشن/خاموش بلهخیر:

* If the field "Add Bootstrap" is set to **Yes**, the linked Bootstrap CSS and JS files will load.
* اگر فیلد "افزودن Bootstrap" روی **بله** تنظیم شده باشد، فایل‌های CSS و JS پیوندشدهٔ Bootstrap بارگذاری خواهند شد.
* This offers a **conditional method** for including assets.
* این روش شیوه‌ای **شرطی** برای افزودن دارایی‌ها فراهم می‌کند.

However, as of now, JCB does not automatically create these conditional fields in all systems. The developer may choose to manually add or script their generation.
بااین‌حال، در حال حاضر، JCB این فیلدهای شرطی را به‌طور خودکار در همه سیستم‌ها ایجاد نمی‌کند. توسعه‌دهنده می‌تواند ایجاد آن‌ها را به‌صورت دستی انجام دهد یا برای تولیدشان اسکریپت بنویسد.

---

## 6. Creating and Linking Local Files
## ۶. ایجاد و پیوند دادن فایل‌های محلی

[00:07:03](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m03s)

To include custom or local files:
برای افزودن فایل‌های سفارشی یا محلی:

1. Click **Edit** in the library.
1. در کتابخانه روی **ویرایش** کلیک کنید.
2. Select **Add New Files**.
2. **افزودن فایل‌های جدید** را انتخاب کنید.
3. Use the green plus icon to attach a file or URL.
3. برای پیوست‌کردن یک فایل یا URL از نماد سبز به‌علاوه استفاده کنید.
4. Example local path:
4. نمونهٔ مسیر محلی:

   ```
   /media/bootstrap4/js/bootstrap.min.js
   ```

These files can be conditionally added using custom fields. For example, create a new field `Add More` (radio), and when set to **Yes**, the corresponding file (e.g., `bootstrap.min.js`) will load.
این فایل‌ها را می‌توان با استفاده از فیلدهای سفارشی به‌صورت شرطی افزود. برای مثال، یک فیلد جدید ایجاد کنید `Add More` (radio)، و وقتی روی **Yes**، تنظیم شود فایل مربوطه (e.g.، `bootstrap.min.js`) بارگذاری می‌شود.

---

## 7. Dynamic Integration and Custom Scripts
## ۷. یکپارچه‌سازی پویا و اسکریپت‌های سفارشی

[00:09:33](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m33s)

Previously, such functionality was **hardcoded in the compiler**-for instance, automatically detecting UIkit v2 usage. The new system aims to make this behavior **dynamic and developer-driven**.
پیش‌تر، چنین قابلیتی در کامپایلر **به‌صورت ثابت کدنویسی شده بود**-برای نمونه، استفاده از UIkit v2 را به‌طور خودکار تشخیص می‌داد. هدف سیستم جدید پویا و **مبتنی بر توسعه‌دهنده-**. کردن این رفتار است

You can still leverage global library buttons such as:
همچنان می‌توانید از دکمه‌های سراسری کتابخانه مانند موارد زیر استفاده کنید:

* **Library Files, Folders & URLs**
* **فایل‌های کتابخانه، پوشه‌ها & URLها**
* **Library Config**
* **پیکربندی کتابخانه**

These can be referenced inside your scripts using global variables like:
می‌توان درون اسکریپت‌ها با استفاده از متغیرهای سراسری مانند موارد زیر به آن‌ها ارجاع داد:

```php
$this->fooTableStyle
```

This allows conditional or custom inclusion through both `prepareDocument` and `setDocument`.
این امکان افزودن شرطی یا سفارشی را از طریق هر دو مورد `prepareDocument` و `setDocument` فراهم می‌کند.

---

## 8. Global vs. Page-Level Conditions
## ۸. سراسری در برابر. سطح- صفحه

[00:10:50](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h10m50s)

A planned enhancement is **dual-level conditional logic**:
یکی از بهبودهای برنامه‌ریزی‌شده منطق شرطی **دو-سطحی**: است

* **Global Value** - Applies library inclusion rules across the entire component.
* **مقدار سراسری** - قوانین افزودن کتابخانه را در سراسر کامپوننت اعمال می‌کند.
* **Page Value** - Allows per-view overrides.
* **مقدار صفحه** - امکان بازنویسی تنظیمات برای هر ویو را فراهم می‌کند-.

This is especially useful when a specific view already loads the same library, and you wish to exclude it to prevent duplication.
این قابلیت به‌ویژه زمانی مفید است که یک ویوی خاص از قبل همان کتابخانه را بارگذاری کرده باشد و بخواهید برای جلوگیری از تکرار، آن را مستثنا کنید.

For instance, a menu item might require Bootstrap globally, but an individual view could override it if another component already includes Bootstrap.
برای نمونه، ممکن است یک آیتم منو در سطح سراسری به Bootstrap نیاز داشته باشد، اما اگر کامپوننت دیگری از قبل Bootstrap را بارگذاری کرده باشد یک ویوی مجزا بتواند این تنظیم را بازنویسی کند.

---

## 9. Always Add vs. Conditional Add
## ۹. همیشه اضافه شود در برابر. افزودن شرطی

[00:12:15](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m15s)

* **Always Add** ensures the file is included on all pages using the library.
* **افزودن همیشگی** تضمین می‌کند که فایل در همهٔ صفحه‌هایی که از کتابخانه استفاده می‌کنند اضافه شود.
* **Conditional Add** only includes specified files when defined conditions are met.
* **افزودن شرطی** فقط زمانی فایل‌های مشخص‌شده را اضافه می‌کند که شرایط تعریف‌شده برقرار باشند.
* Files without explicit conditions are always added automatically.
* فایل‌هایی که شرط صریحی ندارند همیشه به‌طور خودکار اضافه می‌شوند.

Example default Bootstrap URLs:
نمونهٔ URLهای پیش‌فرض Bootstrap:

```text
http://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-alpha.6/js/bootstrap.min.js
http://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-alpha.6/css/bootstrap.min.css
```

---

## 10. Community Collaboration and Ongoing Development
## ۱۰. همکاری جامعه و توسعهٔ مداوم

[00:13:09](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h13m09s)

Development discussions for this feature are ongoing in **GitHub Issue #92: UIkit v3 or Bootstrap Option**.
بحث‌های توسعه برای این قابلیت همچنان در **مسئلهٔ گیت‌هاب #92: گزینهٔ UIkit v3 یا Bootstrap** ادامه دارد.

Developers are encouraged to:
توسعه‌دهندگان تشویق می‌شوند که:

* Record short tutorials explaining ideas or improvements.
* آموزش‌های کوتاهی تهیه کنند و ایده‌ها یا بهبودها را توضیح دهند.
* Contribute to the GitHub discussion threads.
* در رشته‌گفت‌وگوهای GitHub مشارکت کنند.

---

## 11. Implementation Outlook
## ۱۱. چشم‌انداز پیاده‌سازی

[00:13:57](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h13m57s)

When released, this feature will include:
هنگام انتشار، این قابلیت شامل موارد زیر خواهد بود:

* Predefined configurations for **Bootstrap**, **UIkit**, and **FooTable**.
* پیکربندی‌های ازپیش‌تعریف‌شده برای **Bootstrap**، **UIkit**، و **FooTable**.
* Support for dynamic library loading without compiler modifications.
* پشتیبانی از بارگذاری پویای کتابخانه بدون تغییر در کامپایلر.
* Clear separation between global and per-view inclusion behavior.
* تفکیک روشن میان رفتار گنجاندن سراسری و رفتار گنجاندن برای هر ویو-.

Once implemented, users will be able to adapt and extend these libraries locally without disrupting community consistency.
پس از پیاده‌سازی، کاربران می‌توانند این کتابخانه‌ها را به‌صورت محلی سازگار و گسترش دهند بی‌آنکه یکپارچگی جامعه را مختل کنند.

---

## 12. Final Notes
## ۱۲. نکات پایانی

[00:16:04](https://www.youtube.com/watch?v=joT8weuPcwU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h16m04s)

This tutorial introduces the anticipated direction of the new Library Manager. The aim is to make library handling in JCB **dynamic, modular, and extensible**, empowering developers to integrate frameworks efficiently while maintaining structural integrity.
این آموزش مسیر مورد انتظار برای Library Manager جدید را معرفی می‌کند. هدف این است که مدیریت کتابخانه در JCB پویا**، ماژولار، و توسعه‌پذیر شود**، و توسعه‌دهندگان بتوانند ضمن حفظ یکپارچگی ساختاری چارچوب‌ها را به‌طور کارآمد ادغام کنند.

---

### Key Takeaways
### نکات کلیدی

* Libraries will have **immutable names** for community stability.
* کتابخانه‌ها برای پایداری جامعه **نام‌های تغییرناپذیر** خواهند داشت.
* **Conditional logic** allows smart inclusion/exclusion of files.
* **منطق شرطی** امکان گنجاندن هوشمندانه/حذف فایل‌ها. را فراهم می‌کند
* **Global and per-view control** ensures flexibility in resource management.
* **کنترل سراسری و برای هر-ویو** انعطاف‌پذیری در مدیریت منابع را تضمین می‌کند.
* **Custom scripts** provide ultimate control for advanced users.
* **اسکریپت‌های سفارشی** کنترل نهایی را در اختیار کاربران پیشرفته قرار می‌دهند.
* **Community feedback** continues to shape the design and implementation.
* **بازخورد جامعه** همچنان به شکل‌گیری طراحی و پیاده‌سازی کمک می‌کند.

---
