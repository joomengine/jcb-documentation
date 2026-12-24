# Installation Of Joomla Component Builder
# نصب جوملا کامپوننت بیلدر

(*Click on the timestamp links to open the YouTube video at the correct moment.*)
(*برای باز کردن ویدیوی یوتیوب در زمان مناسب روی پیوندهای زمان‌نما کلیک کنید.*)

## Introduction - How To Build a Component
## معرفی - چگونه یک کامپوننت بسازیم

[00:00:00](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

In this tutorial, we begin at the **Joomla Component Builder (JCB) Dashboard** inside the Joomla backend. The goal is to demonstrate the powerful capabilities of JCB, followed by a step-by-step explanation of how to build your own Joomla component from scratch.
در این آموزش، کار را از **داشبورد جوملا کامپوننت بیلدر (JCB)** در بخش مدیریت جوملا. آغاز می‌کنیم هدف، نمایش قابلیت‌های قدرتمند JCB و سپس توضیح گام-به-گام چگونگی ساخت کامپوننت جوملای خودتان از ابتداست.

Joomla Component Builder allows developers to create, manage, and compile complex Joomla components entirely from within the Joomla interface. It provides an environment where multiple components can coexist, share views, and use the same infrastructure.
جوملا کامپوننت بیلدر به توسعه‌دهندگان امکان می‌دهد کامپوننت‌های پیچیدهٔ جوملا را کاملاً از طریق رابط جوملا ایجاد، مدیریت، و کامپایل کنند. این ابزار محیطی فراهم می‌کند که در آن چندین کامپوننت می‌توانند در کنار هم وجود داشته باشند، ویوها را به اشتراک بگذارند، و از زیرساخت یکسانی استفاده کنند.

The instructor introduces several components already built with JCB, including multiple versions of the Component Builder itself - all maintained within a single instance of JCB.
مدرس چندین کامپوننت ساخته‌شده با JCB را معرفی می‌کند، از جمله نسخه‌های متعدد خود کامپوننت بیلدر - که همگی در یک نمونهٔ واحد از JCB نگهداری می‌شوند.
[00:01:10](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m10s)

> **Tip:** You can easily create different versions of your component for clients by **duplicating** a component in JCB and making specific adjustments to the copy. This allows rapid version management and streamlined development.
> **نکته:** می‌توانید به‌راحتی با **تکثیر** یک کامپوننت در JCB و اعمال تغییرات مشخص روی نسخهٔ کپی نسخه‌های متفاوتی از کامپوننت خود را برای مشتریان ایجاد کنید. این کار مدیریت سریع نسخه‌ها و توسعهٔ روان‌تر را ممکن می‌کند.

---

## JCB Is Fully Open Source
## JCB کاملاً متن‌باز است

Joomla Component Builder is a single, unified project released under the GNU GPL. There is **no hidden “pro” edition** and no paid upgrade that unlocks additional capabilities. All advanced tooling, helper scripts, plugins, and demo material ship in the public package you download. The community decided to make the entire feature set openly available so that everyone can study, use, and improve JCB without encountering a pay gate. When you install the extension, you receive the complete toolchain that previously powered the closed “pro” release.
جوملا کامپوننت بیلدر پروژه‌ای یکپارچه، است که تحت مجوز GNU GPL منتشر شده است. هیچ **نسخهٔ مخفی “pro” وجود ندارد** و هیچ ارتقای پولی‌ای برای فعال‌کردن قابلیت‌های بیشتر در کار نیست. همهٔ ابزارهای پیشرفته، اسکریپت‌های هلپر، پلاگین‌ها، و محتوای نمایشی در بستهٔ عمومی‌ای که دانلود می‌کنید ارائه می‌شوند. جامعه تصمیم گرفت مجموعهٔ کامل قابلیت‌ها را به‌صورت آزادانه در دسترس قرار دهد تا همه بتوانند JCB را بدون مواجهه با محدودیت پرداخت بررسی، استفاده، و بهبود دهند. با نصب افزونه، کل زنجیره‌ابزاری را دریافت می‌کنید که پیش‌تر نسخهٔ بستهٔ “pro” را پشتیبانی می‌کرد.

---

## Using the Compiler
## استفاده از کامپایلر

[00:01:55](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m55s)

The **Compiler** is the heart of JCB. It transforms all the database settings, configurations, and code templates into a ready-to-install Joomla component.
**کامپایلر** قلب JCB است. این ابزار تمام تنظیمات دیتابیس، پیکربندی‌ها، و قالب‌های کد را به یک کامپوننت جوملای آمادهٔ نصب تبدیل می‌کند-to-.

1. Select the component you wish to compile (in this example, the Component Builder package itself is chosen).
1. کامپوننتی را که می‌خواهید کامپایل کنید انتخاب کنید(در این مثال، بستهٔ خود کامپوننت بیلدر انتخاب شده است).
2. Click **Compile** to begin.
2. برای شروع روی **Compile** کلیک کنید.
3. JCB runs its internal scripts, taking data from the database and generating complete code for your component.
   [00:02:14](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m14s)
3. JCB اسکریپت‌های داخلی خود را اجرا می‌کند، داده‌ها را از دیتابیس می‌گیرد و کد کامل کامپوننت شما را تولید می‌کند.
   [00:02:14](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m14s)

Once the compilation completes, JCB provides statistics on:
پس از تکمیل کامپایل، JCB آمار زیر را ارائه می‌کند:

* The number of lines written
* تعداد خطوط نوشته‌شده
* Estimated development time saved
* زمان تخمینی توسعهٔ صرفه‌جویی‌شده
* The ability to **install**, **download**, or **copy the installation URL**
* امکان **نصب**، **دانلود**، یا **کپی URL نصب**

[00:03:18](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m18s)

If you're developing online, you can use the provided link to install the component directly into another Joomla site. In an offline environment, you'll download and manually install it.
اگر'به‌صورت آنلاین توسعه می‌دهید، می‌توانید از پیوند ارائه‌شده برای نصب مستقیم کامپوننت در یک سایت دیگر جوملا استفاده کنید. در محیط آفلاین، شما'آن را دانلود و به‌صورت دستی نصب خواهید کرد.

---

## Clear Your Temporary Folder
## پاک‌کردن پوشهٔ موقت

[00:03:37](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m37s)

After compiling and downloading a component, it's **crucial to clear your Joomla temporary folder**.
پس از کامپایل و دانلود یک کامپوننت، آن' ضروری است **پوشهٔ موقت جوملا را پاک کنید**.

If left uncleared, your compiled component's `.zip` file remains accessible in the `/tmp` folder of your site. This can pose a **security risk**, as anyone who can access that file path may download your private component package.
اگر پاک نشود، فایل ' کامپوننت کامپایل‌شدهٔ شما`.zip` در پوشهٔ `/tmp` سایتتان همچنان در دسترس خواهد بود. این می‌تواند **خطر امنیتی**، ایجاد کند زیرا هر کسی که به مسیر آن فایل دسترسی داشته باشد ممکن است بستهٔ خصوصی کامپوننت شما را دانلود کند.

> **Important:** Always delete compiled `.zip` files from the temporary folder to ensure your work remains private and secure.
> *This is especially important when developing commercial or client-specific extensions.*
> **مهم:** همیشه فایل‌های کامپایل‌شدهٔ `.zip` را از پوشهٔ موقت حذف کنید تا مطمئن شوید کارتان خصوصی و امن باقی می‌ماند.
> *این موضوع هنگام توسعهٔ افزونه‌های تجاری یا مخصوص مشتری- اهمیت ویژه‌ای دارد.*

[00:04:22](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m22s)

---

## Setting Up a Blank Test Website
## راه‌اندازی یک وب‌سایت آزمایشی خالی

[00:04:47](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m47s)

To test your component, it's best practice to install it on a **fresh Joomla installation**. This ensures that all tables and configuration data are created cleanly without interference from previous builds.
برای آزمایش کامپوننتتان، بهترین روش این' است که آن را روی یک **نصب تازهٔ جوملا**. نصب کنید. این کار تضمین می‌کند که همهٔ جدول‌ها و داده‌های پیکربندی بدون تداخل ساخت‌های قبلی به‌درستی ایجاد شوند

1. Go to your **test Joomla site**.
1. به **سایت آزمایشی جوملا**. خود بروید
2. Use the installation link or upload the `.zip` package generated by JCB.
2. از پیوند نصب استفاده کنید یا بستهٔ `.zip` تولیدشده توسط JCB را بارگذاری کنید.
3. Click **Install**.
   Once the installation completes, Joomla will display a success message confirming that your component is installed.
3. روی **Install**.
   پس از تکمیل نصب، جوملا پیام موفقیت‌آمیزی نمایش می‌دهد و تأیید می‌کند که کامپوننت شما نصب شده است.

---

## Understanding the Included Sample Data
## آشنایی با داده‌های نمونهٔ موجود

[00:05:19](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m19s)

JCB ships with the full collection of field types, demo components, and configuration examples that were historically bundled with the closed editions. These reference items live inside the package’s SQL files so that every installation starts with the same rich dataset. If you ever experiment with the data and want to compare it to the defaults, the following sections explain how to inspect and restore those records.
JCB مجموعهٔ کامل انواع فیلد،، کامپوننت‌های نمایشی و نمونه‌های پیکربندی را ارائه می‌کند که در گذشته همراه نسخه‌های بسته عرضه می‌شدند. این موارد مرجع درون فایل‌های SQL بسته’ قرار دارند تا هر نصب با همان مجموعه‌دادهٔ غنی آغاز شود. اگر زمانی با داده‌ها آزمایش کردید و خواستید آن‌ها را با مقادیر پیش‌فرض مقایسه کنید، بخش‌های بعدی نحوهٔ بررسی و بازیابی آن رکوردها را توضیح می‌دهند.

---

## Accessing Database Information in Your Component
## دسترسی به اطلاعات دیتابیس در کامپوننت شما

[00:05:49](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m49s)

1. Locate your compiled `.zip` file in your file system.
1. فایل کامپایل‌شدهٔ `.zip` را در سیستم فایل خود پیدا کنید.
2. Extract it and navigate to the `admin/sql/` directory.
   [00:06:02](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m02s)
2. آن را استخراج کنید و به پوشهٔ `admin/sql/` بروید.
   [00:06:02](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m02s)
3. Open the `install.sql` file. This file defines the database tables for your component.
3. فایل `install.sql` را باز کنید. این فایل جدول‌های دیتابیس کامپوننت شما را تعریف می‌کند.
4. Scroll to the bottom of this file to view **dumped data entries**.
   [00:06:28](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m28s)
4. برای مشاهدهٔ **ورودی‌های دادهٔ تخلیه‌شده** به پایین این فایل بروید.
   [00:06:28](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m28s)

The installer now includes the complete dataset by default. You will find numerous predefined field types, help menus, and demo records ready to explore or adapt for your own projects.
اکنون نصب‌کننده به‌صورت پیش‌فرض شامل مجموعه‌دادهٔ کامل است. انواع فیلد ازپیش‌تعریف‌شدهٔ متعددی پیدا خواهید کرد، منوهای راهنما، و رکوردهای نمایشی که آمادهٔ بررسی یا سازگارکردن با پروژه‌های خودتان هستند.

---

## Option 1: Reinstall JCB to Restore Default Data
## گزینه 1: نصب مجدد JCB برای بازیابی داده‌های پیش‌فرض

[00:07:05](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m05s)

If you want to reset JCB to the original dataset, perform a clean reinstall:
اگر می‌خواهید JCB را به مجموعه‌دادهٔ اصلی بازنشانی کنید، نصب مجدد پاک انجام دهید:

1. Go to **Extensions → Manage → Manage**.
1. به **افزونه‌ها → مدیریت → مدیریت** بروید.
2. Select your existing Component Builder installation.
2. نصب موجود Component Builder خود را انتخاب کنید.
3. Click **Uninstall**.
3. روی **حذف نصب** کلیک کنید.
4. Install the current public package you downloaded.
4. بستهٔ عمومی فعلی را که دانلود کرده‌اید نصب کنید.

> Joomla only creates tables during a **fresh installation**, not on updates.
> Therefore, uninstalling ensures the default data is restored exactly as shipped.
> جوملا فقط هنگام **نصب تازه** جدول ایجاد می‌کند، نه هنگام به‌روزرسانی.
> بنابراین، حذف نصب تضمین می‌کند که داده‌های پیش‌فرض دقیقاً مطابق با بستهٔ اصلی بازیابی شوند.

[00:07:29](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m29s)

---

## Option 2: Restore Sample Data Manually via MySQL
## گزینه 2: بازیابی دستی داده‌های نمونه از طریق MySQL

[00:07:41](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m41s)

Advanced users can manually import database content:
کاربران پیشرفته می‌توانند محتوای دیتابیس را به‌صورت دستی وارد کنند:

1. Open **phpMyAdmin** or another MySQL management tool.
1. **phpMyAdmin** یا ابزار مدیریت MySQL دیگری را باز کنید.
2. Locate the relevant JCB tables (e.g., `#__fieldtypes`).
2. جدول‌های مرتبط JCB را پیدا کنید (e.g.، `#__fieldtypes`).
3. **Truncate** the table to clear old data.
   [00:08:30](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m30s)
3. جدول را **خالی کنید** تا داده‌های قدیمی پاک شوند.
   [00:08:30](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m30s)
4. Copy the SQL dump data from the package's `install.sql` file.
4. داده‌های تخلیهٔ SQL را از فایل'های `install.sql` بسته. کپی کنید
5. Replace the table prefix (`#__`) with your actual Joomla table prefix.
5. پیشوند جدول (`#__`) را با پیشوند واقعی جدول جوملای خود جایگزین کنید.
6. Paste and execute the SQL query.
   [00:09:49](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m49s)
6. کوئری SQL را جای‌گذاری و اجرا کنید.
   [00:09:49](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m49s)

This will update your JCB tables with the default dataset—without reinstalling the entire component. However, this approach requires SQL knowledge and careful handling.
این کار جدول‌های JCB شما را با مجموعه‌دادهٔ پیش‌فرض به‌روزرسانی می‌کند—بدون نصب مجدد کل کامپوننت. بااین‌حال، این روش به دانش SQL و دقت در انجام کار نیاز دارد.

[00:10:29](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h10m29s)

---

## Reinstalling JCB After a Reset
## نصب مجدد JCB پس از بازنشانی

[00:10:53](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h10m53s)

After a clean reinstall from **VDM.IO**, you'll start with a clean slate:
پس از نصب مجدد و پاک از **VDM.IO**، با یک شروع کاملاً تازه آغاز خواهید کرد':

* No old component data remains.
* هیچ‌یک از داده‌های قدیمی کامپوننت باقی نمی‌ماند.
* Only the updated field types and structures are installed.
* فقط نوع‌ها و ساختارهای به‌روزشدهٔ فیلد نصب می‌شوند.

After installation, navigate to **Components → Component Builder** in the backend.
پس از نصب، در بخش مدیریت به **کامپوننت‌ها → Component Builder** بروید.
[00:11:20](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h11m20s)

You'll see an empty component list but with a full set of **enhanced field types** available for future projects.
شما' یک فهرست کامپوننت خالی خواهید دید اما مجموعه‌ای کامل از **نوع‌های فیلد بهبودیافته** برای پروژه‌های آینده در دسترس خواهد بود.

---

## Exploring the Included Field Types
## بررسی نوع‌های فیلد موجود

[00:12:15](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m15s)

With the public package installed:
با نصب بستهٔ عمومی:

* Navigate to **Field Types** inside Component Builder.
* درون Component Builder به **نوع‌های فیلد** بروید.
* Notice a larger selection of predefined field types.
* به مجموعهٔ بزرگ‌تر نوع‌های فیلد ازپیش‌تعریف‌شده توجه کنید.
* Some demo fields and configurations are also included.
  [00:12:44](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m44s)
* برخی فیلدهای نمایشی و پیکربندی‌ها نیز گنجانده شده‌اند.
  [00:12:44](https://www.youtube.com/watch?v=t6Eux157428&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m44s)

This version provides an excellent foundation to begin building complex Joomla components.
The tutorial will continue by exploring **Field Types** in detail as the next step in your JCB journey.
این نسخه پایه‌ای عالی برای آغاز ساخت کامپوننت‌های پیچیدهٔ جوملا فراهم می‌کند.
آموزش در گام بعدی مسیر JCB شما با بررسی دقیق **نوع‌های فیلد** ادامه خواهد یافت.

---

## Summary
## خلاصه

| Step | Action                         | Description                                                  |
| ---- | ------------------------------ | ------------------------------------------------------------ |
| 1    | Install or compile a component | Use JCB's compiler to generate an installable `.zip` package |
| 2    | Clear temporary folder         | Remove `.zip` files from `/tmp` for security                 |
| 3    | Install on test Joomla site    | Test on a blank installation to confirm success              |
| 4    | Restore default data (optional)| Reinstall JCB or import the sample dataset if you need a reset |
| 5    | Verify field types             | Confirm that the full library of field types is available    |
| مرحله | اقدام                         | توضیحات                                                  |
| ---- | ------------------------------ | ------------------------------------------------------------ |
| 1    | یک کامپوننت را نصب یا کامپایل کنید | از کامپایلر JCB' استفاده کنید تا یک بستهٔ قابل‌نصب `.zip` ایجاد کند |
| 2    | پوشهٔ موقت را پاک کنید         | فایل‌های `.zip` را از `/tmp` برای امنیت حذف کنید                 |
| 3    | روی یک سایت آزمایشی جوملا نصب کنید    | برای تأیید موفقیت روی یک نصب خالی آزمایش کنید              |
| 4    | داده‌های پیش‌فرض را بازیابی کنید (اختیاری)| اگر به بازنشانی نیاز دارید JCB را دوباره نصب کنید یا مجموعه‌دادهٔ نمونه را وارد کنید |
| 5    | انواع فیلد را بررسی کنید             | تأیید کنید که کتابخانهٔ کامل انواع فیلد در دسترس است    |

---
