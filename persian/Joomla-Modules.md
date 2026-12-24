# JCB Joomla Modules
# ماژول‌های جوملا JCB

Joomla Component Builder (JCB) can compile fully fledged modules alongside your components. Use this primer to understand how they slot into your build workflow, what features they inherit from Joomla, and how JCB keeps them versioned with the rest of your project.
جوملا کامپوننت بیلدر (JCB) JCB می‌تواند ماژول‌های کامل را در کنار کامپوننت‌های شما کامپایل کند. از این راهنمای مقدماتی استفاده کنید تا درک کنید آن‌ها چگونه در گردش‌کار ساخت شما جای می‌گیرند، چه قابلیت‌هایی را از جوملا به ارث می‌برند، و JCB چگونه آن‌ها را همراه با بقیهٔ پروژه‌تان نسخه‌بندی می‌کند.

---

## What Are Joomla Modules?
## ماژول‌های جوملا چیستند?

**Joomla Modules** built in JCB are standalone display blocks that integrate directly into your component and render content into predefined module positions within Joomla.
**ماژول‌های جوملا** که در JCB ساخته می‌شوند بلوک‌های نمایشی مستقلی هستند که مستقیماً با کامپوننت شما یکپارچه می‌شوند و محتوا را در موقعیت‌های ازپیش‌تعریف‌شده ماژول در جوملا نمایش می‌دهند.

Each module is compiled alongside the component it's linked to. Modules are commonly used for:
هر ماژول در کنار کامپوننتی که به آن' پیوند دارد کامپایل می‌شود. ماژول‌ها معمولاً برای این موارد استفاده می‌شوند:

- Listing items or statistics on the frontend
- فهرست‌کردن آیتم‌ها یا آمار در بخش سایت
- Admin dashboard panels or notices
- پنل‌ها یا اعلان‌های داشبورد ادمین
- Dynamic UI widgets and structured content rendering
- ابزارک‌های رابط کاربری پویا و نمایش محتوای ساختاریافته

Modules in JCB support:
ماژول‌ها در JCB از موارد زیر پشتیبانی می‌کنند:

- Fields (for admin-configurable parameters)
- فیلدها (برای- پارامترهای قابل‌پیکربندی ادمین)
- Custom Code (shared logic or snippets)
- کد سفارشی (Custom Code) منطق یا قطعه‌کدهای مشترک
- Custom Scripting (PHP logic rendered in module output)
- اسکریپت‌نویسی سفارشی (منطق PHP که در خروجی ماژول نمایش داده می‌شود)
- Component-aware compilation
- کامپوننت-آگاه از کامپایل
- Joomla version targeting (3.x / 4.x / 5.x)
- هدف‌گیری نسخه جوملا (3.x / 4.x / 5.x)

They follow the native Joomla module structure and install as part of the component.
آن‌ها از ساختار بومی ماژول جوملا پیروی می‌کنند و به‌عنوان بخشی از کامپوننت نصب می‌شوند.

---

## Why Are Modules Useful in JCB?
## چرا ماژول‌ها در JCB مفید هستند?

Modules offer reusable, positionable functionality across your Joomla site:
ماژول‌ها قابلیت‌های قابل‌استفادهٔ مجدد و، قابل‌جای‌گذاری در سراسر سایت جوملای شما ارائه می‌کنند:

- Provide compact dynamic views tied to component data
- ارائه ویوهای پویا و فشرده که به داده‌های کامپوننت متصل هستند
- Accept field-based parameters to drive module behaviour
- پذیرفتن پارامترهای مبتنی بر فیلد- برای کنترل رفتار ماژول
- Include embedded PHP or Custom Code logic
- گنجاندن منطق PHP یا کد سفارشی Custom Code درون‌ساخت
- Designed to be lightweight and fast-loading
- طراحی‌شده برای سبک‌بودن و بارگذاری سریع-
- Automatically compiled with their linked component
- کامپایل خودکار همراه با کامپوننت پیوندخورده

Treat modules as portable UI widgets. Because they live inside the component definition, they inherit its versioning, update channels, and distribution workflow.
ماژول‌ها را به‌عنوان ویجت‌های رابط کاربری قابل‌انتقال در نظر بگیرید. چون درون تعریف کامپوننت قرار دارند، نسخه‌بندی آن، کانال‌های به‌روزرسانی، و گردش‌کار توزیع آن را به ارث می‌برند.

---

## Versioning and Sharing
## نسخه‌بندی و اشتراک‌گذاری

When you need to update Joomla Modules in any JCB project:
وقتی لازم است ماژول‌های جوملا را در هر پروژه JCB به‌روزرسانی کنید:

1. Select the modules to update.
1. ماژول‌هایی را که باید به‌روزرسانی شوند انتخاب کنید.
2. Click **Reset** to pull the latest version from the source repository, or **Fork** to customise while keeping upstream changes accessible.
2. برای دریافت آخرین نسخه از مخزن منبع روی **بازنشانی** کلیک کنید، یا برای سفارشی‌سازی و درعین‌حال دسترس‌پذیر نگه‌داشتن تغییرات بالادستی روی **انشعاب** کلیک کنید.
3. Recompile your component so the refreshed modules ship in the next installable package.
3. کامپوننت خود را دوباره کامپایل کنید تا ماژول‌های تازه‌شده در بسته قابل‌نصب بعدی گنجانده شوند.

This ensures maintainability while still allowing full customization.
این کار قابلیت نگه‌داری را تضمین می‌کند و درعین‌حال امکان سفارشی‌سازی کامل را فراهم می‌آورد.

> JCB modules are tightly integrated with your components — making it easy to deploy dynamic widgets, status panels, and reusable display logic across your Joomla site.
> ماژول‌های JCB به‌طور کامل با کامپوننت‌های شما یکپارچه هستند — و استقرار ویجت‌های پویا، پنل‌های وضعیت، و منطق نمایش قابل‌استفادهٔ مجدد را در سراسر سایت جوملای شما آسان می‌کنند.

---

## Where Modules Fit in the Workflow
## جایگاه ماژول‌ها در گردش‌کار

- **Plan modules alongside views:** define which component data needs to surface in module positions and what configuration fields administrators require.
- **ماژول‌ها را همراه ویوها برنامه‌ریزی کنید:** مشخص کنید کدام داده‌های کامپوننت باید در موقعیت‌های ماژول نمایش داده شوند و مدیران به چه فیلدهای پیکربندی نیاز دارند.
- **Reuse shared logic:** reference Custom Code blocks or helper methods so modules mirror the behaviour of related site views.
- **منطق مشترک را دوباره استفاده کنید:** به بلوک‌های کد سفارشی Custom Code یا متدهای هلپر ارجاع دهید تا ماژول‌ها رفتار ویوهای مرتبط سایت را بازتاب دهند.
- **Target the correct Joomla version:** align module settings with the component's release targets to avoid compatibility drift.
- **نسخهٔ درست جوملا را هدف قرار دهید:** تنظیمات ماژول را با اهداف انتشار کامپوننت' آن هماهنگ کنید تا از ناسازگاری نسخه‌ها جلوگیری شود.
- **Document placement guidance:** note recommended module positions in your component README or changelog so implementers know where to publish them.
- **راهنمای جای‌گذاری را مستند کنید:** موقعیت‌های پیشنهادی ماژول را در README یا گزارش تغییرات کامپوننت خود یادداشت کنید تا پیاده‌سازان بدانند آن‌ها را کجا منتشر کنند.

---

## Index of Joomla Module Resources
## نمایه منابع ماژول‌های جوملا

Use these entries as you expand your module library:
هنگام گسترش کتابخانه ماژول‌های خود از این موارد استفاده کنید:

- _Coming soon:_ individual module walkthroughs will be listed here as they are transcribed and edited.
- _به‌زودی:_ آموزش‌های گام‌به‌گام هر ماژول پس از رونویسی و ویرایش در اینجا فهرست خواهند شد.
- [Joomla Components in JCB](./Joomla-Components.md) – shows how modules ship together with the rest of the component bundle.
- [کامپوننت‌های جوملا در JCB](./Joomla-Components.md) – نشان می‌دهد که ماژول‌ها چگونه همراه با سایر بخش‌های بسته کامپوننت ارائه می‌شوند.
- [JCB Packaging Engine](./JCB-Packaging-Engine.md) – explains how modules are bundled into the installable package during compilation.
- [موتور بسته‌بندی JCB](./JCB-Packaging-Engine.md) – توضیح می‌دهد که ماژول‌ها هنگام کامپایل چگونه در بسته قابل‌نصب گنجانده می‌شوند.

Check the repository regularly for new module examples you can reset or fork into your projects.
مخزن را مرتب بررسی کنید تا نمونه‌های جدید ماژول را بیابید که می‌توانید در پروژه‌های خود بازنشانی یا منشعب کنید.
