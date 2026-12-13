# JAB18 Using Joomla Component Builder (JCB)
# JAB18 استفاده از جوملا کامپوننت بیلدر (JCB)

Joomla Component Builder (JCB) is a powerful open-source tool for building Joomla components directly within your Joomla environment. It offers a complete, model-driven development workflow that allows developers to generate robust components without repetitive manual coding.
جوملا کامپوننت بیلدر (JCB) JCB ابزاری قدرتمند و متن-باز برای ساخت کامپوننت‌های جوملا مستقیماً در محیط جوملای شماست. این ابزار گردش‌کار توسعهٔ کامل، مبتنی-بر مدل را ارائه می‌کند که به توسعه‌دهندگان امکان می‌دهد بدون کدنویسی دستی و تکراری کامپوننت‌های قدرتمندی تولید کنند.

[00:00:00](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

---

## 1. Why Use a Component-Building Tool?
## ۱. چرا از ابزار ساخت کامپوننت-استفاده کنیم?

[00:00:40](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m40s)

Component creation in Joomla traditionally involves repetitive work-manually writing boilerplate code, setting up MVC folders, and maintaining naming conventions. Tools like Component Creator and JoomDD exist to automate parts of this process, but JCB goes further by offering:
ساخت کامپوننت در جوملا به‌طور سنتی شامل کارهای تکراری است-نوشتن دستی کدهای پایه، راه‌اندازی پوشه‌های MVC، و رعایت قراردادهای نام‌گذاری. ابزارهایی مانند Component Creator و JoomDD برای خودکارسازی بخش‌هایی از این فرایند وجود دارند، اما JCB با ارائهٔ این موارد فراتر می‌رود:

* **Complete local control:** JCB runs directly in your Joomla installation.
* **کنترل کامل محلی:** JCB مستقیماً در نصب جوملای شما اجرا می‌شود.
* **No SaaS dependency:** Everything happens within your environment.
* **بدون وابستگی به SaaS:** همه‌چیز در محیط شما انجام می‌شود.
* **Open-source access:** The compiled source is open; you can inspect, modify, and redistribute.
* **دسترسی به کد منبع-باز:** کد منبع کامپایل‌شده باز است; می‌توانید آن را بررسی کنید، تغییر دهید، و بازتوزیع کنید.
* **Round-trip capability:** You can modify your generated component and re-import changes back into JCB.
* **قابلیت- رفت‌وبرگشت:** می‌توانید کامپوننت تولیدشدهٔ خود را تغییر دهید و تغییرات را دوباره- به JCB وارد کنید.

Unlike SaaS tools that limit you to a few tables or features, JCB has no such restrictions.
برخلاف ابزارهای SaaS که شما را به چند جدول یا قابلیت محدود می‌کنند، JCB چنین محدودیت‌هایی ندارد.

---

## 2. Understanding the JCB Environment
## ۲. آشنایی با محیط JCB

[00:02:18](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m18s)

JCB is a **component that builds other components**. Once installed, you work entirely from within Joomla's administrator interface. The component builder itself was built using JCB - a testament to its power and self-sustainability.
JCB یک **کامپوننتی است که کامپوننت‌های دیگری می‌سازد**. پس از نصب، تمام کارها را از رابط مدیریت جوملا انجام می‌دهید' رابط. خودِ کامپوننت‌ساز با JCB ساخته شده است - که گواهی بر قدرت و پایداری- خودبسندهٔ آن است.

### Key Features
### قابلیت‌های کلیدی

* Full MVC component generation
* تولید کامل کامپوننت MVC
* Built-in support for ACL, multilingual, versioning, and custom fields
* پشتیبانی داخلی از ACL- چندزبانه، نسخه‌بندی، و فیلدهای سفارشی،
* Integration of libraries, templates, and layouts
* یکپارچه‌سازی کتابخانه‌ها، قالب‌ها، و لایه‌ها
* Round-trip compilation and synchronization of code edits
* گردآوری رفت‌وبرگشتی- و همگام‌سازی ویرایش‌های کد

---

## 3. Starting with the Dashboard
## ۳. شروع کار با داشبورد

[00:12:35](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m35s)

After installation, JCB's **Dashboard** serves as your control center. From here, you can access:
پس از نصب، داشبورد JCB'**مرکز کنترل شماست** از اینجا. می‌توانید به این موارد دسترسی داشته باشید،:

* **Wiki and Tutorials:** All JCB guides and video tutorials.
* **ویکی و آموزش‌ها:** همه راهنماها و آموزش‌های ویدیویی JCB.
* **Component Management:** Add, edit, or manage components.
* **مدیریت کامپوننت:** افزودن، ویرایش، یا مدیریت کامپوننت‌ها.
* **Global Configuration:** Access to system-wide options and library settings.
* **پیکربندی سراسری:** دسترسی به گزینه‌های سراسری سیستم- و تنظیمات کتابخانه.

The dashboard also includes a **Wiki link** that points to JCB's official documentation and video index, making it easy to explore tutorials on topics like field creation, views, and dynamic data handling.
داشبورد همچنین شامل یک پیوند **ویکی** است که به مستندات رسمی JCB' و فهرست ویدیوهای آن اشاره می‌کند، و کاوش آموزش‌های موضوعاتی مانند ایجاد فیلد، ویوها، و مدیریت داده‌های پویا را آسان می‌کند.

---

## 4. Builder Workflow Overview
## ۴. مرور گردش‌کار بیلدر

[00:14:16](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h14m16s)

The JCB workflow follows a logical structure:
گردش‌کار JCB از ساختاری منطقی پیروی می‌کند:

1. **Create a Component**
1. **ایجاد یک کامپوننت**
2. **Define Field Types**
2. **تعریف انواع فیلد**
3. **Create Fields**
3. **ایجاد فیلدها**
4. **Build Views (List, Item, or Custom)**
4. **ساخت ویوها (لیست، آیتم، یا سفارشی)**
5. **Link Data with Dynamic GET**
5. **پیوند دادن داده‌ها با Dynamic GET**
6. **Add Templates, Layouts, and Libraries**
6. **افزودن قالب‌ها، لایه‌ها، و کتابخانه‌ها**
7. **Integrate Custom/Bespoke Code**
7. **یکپارچه‌سازی کد سفارشی/اختصاصی**
8. **Compile and Install**
8. **کامپایل و نصب**
9. **Collaborate or Export Packages**
9. **همکاری یا برون‌بری بسته‌ها**

This flow ensures your component is cleanly generated and fully functional with Joomla's native architecture.
این جریان تضمین می‌کند که کامپوننت شما به‌درستی تولید شود و با معماری بومی جوملا' کاملاً کار کند.

---

## 5. Creating a Component
## ۵. ایجاد یک کامپوننت

[00:15:04](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h15m04s)

Go to **Components → Joomla Component Builder → Components → New**.
به **کامپوننت‌ها → جوملا کامپوننت بیلدر → کامپوننت‌ها → جدید**. بروید

### Tabs Overview
### مرور زبانه‌ها

* **Details:** Define component name, prefix, and debugging settings.
* **جزئیات:** نام کامپوننت، پیشوند، و تنظیمات اشکال‌زدایی را تعریف کنید.
* **Settings:** Configure component behaviors and options.
* **تنظیمات:** پیکربندی رفتارها و گزینه‌های کامپوننت.
* **Admin & Site Views:** Manage the administrator and frontend interfaces.
* **ویوهای ادمین و & ویوهای سایت:** مدیریت رابط‌های ادمین و فرانت‌اند.
* **Libraries & Helpers:** Include reusable PHP helpers or external libraries.
* **کتابخانه‌ها و & هلپرها:** افزودن هلپرهای PHP قابل‌استفادهٔ مجدد یا کتابخانه‌های خارجی.
* **Dashboard:** Customize the admin dashboard for your component.
* **داشبورد:** سفارشی‌سازی داشبورد ادمین برای کامپوننت خود.
* **MySQL Data:** Define initial SQL data or table creation scripts.
* **داده‌های MySQL:** تعریف داده‌های اولیهٔ SQL یا اسکریپت‌های ایجاد جدول.
* **ReadMe:** Add documentation that will ship with your component.
* **ReadMe:** افزودن مستنداتی که همراه کامپوننت شما ارائه می‌شوند.

---

## 6. Defining Field Types and Fields
## ۶. تعریف نوع فیلدها و فیلدها

[00:16:26](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h16m26s)

### Field Types
### انواع فیلد

Field Types define reusable input structures - e.g., text, calendar, category, checkbox, color, or custom inputs. They are **global** across all your components, promoting reusability.
انواع فیلد ساختارهای ورودی قابل‌استفادهٔ مجدد را تعریف می‌کنند - برای. مثال.، متن، تقویم، دسته‌بندی، چک‌باکس، رنگ، یا ورودی‌های سفارشی. آن‌ها **سراسری** در همهٔ کامپوننت‌های شما هستند، و استفادهٔ مجدد را ترویج می‌کنند.

### Fields
### فیلدها

[00:17:28](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h17m28s)

Each field represents a database column and instance of a field type. You can:
هر فیلد نمایانگر یک ستون دیتابیس و نمونه‌ای از یک نوع فیلد است. شما می‌توانید:

* Assign labels, tooltips, and default values
* برچسب‌ها، راهنماهای ابزار، و مقادیر پیش‌فرض را تعیین کنید
* Configure field validation rules
* قوانین اعتبارسنجی فیلد را پیکربندی کنید
* Attach filters and search behavior
* فیلترها و رفتار جستجو را اضافه کنید
* Define visibility per view (Admin/Site)
* نمایان‌بودن را برای هر ویو تعریف کنید (ادمین/سایت)

> **Tip:** Use field attributes to control sorting, filtering, and permissions at a granular level.
> **نکته:** از ویژگی‌های فیلد برای کنترل مرتب‌سازی، فیلترکردن، و مجوزها در سطحی دقیق استفاده کنید.

---

## 7. Creating Views
## ۷. ایجاد ویوها

[00:18:59](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h18m59s)

Views define how your data is presented.
ویوها نحوهٔ نمایش داده‌های شما را تعریف می‌کنند.

### Types of Views
### انواع ویو

* **List View:** Displays a table of items with filters and batch tools.
* **ویوی لیست:** جدولی از آیتم‌ها را همراه با فیلترها و ابزارهای دسته‌ای نمایش می‌دهد.
* **Item View:** Displays detailed information about a single record.
* **ویوی آیتم:** اطلاعات دقیق دربارهٔ یک رکورد را نمایش می‌دهد.
* **Custom View:** Enables specialized layouts such as reports or dashboards.
* **ویوی سفارشی:** لایه‌های تخصصی مانند گزارش‌ها یا داشبوردها را فراهم می‌کند.

You can assign fields to each view, configure permissions, and define custom behaviors like:
می‌توانید فیلدها را به هر ویو اختصاص دهید، مجوزها را پیکربندی کنید، و رفتارهای سفارشی مانند موارد زیر را تعریف کنید:

* Ajax calls for item retrieval
* فراخوانی‌های Ajax برای بازیابی آیتم‌ها
* Post-save triggers
* محرک‌های پس از -ذخیره
* Custom query filters
* فیلترهای کوئری سفارشی

### Linked Fields
### فیلدهای پیوندی

[00:22:17](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h22m17s)

Views show the linked fields and their configuration (sortable, searchable, required). You can also set visibility per tab or conditionally show fields.
ویوها فیلدهای پیوندی و پیکربندی آن‌ها را نمایش می‌دهند (مرتب‌سازی‌پذیر، قابل جست‌وجو، الزامی). همچنین می‌توانید برای هر زبانه میزان نمایش را تنظیم کنید یا نمایش فیلدها را به‌صورت شرطی انجام دهید.

### Conditional Logic
### منطق شرطی

[00:23:05](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h23m05s)

Define field conditions to control when a field is displayed based on other field values-ideal for cleaner, context-sensitive forms.
شرط‌های فیلد را تعریف کنید تا مشخص شود یک فیلد بر اساس مقادیر فیلدهای دیگر چه زمانی نمایش داده شود-ایده‌آل برای فرم‌های مرتب‌تر، حساس به- زمینه.

---

## 8. Layouts, Templates, and Libraries
## ۸. لایه‌ها، قالب‌ها، و کتابخانه‌ها

[00:23:55](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h23m55s)

### Templates
### قالب‌ها

Manage PHP view files (e.g., `default.php`) and break them into smaller, reusable **sub-layouts**.
فایل‌های ویوی PHP را مدیریت کنید (برای مثال..، `default.php`) و آن‌ها را به ،قابل استفاده مجدد**زیربخش‌های- لایه**. کوچک‌تر تقسیم کنید

### Layouts
### لایه‌ها

[00:24:37](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h24m37s)

Layouts define the structure of frontend and backend elements, fully compatible with Joomla's layout system.
لایه‌ها ساختار عناصر فرانت‌اند و بک‌اند را تعریف می‌کنند، و کاملاً با سیستم لایه‌بندی جوملا' سازگارند.

### Libraries
### کتابخانه‌ها

[00:25:04](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h25m04s)

You can integrate external CSS/JS libraries (e.g., Bootstrap, UIKit) using a CDN or local path. Each reference is automatically loaded where required.
می‌توانید کتابخانه‌های CSS/ و JS (برای مثال..، Bootstrap، UIKit) را از طریق CDN یا مسیر محلی یکپارچه کنید. هر ارجاع به‌طور خودکار در محل موردنیاز بارگذاری می‌شود.

---

## 9. Using the Dynamic GET Builder
## ۹. استفاده از سازنده Dynamic GET

[00:26:52](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h26m52s)

The **Dynamic GET** feature lets you build advanced database queries visually.
قابلیت **Dynamic GET** امکان ساخت بصری کوئری‌های پیشرفته دیتابیس را فراهم می‌کند.

* **Filters:** Restrict data by access level, publication state, or user-defined conditions.
* **فیلترها:** داده‌ها را بر اساس سطح دسترسی، وضعیت انتشار، یا شرایط تعریف‌شده توسط کاربر- محدود کنید.
* **Sorting:** Define default orderings and override them dynamically.
* **مرتب‌سازی:** ترتیب‌های پیش‌فرض را تعریف و به‌صورت پویا بازنویسی کنید.
* **Global Variables:** Create and reuse dynamic global parameters.
* **متغیرهای سراسری:** پارامترهای سراسری پویا ایجاد و دوباره استفاده کنید.

### Table Joins
### پیوستن جدول‌ها

[00:29:16](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h29m16s)

Use joins to combine multiple tables into one dataset. You can add as many joins as needed-inner, left, or right-directly through the GUI. This provides a relational model without writing SQL manually.
از پیوندها برای ترکیب چندین جدول در یک مجموعه‌داده استفاده کنید. می‌توانید هر تعداد پیوند که نیاز دارید اضافه کنید-درونی، چپ، یا راست- مستقیماً از طریق رابط کاربری گرافیکی. این کار بدون نوشتن دستی SQL یک مدل رابطه‌ای فراهم می‌کند.

---

## 10. Adding Custom and Bespoke Code
## ۱۰. افزودن کد سفارشی و اختصاصی

### Custom Code
### کد سفارشی

[00:31:16](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h31m16s)

You can define reusable code snippets that JCB automatically injects at compile time. These snippets centralize logic across your component.
می‌توانید قطعه‌کدهای قابل‌استفادهٔ مجدد تعریف کنید که JCB هنگام کامپایل به‌طور خودکار درج می‌کند. این قطعه‌کدها منطق را در سراسر کامپوننت شما متمرکز می‌کنند.

### Bespoke Modifications
### تغییرات سفارشی

[00:32:17](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h32m17s)

Bespoke code is JCB's most powerful feature-it allows you to insert or modify code anywhere within the compiled component.
کد اختصاصی قدرتمندترین قابلیت JCB' است- و به شما امکان می‌دهد کد را در هر نقطه‌ای از کامپوننت کامپایل‌شده درج یا اصلاح کنید.

When you rebuild, JCB:
هنگام بازسازی، JCB:

* Extracts and reinserts your modifications
* تغییرات شما را استخراج و دوباره درج می‌کند
* Updates only the changed portions
* فقط بخش‌های تغییرکرده را به‌روزرسانی می‌کند
* Keeps your logic intact during upgrades or Joomla version changes
* منطق شما را هنگام ارتقا یا تغییر نسخهٔ جوملا دست‌نخورده نگه می‌دارد

This ensures **true round-trip development**-you can edit generated code safely and rebuild anytime without losing your changes.
این کار **توسعه رفت‌وبرگشتی واقعی- را تضمین می‌کند**-می‌توانید کد تولیدشده را با اطمینان ویرایش کنید و هر زمان که خواستید بدون ازدست‌دادن تغییراتتان دوباره بسازید.

---

## 11. Compiling Your Component
## ۱۱. کامپایل کامپوننت شما

[00:35:57](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h35m57s)

Once your component structure is ready:
پس از آماده‌شدن ساختار کامپوننت:

1. Open **JCB → Compile**.
1. **JCB → Compile** را باز کنید.
2. Select your component from the list.
2. کامپوننت خود را از فهرست انتخاب کنید.
3. Click **Compile Component**.
3. روی **Compile Component** کلیک کنید.

After compiling:
پس از کامپایل:

* You can **install it immediately** on your site.
* می‌توانید آن را **فوراً روی سایت خود نصب کنید**.
* Or **download the ZIP package** for external use.
* یا **بستهٔ ZIP را دانلود کنید** تا در جای دیگری استفاده شود.
* JCB automatically creates all MVC folders and MySQL tables.
* JCB به‌طور خودکار همهٔ پوشه‌های MVC و جدول‌های MySQL را ایجاد می‌کند.

You can also **export/import** packages to move projects between Joomla installations.
همچنین می‌توانید بسته‌ها را **برون‌بری/درون‌بری** کنید تا پروژه‌ها را میان نصب‌های جوملا جابه‌جا کنید.

---

## 12. Collaborative Development
## ۱۲. توسعهٔ مشارکتی

[00:38:48](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h38m48s)

JCB supports **Git-based collaboration**:
جوملا کامپوننت بیلدر JCB از همکاری مبتنی بر **Git- پشتیبانی می‌کند**:

* Each component can be version-controlled in Git.
* هر کامپوننت را می‌توان در Git تحت کنترل نسخه قرار داد-.
* Multiple developers can work independently and merge changes.
* چند توسعه‌دهنده می‌توانند مستقل کار کنند و تغییرات را ادغام کنند.
* The "mapped component" (the JCB project file) can be shared and forked.
* "کامپوننت نگاشت‌شده" (فایل پروژه JCB) را می‌توان به‌اشتراک گذاشت و از آن فورک گرفت.

> **Tip:** This approach prevents Joomla's record-locking issue, allowing parallel development.
> **نکته:** این رویکرد از مشکل قفل رکورد'های جوملا جلوگیری می‌کند- و امکان توسعه موازی را فراهم می‌کند،.

---

## 13. Package Distribution and Giveaways
## ۱۳. توزیع بسته و اهدای رایگان

[00:40:29](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h40m29s)

VDM, the creator of JCB, now provides **free access** to key example packages:
VDM، سازندهٔ JCB، اکنون **دسترسی رایگان** به بسته‌های نمونهٔ کلیدی ارائه می‌دهد:

* Joomla Component Builder
* جوملا کامپوننت بیلدر
* Question and Answer Component
* کامپوننت پرسش و پاسخ
* Sermon Distributor
* توزیع‌کنندهٔ موعظه

Users can obtain keys by forking or starring the public repositories and then importing them via JCB's **Import Packages** feature.
کاربران می‌توانند با فورک‌گرفتن از مخزن‌های عمومی یا ستاره‌دارکردن آن‌ها کلیدها را دریافت کنند و سپس آن‌ها را از طریق قابلیت '**واردکردن بسته‌ها** جوملا کامپوننت بیلدر وارد کنند.

---

## 14. Final Notes and Community Contribution
## ۱۴. نکات پایانی و مشارکت جامعه

[00:44:29](https://www.youtube.com/watch?v=S9heClCWJrg&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h44m29s)

JCB's open-source model encourages collaboration. By contributing improvements or sharing your components, you help grow a powerful ecosystem for Joomla developers.
مدل متن‌باز جوملا کامپوننت بیلدر' همکاری را تشویق می‌کند- با مشارکت در بهبودها یا به‌اشتراک‌گذاری کامپوننت‌هایتان. به رشد اکوسیستمی قدرتمند برای توسعه‌دهندگان جوملا کمک می‌کنید،.

> "The fact that you can modify any location within your component and still maintain round-trip development is what makes JCB unique."
> "این‌که می‌توانید هر بخشی از کامپوننت خود را تغییر دهید و همچنان توسعه رفت‌وبرگشتی را حفظ کنید- همان چیزی است که JCB را منحصربه‌فرد می‌کند."

---

### Summary
### خلاصه

| Feature                  | Description                                   |
| ------------------------ | --------------------------------------------- |
| **Local Development**    | Build components directly within Joomla       |
| **Reusable Field Types** | Create once, use across multiple projects     |
| **Dynamic GET**          | Visually define database joins and filters    |
| **Bespoke Code**         | Safely insert and persist custom logic        |
| **Compiler**             | Generates complete installable ZIP packages   |
| **Collaboration**        | Git integration for shared component building |
| قابلیت                  | توضیحات                                   |
| ------------------------ | --------------------------------------------- |
| **توسعه محلی**    | ساخت کامپوننت‌ها مستقیماً در جوملا       |
| **نوع فیلدهای قابل استفاده مجدد** | یک‌بار ایجاد کنید، در چندین پروژه استفاده کنید     |
| **Dynamic GET**          | اتصال‌ها و فیلترهای دیتابیس را به‌صورت بصری تعریف کنید    |
| **کد سفارشی**         | منطق سفارشی را با اطمینان درج و حفظ کنید        |
| **کامپایلر**             | بسته‌های ZIP کامل و قابل نصب تولید می‌کند   |
| **همکاری**        | یکپارچه‌سازی Git برای ساخت مشترک کامپوننت |

---
