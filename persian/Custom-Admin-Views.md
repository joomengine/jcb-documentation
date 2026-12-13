# Custom Admin Views
# ویوهای ادمین سفارشی

## Concept Primer
## مقدمه مفهومی

### What Are Custom Admin Views?
### ویوهای ادمین سفارشی چیستند?

**Custom Admin Views** give you complete freedom to define bespoke administrative interfaces within your Joomla components—without being limited to Joomla's default view generators. They are the **admin-side counterpart to Site Views**, built using familiar JCB building blocks such as **Templates**, **Layouts**, **Dynamic Gets**, and **Custom Code**, with optional **JavaScript or CSS** assets layered on top when needed.
**ویوهای ادمین سفارشی** به شما آزادی کامل می‌دهند تا رابط‌های مدیریتی اختصاصی را در کامپوننت‌های جوملای خود تعریف کنید— بدون آنکه به تولیدکننده‌های پیش‌فرض ویو جوملا' محدود باشید. آن‌ها همتای سمت **admin- ویوهای سایت هستند**، که با استفاده از بلوک‌های سازندهٔ آشنای JCB مانند **قالب‌ها**، **لایه‌ها**، **Dynamic Gets**، و **کد سفارشی Custom Code**، ساخته شده‌اند و در صورت نیاز می‌توان دارایی‌های اختیاری **JavaScript or CSS** را نیز روی آن‌ها قرار داد.

Use Custom Admin Views to create:
از ویوهای ادمین سفارشی برای ایجاد موارد زیر استفاده کنید:

- Data dashboards
- داشبوردهای داده
- Import/export areas
- بخش‌های درون‌ریزی/برون‌بری
- Report generators
- تولیدکننده‌های گزارش
- One-off administrative tools
- ابزارهای مدیریتی تک‌منظوره-
- Multi-tab editing views
- ویوهای ویرایش چندتب-

This turns Joomla's back end into a **powerful canvas** for any interface you envision—fully powered by the same JCB architecture used throughout the frontend.
این کار بخش پشتی جوملا' را به **بوم قدرتمندی** برای هر رابطی که تصور می‌کنید تبدیل می‌کند— و از همان معماری JCB که در سراسر بخش جلویی به‌کار رفته است بهره می‌برد.

### How Are Custom Admin Views Composed?
### ویوهای ادمین سفارشی چگونه ترکیب می‌شوند?

Each Custom Admin View can be an **Item View** (single entity), **List View** (multiple entities with pagination), or a **Hybrid/Utility View** for dashboards, batch operations, or bespoke tooling. Assemble them by combining:
هر ویوی ادمین سفارشی می‌تواند یک ویوی آیتم**ویوی آیتم** (موجودیت واحد)، **ویوی لیست** (چندین موجودیت با صفحه‌بندی)، یا یک ویوی **ترکیبی/ابزاری** برای داشبوردها، عملیات دسته‌ای، یا ابزارهای اختصاصی. باشند آن‌ها را با ترکیب: بسازید

- One or more **Dynamic Gets** to fetch and relate data across tables
- یک یا چند **Dynamic Gets** برای دریافت و مرتبط کردن داده‌ها در جدول‌ها
- Optional **Forms**, **Filters**, or **Toolbars** to capture input
- **فرم‌ها**، **فیلترها**، یا **نوارابزارها**ی اختیاری برای دریافت ورودی
- **Templates and Layouts** to structure output
- **قالب‌ها و لایه‌ها** برای ساختاربندی خروجی
- **Custom Code blocks** to inject logic at specific compile points
- **بلوک‌های کد سفارشی** برای تزریق منطق در نقاط کامپایل مشخص
- Optional **JavaScript/CSS libraries** for richer interactions
- کتابخانه‌های اختیاری **جاوااسکریپت/CSS** برای تعامل‌های غنی‌تر

The result is total control over both data and design while still benefiting from JCB's compiler-driven workflow.
نتیجه کنترل کامل بر داده‌ها و طراحی است درحالی‌که همچنان از روند کاری مبتنی بر کامپایلر JCB بهره می‌برید'-.

### Reset, Fork, or Customise
### بازنشانی،، انشعاب یا سفارشی‌سازی

Like other JCB-powered assets, Custom Admin Views support version-controlled workflows:
مانند دیگر دارایی‌های مبتنی بر JCB-، ویوهای ادمین سفارشی از گردش‌کارهای کنترل‌شده با نسخه پشتیبانی می‌کنند-:

- **Init** a Custom Admin View from this repository
- یک ویوی ادمین سفارشی را از این مخزن **Init** کنید
- **Reset** to sync with the latest updates
- **بازنشانی** برای همگام‌سازی با آخرین به‌روزرسانی‌ها
- **Push** your own improved versions
- نسخه‌های بهبودیافته خود را **Push** کنید
- **Fork** the repo to fully customise your private admin interfaces
- مخزن را **Fork** کنید تا رابط‌های مدیریتی خصوصی‌تان را به‌طور کامل سفارشی‌سازی کنید

Every Custom Admin View can evolve with your project's back-end needs, and JCB ensures your changes are safely retained through the compile lifecycle.
هر ویوی ادمین سفارشی می‌تواند همراه با نیازهای رو به تغییر پروژه‌تان تکامل یابد'-، و JCB تضمین می‌کند که تغییرات شما در سراسر چرخهٔ کامپایل به‌طور ایمن حفظ شوند.

> Admin interface design should never be an afterthought. With Custom Admin Views, you own the experience—from logic to layout, all inside Joomla Component Builder.
> طراحی رابط ادمین هرگز نباید کاری حاشیه‌ای باشد. با ویوهای ادمین سفارشی، کنترل تجربه در اختیار شماست—از منطق تا لایه، همگی درون جوملا کامپوننت بیلدر.

### Index of Custom Admin Views
### فهرست ویوهای ادمین سفارشی

Use the [_Sidebar](./_Sidebar.md) or [documentation index](./index.md) to jump straight to tutorials, walkthroughs, and reusable view definitions that demonstrate how Custom Admin Views behave in real projects.
برای رفتن مستقیم به آموزش‌ها[_Sidebar](./_Sidebar.md) یا [فهرست مستندات](./index.md)، walkthroughها، و تعریف‌های ویوی قابل استفادهٔ مجدد که نشان می‌دهند ویوهای ادمین سفارشی در پروژه‌های واقعی چگونه رفتار می‌کنند.

---

## Video Walkthrough Overview
## مرور ویدیویی

[00:00:00](https://www.youtube.com/watch?v=gtdQ1lwB9ds&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
(*Click on these time links to see YouTube video.*)
(*برای دیدن ویدیوی YouTube روی این پیوندهای زمانی کلیک کنید.*)

Custom Admin Views in **Joomla Component Builder (JCB)** are specialized backend views that allow you to display **custom layouts, reports, dashboards, or analytics** within the Joomla administrator area.
ویوهای ادمین سفارشی در **جوملا کامپوننت بیلدر (JCB)** ویوهای تخصصی بک‌اند هستند که به شما امکان می‌دهند **لایه‌های سفارشی، گزارش‌ها، داشبوردها، یا تحلیل‌ها** را در بخش مدیریت جوملا نمایش دهید.

While **Site Views** are focused on frontend presentation, **Custom Admin Views** allow you to build highly interactive, PHP-driven, and permission-controlled admin interfaces.
درحالی‌که **ویوهای سایت** بر نمایش فرانت‌اند متمرکز هستند، **ویوهای ادمین سفارشی** به شما امکان می‌دهند رابط‌های ادمین بسیار تعاملی، مبتنی بر PHP- و کنترل‌شده با مجوز،- بسازید.

> ⚠️ Remember: Custom Admin Views do **not** replace standard Admin Views. Every component still needs at least one normal Admin View to define its data schema, database table, and generated CRUD stack. Custom Admin Views build on top of that foundation to deliver bespoke dashboards or workflows.
> ⚠️ به‌خاطر داشته باشید: ویوهای ادمین سفارشی **جایگزین** ویوهای ادمین استاندارد نمی‌شوند. هر کامپوننت همچنان برای تعریف طرح‌وارهٔ داده، جدول دیتابیس، و پشتهٔ عملیات CRUD تولیدشده به حداقل یک ویوی ادمین معمولی نیاز دارد ویوهای ادمین سفارشی بر پایهٔ این زیرساخت ساخته می‌شوند تا داشبوردها یا گردش‌کارهای اختصاصی ارائه دهند..

In this example, we'll reference the **Cost-Benefit Projection** component, which uses Custom Admin Views to visualize company health data and intervention impact.
در این مثال، به' کامپوننت **پیش‌بینی-هزینه‌ـ‌فایده** اشاره می‌کنیم، که از ویوهای ادمین سفارشی برای مصورسازی داده‌های سلامت شرکت و تأثیر مداخله استفاده می‌کند.

---

## Example: Cost-Benefit Projection Component
## مثال: کامپوننت Cost-Benefit Projection

[00:00:33](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h00m33s)

The Cost-Benefit Projection component is used to show companies the **cost benefits of addressing certain diseases or causes** within their workforce.
کامپوننت Cost-Benefit Projection برای نمایش **مزایای هزینه‌ایِ رسیدگی به بیماری‌ها یا عوامل خاص** در نیروی کار شرکت‌ها استفاده می‌شود.

It has two key Custom Admin Views:
این کامپوننت دو ویوی ادمین سفارشی کلیدی دارد:

* **Company Results**
* **نتایج شرکت**
* **Combined Results**
* **نتایج ترکیبی**

These views display data accessible only to users with specific permissions.
این ویوها داده‌هایی را نمایش می‌دهند که فقط برای کاربرانی با مجوزهای مشخص قابل‌دسترسی هستند.

[00:01:04](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h01m04s)

From the admin panel, under **Companies**, each company entry includes an icon to open its result data.
Additionally, there's a **"Combined Results"** button that dynamically appears - this is automatically created by JCB.
از پنل ادمین، در بخش **شرکت‌ها**، هر ورودی شرکت دارای آیکونی برای باز کردن داده‌های نتایج آن است.
علاوه‌براین، دکمه ' **"نتایج ترکیبی"** به‌صورت پویا ظاهر می‌شود - این دکمه به‌طور خودکار توسط JCB ایجاد می‌شود.

[00:01:36](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h01m36s)

---

## Component Builder Custom Admin View
## ویوی ادمین سفارشی در Component Builder

[00:01:55](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h01m55s)

Inside JCB, a **Custom Admin View** represents a blank area where you can load **custom HTML, PHP, and JavaScript**.
درون JCB، یک **ویوی ادمین سفارشی** ناحیه‌ای خالی را نشان می‌دهد که می‌توانید در آن **HTML، سفارشی، PHP و جاوااسکریپت**. بارگذاری کنید

Everything within the white workspace area is managed by you - including content rendering, button controls, and data visualization.
تمام محتوای ناحیه سفید فضای کاری را شما مدیریت می‌کنید - از جمله رندر محتوا، کنترل دکمه‌ها، و مصورسازی داده‌ها.

[00:02:07](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h02m07s)

You can add a sidebar menu and link this view to other areas of the component, such as company lists or dashboards.
می‌توانید یک منوی کناری اضافه کنید و این ویو را به بخش‌های دیگر کامپوننت، مانند فهرست شرکت‌ها یا داشبوردها پیوند دهید.

Each view can be linked to a specific company or record. From there, clicking **Edit** will open the connected record for modification.
هر ویو را می‌توان به یک شرکت یا رکورد مشخص پیوند داد. از آنجا، با کلیک روی **ویرایش** رکورد متصل برای ویرایش باز می‌شود.

[00:03:10](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h03m10s)

If you close the edit window, JCB returns you to the same result page, ensuring smooth workflow continuity for the user.
اگر پنجره ویرایش را ببندید، JCB شما را به همان صفحه نتایج بازمی‌گرداند، و تداوم روان گردش‌کار را برای کاربر تضمین می‌کند.

[00:03:35](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h03m35s)

---

## Adding a Custom Admin View in JCB
## افزودن یک ویوی ادمین سفارشی در JCB

To create a new Custom Admin View:
برای ایجاد یک ویوی ادمین سفارشی جدید:

1. Open **Joomla Component Builder → Admin Views**.
1. **جوملا کامپوننت بیلدر → ویوهای ادمین** را باز کنید.
2. Click **New → Custom Admin View**.
2. روی **جدید → ویوی ادمین سفارشی** کلیک کنید.
3. Enter the **Name** (e.g., `Company Results`).
3. **نام** را وارد کنید (برای مثال..، `Company Results`).
4. Choose a **Menu Location** if you want it visible under a specific admin menu section.
4. اگر می‌خواهید در بخش مشخصی از منوی ادمین نمایش داده شود **موقعیت منو** را انتخاب کنید.
5. Add **Custom Layout Code** in the editor area (PHP, HTML, or template calls).
5. **کد لایه سفارشی** را در ناحیه ویرایشگر اضافه کنید (PHP، HTML، یا فراخوانی‌های قالب).
6. Optionally link **fields**, **layouts**, or **template files**.
6. در صورت تمایل پیوند دهید **فیلدها**، **لایه‌ها**، یا **فایل‌های قالب**.
7. Save the view.
7. ویو را ذخیره کنید.

Once compiled, JCB automatically generates the PHP controller and view files in the component's `admin/views/` folder.
پس از کامپایل، JCB به‌طور خودکار فایل‌های کنترلر و ویوی PHP را در پوشه 'کامپوننت`admin/views/`. ایجاد می‌کند

---

## Add Custom Button Sample
## نمونه افزودن دکمه سفارشی

[00:04:12](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h04m12s)

You can add **custom toolbar buttons** within your Custom Admin View. These buttons trigger controller methods that perform specific actions.
می‌توانید **دکمه‌های نوار ابزار سفارشی** را در ویوی ادمین سفارشی خود اضافه کنید. این دکمه‌ها متدهای کنترلر را اجرا می‌کنند که اقدامات مشخصی را انجام می‌دهند.

1. In your Custom Admin View, scroll to the **Custom Buttons** section.
1. در ویوی ادمین سفارشی خود، به بخش **دکمه‌های سفارشی** بروید.
2. Click **Add**.
2. روی **افزودن** کلیک کنید.
3. Configure:
3. پیکربندی کنید:

   * **Icon** - Choose from Joomla's built-in icons.
   * **آیکون** - از آیکون‌های داخلی جوملا'-. انتخاب کنید
   * **Name** - Example: `Edit Company`.
   * **نام** - برای مثال: `Edit Company`.
   * **Controller Method** - Example: `editcompany`.
   * **متد کنترلر** - برای مثال: `editcompany`.
   * **Target Type** - Select whether the button applies to a **single item**, a **list**, or **both**.
   * **نوع هدف** - انتخاب کنید که دکمه برای **یک آیتم**، یک **فهرست**، یا **هر دو**. اعمال شود
4. Click **Save**.
4. روی **ذخیره** کلیک کنید.

> **Note:** The button configuration is saved in the JCB form but not yet implemented in the database or PHP logic until the component is compiled.
> **توجه:** پیکربندی دکمه در فرم JCB ذخیره می‌شود اما تا زمان کامپایل کامپوننت در دیتابیس یا منطق PHP پیاده‌سازی نمی‌شود.

[00:04:52](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h04m52s)

---

## Adding Scripts for Controller Methods
## افزودن اسکریپت برای متدهای کنترلر

[00:05:05](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h05m05s)

Each button you create needs an associated **controller method** to define its behavior.
هر دکمه‌ای که ایجاد می‌کنید به یک **متد کنترلر** مرتبط نیاز دارد تا رفتار آن را تعریف کند.

1. In the JCB backend, open your component and go to:
   **Custom Admin View → PHP Controller Script Area.**
1. در بک‌اند JCB، کامپوننت خود را باز کنید و به این مسیر بروید:
   **ناحیه اسکریپت کنترلر PHP → ویوی ادمین سفارشی.**
2. Add your PHP logic for each custom button, for example:
2. منطق PHP هر دکمهٔ سفارشی را اضافه کنید، برای مثال:

```php
// Example controller method
public function gotocompanies()
{
    $this->setRedirect('index.php?option=com_costbenefitprojection&view=companies');
}
```

[00:05:16](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h05m16s)

You may also include related model logic by adding code in the **Model Script** section.
If no model script is needed, use comment placeholders (`//`) to suppress warnings.
همچنین می‌توانید با افزودن کد در بخش **اسکریپت مدل** منطق مدل مرتبط را نیز لحاظ کنید.
اگر به اسکریپت مدل نیازی نیست، از جای‌نگهدارهای توضیحی (`//`) برای سرکوب هشدارها استفاده کنید.

[00:05:47](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h05m47s)

The `editcompany` method, for example, follows Joomla's convention for opening items securely, including CSRF token validation and permission checks.
متد `editcompany`، برای مثال، از قرارداد جوملا برای باز کردن ایمن آیتم‌ها پیروی می‌کند از جمله اعتبارسنجی توکن CSRF و بررسی مجوزها'،.

[00:06:13](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h06m13s)

---

## Area for Custom Scripting
## بخش اسکریپت‌نویسی سفارشی

[00:06:17](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h06m17s)

JCB provides specific **code insertion areas** for Custom Admin Views, where you can safely add custom scripting.
JCB ناحیه‌های **درج کد** مشخصی را برای ویوهای ادمین سفارشی فراهم می‌کند، که می‌توانید با خیال راحت اسکریپت‌نویسی سفارشی را در آن‌ها اضافه کنید.

If you're unsure where a particular code snippet executes:
اگر مطمئن نیستید یک قطعه‌کد خاص کجا اجرا می‌شود':

1. Compile your component.
1. کامپوننت خود را کامپایل کنید.
2. Search for the snippet text within the generated component files.
2. متن قطعه‌کد را در فایل‌های کامپوننت تولیدشده جست‌وجو کنید.
3. Observe its position in the PHP flow (controller, model, or view).
3. جایگاه آن را در جریان PHP (کنترلر، مدل، یا ویو) در نظر بگیرید.

This makes debugging and customization straightforward.
این کار اشکال‌زدایی و سفارشی‌سازی را ساده می‌کند.

---

## Combining Multiple Data Example
## مثال ترکیب چند داده

[00:06:58](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h06m58s)

In the **Combined Results** view, multiple company data entries can be selected and aggregated.
When you click **Combined Results**, JCB merges the selected records and renders a single structured output.
در ویوی **نتایج ترکیبی**، می‌توان چندین ورودی دادهٔ شرکت را انتخاب و تجمیع کرد.
با کلیک روی **نتایج ترکیبی**، JCB رکوردهای انتخاب‌شده را ادغام می‌کند و یک خروجی ساختاریافتهٔ واحد نمایش می‌دهد.

[00:07:16](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h07m16s)

The layout uses a combination of HTML and PHP, and can include templates for reusable design.
لایه از ترکیبی از HTML و PHP استفاده می‌کند، و می‌تواند شامل قالب‌هایی برای طراحیِ قابل‌استفادهٔ مجدد باشد.

[00:07:41](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h07m41s)

> **Tip:**
> You can use **templates and layouts** interchangeably across **Site** and **Admin Views**.
> This ensures consistent design and code reuse throughout your component.
> **نکته:**
> می‌توانید **قالب‌ها و لایه‌ها** را به‌صورت متقابل در **ویوهای سایت** و **ویوهای ادمین** استفاده کنید.
> این کار طراحی یکپارچه و استفادهٔ مجدد از کد را در سراسر کامپوننت شما تضمین می‌کند.

[00:08:11](https://www.youtube.com/watch?v=gtdQ1lwB9ds&t=00h08m11s)

---

## Summary
## خلاصه

Custom Admin Views in JCB enable you to:
ویوهای ادمین سفارشی در JCB به شما امکان می‌دهند:

* Build **complex backend interfaces** with dynamic content.
* **رابط‌های پیچیدهٔ بک‌اند** با محتوای پویا بسازید.
* Integrate **custom scripts and controller logic**.
* **اسکریپت‌های سفارشی و منطق کنترلر** را یکپارچه کنید.
* Add **interactive toolbar buttons**.
* **دکمه‌های نوارابزار تعاملی** اضافه کنید.
* Reuse **layouts and templates** across multiple views.
* **لایه‌ها و قالب‌ها** را در چندین ویو دوباره استفاده کنید.

They are powerful for displaying advanced data, combining results, or building specialized dashboards directly in your Joomla admin area.
آن‌ها برای نمایش داده‌های پیشرفته، ترکیب نتایج، یا ساخت داشبوردهای تخصصی مستقیماً در بخش ادمین جوملای شما قدرتمند هستند.

---
