# How to Change the License Template in Joomla Component Builder (JCB)
# نحوه تغییر قالب مجوز در جوملا کامپوننت بیلدر (JCB)

This guide explains how to modify, create, and apply a custom license template within **Joomla Component Builder (JCB)**. It is ideal for developers who have customized existing components (such as Sermon Distributor) and want to properly manage license text across compiled files.
این راهنما توضیح می‌دهد چگونه یک قالب مجوز سفارشی را در ، ، و در **Joomla Component Builder (JCB)**. ایجاد و به‌کار ببرید این راهنما برای توسعه‌دهندگانی ایده‌آل است که کامپوننت‌های موجود (مانند Sermon Distributor) را سفارشی‌سازی کرده‌اند و می‌خواهند متن مجوز را در فایل‌های کامپایل‌شده به‌درستی مدیریت کنند.

---

## Introduction
## مقدمه

[00:00:00](https://www.youtube.com/watch?v=AveBf6YZzmo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

When you've modified one of JCB's demo components significantly (about 40% or more), it is appropriate to update its **license template**.
This determines what license text appears in the headers of your component's generated files.
وقتی شما' یکی از کامپوننت‌های نمایشی JCB' را به‌طور قابل‌توجهی تغییر داده‌اید (حدود 40% یا بیشتر)، مناسب است **قالب مجوز**. آن را به‌روزرسانی کنید
این تعیین می‌کند چه متن مجوزی در سرآیند فایل‌های تولیدشدهٔ کامپوننت شما' نمایش داده شود.

The license template is managed inside the JCB compiler system and can be easily customized with your own `.txt` file.
قالب مجوز درون سیستم کامپایلر JCB مدیریت می‌شود و می‌توان آن را به‌آسانی با فایل `.txt` خودتان سفارشی کرد.

---

## Step 1 - Locate the License Template Files
## ۱. یافتن فایل‌های قالب مجوز

[00:00:34](https://www.youtube.com/watch?v=AveBf6YZzmo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m34s)

All available license templates are stored within:
همه قالب‌های مجوز موجود در این مسیر ذخیره شده‌اند:

```
administrator/components/com_componentbuilder/compiler/
```

This folder contains several `.txt` template files.
Each file defines a different license format that JCB can apply across your component files.
این پوشه شامل چند فایل قالب `.txt` است.
هر فایل قالب مجوز متفاوتی را تعریف می‌کند که JCB می‌تواند در فایل‌های کامپوننت شما اعمال کند.

You can add your own `.txt` file here and select it as a license template within JCB.
می‌توانید فایل `.txt` خود را در اینجا اضافه کنید و آن را به‌عنوان قالب مجوز در JCB انتخاب کنید.

---

## Step 2 - Viewing the Available Templates
## ۲. مشاهده قالب‌های موجود

[00:00:57](https://www.youtube.com/watch?v=AveBf6YZzmo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m57s)

Inside the `compiler` folder, you'll typically find about five `.txt` templates. Avoid using `.html` templates, as those are not suitable for license use.
درون پوشهٔ `compiler`،  شما' معمولاً حدود پنج قالب `.txt` پیدا می‌کنید. از قالب‌های `.html` استفاده نکنید، زیرا برای استفادهٔ مجوز مناسب نیستند.

Choose one `.txt` file to serve as your current template, or create a new one based on an existing file.
یک فایل `.txt` را به‌عنوان قالب فعلی خود انتخاب کنید یا بر اساس یک فایل موجود، فایل جدیدی ایجاد کنید.

---

## Step 3 - Editing an Existing Template
## ۳. ویرایش یک قالب موجود

[00:01:50](https://www.youtube.com/watch?v=AveBf6YZzmo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m50s)

You can edit a default template directly; however, this is **not recommended** because your changes will be overwritten during a JCB update.
می‌توانید قالب پیش‌فرض را مستقیماً ویرایش کنید; بااین‌حال، این کار **توصیه نمی‌شود** زیرا تغییرات شما هنگام به‌روزرسانی JCB بازنویسی خواهند شد.

Instead:
در عوض:

1. Open the default license file in the compiler folder.
1. فایل مجوز پیش‌فرض را در پوشه کامپایلر باز کنید.
2. Modify it as needed - for example, remove lines or adjust credits.
2. در صورت نیاز آن را تغییر دهید - برای مثال، خط‌هایی را حذف کنید یا اطلاعات مربوط به اعتبار را تنظیم کنید.
3. **Leave the following placeholders intact:**
3. **پلیس هولدرهای زیر را دست‌نخورده نگه دارید:**

   * `@copyright`
   * `@license`

These placeholders are dynamically replaced during compilation with the values from your component's configuration (author, version, license, etc.).
این پلیس‌هولدرها هنگام کامپایل به‌صورت پویا با مقادیر پیکربندی کامپوننت شما'نویسنده( نسخه، مجوز، و غیره،.). جایگزین می‌شوند

> **Tip:** Only change what's unique to your project. The overall codebase remains shared between JCB and Joomla, so your copyright applies mainly to your modifications.
> **نکته:** فقط چیزهایی را تغییر دهید که' مختص پروژهٔ شما هستند. کدبیس کلی بین JCB و جوملا مشترک باقی می‌ماند، بنابراین حق نشر شما عمدتاً شامل تغییرات شما می‌شود.

---

## Step 4 - Understanding Placeholder Variables
## ۴. آشنایی با متغیرهای پلیس هولدر

[00:05:00](https://www.youtube.com/watch?v=AveBf6YZzmo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m00s)

JCB's compiler supports many **placeholder variables** that can be inserted into your license template.
These are found in the helper compiler's "infusion" section.
کامپایلر JCB's از بسیاری از **متغیرهای پلیس هولدر** پشتیبانی می‌کند که می‌توان آن‌ها را در قالب مجوز خود درج کرد.
این موارد در بخش 's "تزریق" کامپایلر هلپر یافت می‌شوند.

Common placeholders include:
پلیس هولدرهای متداول عبارت‌اند از:

| Placeholder                              | Description                     |
| ---------------------------------------- | ------------------------------- |
| `COMPANYNAME`                            | Your company name               |
| `CREATIONDATE`                           | Original creation date          |
| `BUILDDATE`                              | Date the component was compiled |
| `AUTHOR`, `AUTHOREMAIL`, `AUTHORWEBSITE` | Developer information           |
| `COPYRIGHT`                              | Copyright notice                |
| `LICENSE`                                | License name and text           |
| `VERSION`, `ACTUALVERSION`               | Component version numbers       |
| `COMPONENT_NAMES`                        | Component name list             |
| `SHORT_DESCRIPTION`, `DESCRIPTION`       | Component descriptions          |
| پلیس هولدر                              | توضیحات                     |
| ---------------------------------------- | ------------------------------- |
| `COMPANYNAME`                            | نام شرکت شما               |
| `CREATIONDATE`                           | تاریخ ایجاد اولیه          |
| `BUILDDATE`                              | تاریخ کامپایل کامپوننت |
| `AUTHOR`، `AUTHOREMAIL`، `AUTHORWEBSITE` | اطلاعات توسعه‌دهنده           |
| `COPYRIGHT`                              | اعلامیه حق‌نشر                |
| `LICENSE`                                | نام و متن مجوز           |
| `VERSION`، `ACTUALVERSION`               | شماره نسخه‌های کامپوننت       |
| `COMPONENT_NAMES`                        | فهرست نام کامپوننت‌ها             |
| `SHORT_DESCRIPTION`، `DESCRIPTION`       | توضیحات کامپوننت‌ها          |

> ⚙️ **Note:** Avoid using placeholders meant for scripts (e.g., custom helper scripts).
> They are not suitable for license text and will break formatting.
> ⚙️ **توجه:** از استفاده از پلیس هولدرهایی که برای اسکریپت‌ها در نظر گرفته شده‌اند خودداری کنید (e.g.، اسکریپت‌های هلپر سفارشی).
> آن‌ها برای متن مجوز مناسب نیستند و قالب‌بندی را به‌هم می‌ریزند.

---

## Step 5 - Saving a New Template (Recommended Method)
## ۵. ذخیره یک قالب جدید (روش پیشنهادی)

[00:07:03](https://www.youtube.com/watch?v=AveBf6YZzmo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m03s)

To preserve your edits across updates:
برای حفظ ویرایش‌های خود در به‌روزرسانی‌ها:

1. Open your preferred `.txt` license file.
1. فایل مجوز `.txt` موردنظر خود را باز کنید.
2. Select **"Save As…"** and rename it (for example, `default_q.txt`).
2. **"ذخیره با نام…"** را انتخاب کنید و نام آن را تغییر دهید (برای مثال، `default_q.txt`).
3. Save the new file in the same `compiler` directory.
3. فایل جدید را در همان پوشه `compiler` ذخیره کنید.

Return to JCB, refresh the component configuration, and your new license template will appear as an option in the "License Template" dropdown.
به JCB برگردید، پیکربندی کامپوننت را تازه‌سازی کنید، و قالب مجوز جدید شما به‌عنوان گزینه‌ای در فهرست کشویی "License Template" نمایش داده می‌شود.

When you select it and recompile your component, JCB will use your new license template across all files.
با انتخاب آن و کامپایل مجدد کامپوننت، JCB از قالب مجوز جدید شما در همه فایل‌ها استفاده خواهد کرد.

---

## Step 6 - Verify the License Update
## ۶. تأیید به‌روزرسانی مجوز

[00:08:03](https://www.youtube.com/watch?v=AveBf6YZzmo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m03s)

After recompiling:
پس از کامپایل مجدد:

1. Open one of your component's generated files (e.g., from the Sermon Distributor component).
1. یکی از فایل‌های تولیدشده کامپوننت' خود را باز کنید (مثلاً..، از کامپوننت Sermon Distributor).
2. Scroll to the file header.
2. به سرآیند فایل بروید.
3. Confirm that the license text now reflects your new template.
3. تأیید کنید که متن مجوز اکنون الگوی جدید شما را منعکس می‌کند.

JCB automatically replaces the license content during compilation, applying your new template to every file.
JCB هنگام کامپایل، محتوای مجوز را به‌طور خودکار جایگزین می‌کند و الگوی جدید شما را روی هر فایل اعمال می‌کند.

---

## Step 7 - Final Notes and Good Practices
## ۷. یادداشت‌های پایانی و روش‌های خوب

[00:09:02](https://www.youtube.com/watch?v=AveBf6YZzmo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m02s)

* **Escaping and Unescaping:** Ensure proper escaping in your template text to avoid code formatting issues.
* **گریزدهی و بازگردانی از گریز:** برای جلوگیری از مشکلات قالب‌بندی کد مطمئن شوید که متن الگوی شما به‌درستی گریزدهی شده است.
* **Keep the Copyright & License Tags:** These help users and developers understand how your component may be used.
* **برچسب‌های حق نشر & مجوز را حفظ کنید:** این برچسب‌ها به کاربران و توسعه‌دهندگان کمک می‌کنند تا بفهمند کامپوننت شما چگونه می‌تواند استفاده شود.
* **Open Source Compatibility:**
  While you have freedom to customize, remember that JCB and Joomla are open-source projects. Some parts may not legally be relicensed as proprietary.
* **سازگاری با متن‌باز:**
  با وجود آزادی شما برای سفارشی‌سازی، به یاد داشته باشید که JCB و جوملا پروژه‌های متن‌باز هستند-. ممکن است برخی بخش‌ها را نتوان به‌طور قانونی با مجوز اختصاصی دوباره منتشر کرد.

> **Best Practice:** Always maintain transparency about which parts of your component are your original work and which are derived from open-source code.
> **بهترین روش:** همیشه دربارهٔ اینکه کدام بخش‌های کامپوننت شما حاصل کار خودتان هستند و کدام بخش‌ها از کد منبع باز اقتباس شده‌اند شفاف باشید-کد منبع.

---

## Summary
## مرور

Changing the license template in Joomla Component Builder allows you to:
تغییر قالب مجوز در جوملا کامپوننت بیلدر به شما امکان می‌دهد:

* Customize license headers for your components.
* سربرگ‌های مجوز را برای کامپوننت‌های خود سفارشی‌سازی کنید.
* Add your own branding or wording.
* برند یا عبارت‌بندی خود را اضافه کنید.
* Keep updates safe by saving under a new filename.
* با ذخیره‌سازی با نام فایلی جدید به‌روزرسانی‌ها را ایمن نگه دارید.

With careful editing and by respecting placeholder variables, you can tailor your license template without disrupting future JCB updates.
با ویرایش دقیق و رعایت متغیرهای پلیس هولدر، می‌توانید قالب مجوز خود را بدون ایجاد اختلال در به‌روزرسانی‌های آینده JCB تنظیم کنید.

---
