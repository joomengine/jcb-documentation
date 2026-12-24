# Component Settings in Joomla Component Builder
# تنظیمات کامپوننت در جوملا کامپوننت بیلدر

Joomla Component Builder (JCB) lets you describe almost every part of an extension without leaving the web interface. The **Component Settings** area is where you stitch custom menus together, import bespoke files, and expose configuration options to administrators and menu items. This guide turns the original transcript into a reference you can scan and apply while building real projects.
جوملا کامپوننت بیلدر (JCB) به شما امکان می‌دهد تقریباً همه بخش‌های یک افزونه را بدون ترک رابط وب توصیف کنید. بخش **تنظیمات کامپوننت** جایی است که منوهای سفارشی را به هم پیوند می‌دهید، فایل‌های اختصاصی را وارد می‌کنید، و گزینه‌های پیکربندی را در دسترس ادمین‌ها و آیتم‌های منو قرار می‌دهید. این راهنما متن پیاده‌سازی اولیه را به مرجعی تبدیل می‌کند که هنگام ساخت پروژه‌های واقعی می‌توانید آن را مرور و به‌کار ببندید.

## Prerequisites
## پیش‌نیازها

Before working in Component Settings make sure you have:
پیش از کار با تنظیمات کامپوننت مطمئن شوید که موارد زیر را دارید:

- A component created in JCB with at least one administrator view.
- یک کامپوننت ایجادشده در JCB با دست‌کم یک ویوی مدیریتی.
- Any custom code or layouts prepared in the `/custom` folder of your JCB installation if you plan to import files.
- اگر قصد واردکردن فایل‌ها را دارید هر کد سفارشی یا لایه‌ای که در پوشه `/custom` نصب JCB خود آماده کرده‌اید.
- The field names you want to expose globally already created under **Fields**.
- نام فیلدهایی که می‌خواهید در دسترس سراسری باشند از پیش در بخش **Fields** ایجاد شده‌اند.

> Need a refresher on what a component controls? Read [Joomla Components in JCB](./Joomla-Components.md) for the full list of assets that compile together.
> می‌خواهید مروری بر آنچه یک کامپوننت کنترل می‌کند داشته باشید? برای دیدن فهرست کامل دارایی‌هایی که با هم کامپایل می‌شوند [کامپوننت‌های جوملا در JCB](./Joomla-Components.md) را بخوانید.

## Navigating the Component Settings workspace
## پیمایش در فضای کاری تنظیمات کامپوننت

Component Settings consists of three high-impact tabs:
تنظیمات کامپوننت شامل سه زبانه با-تأثیر زیاد: است

1. **Admin Views & Site Views:** connect the views you created elsewhere in JCB.
1. **ویوهای ادمین & ویوهای سایت:** ویوهایی را که در بخش‌های دیگر JCB ایجاد کرده‌اید به هم متصل می‌کنند.
2. **Custom Admin Menus:** create extra administrator menu entries that point to custom controllers or external links.
2. **منوهای ادمین سفارشی:** ورودی‌های اضافی منوی ادمین ایجاد کنید که به کنترلرهای سفارشی یا پیوندهای خارجی اشاره می‌کنند.
3. **Config:** expose component-wide parameters (and, when convention is followed, their menu overrides).
3. **پیکربندی:** پارامترهای سراسری- کامپوننت را در دسترس قرار می‌دهد (و، در صورت پیروی از قرارداد، بازنویسی‌های منوی آن‌ها را).

Each tab works together. Custom menus generally load code you imported via the **Files** tab, and config fields must already exist under **Fields** before you can assign them here.
هر زبانه در کنار زبانه‌های دیگر کار می‌کند. منوهای سفارشی عموماً کدی را بارگذاری می‌کنند که از طریق زبانه **Files** وارد کرده‌اید، و فیلدهای پیکربندی باید پیش از انتساب به اینجا در بخش **Fields** وجود داشته باشند.

## Building custom administrator menus
## ساخت منوهای ادمین سفارشی

Use **Custom Admin Menus** when you want an extra navigation item that is not generated from a standard view.
وقتی به یک آیتم ناوبری اضافی نیاز دارید که از ویوی استاندارد تولید نمی‌شود از **منوهای ادمین سفارشی** استفاده کنید.

1. **Define the menu item** – provide a title, internal code name, optional external link, and pick an icon.
1. **آیتم منو را تعریف کنید** – عنوان،، نام کد داخلی، پیوند خارجی اختیاری ارائه دهید و یک نماد انتخاب کنید.
2. **Choose placement** – decide whether the menu appears in the main component navigation or as a submenu and choose where it sits relative to existing entries.
2. **انتخاب محل قرارگیری** – مشخص کنید که منو در ناوبری اصلی کامپوننت یا به‌صورت زیرمنو نمایش داده شود و جایگاه آن را نسبت به موارد موجود انتخاب کنید.
3. **Link supporting code** – if the menu should open a bespoke view, ensure that the controller, model, and layout files are imported via the **Files** tab (see below).
3. **پیوند کد پشتیبان** – اگر منو باید یک ویوی اختصاصی را باز کند، مطمئن شوید که فایل‌های کنترلر، مدل، و لایه از طریق زبانهٔ **فایل‌ها** وارد شده‌اند (به زیر مراجعه کنید).

This is how the JCB compiler view itself is bundled: its controller, model, view, and helper files are kept in a `compiler` folder under `/custom`, then mapped into `admin/views/compiler` at build time. The custom menu simply points to that view.
این روش بسته‌بندی خود ویوی کامپایلر JCB است: فایل‌های کنترلر، مدل، ویو، و هلپر آن در یک پوشهٔ `compiler` زیر `/custom`، نگهداری می‌شوند سپس هنگام ساخت به `admin/views/compiler` نگاشت می‌شوند. منوی سفارشی فقط به آن ویو اشاره می‌کند.

## Importing custom files and folders
## وارد کردن فایل‌ها و پوشه‌های سفارشی

Sometimes you need files that JCB does not generate automatically (for example, PHPExcel, a bespoke controller, or a layout). Use the **Files** tab in the component to import them.
گاهی به فایل‌هایی نیاز دارید که JCB به‌طور خودکار تولید نمی‌کند (برای مثال، PHPExcel، یک کنترلر اختصاصی، یا یک لایه). برای وارد کردن آن‌ها از زبانه **فایل‌ها** در کامپوننت استفاده کنید.

1. Place your assets inside the `custom` directory of your JCB installation, mirroring the destination structure you expect (folders are allowed).
1. دارایی‌های خود را درون پوشهٔ `custom` در نصب JCB خود قرار دهید، به‌گونه‌ای که ساختار مقصد مورد انتظار شما را منعکس کند (استفاده از پوشه‌ها مجاز است).
2. In Component Settings → **Files**, map each asset or folder to its target location. You can rename the destination file as part of the mapping.
2. در تنظیمات کامپوننت → **Files**، هر دارایی یا پوشه را به محل مقصد نگاشت کنید. می‌توانید فایل مقصد را هنگام نگاشت تغییر نام دهید.
3. When the component compiles, JCB first creates the destination folders and then moves your custom assets into place.
3. هنگام کامپایل کامپوننت، JCB ابتدا پوشه‌های مقصد را ایجاد می‌کند و سپس دارایی‌های سفارشی شما را در جای خود قرار می‌دهد.

Using folders keeps related files together. For example, dropping an entire `compiler` folder ensures all of its files arrive under `admin/views/compiler` without listing them one by one.
استفاده از پوشه‌ها فایل‌های مرتبط را کنار هم نگه می‌دارد. برای مثال، انداختن یک پوشهٔ کامل `compiler` تضمین می‌کند که همهٔ فایل‌های آن زیر `admin/views/compiler` قرار بگیرند بی‌آنکه لازم باشد آن‌ها را یکی‌یکی فهرست کنید.

## Configuring global component options
## پیکربندی گزینه‌های سراسری کامپوننت

The **Config** tab drives the Joomla Options screen that appears when you open your component and click **Options**. These settings can manage timers, versioning, contributors, permissions, and any custom toggles you create.
زبانهٔ **پیکربندی** صفحهٔ گزینه‌های جوملا را کنترل می‌کند که هنگام باز کردن کامپوننت و کلیک روی **گزینه‌ها**. ظاهر می‌شود این تنظیمات می‌توانند زمان‌سنج‌ها، نسخه‌بندی، مشارکت‌کنندگان، مجوزها، و هر کلید سفارشی‌ای را که ایجاد می‌کنید مدیریت کنند.

### Create the underlying fields first
### ابتدا فیلدهای زیربنایی را ایجاد کنید

1. Go to **Fields** and create the field definitions you need (radio buttons, dropdowns, spacers, etc.).
1. به **فیلدها** بروید و تعریف‌های فیلد موردنیازتان را ایجاد کنید (دکمه‌های رادیویی، فهرست‌های کشویی، فاصله‌گذارها، و غیره.).
2. Give each field a unique **System Name** such as `preachers_display` or `categories_display`. Reusing names causes conflicts when options are saved.
2. به هر فیلد یک **System Name** یکتا مانند `preachers_display` یا `categories_display` بدهید. استفادهٔ مجدد از نام‌ها هنگام ذخیره‌شدن گزینه‌ها باعث تداخل می‌شود.

### Add fields to the Config tab
### افزودن فیلدها به زبانه Config

- For each setting, select the previously created field and assign it to a **Tab Name**. Fields with the same tab name are grouped in Joomla's Options modal in the order shown here.
- برای هر تنظیم، فیلدی را که پیش‌تر ایجاد کرده‌اید انتخاب کنید و آن را به یک **نام زبانه**. اختصاص دهید فیلدهایی با نام زبانهٔ یکسان در پنجرهٔ گزینه‌های جوملا' به ترتیبی که اینجا نشان داده شده گروه‌بندی می‌شوند.
- You can include spacer fields to improve readability. JCB recognises repeated spacer names and reuses them safely.
- برای بهبود خوانایی می‌توانید فیلدهای فاصله‌گذار را اضافه کنید. JCB نام‌های تکراری فاصله‌گذار را تشخیص می‌دهد و با خیال آسوده دوباره از آن‌ها استفاده می‌کند.
- Provide default values when you want newly installed components to ship with recommended settings. These defaults are written to the database during installation.
- مقادیر پیش‌فرض را زمانی ارائه کنید که می‌خواهید کامپوننت‌های تازه‌نصب‌شده با تنظیمات پیشنهادی عرضه شوند. این پیش‌فرض‌ها هنگام نصب در دیتابیس نوشته می‌شوند.

### Automate frontend menu overrides
### خودکارسازی بازنویسی‌های منوی فرانت‌اند

JCB automatically mirrors configuration tabs into frontend menu parameters when you follow a simple convention:
JCB با پیروی از یک قرارداد ساده زبانه‌های پیکربندی را به‌طور خودکار در پارامترهای منوی فرانت‌اند منعکس می‌کند:

1. Match the Config tab name to the name of the frontend view (for example, a tab called `Preachers` maps to the `preachers` list view).
1. نام زبانه پیکربندی را با نام ویوی فرانت‌اند مطابقت دهید (برای مثال، زبانه‌ای با نام `Preachers` به ویوی لیست `preachers` نگاشت می‌شود).
2. Ensure the frontend view is configured to generate menu parameters (`Add as Menu` set to **Yes**). JCB then creates a `default.xml` layout alongside the view with the same fields.
2. مطمئن شوید که ویوی فرانت‌اند برای تولید پارامترهای منو پیکربندی شده است (`Add as Menu` روی **Yes** تنظیم شده باشد). سپس JCB در کنار ویو یک لایهٔ `default.xml` با همان فیلدها ایجاد می‌کند.
3. Within your view's PHP (`view.html.php` or layout files) fetch the parameters using `$params = $this->state->get('params');` or `$app->getParams();` and honour the user's choices. Joomla automatically falls back to the global value when the menu item is set to **Use Global**.
3. در فایل‌های PHP ویوی' خود(`view.html.php` یا فایل‌های لایه) پارامترها را با استفاده از `$params = $this->state->get('params');` یا `$app->getParams();` دریافت کنید و انتخاب‌های کاربر را' رعایت کنید. جوملا هنگامی که گزینهٔ آیتم منو روی **استفاده از سراسری**. تنظیم شده باشد به‌طور خودکار از مقدار سراسری استفاده می‌کند

This is how the Seven Distributor demo component exposes choices such as “table”, “grid”, or “list” across both the Options screen and each menu item.
کامپوننت نمایشی Seven Distributor از این روش برای نمایش گزینه‌هایی مانند “جدولی”، “شبکه‌ای”، یا “فهرستی” هم در صفحهٔ گزینه‌ها و هم در هر آیتم منو استفاده می‌کند.

## Advanced tools: MySQL tweak
## ابزارهای پیشرفته: بهینه‌سازی MySQL

The **MySQL Tweak** area is intended for complex distribution scenarios where you ship multiple editions of the same component. It allows you to include or exclude demo data per release. Most builders can ignore it until they curate separate packages.
بخش **MySQL Tweak** برای سناریوهای توزیع پیچیده‌ای در نظر گرفته شده است که در آن‌ها چند نسخه از یک کامپوننت را عرضه می‌کنید. این بخش به شما امکان می‌دهد داده‌های نمایشی را برای هر انتشار بگنجانید یا حذف کنید. بیشتر سازندگان می‌توانند تا زمانی که بسته‌های جداگانه آماده کنند آن را نادیده بگیرند.

## Recommended conventions
## قراردادهای پیشنهادی

- Adopt consistent prefixes (such as `preachers_`, `categories_`) for related Config fields to avoid naming collisions.
- برای جلوگیری از تداخل نام‌ها برای فیلدهای Config مرتبط از پیشوندهای یکسان (مانند `preachers_`، `categories_`) استفاده کنید.
- Keep supporting documentation inside your repository so future maintainers know why a field exists.
- مستندات پشتیبان را در مخزن خود نگه دارید تا نگه‌دارندگان آینده بدانند چرا یک فیلد وجود دارد.
- Test each custom menu item after compilation to confirm that included files are copied to the expected location.
- پس از کامپایل هر آیتم منوی سفارشی را آزمایش کنید تا مطمئن شوید فایل‌های واردشده در محل مورد انتظار کپی شده‌اند.

## Related resources
## منابع مرتبط

- [Component Settings Overview](./Component-Settings-Overview.md) – screenshot-driven orientation for the same interface.
- [مرور تنظیمات کامپوننت](./Component-Settings-Overview.md) راهنمایی مبتنی بر – تصویر- برای همان رابط.
- [Manage a Component's Global Config Option Field in Relation With Menu Params](./Manage-a-Components-Global-Config-Option-Field-in-Relation-With-Menu-Params.md) – deeper look at how menu overrides interact with component options.
- [مدیریت فیلد گزینهٔ پیکربندی سراسری یک کامپوننت' در ارتباط با پارامترهای منو](./Manage-a-Components-Global-Config-Option-Field-in-Relation-With-Menu-Params.md) نگاهی –عمیق‌تر به تعامل بازنویسی‌های منو با گزینه‌های کامپوننت.
- [Automatic Import of Custom Code During Compilation](./Automatic-import-of-custom-code-during-compilation-in-JCB.md) – strategies for managing reusable code packages.
- [واردسازی خودکار کد سفارشی هنگام کامپایل](./Automatic-import-of-custom-code-during-compilation-in-JCB.md) – راهکارهایی برای مدیریت بسته‌های کد قابل‌استفاده مجدد.
