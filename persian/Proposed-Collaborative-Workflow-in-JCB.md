# Proposed Collaborative Workflow in Joomla Component Builder (JCB)
# گردش‌کار مشارکتی پیشنهادی در جوملا کامپوننت بیلدر (JCB)

JCB’s packaging engine turns every blueprint into a Git repository. That means teams can collaborate
on components, field types, snippets, and powers with the same Git-based discipline used for source
code. This guide outlines a practical workflow that combines JCB’s UI with Git branches, pull
requests, and repository documentation.
موتور بسته‌بندی JCB’ هر طرح اولیه را به یک مخزن Git تبدیل می‌کند. این یعنی تیم‌ها می‌توانند با همان رویکرد منضبط مبتنی بر Git
برای کد، روی کامپوننت‌ها، نوع‌های فیلد، قطعه‌کدها و قدرت‌ها همکاری کنند- که برای کد
 منبع به کار می‌رود. این راهنما یک گردش‌کار عملی را شرح می‌دهد که رابط کاربری JCB’ را با شاخه‌های Git، درخواست‌های pull
 و مستندات مخزن ترکیب می‌کند،.

---

## 1. Understand JCB’s Built-in Safeguards
## ۱. درک محافظت‌های داخلی’ JCB-

JCB keeps collaborative work predictable even before Git enters the picture:
JCB حتی پیش از ورود Git به ماجرا همکاری را قابل‌پیش‌بینی نگه می‌دارد:

* **Check-in/check-out** – when a user edits a component, JCB locks it until they save and close the
  form. This prevents conflicting edits on the same Joomla site.
* **بررسی-هنگام/ویرایش-** – وقتی کاربری یک کامپوننت را ویرایش می‌کند، JCB آن را قفل می‌کند تا زمانی که فرم را ذخیره کند و ببندد
  فرم. این کار از ویرایش‌های متعارض در یک سایت جوملا جلوگیری می‌کند.
* **Permissions** – Joomla’s ACL controls who can view, edit, or manage specific entity types inside
  JCB. Configure permissions under *Components → Component Builder → Options → Permissions* to match
  your team roles.
* **مجوزها** – ACL جوملا’ها مشخص می‌کند چه کسی می‌تواند انواع موجودیت خاص را در ، مشاهده، ویرایش یا مدیریت کند
  JCB. مجوزها را در *کامپوننت‌ها → کامپوننت بیلدر → گزینه‌ها → مجوزها* طوری پیکربندی کنید که با
  نقش‌های تیم شما. مطابقت داشته باشد

These guardrails are still important when each developer runs a local Joomla instance – they ensure
consistency if multiple people connect to the same site for quick fixes or demos.
این موانع حفاظتی زمانی هم اهمیت دارند که هر توسعه‌دهنده یک نمونهٔ محلی جوملا اجرا می‌کند – آن‌ها
 در صورت اتصال چند نفر به یک سایت برای اصلاحات سریع یا نمایش سازگاری را تضمین می‌کنند.

---

## 2. Prefer Local Development, Sync Through Git
## ۲. توسعه محلی را ترجیح دهید، از طریق Git همگام‌سازی کنید

Most teams run JCB on local containers, VMs, or dedicated development servers. Local work keeps your
Joomla environment fast, disposable, and isolated. To collaborate, developers exchange the JCB
blueprints through the packaging engine instead of sharing database dumps or ZIP exports.
بیشتر تیم‌ها JCB را روی کانتینرهای محلی، ماشین‌های مجازی، یا سرورهای توسعه اختصاصی اجرا می‌کنند. کار محلی محیط
جوملای شما را سریع، دورریختنی، و ایزوله نگه می‌دارد. برای همکاری، توسعه‌دهندگان نقشه‌های JCB را
از طریق موتور بسته‌بندی مبادله می‌کنند به‌جای آن‌که نسخه‌های تخلیه دیتابیس یا خروجی‌های ZIP را به اشتراک بگذارند.

> 🧠 **Tip:** Automate local setup (e.g. Docker + OctoJoom) so every developer can recreate the same
> environment before importing repositories.
> 🧠 **نکته:** راه‌اندازی محلی را خودکار کنید (e.g. Docker + OctoJoom) تا هر توسعه‌دهنده بتواند پیش از درون‌ریزی مخزن‌ها همان
> محیط را دوباره ایجاد کند.

---

## 3. Bootstrap Repositories with the Catalogue
## ۳. مخازن را با کاتالوگ راه‌اندازی کنید

1. Register the `joomengine/repoindex` repository in JCB (see the
   [JCB Packaging Engine guide](./JCB-Packaging-Engine.md)).
1. مخزن `joomengine/repoindex` را در JCB ثبت کنید (به راهنمای موتور بسته‌بندی JCB
   [مراجعه کنید](./JCB-Packaging-Engine.md)).
2. Use **Init** in the Repositories list to clone the catalogue and create entries for official demo
   packages, field type libraries, and helper repositories.
2. برای کلون کردن کاتالوگ و ایجاد ورودی‌هایی برای پکیج‌های نمایشی رسمی کتابخانه‌های نوع فیلد و مخازن هلپر از **Init** در فهرست مخازن استفاده کنید
   پکیج‌ها، کتابخانه‌های نوع فیلد، و مخازن هلپر.
3. For each entity you plan to collaborate on, open it and press **Init** to link the relevant
   repositories.
3. برای هر موجودیتی که قصد همکاری روی آن را دارید، آن را باز کنید و **Init** را بزنید تا مخازن مرتبط
    پیوند داده شوند.

Every repository entry includes documentation that explains how the blueprint works, expected
dependencies, and contribution notes.
هر ورودی مخزن شامل مستنداتی است که نحوهٔ کار بلوپرینت را توضیح می‌دهد، موردانتظار
وابستگی‌ها، و یادداشت‌های مشارکت.

---

## 4. Learn the Init → Reset → Push Cycle
## ۴. چرخهٔ Init → Reset → Push را یاد بگیرید

Once a repository is linked to an entity:
پس از پیوند دادن یک مخزن به یک موجودیت:

* **Init** – imports the blueprint for the first time. Run this when onboarding a new developer or
  when you need to add a blueprint from the catalogue.
* **Init** – طرح اولیه را برای نخستین بار درون‌ریزی می‌کند. هنگام پذیرش یک توسعه‌دهندهٔ جدید یا
   هنگامی که باید طرح اولیه‌ای از کاتالوگ اضافه کنید آن را اجرا کنید.
* **Reset** – pulls the latest commit from the published repositories. Use it after a teammate merges
  a pull request so your local copy matches the canonical repository.
* **Reset** – آخرین کامیت را از مخازن منتشرشده دریافت می‌کند. پس از آن‌که هم‌تیمی‌تان درخواست ادغام
   را ادغام کرد از آن استفاده کنید تا نسخهٔ محلی شما با مخزن مرجع مطابقت داشته باشد.
* **Push** – publishes your local changes back to Git. Make sure the repository entry has a write
  branch and valid credentials. Push affects every published repository for that target content, so
  unpublish any destinations you do not want to update.
* **ارسال** – تغییرات محلی شما را دوباره در Git منتشر می‌کند. مطمئن شوید که ورودی مخزن دارای شاخه‌ای با دسترسی نوشتن
  و اعتبارنامه‌های معتبر است. ارسال بر همه مخزن‌های منتشرشده برای آن محتوای هدف تأثیر می‌گذارد، بنابراین
  هر مقصدی را که نمی‌خواهید به‌روزرسانی شود از انتشار خارج کنید.

Developers can now collaborate in parallel: each person works locally, pushes to their fork, and opens
pull requests for review.
اکنون توسعه‌دهندگان می‌توانند به‌صورت موازی همکاری کنند: هر فرد به‌صورت محلی کار می‌کند، تغییرات را به فورک خود می‌فرستد و برای بازبینی،
درخواست‌های ادغام را باز می‌کند.

---

## 5. Recommended Git Workflow
## ۵. گردش‌کار پیشنهادی Git

1. **Fork** the upstream repository (e.g. `joomengine/packages`).
1. **مخزن بالادستی را فورک کنید** (e.g. `joomengine/packages`).
2. **Clone** your fork locally and register it in JCB with both read and write branches.
2. فورک خود را به‌صورت محلی **Clone** کنید و آن را با هر دو شاخهٔ خواندن و نوشتن در JCB ثبت کنید.
3. **Init** the relevant entities so they point to your fork.
3. موجودیت‌های مرتبط را **Init** کنید تا به فورک شما اشاره کنند.
4. Make changes inside JCB, run **Push**, and commit the resulting files.
4. تغییرات را درون JCB انجام دهید، اجرا کنید **Push**، و فایل‌های حاصل را کامیت کنید.
5. Open a **pull request** against the upstream repository describing the update and linking to any
   related issues or discussions.
5. درخواست **pull request** را در برابر مخزن بالادستی باز کنید و به‌روزرسانی را شرح دهید و به هر
    مسئله یا بحث مرتبط پیوند دهید.
6. Once merged, other developers **Reset** their local copies to receive the changes.
6. پس از ادغام، توسعه‌دهندگان دیگر نسخه‌های محلی خود را **Reset** می‌کنند تا تغییرات را دریافت کنند.

Because repositories are plain Git, you can branch, tag releases, run CI, and review diffs before
accepting changes.
ازآنجاکه مخزن‌ها Git ساده هستند، می‌توانید شاخه ایجاد کنید، انتشارها را برچسب‌گذاری کنید، CI را اجرا کنید، و پیش از
پذیرفتن تغییرات تفاوت‌ها را بازبینی کنید.

---

## 6. Example: Sharing a Component Blueprint
## ۶. مثال: اشتراک‌گذاری یک طرح اولیهٔ کامپوننت

Imagine a team maintaining a complex CRM component:
تیمی را تصور کنید که یک کامپوننت پیچیدهٔ CRM را نگه‌داری می‌کند:

1. The tech lead forks `joomengine/packages`, creates `acme-crm`, and documents dependencies on custom
   field types.
1. رهبر فنی فورک می‌کند `joomengine/packages`، ایجاد می‌کند `acme-crm`، و وابستگی‌ها به نوع‌های فیلد سفارشی را مستند می‌کند
   فیلدها.
2. Each developer registers the fork in their JCB installation, presses **Init**, and imports the
   component.
2. هر توسعه‌دهنده فورک را در نصب JCB خود ثبت می‌کند، فشار می‌دهد **Init**، و کامپوننت را وارد می‌کند
   .
3. Developers work on separate features in JCB. When ready, they **Push** to their fork, commit, and
   open a pull request.
3. توسعه‌دهندگان در JCB روی قابلیت‌های جداگانه کار می‌کنند. وقتی آماده شد، آن‌ها **Push** را به فورک خود انجام می‌دهند، کامیت می‌کنند، و
   یک درخواست ادغام باز می‌کنند.
4. The reviewer tests the change by pulling the branch locally, running **Reset**, and compiling the
   component.
4. بازبین با دریافت محلی شاخه، اجرای **Reset** و کامپایل کامپوننت، تغییر را آزمایش می‌کند
   .
5. After the pull request is merged, everyone runs **Reset** to synchronise their local blueprints and
   continues development.
5. پس از ادغام درخواست ادغام، همه برای همگام‌سازی طرح‌های محلی خود **Reset** را اجرا می‌کنند و
   به توسعه ادامه می‌دهند.

This mirrors conventional Git workflows while letting JCB handle dependency resolution and ID
remapping behind the scenes.
این کار گردش‌کارهای متداول Git را بازتاب می‌دهد و در عین حال به JCB اجازه می‌دهد حل وابستگی‌ها و
نگاشت مجدد شناسه‌ها را در پشت‌صحنه انجام دهد.

---

## 7. Optional: Remote Synchronisation
## ۷. اختیاری: همگام‌سازی از راه دور

The **Servers** feature (SFTP integrations) can mirror repositories between remote JCB installations.
Use it when you need a central staging server to consolidate work from multiple teams. Even with SFTP
sync, keep the Git repositories as the source of truth – it provides history, review tools, and safer
rollbacks.
قابلیت **Servers** (ادغام‌های SFTP) می‌تواند مخازن را بین نصب‌های راه‌دور JCB آینه‌سازی کند.
وقتی به یک سرور مرحله‌بندی مرکزی برای یکپارچه‌سازی کار چندین تیم نیاز دارید از آن استفاده کنید. حتی با همگام‌سازی SFTP
، مخازن Git را به‌عنوان مرجع اصلی نگه دارید – این مخازن تاریخچه، ابزارهای بازبینی، و بازگردانی‌های امن‌تری
. ارائه می‌کنند

---

## 8. Keep Security in Mind
## ۸. امنیت را در نظر داشته باشید

* Store GitHub tokens securely using JCB’s encrypted options.
* توکن‌های GitHub را با استفاده از گزینه‌های رمزگذاری‌شده JCB’ به‌شکل امن ذخیره کنید.
* Limit repository write access to trusted users.
* دسترسی نوشتن به مخزن را به کاربران مورد اعتماد محدود کنید.
* Review pull requests carefully, especially when they add superpowers or snippets that execute PHP.
* درخواست‌های ادغام را با دقت بازبینی کنید، به‌ویژه هنگامی که ابرقدرت‌ها یا قطعه‌کدهایی اضافه می‌کنند که PHP را اجرا می‌کنند.
* Document deployment procedures in the repository README so new contributors follow the same steps.
* رویه‌های استقرار را در README مخزن مستند کنید تا مشارکت‌کنندگان جدید همان مراحل را دنبال کنند.

---

## 9. Additional Resources
## ۹. منابع بیشتر

* [JCB Packaging Engine](./JCB-Packaging-Engine.md)
* [موتور بسته‌بندی JCB](./JCB-Packaging-Engine.md)
* [Publish Your JCB Packages](./Add-your-own-JCB-packages-to-the-JCB-Communty-Directory.md)
* [انتشار بسته‌های JCB](./Add-your-own-JCB-packages-to-the-JCB-Communty-Directory.md)
* [Import JCB Packages](./How-to-install-jcb-packages.md)
* [وارد کردن بسته‌های JCB](./How-to-install-jcb-packages.md)
* [Automated Backup System](./Automated-backup-system-in-JCB.md)
* [سامانه پشتیبان‌گیری خودکار](./Automated-backup-system-in-JCB.md)

Adopting the packaging engine keeps your JCB projects transparent, reviewable, and easy to share
across multiple Joomla instances.
استفاده از موتور بسته‌بندی، پروژه‌های JCB شما را شفاف، قابل بازبینی و قابل اشتراک‌گذاری آسان در
چندین نمونه جوملا نگه می‌دارد.
