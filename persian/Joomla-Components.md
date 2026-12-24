# Joomla Components in JCB
# کامپوننت‌های جوملا در JCB

Understanding how Joomla Component Builder (JCB) treats a **component** makes the rest of the toolchain easier to follow. This overview explains the role of a component, the assets it gathers, and how it anchors collaboration workflows.
درک نحوه برخورد جوملا کامپوننت بیلدر (JCB) با یک **کامپوننت** دنبال‌کردن بقیه زنجیره ابزار را آسان‌تر می‌کند. این مرور، نقش یک کامپوننت، دارایی‌هایی را که گردآوری می‌کند و چگونگی پایه‌گذاری جریان‌های کاری همکاری را توضیح می‌دهد.

---

## What is a JCB component?
## کامپوننت JCB چیست?

A component is the **top-level bundle** that JCB compiles into an installable Joomla extension. It acts as the central container that connects every entity you configure elsewhere in the builder.
کامپوننت بسته‌ای در **بالاترین- سطح** است که JCB آن را به افزونه‌ای قابل نصب برای جوملا کامپایل می‌کند. این بسته به‌عنوان ظرف مرکزی عمل می‌کند که همه موجودیت‌هایی را که در بخش‌های دیگر بیلدر پیکربندی می‌کنید به هم پیوند می‌دهد.

A component can include:
یک کامپوننت می‌تواند شامل این موارد باشد:

- **Admin Views** – data tables, edit forms, ACL rules, and toolbar actions that power the backend experience; review the
  [JCB Admin Views feature deep dive](./Features/JCB-Admin-Views.md) to see how they accelerate builds.
- **ویوهای ادمین** – جدول‌های داده، فرم‌های ویرایش، قوانین ACL، و اقدامات نوار ابزار که تجربهٔ بک‌اند را فراهم می‌کنند; بررسی کنید
  [بررسی عمیق قابلیت JCB Admin Views](./Features/JCB-Admin-Views.md) تا ببینید چگونه ساخت را سرعت می‌بخشند.
- **Site Views** – list and item layouts that ship to the frontend.
- **ویوهای سایت** –لایه‌های لیست و آیتم که در بخش کاربری ارائه می‌شوند.
- **Custom Admin Views** – bespoke management screens that sit outside the CRUD scaffolding.
- **ویوهای ادمین سفارشی** –صفحه‌های مدیریتی اختصاصی که خارج از چارچوب CRUD قرار دارند.
- **Modules and Plugins** – optional extensions that are packaged alongside the main component; see [JCB Joomla Modules](./Joomla-Modules.md) for module-specific workflows and the [JCB Joomla Plugins](./Joomla-Plugins.md) notes for event-driven logic.
- **ماژول‌ها و پلاگین‌ها** –افزونه‌های اختیاری که در کنار کامپوننت اصلی بسته‌بندی می‌شوند; برای گردش‌کارهای ویژه ماژول[ ]ماژول‌های جوملای JCB(./Joomla-Modules.md) را ببینید- و برای منطق مبتنی بر رویداد[ یادداشت‌های ]پلاگین‌های جوملای JCB(./Joomla-Plugins.md) را مطالعه کنید-.
- **Custom Code** – helper methods, class overrides, and reusable snippets injected into the generated output.
- **کد سفارشی Custom Code** –متدهای هلپر،، بازنویسی کلاس‌ها و قطعه‌کدهای قابل استفاده مجدد که در خروجی تولیدشده تزریق می‌شوند.
- **Files and Folders** – media assets, scripts, language packs, or other resources that need to be copied into Joomla's filesystem.
- **فایل‌ها و پوشه‌ها** –دارایی‌های رسانه‌ای،، اسکریپت‌ها، بسته‌های زبان یا منابع دیگری که باید در فایل‌سیستم جوملا کپی شوند'.
- **Database Tweaks** – schema updates, install/upgrade SQL, and demo data.
- **تغییرات دیتابیس** –به‌روزرسانی‌های طرح‌واره، SQL نصب/ و ارتقا، و داده‌های نمایشی.
- **Helper Classes** – PHP utilities that other parts of the component can call.
- **کلاس‌های هلپر** – ابزارهای PHP که بخش‌های دیگر کامپوننت می‌توانند آن‌ها را فراخوانی کنند.
- **Global Configuration** – the XML parameters that surface in Joomla's component options screen.
- **پیکربندی سراسری** – پارامترهای XML که در صفحه گزینه‌های کامپوننت جوملا' نمایش داده می‌شوند.
- **Placeholders and Overrides** – automated replacements and layout overrides to keep code dry.
- **پلیس هولدرها و بازنویسی‌ها** – جایگزینی‌های خودکار و بازنویسی‌های لایه برای خشک نگه‌داشتن کد.
- **Dashboards** – dynamic overview screens for administrators.
- **داشبوردها** – صفحه‌های مرور پویا برای ادمین‌ها.
- **Routing Rules** – site and administrator routing definitions.
- **قواعد مسیریابی** – تعریف‌های مسیریابی سایت و ادمین.
- **Version Targets** – Joomla 3/4/5 compatibility settings and packaging instructions.
- **نسخه‌های هدف** – جوملا 3/4/5 تنظیمات سازگاری و دستورالعمل‌های بسته‌بندی.
- **Documentation Assets** – README files, wikis, changelogs, or authorship metadata that help teammates orient themselves.
- **دارایی‌های مستندات** – فایل‌های README، ویکی‌ها، گزارش‌های تغییرات، یا فرادادهٔ نویسندگی که به هم‌تیمی‌ها کمک می‌کنند با پروژه آشنا شوند.

When you compile, JCB assembles these moving parts into a single versioned package. Every other entity you create in JCB eventually belongs to one or more components.
هنگامی که کامپایل می‌کنید، JCB این اجزای متغیر را در یک بستهٔ نسخه‌بندی‌شده گرد هم می‌آورد. هر موجودیت دیگری که در JCB ایجاد می‌کنید در نهایت به یک یا چند کامپوننت تعلق می‌گیرد.

---

## Why components are central
## چرا کامپوننت‌ها محوری هستند

Components define the boundaries of your Joomla extension. Within a component you decide:
کامپوننت‌ها مرزهای افزونهٔ جوملای شما را تعریف می‌کنند. درون یک کامپوننت شما تصمیم می‌گیرید:

- **Packaging** – which views, modules, plugins, and helpers are installed together.
- **بسته‌بندی** – کدام ویوها، ماژول‌ها، پلاگین‌ها، و هلپرها با هم نصب شوند.
- **Database lifecycle** – how tables are installed, migrated, and seeded.
- **چرخهٔ عمر دیتابیس** – جدول‌ها چگونه نصب شوند، مهاجرت داده شوند، و مقداردهی اولیه شوند.
- **Filesystem layout** – where assets land during installation.
- **چیدمان سیستم فایل** – دارایی‌ها هنگام نصب در کجا قرار می‌گیرند.
- **Compatibility** – which Joomla versions and branches the package supports.
- **سازگاری** – بسته از کدام نسخه‌ها و شاخه‌های جوملا پشتیبانی می‌کند.
- **Distribution flow** – update servers, changelogs, versioning, and authorship metadata.
- **روند توزیع** – سرورهای به‌روزرسانی، گزارش‌های تغییرات، نسخه‌بندی، و فرادادهٔ نویسندگی.
- **Language coverage** – which language files and translation overrides are included.
- **پوشش زبان‌ها** – کدام فایل‌های زبان و بازنویسی‌های ترجمه گنجانده شده‌اند.
- **Collaboration details** – Git repository links, author information, and notes that help a team coordinate their work.
- **جزئیات همکاری** – پیوندهای مخزن Git، اطلاعات نویسنده، و یادداشت‌هایی که به تیم کمک می‌کنند کارشان را هماهنگ کنند.

> Think of the component as your **single source of truth**. Fields, views, layouts, and snippets only become a coherent extension once you bind them to a component and compile.
> کامپوننت را به‌عنوان **تنها مرجع معتبر**. در نظر بگیرید فیلدها، ویوها، لایه‌ها، و قطعه‌کدها تنها زمانی به افزونه‌ای یکپارچه تبدیل می‌شوند که آن‌ها را به یک کامپوننت پیوند دهید و کامپایل کنید.

---

## Version control and collaboration
## کنترل نسخه و همکاری

Components participate fully in JCB's synchronisation tooling:
کامپوننت‌ها به‌طور کامل در ابزارهای همگام‌سازی JCB's synchronisation tooling: مشارکت دارند

- **Branch-aware configuration** lets you prepare different outputs for Joomla 3, 4, or 5.
- **پیکربندی- آگاه از شاخه** به شما امکان می‌دهد خروجی‌های متفاوتی برای جوملا 3, 4, یا 5. آماده کنید
- **Reset and init workflows** help teams clone baseline configurations and keep forks aligned.
- **گردش‌کارهای بازنشانی و راه‌اندازی** به تیم‌ها کمک می‌کنند پیکربندی‌های پایه را کلون کنند و فورک‌ها را هم‌راستا نگه دارند.
- **Component-level versioning** records changelog entries so you can track what changed between releases.
- **نسخه‌بندی در سطح کامپوننت- ورودی‌های گزارش تغییرات را ثبت می‌کند تا بتوانید تغییرات بین نسخه‌ها را دنبال کنید**.
- **Forking and sharing** make it easy to maintain white-label variants or community editions from the same source definition.
- **فورک‌سازی و اشتراک‌گذاری** نگهداری گونه‌های برچسب سفید- یا نسخه‌های جامعه را از یک تعریف منبع آسان می‌کنند.
- **Update pushes** allow maintainers to send improvements upstream or distribute them across shared repositories.
- **ارسال به‌روزرسانی‌ها** به نگه‌دارندگان امکان می‌دهد بهبودها را به بالادست ارسال کنند یا آن‌ها را در مخازن مشترک توزیع کنند.

Because components encapsulate every dependency, they are ideal for distributed teams, client projects, and open-source releases alike.
از آنجا که کامپوننت‌ها همه وابستگی‌ها را در خود جای می‌دهند، برای تیم‌های توزیع‌شده، پروژه‌های مشتریان، و انتشارهای متن‌باز- به یک اندازه ایدئال هستند.

---

## What to read next
## بعد چه چیزی بخوانیم

Use this page as a hub before diving into the deeper tutorials:
از این صفحه به‌عنوان یک مرکز استفاده کنید پیش از آنکه به آموزش‌های مفصل‌تر بپردازید:

- [Component Structure and MVC Implementation](./Component-Structure-and-MVC-Implementation.md) – map the generated code to Joomla's architecture.
- [ساختار کامپوننت و پیاده‌سازی MVC](./Component-Structure-and-MVC-Implementation.md) – کد تولیدشده را با معماری جوملا' تطبیق می‌دهند.
- [Component Settings Overview](./Component-Settings-Overview.md) – understand global options, version targets, and packaging metadata.
- [مرور تنظیمات کامپوننت](./Component-Settings-Overview.md) – گزینه‌های سراسری، اهداف نسخه، و فراداده بسته‌بندی را درک کنید.
- [Adding Admin Views to a Component](./Adding-Admin-Views-to-a-Component.md) – define the data tables and backend screens that live inside your component.
- [افزودن ویوهای ادمین به یک کامپوننت](./Adding-Admin-Views-to-a-Component.md) – جدول‌های داده و صفحه‌های بک‌اندی را تعریف کنید که داخل کامپوننت شما قرار دارند.
- [Adding Site Views to a Component](./Adding-Site-Views-to-a-Component.md) – surface data to the frontend once the component structure is in place.
- [افزودن ویوهای سایت به یک کامپوننت](./Adding-Site-Views-to-a-Component.md) – پس از آماده‌شدن ساختار کامپوننت داده‌ها را در فرانت‌اند نمایش دهید.
- [JCB Joomla Modules](./Joomla-Modules.md) – plan reusable widgets that sit in module positions while staying versioned with the component.
- [ماژول‌های جوملای JCB](./Joomla-Modules.md) – ویجت‌های قابل‌استفادهٔ مجددی را طراحی کنید که در جایگاه‌های ماژول قرار می‌گیرند و هم‌زمان با کامپوننت نسخه‌بندی می‌شوند.
- [JCB Joomla Plugins](./Joomla-Plugins.md) – document how background automation and event listeners travel with the component during every compile.
- [پلاگین‌های جوملا JCB](./Joomla-Plugins.md) – مستند کنید که خودکارسازی پس‌زمینه و شنونده‌های رویداد چگونه در هر کامپایل همراه کامپوننت منتقل می‌شوند.
- [JCB Packaging Engine](./JCB-Packaging-Engine.md) – learn how JCB builds the installable archive after you configure your component.
- [موتور بسته‌بندی JCB](./JCB-Packaging-Engine.md) – بیاموزید که پس از پیکربندی کامپوننت JCB چگونه آرشیو قابل‌نصب را می‌سازد.

---

## Index of component-related topics
## نمایهٔ موضوعات مرتبط- با کامپوننت

- [Adding Custom Admin Views to a Component](./Adding-Custom-Admin-Views-to-a-Component.md)
- [افزودن ویوهای ادمین سفارشی به یک کامپوننت](./Adding-Custom-Admin-Views-to-a-Component.md)
- [Component Scripts](./Component-Scripts.md)
- [اسکریپت‌های کامپوننت](./Component-Scripts.md)
- [Component Settings](./Component-Settings.md)
- [تنظیمات کامپوننت](./Component-Settings.md)
- [Develop a Joomla Component](./Develop-a-Joomla-Component---Guide-to-use-the-Component-Builder.md)
- [توسعه یک کامپوننت جوملا](./Develop-a-Joomla-Component---Guide-to-use-the-Component-Builder.md)
- [Developing with Joomla Component Builder](./Developing-with-Joomla-Component-Builder.md)
- [توسعه با جوملا کامپوننت بیلدر](./Developing-with-Joomla-Component-Builder.md)
- [Dynamic File and Folder Inclusion Concept](./Dynamic-File-and-Folder-Inclusion-concept.md)
- [مفهوم گنجاندن پویا فایل و پوشه](./Dynamic-File-and-Folder-Inclusion-concept.md)
- [Global Settings of Component Builder](./Global-Settings-of-Component-Builder.md)
- [تنظیمات سراسری کامپوننت بیلدر](./Global-Settings-of-Component-Builder.md)
- [Proposed Collaborative Workflow in JCB](./Proposed-Collaborative-Workflow-in-JCB.md)
- [گردش‌کار مشارکتی پیشنهادی در JCB](./Proposed-Collaborative-Workflow-in-JCB.md)

Bookmark this reference whenever you need to explain what “a component” means inside JCB to teammates or clients.
هر زمان که لازم است برای هم‌تیمی‌ها یا مشتریان توضیح دهید “یک کامپوننت” در JCB چه معنایی دارد این مرجع را نشانک‌گذاری کنید.
