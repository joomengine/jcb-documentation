# Easy Translation via Excel in Joomla Component Builder (JCB)
# ترجمه آسان با Excel در جوملا کامپوننت بیلدر (JCB)

### Overview
### مرور

**Video Reference:** [00:00:00](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
**مرجع ویدئو:** [00:00:00](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

This feature introduces a **new implementation** in JCB that allows translations to be performed using an **Excel spreadsheet**, making multilingual component development simpler and faster.
You can now **export language strings**, send them to translators, and **import** the translated values back into JCB - without manually editing `.ini` language files.
این قابلیت **پیاده‌سازی جدید** را در JCB معرفی می‌کند که امکان انجام ترجمه‌ها با استفاده از **صفحه‌گسترده Excel**، را فراهم می‌کند و توسعه کامپوننت‌های چندزبانه را ساده‌تر و سریع‌تر می‌سازد.
اکنون می‌توانید **رشته‌های زبان را صادر کنید**،، آن‌ها را برای مترجمان بفرستید و **مقادیر ترجمه‌شده را** به JCB وارد کنید - بدون آنکه فایل‌های زبان `.ini` را به‌صورت دستی ویرایش کنید.

---

## 1. Understanding How JCB Handles Language Strings
## ۱. آشنایی با نحوهٔ مدیریت رشته‌های زبانی در JCB

### 1.1. JCB Works with English Strings, Not Placeholders
### ۱.۱ JCB با رشته‌های انگلیسی کار می‌کند، نه پلیس هولدرها

[00:00:51](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m51s)

JCB does **not** rely on placeholders (like `COM_MYCOMPONENT_BACK`). Instead, it directly uses the **English string** (e.g., "Back").
JCB به **تکیه نمی‌کند** به پلیس هولدرهایی (مانند `COM_MYCOMPONENT_BACK`).، بلکه مستقیماً از **رشته انگلیسی** استفاده می‌کند (مثلاً..، "بازگشت").

* The same word (e.g., *back*) may appear in multiple contexts or views.
* ممکن است یک واژه یکسان (مثلاً..، *بازگشت*) در چندین بافت یا ویو ظاهر شود.
* JCB intelligently ensures that you **translate each unique English string only once**, regardless of how many times it appears.
* JCB هوشمندانه اطمینان حاصل می‌کند که **هر رشتهٔ انگلیسی منحصربه‌فرد را فقط یک‌بار ترجمه کنید**، بدون توجه به تعداد دفعاتی که ظاهر می‌شود.

**Example:**
The word *"Create New"* is used in many admin and site views, but JCB only requires you to translate it once.
**مثال:**
واژهٔ *"Create New"* در بسیاری از ویوهای ادمین و سایت استفاده می‌شود، اما JCB فقط یک‌بار ترجمهٔ آن را از شما می‌خواهد.

---

## 2. Translating Shared Strings Across Components
## ۲. ترجمهٔ رشته‌های مشترک در کامپوننت‌ها

[00:02:36](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m36s)

Common words like `Back`, `Cancel`, or `Close` appear across multiple components.
JCB automatically reuses their translations globally, so once translated, they apply everywhere.
واژه‌های رایجی مانند `Back`، `Cancel`، یا `Close` در چندین کامپوننت ظاهر می‌شوند.
JCB ترجمه‌های آن‌ها را به‌طور خودکار در سراسر سیستم دوباره استفاده می‌کند، بنابراین پس از ترجمه، همه‌جا اعمال می‌شوند.

---

## 3. How JCB Populates the Translation Strings
## ۳. نحوهٔ پر کردن رشته‌های ترجمه توسط JCB

[00:03:26](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m26s)

When compiling your component:
هنگام کامپایل کامپوننت شما:

* JCB gathers English strings from **fields**, **site views**, and **admin views**.
* JCB رشته‌های انگلیسی را از **فیلدها**، **ویوهای سایت**، و **ویوهای ادمین**. گردآوری می‌کند
* These are dynamically populated in the **Language Translations** area.
* این رشته‌ها به‌صورت پویا در بخش **ترجمه‌های زبان** قرار می‌گیرند.
* You do not need to manually click "New" - the compiler handles it.
* نیازی نیست به‌صورت دستی روی "New" کلیک کنید - کامپایلر این کار را انجام می‌دهد.

**Pro Tip:** If you run the compiler once and then revisit "Language Translations," you'll see all strings listed, ready for translation.
**نکته حرفه‌ای:** اگر کامپایلر را یک بار اجرا کنید و سپس دوباره به "ترجمه‌های زبان،" سر بزنید' خواهید دید که همه رشته‌ها فهرست شده‌اند، و برای ترجمه آماده هستند.

---

## 4. Editing and Managing Strings
## ۴. ویرایش و مدیریت رشته‌ها

[00:05:34](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m34s)

If you need to change a string, **edit it at its source**:
اگر لازم است رشته‌ای را تغییر دهید، **آن را در منبعش ویرایش کنید**:

* Go to the **Field**, **Admin View**, or **Site View** where the string was created.
* به **فیلد**، **ویوی مدیریتی**، یا **ویوی سایت** بروید جایی که رشته ایجاد شده است.
* Update the English string (e.g., changing "Demo" to "Demoo").
* رشته انگلیسی را به‌روزرسانی کنید (مثلاً..، با تغییر "Demo" به "Demoo").
* Recompile your component.
* کامپوننت خود را دوباره کامپایل کنید.
* The old string will be automatically removed, and the new one will appear in Language Translations.
* رشتهٔ قدیمی به‌طور خودکار حذف می‌شود، و رشتهٔ جدید در ترجمه‌های زبان نمایش داده می‌شود.

---

## 5. Setting Up Languages
## ۵. راه‌اندازی زبان‌ها

[00:07:23](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m23s)

You must first create the language(s) you want to translate into:
ابتدا باید زبان(هایی) را که می‌خواهید به آن‌ها ترجمه کنید ایجاد کنید:

1. Go to **Languages** in JCB.
1. در JCB به **Languages** بروید.
2. Click **New**.
2. روی **New** کلیک کنید.
3. Enter the **Language Name** (e.g., Afrikaans) and **Tag** (e.g., `af-ZA`).
3. وارد کنید **نام زبان** (e.g.، Afrikaans) و **برچسب** (e.g.، `af-ZA`).
4. Save and publish it.
4. آن را ذخیره و منتشر کنید.

If you're unsure of the correct language tag, visit [Joomla's translation page](https://community.joomla.org/translations.html) to find the proper code (e.g., `nl-NL` for Dutch).
اگر' درباره برچسب زبان درست مطمئن نیستید، به [صفحه ترجمه' جوملا](https://community.joomla.org/translations.html) مراجعه کنید تا کد مناسب را پیدا کنید (برای مثال. .، `nl-NL` برای هلندی).

---

## 6. Adding Translations
## ۶. افزودن ترجمه‌ها

[00:09:31](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m31s)

To translate a string:
برای ترجمهٔ یک رشته:

1. Open **Language Translations**.
1. **Language Translations** را باز کنید.
2. Select the English string (e.g., "Author").
2. رشته انگلیسی را انتخاب کنید (مثلاً..، "Author").
3. Choose your target **Language** (e.g., Afrikaans).
3. زبان مقصد را انتخاب کنید **زبان** (مثلاً..، Afrikaans).
4. Enter the translated value (e.g., "Outeur").
4. مقدار ترجمه‌شده را وارد کنید (مثلاً..، "Outeur").
5. Save and close.
5. ذخیره کنید و ببندید.

From now on, every instance of "Author" will use the Afrikaans translation automatically.
از این پس، هر نمونه از "Author" به‌طور خودکار از ترجمهٔ آفریکانس استفاده می‌کند.

---

## 7. New Feature - Translation via Excel
## ۷. قابلیت جدید - ترجمه از طریق Excel

[00:10:51](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h10m51s)

You can now **export and import translations** through Excel for easier collaboration.
اکنون می‌توانید برای همکاری آسان‌تر ترجمه‌ها را از طریق Excel **برون‌بری و درون‌ریزی کنید**.

### Exporting Strings:
### برون‌بری رشته‌ها:

1. Go to **Language Translations**.
1. به **Language Translations** بروید.
2. Select the strings you want to translate.
2. رشته‌هایی را که می‌خواهید ترجمه کنید انتخاب کنید.
3. Click **Export Data**.
3. روی **Export Data** کلیک کنید.
4. Save the generated Excel file.
4. فایل Excel ایجادشده را ذخیره کنید.

The file includes:
فایل شامل موارد زیر است:

* **IDs**
* **شناسه‌ها**
* **English strings**
* **رشته‌های انگلیسی**
* **Language tags**
* **برچسب‌های زبان**
* **Current translations**
* **ترجمه‌های فعلی**

You can send this file to a translator who fills in the translations per language column.
می‌توانید این فایل را برای مترجمی بفرستید تا ترجمه‌ها را در ستون هر زبان وارد کند.

---

## 8. Importing Translated Spreadsheets
## ۸. درون‌ریزی صفحه‌گسترده‌های ترجمه‌شده

[00:12:13](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m13s)

When importing:
هنگام درون‌ریزی:

* Ensure the top header matches the **language tag** (e.g., `af-ZA`).
* مطمئن شوید سربرگ بالایی با **برچسب زبان** مطابقت دارد (مثلاً..، `af-ZA`).
* The corresponding language must already exist in JCB.
* زبان مربوطه باید از قبل در JCB وجود داشته باشد.
* **Do not modify the English strings** - JCB matches by both **ID** and **string**.
* **رشته‌های انگلیسی را تغییر ندهید** - JCB بر اساس **شناسه** و **رشته** تطبیق می‌دهد.

### Import Steps:
### مراحل درون‌ریزی:

1. Click **Import Data**.
1. روی **Import Data** کلیک کنید.
2. Choose and upload the Excel file.
2. فایل Excel را انتخاب و بارگذاری کنید.
3. JCB will automatically map spreadsheet columns to database fields.
3. JCB ستون‌های صفحه‌گسترده را به‌طور خودکار با فیلدهای دیتابیس تطبیق می‌دهد.
4. Review and confirm the import.
4. درون‌ریزی را بررسی و تأیید کنید.

If you have multiple languages but only wish to import one, add the column header **"Ignore This Column"** above the ones to skip.
اگر چندین زبان دارید اما می‌خواهید فقط یکی را درون‌ریزی کنید، سرستون **"Ignore This Column"** را بالای ستون‌هایی که باید نادیده گرفته شوند اضافه کنید.

**Note:** If JCB cannot match an English string (due to changes), that line will be ignored.
**توجه:** اگر JCB نتواند رشتهٔ انگلیسی را تطبیق دهد (به‌دلیل تغییرات)، آن سطر نادیده گرفته می‌شود.

---

## 9. Troubleshooting Import Errors
## ۹. عیب‌یابی خطاهای درون‌ریزی

[00:14:06](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h14m06s)

If the import halts due to a mismatch or format issue, JCB will skip the problematic entries.
Later versions include fixes for smoother importing.
اگر درون‌ریزی به‌دلیل عدم تطابق یا مشکل قالب متوقف شود، JCB ورودی‌های مشکل‌دار را نادیده می‌گیرد.
نسخه‌های بعدی شامل اصلاحاتی برای روان‌تر شدن درون‌ریزی هستند.

After successful import:
پس از درون‌ریزی موفق:

* Translations are automatically linked to their strings.
* ترجمه‌ها به‌طور خودکار به رشته‌های مربوطه پیوند داده می‌شوند.
* Changes appear immediately in the **Language Translations** view.
* تغییرات بلافاصله در ویوی **Language Translations** ظاهر می‌شوند.

---

## 10. Automatic Language Inclusion
## ۱۰. افزودن خودکار زبان

[00:15:38](https://www.youtube.com/watch?v=q5NwKGnOHoQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h15m38s)

If **more than 50%** of a component's strings have been translated, JCB automatically adds that language to the compiled component.
اگر **بیش از 50%** از رشته‌های یک کامپوننت' ترجمه شده باشند، JCB آن زبان را به‌طور خودکار به کامپوننت کامپایل‌شده اضافه می‌کند.

You can adjust this threshold:
می‌توانید این آستانه را تنظیم کنید:

1. Open **JCB → Options**.
1. **گزینه‌های JCB → را** باز کنید.
2. Under **Add Language**, modify the **translation percentage** threshold.
2. در بخش **افزودن زبان**، آستانه **درصد ترجمه** را تغییر دهید.
3. Save changes.
3. تغییرات را ذخیره کنید.

This ensures that only sufficiently translated languages are included in builds.
این کار تضمین می‌کند که فقط زبان‌هایی که به‌اندازه کافی ترجمه شده‌اند در ساخت‌ها گنجانده شوند.

---

## 11. Summary
## ۱۱. خلاصه

This new **Excel-based translation workflow** dramatically simplifies managing multilingual Joomla components:
این جریان کاری ترجمهٔ مبتنی بر **Excel- جدید** مدیریت کامپوننت‌های چندزبانهٔ جوملا را به‌طور چشمگیری ساده می‌کند:

* Export your strings easily.
* رشته‌هایتان را به‌راحتی صادر کنید.
* Send to translators in Excel.
* آن‌ها را در Excel برای مترجمان بفرستید.
* Import translations in seconds.
* ترجمه‌ها را در چند ثانیه وارد کنید.
* Automatically synchronize across all components.
* ترجمه‌ها را به‌طور خودکار در همهٔ کامپوننت‌ها همگام‌سازی کنید.

You only need to translate each unique string once - JCB takes care of everything else dynamically.
فقط کافی است هر رشتهٔ یکتا را یک‌بار ترجمه کنید - JCB بقیهٔ کارها را به‌صورت پویا انجام می‌دهد.

---
