# Template Setup
# راه‌اندازی قالب

**Tutorial Reference:** [Watch on YouTube](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
(*Click timestamps below to jump to specific moments in the video*)
**مرجع آموزش:** [تماشا در یوتیوب](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
(*برای رفتن به لحظات مشخصی از ویدیو روی زمان‌های زیر کلیک کنید*)

---

## Overview
## مرور

Templates in **Joomla Component Builder (JCB)** are more than convenient snippets—they are modular, reusable view structures that wrap your component's presentation layer. They provide the high-level skeleton that renders data for both **site views** and **custom admin views**, mirroring Joomla's MVC templating approach while remaining fully overrideable.
قالب‌ها در **جوملا کامپوننت بیلدر (JCB)** چیزی فراتر از قطعه‌کدهای کاربردی هستند—آن‌ها ساختارهای ویوی ماژولار و ، قابل‌بازاستفاده‌ای هستند که لایه نمایشی کامپوننت شما را دربر می‌گیرند'. آن‌ها اسکلت سطح -بالایی را فراهم می‌کنند که داده‌ها را برای هر دو نوع **ویوی سایت** و **ویوهای ادمین سفارشی**، رندر می‌کند و در عین حال رویکرد قالب‌بندی MVC جوملا' را بازتاب می‌دهد و کاملاً قابل بازنویسی باقی می‌ماند.

Use templates to:
از قالب‌ها برای:

1. Coordinate the HTML and PHP that wraps each view.
1. هماهنگ‌کردن HTML و PHP که هر ویو را در بر می‌گیرند.
2. Delegate repeated markup to layouts or even other templates.
2. واگذاری نشانه‌گذاری‌های تکراری به لایه‌ها یا حتی قالب‌های دیگر.
3. Keep business logic in models/controllers while letting templates focus on presentation.
3. نگه‌داشتن منطق کسب‌وکار در مدل‌ها/کنترلرها و در عین حال سپردن تمرکز بر ارائه به قالب‌ها.
4. Share consistent UI building blocks across components or projects.
4. به‌اشتراک‌گذاشتن اجزای سازندهٔ رابط کاربری یکپارچه در میان کامپوننت‌ها یا پروژه‌ها.

In this tutorial, we'll cover:
در این آموزش، ما' بررسی می‌کنیم:

1. Understanding what JCB templates are and why they matter
1. درک قالب‌های JCB و اهمیت آن‌ها
2. Creating new templates
2. ایجاد قالب‌های جدید
3. Copying and modifying existing templates
3. کپی‌کردن و اصلاح قالب‌های موجود
4. Managing language strings
4. مدیریت رشته‌های زبانی
5. Adding custom scripts and JavaScript
5. افزودن اسکریپت‌های سفارشی و جاوااسکریپت
6. Understanding how templates integrate with site views
6. درک نحوهٔ ادغام قالب‌ها با ویوهای سایت
7. Syncing templates with repositories for collaborative reuse
7. همگام‌سازی قالب‌ها با مخزن‌ها برای استفادهٔ مجدد مشارکتی

---

## What Are JCB Templates?
## قالب‌های JCB چه هستند?

JCB Templates act as **modular wrappers** around your component output. Within a template you can:
قالب‌های JCB به‌عنوان **پوشش‌دهنده‌های ماژولار** پیرامون خروجی کامپوننت شما عمل می‌کنند. درون یک قالب می‌توانید:

* Include other templates to nest more complex structures.
* قالب‌های دیگری را برای تو‌در‌توکردن ساختارهای پیچیده‌تر دربر بگیرید.
* Render layouts (`JLayoutHelper::render()`) to reuse fragments.
* لایه‌ها را رندر کنید (`JLayoutHelper::render()`) تا قطعه‌ها را دوباره به‌کار ببرید.
* Mix PHP logic and HTML safely, just like Joomla's native templates.
* منطق PHP و HTML را به‌شکلی امن ترکیب کنید، درست مانند قالب‌های بومی جوملا'.

Because templates are loaded through `$this->loadTemplate('name');`, they have full access to the view object and any helper methods you expose. That parity with Joomla's default approach means any developer already familiar with Joomla templating can quickly adapt to JCB's workflow.
از آنجا که قالب‌ها از طریق `$this->loadTemplate('name');`، بارگذاری می‌شوند به شیء ویو و هر متد هلپری که در دسترس قرار می‌دهید دسترسی کامل دارند. این هم‌ارزی با رویکرد پیش‌فرض جوملا' به این معناست که هر توسعه‌دهنده‌ای که از قبل با قالب‌بندی جوملا آشنا باشد می‌تواند به‌سرعت با جریان کار JCB' سازگار شود.

---

## Why Use Templates in JCB?
## چرا در JCB از قالب‌ها استفاده کنیم?

Templates give you a clean separation of concerns:
قالب‌ها جداسازی شفاف دغدغه‌ها را برای شما فراهم می‌کنند:

* **Consistency:** reuse the same structural wrapper across multiple views for visual alignment.
* **یکپارچگی:** برای هماهنگی بصری از یک پوشش ساختاری یکسان در چندین ویو استفاده کنید.
* **Maintainability:** update one template and instantly refresh its presentation wherever it is loaded.
* **نگهداشت‌پذیری:** یک قالب را به‌روزرسانی کنید تا ارائهٔ آن فوراً در هر جایی که بارگذاری شده است تازه شود.
* **Extensibility:** override or extend templates per project, just as you would with Joomla's core template overrides.
* **گسترش‌پذیری:** قالب‌ها را برای هر پروژه بازنویسی یا گسترش دهید، درست مانند کاری که با بازنویسی قالب اصلی جوملا' انجام می‌دهید.
* **Composability:** nest layouts, call helper logic, or include other templates for complex UIs.
* **ترکیب‌پذیری:** لایه‌ها را تو در تو قرار دهید، منطق هلپر را فراخوانی کنید، یا قالب‌های دیگری را برای رابط‌های کاربری پیچیده درج کنید.

Templates are especially valuable when you are:
قالب‌ها زمانی بسیار ارزشمند هستند که:

* Building a suite of components that should share the same design system.
* مجموعه‌ای از کامپوننت‌ها می‌سازید که باید از یک سیستم طراحی یکسان استفاده کنند.
* Maintaining custom admin dashboards that need repeatable panels or grids.
* داشبوردهای ادمین سفارشی را نگه‌داری می‌کنید که به پنل‌ها یا شبکه‌های تکرارپذیر نیاز دارند.
* Creating frontend experiences that mix multiple dynamic fragments on a single page.
* تجربه‌های فرانت‌اندی ایجاد می‌کنید که چندین قطعه پویای مختلف را در یک صفحه ترکیب می‌کنند.

---

## Managing Templates in the JCB Interface
## مدیریت قالب‌ها در رابط JCB

Templates are managed directly from the **Templates** tab inside JCB's GUI. Here you can:
قالب‌ها مستقیماً از زبانه **قالب‌ها** در رابط گرافیکی JCB' مدیریت می‌شوند. در اینجا می‌توانید:

1. Click **Init** to connect to a repository.
1. برای اتصال به یک مخزن روی **Init** کلیک کنید.
2. Choose the repository that stores reusable templates.
2. مخزنی را انتخاب کنید که قالب‌های قابل استفاده مجدد را ذخیره می‌کند.
3. Select individual templates to **import**, **reset**, or **push** back to the source.
3. قالب‌های جداگانه را برای **وارد کردن**، **بازنشانی**، یا **ارسال** به منبع انتخاب کنید.

This repository-driven workflow keeps teams in sync. You can fork the official library, maintain a private collection, or contribute updates upstream—all without leaving the interface.
این گردش‌کار مبتنی بر مخزن- تیم‌ها را هماهنگ نگه می‌دارد. می‌توانید از کتابخانه رسمی فورک بگیرید، مجموعه‌ای خصوصی را نگه‌داری کنید، یا به‌روزرسانی‌ها را در بالادست مشارکت دهید— همه این کارها بدون ترک رابط.

---

## Creating Templates
## ایجاد قالب‌ها

[00:00:00](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

In the previous tutorial, we explored how to set up templates and layouts for a **site view**. Inside a typical site view-like `preacherpanel`, `preachersmall`, or `preacherbox`-you'll find templates loaded to define how data is displayed.
در آموزش قبلی، بررسی کردیم که چگونه قالب‌ها و لایه‌ها را برای یک **ویوی سایت**. تنظیم کنیم در یک ویوی سایت معمولی-مانند `preacherpanel`، `preachersmall`، یا `preacherbox`-قالب‌هایی را خواهید یافت که برای تعریف نحوهٔ نمایش داده‌ها بارگذاری شده‌اند'.

To view or modify these, go to:
**JCB → Templates**
برای مشاهده یا تغییر این موارد، به این مسیر بروید:
**JCB → قالب‌ها**

Here, all available templates are listed, each corresponding to a layout used in one or more site views.
در اینجا، همه قالب‌های موجود فهرست شده‌اند، و هرکدام متناظر با لایه‌ای هستند که در یک یا چند ویوی سایت استفاده می‌شود.

---

## Creating or Copying Templates
## ایجاد یا کپی کردن قالب‌ها

[00:00:27](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m27s)

To create a new template:
برای ایجاد یک قالب جدید:

1. Click **New** in the JCB Templates area.
1. در بخش قالب‌های JCB روی **New** کلیک کنید.

   * You can also copy an existing one by selecting it and using the **Batch → Copy** feature.
   * همچنین می‌توانید با انتخاب یک قالب موجود و استفاده از قابلیت **Batch → Copy** آن را کپی کنید.
   * Click **Process** to complete the copy.
   * برای تکمیل کپی روی **Process** کلیک کنید.

[00:00:49](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m49s)

Open the **Preacher Panel** template (used in the tutorial example).
This area contains the **HTML view** of your layout. If you prefer using PHP, toggle into the PHP editor mode. You can switch back and forth as needed.
قالب **Preacher Panel** را (که در مثال آموزش استفاده شده است).
این بخش شامل **نمای HTML** لایه شماست. اگر ترجیح می‌دهید از PHP استفاده کنید، به حالت ویرایشگر PHP بروید. می‌توانید در صورت نیاز بین این دو جابه‌جا شوید.

**Tip:** Use text placeholders (`{placeholder}`) in your template to make content translatable and dynamically replaced when rendered.
**نکته:** برای قابل‌ترجمه‌کردن محتوا و جایگزینی پویا هنگام نمایش از جای‌نگهدارهای متنی (`{placeholder}`) در قالب خود استفاده کنید.

---

## Language Strings
## رشته‌های زبان

[00:01:20](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m20s)

JCB automatically adds your text strings to the **language file** of your component.
By default, it manages **British English (en-GB)** entries.
JCB رشته‌های متنی شما را به‌طور خودکار به **فایل زبان** کامپوننت شما اضافه می‌کند.
به‌طور پیش‌فرض، این افزونه ورودی‌های **انگلیسی بریتانیایی (en-GB)** را مدیریت می‌کند.

If you need additional languages:
اگر به زبان‌های بیشتری نیاز دارید:

* Follow Joomla's standard approach for adding language overrides.
* برای افزودن بازنویسی‌های زبان از روش استاندارد جوملا' پیروی کنید.
* Copy the English file to your target language (e.g., `fr-FR.com_yourcomponent.ini`).
* فایل انگلیسی را به زبان مقصد خود کپی کنید (برای مثال..، `fr-FR.com_yourcomponent.ini`).
* Translate each line accordingly.
* هر خط را متناسب با آن ترجمه کنید.

[00:01:44](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m44s)

### Layout Snippets
### قطعه‌کدهای لایه

Within **Layout Code Snippets**, you can:
در **قطعه‌کدهای لایه Layout Code Snippets**، می‌توانید:

* Embed **layouts** inside templates.
* **لایه‌ها** را درون قالب‌ها جای‌گذاری کنید.
* Nest **templates within templates**.
* قالب‌ها را درون قالب‌های دیگر تو‌در‌تو کنید****.
* Reference existing layouts for modular, maintainable code.
* برای کدی ماژولار و قابل‌نگه‌داری، به لایه‌های موجود ارجاع دهید.

This behavior is consistent with how layouts and templates are handled in Joomla site views.
این رفتار با نحوه مدیریت لایه‌ها و قالب‌ها در ویوهای سایت جوملا سازگار است.

---

## Adding Custom Script or Code to a Template
## افزودن اسکریپت یا کد سفارشی به یک قالب

[00:02:13](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m13s)

Each template includes a **Snippet Box**, which allows you to quickly insert scripts or inline logic.
For example, you can add a small PHP or JavaScript block relevant to your template's data display.
هر قالب شامل یک **کادر قطعه‌کد**، است که به شما امکان می‌دهد اسکریپت‌ها یا منطق درون‌خطی را به‌سرعت درج کنید.
برای مثال، می‌توانید یک بلوک کوچک PHP یا جاوااسکریپت مرتبط با نمایش داده‌های قالب' خود اضافه کنید.

The **Preacher Panel** example in the video shows how inline script can enhance a view's interactivity.
نمونه **پنل واعظ** در ویدئو نشان می‌دهد که چگونه اسکریپت درون‌خطی می‌تواند تعامل‌پذیری ویو' را افزایش دهد.

**Best Practice:** Keep business logic in your view's model or controller, and use snippets only for minor UI behavior.
**بهترین روش:** منطق کسب‌وکار را در مدل یا کنترلر ویو' خود نگه دارید، و از قطعه‌کدها فقط برای رفتارهای جزئی رابط کاربری استفاده کنید.

---

## Adding JavaScript to a Template
## افزودن جاوااسکریپت به یک قالب

[00:02:46](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m46s)

In the **Details** tab of your template, you'll find a note about adding JavaScript.
در زبانه **جزئیات** قالب خود، یادداشتی درباره افزودن جاوااسکریپت'. خواهید یافت

To include JS:
برای افزودن JS:

1. Wrap your code in `<script>` tags.
1. کد خود را درون برچسب‌های `<script>` قرار دهید.
2. It will automatically load into your component's frontend page.
2. این کد به‌طور خودکار در صفحه فرانت‌اند کامپوننت' شما بارگذاری می‌شود.

[00:03:13](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m13s)

You still have full access to all **global "this" field values**-meaning your JS can interact dynamically with JCB's runtime data.
شما همچنان به همه مقادیر فیلد **سراسری "this" دسترسی کامل دارید**- بنابراین JS شما می‌تواند به‌صورت پویا با داده‌های زمان اجرای JCB' تعامل داشته باشد.

[00:03:35](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m35s)

Templates use the same setup conventions as **site views**, except that they are **not standalone views**. Instead, templates are included **within** a main view via Joomla's `getTemplate()` method.
قالب‌ها از همان قراردادهای راه‌اندازی ویوهای سایت استفاده می‌کنند****، با این تفاوت که **ویوهای مستقل نیستند**. در عوض، قالب‌ها از طریق متد **درون** یک ویوی اصلی در جوملا's `getTemplate()` گنجانده می‌شوند.

---

## Loading Templates Dynamically
## بارگذاری پویای قالب‌ها

[00:04:02](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m02s)

To load a template from within a view:
برای بارگذاری یک قالب از درون یک ویو:

```php
echo $this->loadTemplate('preacherpanel');
```

This method includes the specified template file and renders it with all available variables.
این متد فایل قالب مشخص‌شده را شامل می‌شود و آن را با همه متغیرهای موجود رندر می‌کند.

[00:04:29](https://www.youtube.com/watch?v=khxKeeubhiY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m29s)

This is how your template becomes part of the main component view, ensuring that all scripts, code snippets, and translations are automatically integrated.
به این صورت قالب شما بخشی از ویوی اصلی کامپوننت می‌شود، و تضمین می‌کند که همه اسکریپت‌ها، قطعه‌کدها، و ترجمه‌ها به‌طور خودکار ادغام شوند.

---

## Summary
## خلاصه

* Templates in JCB are modular layout pieces that can include HTML, PHP, and JavaScript.
* قالب‌ها در JCB قطعه‌های لایه‌ای ماژولار هستند که می‌توانند شامل HTML، PHP، و JavaScript. باشند
* You can **create**, **copy**, or **extend** templates easily from the JCB interface, and keep them synced through repository imports/exports.
* می‌توانید به‌راحتی قالب‌ها را از رابط JCB **ایجاد کنید**، **کپی کنید**، یا **گسترش دهید** و آن‌ها را از طریق واردسازی مخزن همگام نگه دارید، و/صادر کنید.
* Language strings are managed automatically for English but can be extended.
* رشته‌های زبان برای انگلیسی به‌طور خودکار مدیریت می‌شوند اما می‌توان آن‌ها را گسترش داد.
* Code snippets and JS can be safely added for UI customization.
* قطعه‌کدها و JS را می‌توان با خیال راحت برای سفارشی‌سازی رابط کاربری افزود.
* Templates are linked to main views via the Joomla `loadTemplate()` method.
* قالب‌ها از طریق متد `loadTemplate()` جوملا به ویوهای اصلی پیوند داده می‌شوند.

---
