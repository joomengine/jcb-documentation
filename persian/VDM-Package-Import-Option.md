# Repository Index & Demo Packages
# فهرست مخزن& بسته‌های نمایشی

JCB no longer downloads ZIP archives from the “VDM Packages” tab. Instead, you can initialise a
repository index that lists official demo components and helper libraries. This page explains how to
bring the catalogue into your installation, explore the included documentation, and import the
blueprints you need.
JCB دیگر آرشیوهای ZIP را از زبانهٔ “VDM Packages” دانلود نمی‌کند. در عوض، می‌توانید یک
نمایهٔ مخزن را راه‌اندازی کنید که کامپوننت‌های نمایشی رسمی و کتابخانه‌های هلپر را فهرست می‌کند. این صفحه توضیح می‌دهد چگونه
 کاتالوگ را به نصب خود بیاورید، مستندات گنجانده‌شده را بررسی کنید، و
 بلوپرینت‌های موردنیاز خود را وارد کنید.

---

## 1. Load the Repository Index
## ۱. بارگذاری فهرست مخزن

1. Go to **Components → Component Builder → Repositories**.
1. به **کامپوننت‌ها → Component Builder → مخزن‌ها**. بروید
2. Click **New** and create an entry for the index:
2. روی **جدید** کلیک کنید و یک ورودی برای فهرست ایجاد کنید:
   * **Organization:** `joomengine`
   * **سازمان:** `joomengine`
   * **Repository:** `repoindex`
   * **مخزن:** `repoindex`
   * **Read Branch:** `master`
   * **شاخهٔ خواندن:** `master`
   * **Type:** `GitHub`
   * **نوع:** `GitHub`
   * **Target Content:** `repositories`
   * **محتوای هدف:** `repositories`
   * **Access:** `global`
   * **دسترسی:** `global`
3. Save the record and return to the list view.
3. رکورد را ذخیره کنید و به ویوی لیست بازگردید.
4. Press **Init**, select the repo index entry, and choose **Initialize Selected Repositories**.
4. فشار دهید **Init**، ورودی فهرست مخزن را انتخاب کنید، و گزینهٔ **Initialize Selected Repositories**. را انتخاب کنید

JCB clones the index, creates local records for every listed repository, and displays their README
files directly in the interface. You now have instant access to the demo catalogue.
JCB فهرست را کلون می‌کند، برای هر مخزن فهرست‌شده رکوردهای محلی ایجاد می‌کند، و فایل‌های README آن‌ها را مستقیماً در رابط کاربری نمایش می‌دهد
. اکنون دسترسی فوری به کاتالوگ نمایشی دارید.

---

## 2. Explore the Included Demo Components
## ۲. بررسی کامپوننت‌های نمایشی گنجانده‌شده

After initialisation you will see repositories for:
پس از مقداردهی اولیه مخازنی را برای: خواهید دید

* **Joomla 4 Demo Component**
* **کامپوننت نمایشی جوملا 4**
* **Joomla 5 Demo Component**
* **کامپوننت نمایشی جوملا 5**
* **Hello World for Joomla 5**
* **سلام دنیا برای جوملا 5**
* **Recipe Manager for Joomla 5**
* **مدیریت دستورهای پخت برای جوملا 5**
* **E-Health Portal for Joomla 5**
* **E-پرتال سلامت برای جوملا 5**

Each entry includes documentation that highlights the patterns used in the component, such as
multi-view relationships, custom field types, or advanced routing examples.
هر ورودی شامل مستنداتی است که الگوهای به‌کاررفته در کامپوننت را برجسته می‌کند، مانند
روابط چندنمایی- انواع فیلد سفارشی، یا نمونه‌های مسیریابی پیشرفته،.

---

## 3. Import a Demo Using Init
## ۳. وارد کردن یک نمونهٔ نمایشی با استفاده از Init

1. Open the entity type that matches the repository (e.g. **Components** for the demo component).
1. نوع موجودیتی را باز کنید که با مخزن مطابقت دارد (برای نمونه.. **کامپوننت‌ها** برای کامپوننت نمایشی).
2. Select **Init** in the toolbar.
2. **Init** را در نوار ابزار انتخاب کنید.
3. Pick the repository entry you want to import and confirm.
3. ورودی مخزنی را که می‌خواهید وارد کنید انتخاب و تأیید کنید.
4. Review the README to understand prerequisites or optional dependencies.
4. برای آگاهی از پیش‌نیازها یا وابستگی‌های اختیاری README را بررسی کنید.

JCB imports the blueprint, resolves any linked field types, snippets, or superpowers, and makes the
component available in your installation. Compile it as usual to generate a Joomla extension ZIP for
local testing.
JCB بلوپرینت را وارد می‌کند،، هر نوع فیلد پیوندشده را برطرف می‌کند،، قطعه‌کدها یا ابرقدرت‌ها را resolve می‌کند و کامپوننت را
در نصب شما در دسترس قرار می‌دهد. آن را طبق روال معمول کامپایل کنید تا یک ZIP افزونه جوملا برای
آزمایش محلی تولید شود.

---

## 4. Reset to Pull Updates
## ۴. بازنشانی برای دریافت به‌روزرسانی‌ها

When the upstream repository receives improvements:
هنگامی که مخزن بالادستی بهبودهایی دریافت می‌کند:

1. Ensure only the repositories you trust are **published** for the relevant target content.
1. مطمئن شوید فقط مخازنی که به آن‌ها اعتماد دارید برای محتوای هدف مربوطه **منتشر شده‌اند**.
2. Open the entity and press **Reset**.
2. موجودیت را باز کنید و **بازنشانی** را بزنید.
3. JCB pulls the latest commit and updates the blueprint, keeping your local copy in sync.
3. JCB آخرین commit را دریافت می‌کند و بلوپرینت را به‌روزرسانی می‌کند، و نسخه محلی شما را همگام نگه می‌دارد.

If multiple repositories provide the same entity, drag them into the desired order or temporarily
unpublish alternatives before resetting.
اگر چندین مخزن یک موجودیت یکسان ارائه می‌کنند، آن‌ها را به ترتیب دلخواه مرتب کنید یا پیش از بازنشانی گزینه‌های جایگزین را موقتاً
منتشرنشده کنید.

---

## 5. Use the README as Documentation
## ۵. از README به‌عنوان مستندات استفاده کنید

The packaging engine doubles as a documentation viewer. Each repository README may include:
موتور بسته‌بندی به‌عنوان نمایشگر مستندات نیز عمل می‌کند. README هر مخزن ممکن است شامل موارد زیر باشد:

* Overview of the component or library
* مروری بر کامپوننت یا کتابخانه
* Setup and configuration notes
* یادداشت‌های راه‌اندازی و پیکربندی
* Links to tutorials, issues, or sample data
* پیوندهایی به آموزش‌ها،، issues یا داده‌های نمونه
* Contribution guidelines
* دستورالعمل‌های مشارکت

Read the documentation before importing so you understand how the blueprint fits into your project.
پیش از واردکردن مستندات را بخوانید تا متوجه شوید بلوپرینت چگونه با پروژه شما تناسب دارد.

---

## 6. Next Steps
## ۶. گام‌های بعدی

* Import additional repositories from the catalogue (field types, snippets, powers) as needed.
* در صورت نیاز مخازن بیشتری را از فهرست (نوع‌های فیلد، قطعه‌کدها، سوپرپاورها) وارد کنید.
* Fork the repositories to customise demos or propose improvements.
* مخازن را فورک کنید تا دموها را سفارشی‌سازی کنید یا بهبودهایی پیشنهاد دهید.
* Contribute new blueprints by following the
  [package publishing workflow](./Add-your-own-JCB-packages-to-the-JCB-Communty-Directory.md).
* با دنبال‌کردن
  [گردش‌کار انتشار بسته](./Add-your-own-JCB-packages-to-the-JCB-Communty-Directory.md) بلوپرینت‌های جدید ارائه دهید.

The repository index keeps your JCB installation stocked with maintained demo projects that reflect
the latest best practices.
نمایه مخزن نصب JCB شما را با پروژه‌های دموی نگه‌داری‌شده‌ای پر می‌کند که
بهترین رویه‌های روز را بازتاب می‌دهند.
