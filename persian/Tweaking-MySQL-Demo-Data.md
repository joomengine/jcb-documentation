# Tweaking MySQL Demo Data in Joomla Component Builder
# تنظیم داده‌های نمایشی MySQL در جوملا کامپوننت بیلدر

### Video Reference
### مرجع ویدیویی

[00:00:00 - Watch on YouTube](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
(*Click the time links in this document to jump directly to sections in the video.*)
[00:00:00 - در YouTube تماشا کنید](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
(*برای رفتن مستقیم به بخش‌های ویدیو روی پیوندهای زمان در این سند کلیک کنید.*)

---

## Overview
## مرور

In Joomla Component Builder (JCB), **MySQL Tweaks** provide a flexible way to control which demo or dummy data gets included when compiling your component.
This is especially helpful when maintaining **multiple versions** of the same component, where some versions require example data and others don't.
در جوملا کامپوننت بیلدر (JCB)، **تنظیمات MySQL** روشی انعطاف‌پذیر برای کنترل داده‌های نمایشی یا آزمایشی فراهم می‌کنند که هنگام کامپایل کامپوننت شما گنجانده می‌شوند.
این قابلیت به‌ویژه هنگام نگهداری **چندین نسخه** از یک کامپوننت مفید است، زیرا برخی نسخه‌ها به داده‌های نمونه نیاز دارند و برخی دیگر نه'.

This guide uses the **"Editing a Component"** example to explain how the MySQL tweak works, how to use it effectively, and when to ignore it.
این راهنما از مثال **"ویرایش یک کامپوننت"** برای توضیح نحوه کار تنظیم MySQL،، نحوه استفاده مؤثر از آن و زمان نادیده گرفتن آن. استفاده می‌کند

---

## 1. Accessing the MySQL Tweaking Area
## ۱. دسترسی به بخش تنظیمات MySQL

[00:00:43](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m43s)

1. Open your component in **Joomla Component Builder**.
1. کامپوننت خود را در **جوملا کامپوننت بیلدر**. باز کنید
2. Go to the **Settings** tab.
2. به زبانه **تنظیمات** بروید.
3. Locate the **MySQL** tweak area.
3. بخش تنظیمات **MySQL** را پیدا کنید.

### What It Does
### کاری که انجام می‌دهد

If your component has **multiple versions**, and some of them include demo data related to specific views or datasets, the MySQL tweak allows you to **include or exclude** that data per version.
اگر کامپوننت شما **چندین نسخه**، دارد و برخی از آن‌ها شامل داده‌های نمایشی مرتبط با ویوها یا مجموعه‌داده‌های خاص هستند، تنظیم MySQL به شما امکان می‌دهد **آن داده‌ها را برای هر نسخه بگنجانید یا مستثنا کنید**.

This setting is particularly useful if you've linked your view to a **dummy data table** or another database source.
این تنظیم به‌ویژه زمانی مفید است که نمای خود را به یک '**جدول داده ساختگی** یا منبع دیتابیس دیگری پیوند داده باشید.

> **Tip:** This feature is only applicable when a **database connection** has been established between your component's view and a data source in MySQL.
> **نکته:** این قابلیت فقط زمانی کاربرد دارد که یک **اتصال دیتابیس** بین ویوی کامپوننت شما' و یک منبع داده در MySQL. برقرار شده باشد

---

## 2. Understanding How JCB Uses MySQL Connections
## ۲. درک نحوه استفاده JCB از اتصال‌های MySQL

[00:01:07](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m07s)

For example, if you open one of JCB's internal views, such as **Field Types**, and connect it to MySQL:
برای نمونه، اگر یکی از ویوهای داخلی JCB' آن را باز کنید، مانند **Field Types**، و آن را به MySQL متصل کنید:

* Select **Yes** under *MySQL connection*.
* در بخش **Yes***MySQL connection*. انتخاب کنید
* Choose the relevant database table.
* جدول دیتابیس مرتبط را انتخاب کنید.
* JCB will automatically **pull the field type data** into your component's **build file**.
* JCB به‌طور خودکار **داده‌های نوع فیلد را دریافت می‌کند** و در فایل ساخت' کامپوننت شما**قرار می‌دهد**.

This ensures all your component's data definitions are consistently included in the compiled output.
این کار تضمین می‌کند که همهٔ تعریف‌های دادهٔ کامپوننت شما به‌طور یکپارچه در خروجی کامپایل‌شده گنجانده شوند'.

---

## 3. The Tweaking Feature Explained
## ۳. قابلیت تغییرات جزئی توضیح داده شده

[00:01:33](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m33s)

JCB comes with demo versions where not all field types are available by default.
To customize this behavior, use the **Tweaking Feature** in the settings.
JCB با نسخه‌های نمایشی ارائه می‌شود که در آن‌ها همه نوع فیلدها به‌طور پیش‌فرض در دسترس نیستند.
برای سفارشی‌سازی این رفتار، از قابلیت **Tweaking Feature** در تنظیمات استفاده کنید.

[00:01:57](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m57s)

When you open this tweak feature:
وقتی این قابلیت اصلاح را باز می‌کنید:

* You'll see several configurable options (e.g., *Custom Admin*, *MySQL to View Table*).
* چندین گزینه قابل پیکربندی خواهید دید'(e.g.، *ادمین سفارشی*، *MySQL به جدول ویو*).
* Some values may be set to **"No"**, meaning that data is excluded from the build.
* ممکن است برخی مقادیر روی **"خیر"** تنظیم شوند، به این معنی که داده‌ها از ساخت مستثنا هستند.
* If **MySQL** is enabled in a view, this section lets you specify **which IDs** from that view's database should be included.
* اگر **MySQL** در یک ویو فعال باشد، این بخش به شما امکان می‌دهد مشخص کنید **کدام شناسه‌ها** از دیتابیس آن ویو' باید گنجانده شوند.

[00:02:19](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m19s)

For example, in an Admin View, IDs `33` and `42` may have been included from the database.
These are controlled directly through the MySQL tweak.
برای مثال، در یک ویوی ادمین، ممکن است شناسه‌های `33` و `42` از دیتابیس گنجانده شده باشند.
این موارد مستقیماً از طریق تنظیم MySQL کنترل می‌شوند.

> **Control Data Inclusion:**
> The tweak system is **ID-based**, allowing you to define which records are packaged into your component.
> **شامل‌سازی داده‌ها:**
> سیستم اصلاحات **ID-محور**، است و به شما امکان می‌دهد تعیین کنید کدام رکوردها در کامپوننت شما بسته‌بندی شوند.

---

## 4. Working with ID-Based Tweaks
## ۴. کار با اصلاحات مبتنی- بر شناسه

[00:02:46](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m46s)

This feature gives you **fine-grained control** over what data gets included by ID.
این قابلیت کنترل **دقیق-دانه‌ای** را بر داده‌هایی که بر اساس شناسه گنجانده می‌شوند در اختیار شما قرار می‌دهد.

### Syntax Format
### قالب نحوی

You can specify ranges and individual IDs in a **comma-delimited list**:
می‌توانید بازه‌ها و شناسه‌های منفرد را در فهرستی جداشده با **comma-delimited list**: مشخص کنید

```text
1,2,3,4,20,40=>90
```

This example includes:
این مثال شامل موارد زیر است:

* IDs `1`, `2`, `3`, `4`
* شناسه‌های `1`، `2`، `3`، `4`
* ID `20`
* شناسه `20`
* All IDs from `40` through `90`
* همه شناسه‌ها از `40` تا `90`

[00:03:15](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m15s)

You can also mix ranges and discrete IDs, e.g.:
همچنین می‌توانید بازه‌ها و شناسه‌های مجزا را ترکیب کنید، e.g.:

```text
1=>4, 23, 199, 597=>604, 682=>684
```

This makes it easy to include **specific datasets** without manually managing each record.
این کار گنجاندن **مجموعه‌داده‌های مشخص** را بدون مدیریت دستی هر رکورد آسان می‌کند.

[00:04:08](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m08s)

After setting your ID list, toggle **Include = Yes** to activate the tweak.
پس از تنظیم فهرست شناسه‌ها، برای فعال‌کردن این تنظیم گزینه **گنجاندن = بله** را تغییر دهید.

---

## 5. When to Ignore the MySQL Tweaking Area
## ۵. چه زمانی بخش تنظیم MySQL را نادیده بگیریم

[00:04:46](https://www.youtube.com/watch?v=wkSLZUEN-RE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m46s)

If your component **does not include dummy or demo data**, there's no need to configure the MySQL tweak.
It will have no effect on your build output.
اگر کامپوننت شما دادهٔ ساختگی یا نمایشی ندارد نیازی به پیکربندی تنظیم MySQL نیست****،'.
این کار هیچ تأثیری بر خروجی ساخت شما نخواهد داشت.

> **Ignore Unused Tweaks:**
> If no data has been selected or connected in your component, this feature can be safely ignored.
> **نادیده‌گرفتن تنظیمات استفاده‌نشده:**
> اگر هیچ داده‌ای در کامپوننت شما انتخاب یا متصل نشده باشد، می‌توانید با خیال راحت این قابلیت را نادیده بگیرید.

---

## 6. Summary
## ۶. خلاصه

| Purpose                 | Description                                                                   |
| ----------------------- | ----------------------------------------------------------------------------- |
| **Control Demo Data**   | Manage which sample or demo data is packaged into your component builds.      |
| **Version Flexibility** | Exclude data for production versions and include it for demo or dev versions. |
| **ID-Based Inclusion**  | Include records by listing their database IDs or specifying ranges.           |
| **Optional Feature**    | Only needed if your component integrates dummy data tables.                   |
| هدف                 | توضیحات                                                                   |
| ----------------------- | ----------------------------------------------------------------------------- |
| **کنترل داده‌های نمایشی**   | مدیریت نمونه‌داده‌ها یا داده‌های نمایشی که در بیلدهای کامپوننت شما بسته‌بندی می‌شوند.      |
| **انعطاف‌پذیری نسخه** | داده‌ها را برای نسخه‌های تولیدی حذف کنید و برای نسخه‌های نمایشی یا توسعه‌ای بگنجانید. |
| **شناسه-شمول مبتنی بر**  | رکوردها را با فهرست‌کردن شناسه‌های دیتابیس یا تعیین محدوده‌ها بگنجانید.           |
| **قابلیت اختیاری**    | فقط در صورتی لازم است که کامپوننت شما با جدول‌های داده‌های ساختگی ادغام شود.                   |

---

## Key Takeaways
## نکات کلیدی

* Access the **MySQL tweak** in component **Settings**.
* به **تنظیم MySQL** در **تنظیمات** کامپوننت دسترسی پیدا کنید.
* Connect your view to MySQL if you want to include real or demo data.
* اگر می‌خواهید داده‌های واقعی یا نمایشی را بگنجانید ویوی خود را به MySQL متصل کنید.
* Use **comma-delimited ID lists** to specify which entries to include.
* از فهرست شناسه‌های جداشده با **کاما-استفاده کنید** تا مشخص کنید کدام ورودی‌ها گنجانده شوند.
* Skip this step entirely if your component doesn't use demo or example data.
* اگر کامپوننت شما از داده‌های نمایشی یا نمونه استفاده نمی‌کند این مرحله را کاملاً رد کنید'.

> **Pro Tip:**
> MySQL Tweaks are especially powerful when used in **multi-version component development**, helping you maintain clean data separation between production and demo builds.
> **نکته حرفه‌ای:**
> تنظیمات MySQL به‌ویژه هنگامی قدرتمند هستند که در توسعه کامپوننت چند**نسخه‌ای- استفاده شوند**، و به شما کمک می‌کنند جداسازی داده‌ها میان بیلدهای تولیدی و نمایشی را تمیز نگه دارید.

---
