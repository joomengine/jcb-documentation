# JCB Joomla Plugins
# پلاگین‌های جوملا JCB

## What Are Joomla Plugins?
## پلاگین‌های جوملا چیستند?
**Joomla Plugins** created in JCB are event-driven extensions that allow you to inject custom logic at key points in the Joomla application lifecycle. They are perfect for scenarios such as:
**پلاگین‌های جوملا** که در JCB ایجاد می‌شوند افزونه‌های رویداد-محور هستند و به شما امکان می‌دهند منطق سفارشی را در نقاط کلیدی چرخهٔ حیات برنامهٔ جوملا تزریق کنید. این افزونه‌ها برای سناریوهایی مانند موارد زیر مناسب‌اند:

- Command-line (CLI) tasks
- خط فرمان- (CLI) وظایف
- Scheduled cron operations
- عملیات زمان‌بندی‌شده cron
- Authentication filters
- فیلترهای احراز هویت
- Data transformations or validation layers
- تبدیل داده یا لایه‌های اعتبارسنجی
- System-level integrations with external services
- یکپارچه‌سازی‌های سطح-سیستم با سرویس‌های خارجی

Each plugin can bundle PHP classes, helper libraries, language strings, and the plugin XML manifest. JCB also lets you attach custom fields so that the plugin ships with configuration parameters a site maintainer can adjust directly in Joomla.
هر پلاگین می‌تواند کلاس‌های PHP، کتابخانه‌های هلپر، رشته‌های زبان، و مانیفست XML پلاگین را در خود جای دهد. JCB همچنین به شما امکان می‌دهد فیلدهای سفارشی اضافه کنید تا پلاگین همراه با پارامترهای پیکربندی‌ای ارائه شود که نگه‌دارندهٔ سایت بتواند مستقیماً در جوملا تنظیم کند.

---

## How Plugins Fit Into Your Component
## پلاگین‌ها چگونه در کامپوننت شما جای می‌گیرند
When you link a plugin to a component inside JCB, that plugin is compiled whenever the component is built. The packaging engine automatically:
وقتی در JCB یک پلاگین را به یک کامپوننت پیوند می‌دهید، آن پلاگین هر بار که کامپوننت ساخته می‌شود کامپایل می‌شود. موتور بسته‌بندی به‌صورت خودکار:

1. Collects the plugin files, helper classes, and language strings.
1. فایل‌های پلاگین، کلاس‌های هلپر، و رشته‌های زبان را گردآوری می‌کند.
2. Generates any configuration fields you defined for the plugin.
2. هر فیلد پیکربندی‌ای را که برای پلاگین تعریف کرده‌اید ایجاد می‌کند.
3. Ships the compiled plugin alongside your component install package.
3. پلاگین کامپایل‌شده را همراه با بسته نصب کامپوننت شما ارائه می‌کند.

This tight coupling means you can guarantee that background automation, authentication hooks, or API synchronisation logic are distributed with the exact component version that needs them—without touching Joomla core files.
این پیوند تنگاتنگ به این معناست که می‌توانید تضمین کنید خودکارسازی پس‌زمینه، هوک‌های احراز هویت یا منطق همگام‌سازی API، همراه با نسخه دقیق کامپوننتی که به آن‌ها نیاز دارد توزیع می‌شوند—بدون دست‌کاری فایل‌های هسته جوملا.

> **Tip:** Use plugin parameters to expose switches or credentials that should remain editable after deployment while keeping the implementation details inside the compiled code.
> **نکته:** از پارامترهای پلاگین برای نمایش کلیدها یا اطلاعات دسترسی‌ای استفاده کنید که باید پس از استقرار همچنان قابل ویرایش باشند درحالی‌که جزئیات پیاده‌سازی را داخل کد کامپایل‌شده نگه می‌دارید.

---

## Event Triggers and Execution Contexts
## محرک‌های رویداد و زمینه‌های اجرا
Joomla plugins subscribe to specific events (for example, `onUserLogin`, `onContentPrepare`, or CLI callbacks). Within JCB you can:
پلاگین‌های جوملا به رویدادهای مشخصی گوش می‌دهند (برای مثال، `onUserLogin`، `onContentPrepare`، یا فراخوانی‌های برگشتی CLI). در JCB می‌توانید:

- Declare the events your plugin should listen to and implement the corresponding methods.
- رویدادهایی را که پلاگین باید به آن‌ها گوش دهد اعلام کنید و متدهای متناظر را پیاده‌سازی کنید.
- Decide whether the plugin should run in the **site**, **administrator**, or **CLI** application by configuring the plugin group and context.
- تصمیم بگیرید که پلاگین باید در برنامهٔ **سایت**، **مدیریتی**، یا **CLI** اجرا شود برای این کار گروه و زمینهٔ پلاگین را پیکربندی کنید.
- Reuse shared helper classes from the component, ensuring consistent business rules across web and automation entry points.
- کلاس‌های هلپر مشترک را از کامپوننت دوباره استفاده کنید، تا از یکسان‌بودن قواعد کسب‌وکار در ورودی‌های وب و خودکارسازی اطمینان حاصل شود.

Because plugins run independently of Joomla's MVC views, you can place business logic, integrations, or scheduled jobs directly in the event listeners while leaving the component controllers focused on request handling.
ازآنجاکه پلاگین‌ها مستقل از ویوهای MVC جوملا' اجرا می‌شوند، می‌توانید منطق کسب‌وکار، یکپارچه‌سازی‌ها، یا کارهای زمان‌بندی‌شده را مستقیماً در شنونده‌های رویداد قرار دهید و در عین حال کنترلرهای کامپوننت را بر پردازش درخواست متمرکز نگه دارید.

---

## Building, Testing, and Shipping Plugins in JCB
## ساخت، آزمایش، و انتشار پلاگین‌ها در JCB

### During Development
### در طول توسعه
- Start by scaffolding the plugin in JCB, then add your PHP logic and helper includes.
- ابتدا در JCB ساختار اولیه پلاگین را ایجاد کنید، سپس منطق PHP و فایل‌های شامل هلپر را اضافه کنید.
- Use JCB's field manager to define configuration options that appear in Joomla's plugin editor.
- از مدیر فیلد JCB' برای تعریف گزینه‌های پیکربندی‌ای استفاده کنید که در ویرایشگر پلاگین جوملا' نمایش داده می‌شوند.
- Trigger plugin events locally using Joomla's test tools or CLI entry points to confirm the logic behaves as expected.
- رویدادهای پلاگین را با استفاده از ابزارهای آزمایش جوملا' یا نقاط ورودی CLI به‌صورت محلی اجرا کنید تا مطمئن شوید منطق مطابق انتظار عمل می‌کند.

### At Compile Time
### هنگام کامپایل
- Include the plugin in your component export so that every build ships a current copy.
- پلاگین را در خروجی کامپوننت خود بگنجانید تا هر ساخت نسخه به‌روزی از آن را ارائه کند.
- Verify the generated plugin XML manifest lists all files, language strings, and configuration fields.
- بررسی کنید که مانیفست XML پلاگین تولیدشده، همه فایل‌ها، رشته‌های زبان و فیلدهای پیکربندی را فهرست کرده باشد.
- Check that helper classes referenced by both the component and plugin are autoloaded correctly.
- بررسی کنید که کلاس‌های هلپر مورد استفاده کامپوننت و پلاگین به‌درستی بارگذاری خودکار می‌شوند.

### After Installation
### پس از نصب
- Enable the plugin from Joomla's Plugin Manager and adjust any parameters you exposed during development.
- پلاگین را از مدیر پلاگین جوملا' فعال کنید و هر پارامتری را که هنگام توسعه در دسترس گذاشته‌اید تنظیم کنید.
- Monitor Joomla's logs or CLI output to verify that your event listeners run without errors.
- گزارش‌های جوملا' یا خروجی CLI را بررسی کنید تا مطمئن شوید شنونده‌های رویداد شما بدون خطا اجرا می‌شوند.

---

## Versioning and Sharing
## نسخه‌بندی و اشتراک‌گذاری
When you need to update Joomla Plugins in any JCB project:
وقتی لازم است پلاگین‌های جوملا را در هر پروژه JCB به‌روزرسانی کنید:

- Select the plugin(s) you wish to refresh.
- پلاگین(هایی) را که می‌خواهید به‌روزرسانی کنید انتخاب کنید.
- Click **"Reset"** to pull the latest version from this repository.
- برای دریافت آخرین نسخه از این مخزن روی **"Reset"** کلیک کنید.
- Or **Fork** this repository and point your JCB instance to your fork.
- یا این مخزن را **Fork** کنید و نمونه JCB خود را به فورک‌تان متصل کنید.

This ensures your plugins are version-controlled and up-to-date, while still allowing full customization per project.
این کار تضمین می‌کند که پلاگین‌های شما تحت کنترل- نسخه و به-روز- هستند، درحالی‌که همچنان امکان سفارشی‌سازی کامل برای هر پروژه را فراهم می‌کند.

> Plugins are an essential part of a robust Joomla architecture—offering silent, background-driven functionality with full JCB integration.
> پلاگین‌ها بخش ضروری یک معماری قدرتمند جوملا هستند—و قابلیت‌های مبتنی بر پس‌زمینه، ارائه می‌دهند- که با JCB به‌طور کامل یکپارچه شده‌اند.

---

## Documentation Checklist
## چک‌لیست مستندات
To help collaborators understand how plugins complement a component, make sure your project notes include:
برای کمک به همکاران در درک چگونگی تکمیل کامپوننت به‌وسیله پلاگین‌ها، مطمئن شوید یادداشت‌های پروژه شما شامل موارد زیر هستند:

- A summary of each plugin, its event triggers, and the problem it solves.
- خلاصه‌ای از هر پلاگین،، رویدادهای فعال‌کنندهٔ آن و مشکلی که حل می‌کند.
- Any configuration parameters, default values, or required credentials.
- هرگونه پارامتر پیکربندی، مقادیر پیش‌فرض، یا اعتبارنامه‌های الزامی.
- Dependencies on helper classes or external services.
- وابستگی‌ها به کلاس‌های هلپر یا سرویس‌های خارجی.
- Testing steps (CLI commands, cron frequency, or user flows) that exercise the plugin.
- مراحل آزمایش (فرمان‌های CLI، تناوب cron، یا جریان‌های کاربری) که افزونه را آزمایش می‌کنند.

Keeping these points close to the component's main documentation ensures new developers can immediately see how automation and event-driven logic accompany the visible features of your build.
نزدیک نگه‌داشتن این نکات به مستندات اصلی کامپوننت' تضمین می‌کند توسعه‌دهندگان جدید فوراً ببینند اتوماسیون و منطق مبتنی بر رویداد- چگونه همراه قابلیت‌های قابل‌مشاهدهٔ ساخت شما هستند.
