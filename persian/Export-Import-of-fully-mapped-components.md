# Export & Import Fully Mapped Components via the Packaging Engine
# خروجی‌گرفتن & واردکردن کامپوننت‌های کاملاً نگاشت‌شده از طریق موتور بسته‌بندی

The Git-based packaging engine introduced with Joomla 4 transforms how JCB shares complete component
blueprints. Instead of downloading encrypted ZIP archives, you push your components to a repository
and let other installations pull them through **Init** and **Reset**. This page explains how the
engine serialises every related entity, how to publish those exports, and how to import them on a
fresh site.
موتور بسته‌بندی مبتنی- بر Git که همراه با جوملا 4 معرفی شد شیوه اشتراک‌گذاری طرح‌واره‌های
 کامل کامپوننت در JCB را دگرگون می‌کند. به‌جای دانلود آرشیوهای ZIP رمزگذاری‌شده، کامپوننت‌های خود را به یک مخزن پوش می‌کنید
 و اجازه می‌دهید نصب‌های دیگر آن‌ها را از طریق **Init** و **Reset**. دریافت کنند این صفحه توضیح می‌دهد که موتور چگونه
 هر موجودیت مرتبط را سریال‌سازی می‌کند،، چگونه آن خروجی‌ها را منتشر کنید و چگونه آن‌ها را در یک
 سایت تازه وارد کنید.

---

## 1. What the Packaging Engine Captures
## ۱. آنچه موتور بسته‌بندی ثبت می‌کند

When you push a component, JCB collects everything required to recreate it elsewhere:
هنگام پوش‌کردن یک کامپوننت، JCB همه موارد موردنیاز برای بازسازی آن در جای دیگر را گردآوری می‌کند:

* Components and settings
* کامپوننت‌ها و تنظیمات
* Admin views, site views, and custom admin views
* ویوهای ادمین، ویوهای سایت، و ویوهای ادمین سفارشی
* Fields, field types, validation rules, and dynamic get relationships
* فیلدها، نوع‌های فیلد، قوانین اعتبارسنجی، و رابطه‌های Dynamic Get
* Layouts, templates, snippets, and language strings
* لایه‌ها، قالب‌ها، قطعه‌کدها، و رشته‌های زبان
* Superpowers, Joomla powers, and any dependency referenced by the component
* ابرقدرت‌ها، قابلیت‌های جوملا، و هر وابستگی‌ای که کامپوننت به آن ارجاع می‌دهد

The result is a **fully mapped blueprint** that mirrors the structure stored in your Joomla database.
نتیجه یک **طرح کلی کاملاً نگاشت‌شده** است که ساختار ذخیره‌شده در دیتابیس جوملای شما را بازتاب می‌دهد.

---

## 2. Prepare a Repository
## ۲. آماده‌سازی یک مخزن

1. Register a repository under **Components → Component Builder → Repositories**.
1. یک مخزن را در **کامپوننت‌ها → کامپوننت بیلدر → مخازن** ثبت کنید.
2. Set **Target Content** to `packages` for full components and define read/write branches.
2. **محتوای هدف** را برای کامپوننت‌های کامل روی `packages` تنظیم کنید و شاخه‌های خواندن/نوشتن را تعریف کنید.
3. Provide authentication (GitHub token or other credentials) if the repository requires it.
3. اگر مخزن به احراز هویت نیاز دارد اطلاعات آن را وارد کنید (توکن GitHub یا سایر اطلاعات ورود).
4. Press **Init** so JCB links the repository and displays its README.
4. **Init** را بزنید تا JCB مخزن را پیوند دهد و README آن را نمایش دهد.

For team projects, fork the official catalogue repository first, then add your fork to JCB with a
write branch.
برای پروژه‌های تیمی، ابتدا از مخزن رسمی کاتالوگ فورک بگیرید، سپس فورک خود را با یک شاخه
نوشتنی به JCB اضافه کنید.

---

## 3. Export by Pushing the Component
## ۳. خروجی گرفتن با پوش‌کردن کامپوننت

1. Open the component in JCB.
1. کامپوننت را در JCB باز کنید.
2. Confirm it is linked to the repository via the sidebar.
2. از طریق نوار کناری تأیید کنید که به مخزن پیوند داده شده است.
3. Click **Push**.
3. روی **Push** کلیک کنید.
4. JCB serialises the component and every related entity to the repository branch.
4. JCB کامپوننت و همه موجودیت‌های مرتبط را به شاخه مخزن سریال‌سازی می‌کند.
5. Use your Git client to review the changes, commit with a descriptive message, and push to the
   remote origin.
5. از کلاینت Git خود برای بازبینی تغییرات استفاده کنید، با پیامی گویا کامیت کنید، و به مبدأ راه‌دور
   پوش کنید.

Because the export is stored in Git, you gain full history, diffing, and pull request review.
ازآنجاکه خروجی در Git ذخیره می‌شود، از تاریخچهٔ کامل، مقایسه، و بازبینی درخواست‌های ادغام. بهره‌مند می‌شوید

---

## 4. Import on Another Installation
## ۴. واردکردن در یک نصب دیگر

1. On the target site, register the same repository and press **Init**.
1. در سایت مقصد، همان مخزن را ثبت کنید و **Init** را بزنید.
2. Navigate to **Components**, click **Init**, and select the component from the repository list.
2. به **کامپوننت‌ها**، بروید روی **Init**، کلیک کنید و کامپوننت را از فهرست مخزن انتخاب کنید.
3. JCB creates the component locally, resolves dependencies, and updates IDs automatically.
3. JCB کامپوننت را به‌صورت محلی ایجاد می‌کند، وابستگی‌ها را حل می‌کند، و شناسه‌ها را به‌طور خودکار به‌روزرسانی می‌کند.
4. If the component already exists, use **Reset** to pull the latest changes instead of importing a
   duplicate.
4. اگر کامپوننت از قبل وجود دارد، از **Reset** استفاده کنید تا به‌جای واردکردن یک
   نسخهٔ تکراری. آخرین تغییرات را دریافت کنید

You can repeat the process for related repositories (field types, snippets, superpowers) to ensure
all dependencies are available before compiling the component.
می‌توانید این فرایند را برای مخزن‌های مرتبط (نوع‌های فیلد، قطعه‌کدها، قابلیت‌های ویژه) تکرار کنید تا مطمئن شوید
همهٔ وابستگی‌ها پیش از کامپایل کامپوننت در دسترس هستند.

---

## 5. Manage Versions and Branches
## ۵. مدیریت نسخه‌ها و شاخه‌ها

* Use Git branches to stage experimental work before merging to the main packaging branch.
* از شاخه‌های Git برای آماده‌سازی کارهای آزمایشی پیش از ادغام با شاخه اصلی بسته‌بندی استفاده کنید.
* Tag releases so other installations can target a specific version when importing.
* نسخه‌های انتشار را برچسب‌گذاری کنید تا نصب‌های دیگر هنگام واردکردن بتوانند نسخه‌ای مشخص را هدف قرار دهند.
* Document upgrade steps in the repository README – JCB renders it alongside the Init/Reset buttons.
* مراحل ارتقا را در README مخزن مستند کنید – JCB آن را در کنار دکمه‌های Init/Reset نمایش می‌دهد.

---

## 6. Troubleshooting
## ۶. عیب‌یابی

| Issue | Resolution |
| --- | --- |
| Component does not appear in the Init list | Ensure the repository entry is **published**, the correct target content (`packages`) is selected, and the read branch contains the exported blueprint. |
| Dependencies missing after import | Publish repositories for field types, snippets, or superpowers referenced by the component, then run **Reset** again. |
| Push fails | Verify the repository has a write branch, credentials are configured, and you have write permissions. |
| Unexpected overwrites | Reorder or temporarily unpublish repositories that should not update the component before running **Reset**. |
| مسئله | راه‌حل |
| --- | --- |
| کامپوننت در فهرست Init ظاهر نمی‌شود | مطمئن شوید ورودی مخزن **منتشر شده**، محتوای هدف درست (`packages`) انتخاب شده است، و شاخهٔ خواندن حاوی طرح اولیهٔ خروجی‌گرفته‌شده باشد. |
| وابستگی‌ها پس از درون‌ریزی وجود ندارند | مخازن مربوط به انواع فیلد، قطعه‌کدها، یا ابرقدرت‌های موردارجاع کامپوننت را منتشر کنید، سپس دوباره **بازنشانی** را اجرا کنید. |
| ارسال ناموفق است | بررسی کنید مخزن شاخهٔ نوشتن داشته باشد، اعتبارنامه‌ها پیکربندی شده باشند، و مجوز نوشتن داشته باشید. |
| بازنویسی‌های غیرمنتظره | پیش از اجرای **بازنشانی**. ترتیب مخازنی را که نباید کامپوننت را به‌روزرسانی کنند تغییر دهید یا موقتاً انتشارشان را لغو کنید |

---

## 7. Compile & Deploy
## ۷. کامپایل & استقرار

After importing, compile the component to generate the Joomla installable ZIP. The packaging engine
keeps your blueprint synchronised while the compiler produces the runtime artefact for your Joomla
site.
پس از واردکردن، کامپوننت را کامپایل کنید تا ZIP قابل‌نصب جوملا تولید شود. موتور بسته‌بندی طرح شما را همگام نگه می‌دارد
 درحالی‌که کامپایلر آرتیفکت زمان اجرا را برای سایت جوملای شما تولید می‌کند
.

Version-controlled exports make it straightforward to maintain backups, collaborate across multiple
installations, and audit every change introduced to a component.
خروجی‌های کنترل‌شدهٔ نسخه- نگهداری نسخه‌های پشتیبان را ساده می‌کنند، همکاری میان چندین
نصب، و بررسی هر تغییری را که در یک کامپوننت ایجاد می‌شود ممکن می‌سازند.
