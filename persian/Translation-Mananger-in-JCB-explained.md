# Translation Manager in Joomla Component Builder (JCB)
# مدیریت ترجمه در جوملا کامپوننت بیلدر (JCB)

> **Video Reference:** [Translation Manager in JCB Explained](https://www.youtube.com/watch?v=zzAcVkn_cWU)
> (*Timestamps included throughout this documentation link directly to video sections.*)
> **مرجع ویدیو:** [مدیر ترجمه در JCB توضیح داده شده است](https://www.youtube.com/watch?v=zzAcVkn_cWU)
> (*زمان‌نماهای موجود در سراسر این مستندات مستقیماً به بخش‌های ویدیو پیوند دارند.*)

---

## Overview
## مرور

Joomla Component Builder (JCB) now includes a **powerful translation management system** that allows developers to automatically extract, manage, and maintain multilingual strings from their components.
This enhancement was developed collaboratively by contributors and integrated into the JCB core to ensure stability and long-term maintainability.
جوملا کامپوننت بیلدر (JCB) اکنون شامل یک **سیستم قدرتمند مدیریت ترجمه** است که به توسعه‌دهندگان امکان می‌دهد رشته‌های چندزبانه را از کامپوننت‌های خود به‌طور خودکار استخراج، مدیریت، و نگهداری کنند.
این بهبود با همکاری مشارکت‌کنندگان توسعه داده شد و برای اطمینان از پایداری و نگه‌داری بلند-مدت در هسته JCB ادغام شد.

JCB automatically handles:
JCB به‌طور خودکار این موارد را مدیریت می‌کند:

* English language file generation
* تولید فایل زبان انگلیسی
* Extraction of `JText` placeholders from code, templates, and XML
* استخراج `JText` پلیس هولدرها از کد، قالب‌ها، و XML
* Management of translations for multiple languages
* مدیریت ترجمه‌ها برای چندین زبان
* Purging of unused strings
* پاک‌سازی رشته‌های استفاده‌نشده
* Import/export for collaboration with translation teams
* وارد/سازی و صادر کردن برای همکاری با تیم‌های ترجمه

---

## 1. Automatic English Language File Generation
## ۱. تولید خودکار فایل زبان انگلیسی

[00:00:49](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=49s)

JCB is built as an English-first component builder. Whenever you define **fields, templates, or views**, JCB automatically detects and extracts **translatable text**.
JCB به‌عنوان یک سازندهٔ کامپوننت انگلیسی-محور ساخته شده است. هر زمان که **فیلدها، قالب‌ها، یا ویوها را تعریف کنید**، JCB به‌طور خودکار **متن قابل‌ترجمه**. را شناسایی و استخراج می‌کند

### How It Works
### نحوه کار

When creating a field, certain text areas-such as labels or descriptions-can be marked as *translatable*.
If you add a description like:
هنگام ایجاد یک فیلد، برخی نواحی متنی-مانند برچسب‌ها یا توضیحات-را می‌توان به‌عنوان *قابل‌ترجمه* علامت‌گذاری کرد.
اگر توضیحی مانند این اضافه کنید:

```xml
<field
    name="acronym"
    type="text"
    label="Enter Acronym"
    description="Enter a short acronym"
/>
```

JCB automatically converts `"Enter a short acronym"` into a **language placeholder** (e.g., `COM_EXAMPLE_FIELD_ACRONYM_DESC`) and adds it to the `en-GB` language file.
JCB به‌طور خودکار `"Enter a short acronym"` را به یک **پلیس هولدر زبان** تبدیل می‌کند (برای.مثال.، `COM_EXAMPLE_FIELD_ACRONYM_DESC`) و آن را به فایل زبان `en-GB` اضافه می‌کند.

This happens throughout the compiler-for admin views, site views, and templates-ensuring that all visible text can be translated later.
این فرایند در سراسر کامپایلر انجام می‌شود-برای ویوهای ادمین، ویوهای سایت، و قالب‌ها-تا اطمینان حاصل شود که همه متن‌های قابل‌مشاهده را می‌توان بعداً ترجمه کرد.

---

## 2. Placeholder Conversion with `JText`
## ۲. تبدیل پلیس هولدر با `JText`

[00:01:25](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=85s)

In templates and layouts, whenever you wrap text in a `JText` call, like:
در قالب‌ها و لایه‌ها، هرگاه متنی را در یک فراخوانی `JText` بگنجانید، مانند:

```php
<?php echo JText::_('COM_EXAMPLE_HELLO_WORLD'); ?>
```

JCB's parser automatically captures the English string and ensures it's added to the correct `en-GB` file during compilation.
پارسر JCB' به‌طور خودکار رشته انگلیسی را ثبت می‌کند و اطمینان می‌دهد که' هنگام کامپایل به فایل `en-GB` درست افزوده شود.

**Tip:** You do not need to manually maintain English language files - JCB compiles and updates them for you.
**نکته:** نیازی نیست فایل‌های زبان انگلیسی را به‌صورت دستی نگه‌داری کنید - JCB آن‌ها را برای شما کامپایل و به‌روزرسانی می‌کند.

---

## 3. Adding Additional Languages
## ۳. افزودن زبان‌های بیشتر

[00:02:43](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=163s)

Developers requested multi-language support so that JCB can compile multiple translation files.
Now you can define **multiple language tags** (e.g., `fr-FR`, `de-DE`, `es-ES`) and JCB will generate separate `.ini` files automatically.
توسعه‌دهندگان درخواست پشتیبانی چندزبانه کردند تا JCB بتواند چندین فایل ترجمه را کامپایل کند-.
اکنون می‌توانید **چندین برچسب زبان** (e.g.، `fr-FR`، `de-DE`، `es-ES`) را تعریف کنید و JCB به‌طور خودکار فایل‌های جداگانهٔ `.ini` را تولید می‌کند.

### Steps:
### مراحل:

1. Open the **Translation Manager** tab.
1. زبانه **Translation Manager** را باز کنید.
2. Click **New Language**.
2. روی **New Language** کلیک کنید.
3. Enter:
3. وارد کنید:

   * **Language Tag** (e.g., `fr-FR`)
   * **برچسب زبان** (برای.مثال.، `fr-FR`)
   * **Language Name** (e.g., French)
   * **نام زبان** (برای.مثال.، فرانسوی)
4. JCB will use Joomla's naming conventions for prefixes (links to reference may be added later).
4. JCB از قراردادهای نام‌گذاری جوملا' برای پیشوندها استفاده می‌کند (ممکن است پیوندهای ارجاع بعداً اضافه شوند).
5. On compile, all strings are extracted into the `en-GB` file and then translated versions are created based on your database entries.
5. هنگام کامپایل، همه رشته‌ها در فایل `en-GB` استخراج می‌شوند و سپس نسخه‌های ترجمه‌شده بر اساس ورودی‌های دیتابیس شما ایجاد می‌شوند.

---

## 4. Internal Code Flow for Language Extraction
## ۴. جریان داخلی کد برای استخراج زبان

[00:03:50](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=230s)

The main logic resides in the `a_Get.php` class, in a function called `setLangStrings()`.
منطق اصلی در کلاس `a_Get.php`، در تابعی به نام `setLangStrings()` قرار دارد.

### Key Process:
### فرایند اصلی:

* Gathers all potential language strings (`sprintf`, `JText`, etc.)
* همه رشته‌های زبانی بالقوه را گردآوری می‌کند (`sprintf`، `JText`، و غیره.)
* Converts them into a standardized array of language entries
* آن‌ها را به آرایه‌ای استاندارد از ورودی‌های زبان تبدیل می‌کند
* Builds a master `langContent` array categorized by area:
* یک آرایهٔ اصلی `langContent` ایجاد می‌کند که بر اساس بخش دسته‌بندی شده است:

  * `admin`
  * `site`
  * `system`
  * `both`

At compilation, JCB places each language key/value pair into the proper file for the correct context.
هنگام کامپایل، JCB هر جفت کلید/مقدار زبان را در فایل مناسب و برای زمینهٔ درست قرار می‌دهد.

---

## 5. Adding Strings to Language Files
## ۵. افزودن رشته‌ها به فایل‌های زبان

[00:06:04](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=364s)

When compilation reaches the final stage:
هنگامی که کامپایل به مرحلهٔ نهایی می‌رسد:

* `setLangAdmin`, `setLangSite`, and `setLangSys` functions in the **Interpreter** handle the file creation.
* `setLangAdmin`، `setLangSite`، و تابع‌های `setLangSys` در **Interpreter** ایجاد فایل را مدیریت می‌کنند.
* Each area (admin/site/system) receives its corresponding `en-GB` `.ini` file.
* هر بخش (admin/site/system) فایل `en-GB` `.ini` مربوط به خود را دریافت می‌کند.
* All default and dynamically generated strings are added.
* همهٔ رشته‌های پیش‌فرض و تولیدشده به‌صورت پویا افزوده می‌شوند.

This ensures that no hardcoded language strings are lost during component compilation.
این کار تضمین می‌کند که هیچ رشتهٔ زبانی hardcoded در حین کامپایل کامپوننت از بین نرود.

---

## 6. Multi-Language String Implementation
## ۶. پیاده‌سازی رشته‌های چند-زبانه

[00:07:09](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=429s)

The multi-language system checks the database for existing English strings and determines whether translations already exist.
سیستم چند-زبانه پایگاه داده را برای یافتن رشته‌های انگلیسی موجود بررسی می‌کند و تعیین می‌کند آیا ترجمه‌ها از قبل وجود دارند یا خیر.

### Process Summary:
### خلاصهٔ فرایند:

1. JCB compiles the component and gathers all English strings.
1. JCB کامپوننت را کامپایل می‌کند و همهٔ رشته‌های انگلیسی را گردآوری می‌کند.
2. It checks the **Translation Database Table**:
2. جدول **Translation Database Table** را بررسی می‌کند:

   * If a string exists, translations are retrieved.
   * اگر رشته‌ای وجود داشته باشد، ترجمه‌ها بازیابی می‌شوند.
   * If new, the string is inserted as an English entry.
   * اگر رشته جدید باشد، به‌عنوان ورودی انگلیسی درج می‌شود.
3. Translations are grouped by:
3. ترجمه‌ها بر اساس موارد زیر گروه‌بندی می‌شوند:

   * Language tag
   * برچسب زبان
   * Component area
   * بخش کامپوننت
4. The `getMultipleLangStrings`, `setLangPlaceholders`, and `purgeLanguageStrings` methods perform this work.
4. متدهای `getMultipleLangStrings`، `setLangPlaceholders`، و `purgeLanguageStrings` این کار را انجام می‌دهند.

These functions reside in `a_Get.php` (open-source).
این تابع‌ها در `a_Get.php` (متن-باز). قرار دارند

---

## 7. Reintegrating Translations During Compilation
## ۷. ادغام دوبارهٔ ترجمه‌ها هنگام کامپایل

[00:09:13](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=553s)

After fetching translations, JCB injects them back into the compiled component.
During build, each string is evaluated and merged into the `.ini` files corresponding to its target language.
پس از دریافت ترجمه‌ها، JCB آن‌ها را دوباره به کامپوننت کامپایل‌شده تزریق می‌کند.
هنگام ساخت، هر رشته ارزیابی و در فایل‌های `.ini` مربوط به زبان مقصد آن ادغام می‌شود.

You can see this in action by compiling any component (e.g., "Document Manager").
JCB will automatically:
با کامپایل هر کامپوننتی (م.ث.، "Document Manager").
می‌توانید این قابلیت را در عمل ببینید JCB به‌طور خودکار:

* Collect all English strings
* همهٔ رشته‌های انگلیسی را گردآوری می‌کند
* Match translations from the database
* ترجمه‌ها را با دیتابیس تطبیق می‌دهد
* Generate translated language files per language
* برای هر زبان فایل‌های زبان ترجمه‌شده ایجاد می‌کند

---

## 8. Purging Unused Strings
## ۸. پاک‌سازی رشته‌های استفاده‌نشده

[00:10:05](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=605s)

When field names or descriptions change, some old strings may no longer be needed.
JCB uses a **smart purge mechanism** to manage this.
وقتی نام فیلدها یا توضیحات تغییر می‌کنند، ممکن است دیگر نیازی به برخی رشته‌های قدیمی نباشد.
JCB از **سازوکار پاک‌سازی هوشمند** برای مدیریت این مورد استفاده می‌کند.

### How Purging Works
### نحوهٔ کار پاک‌سازی

1. JCB detects unused strings during compilation.
1. JCB رشته‌های استفاده‌نشده را هنگام کامپایل شناسایی می‌کند.
2. It checks if other components still reference them.
2. بررسی می‌کند که آیا کامپوننت‌های دیگر هنوز به آن‌ها ارجاع می‌دهند یا خیر.

   * ✅ If another component uses it → string is kept.
   * ✅ اگر کامپوننت دیگری از آن استفاده کند → رشته نگه داشته می‌شود.
   * ❌ If unused anywhere:
   * ❌ اگر در هیچ‌جا استفاده نشود:

     * If translated → moved to **Archived** state.
     * اگر ترجمه شده باشد → به وضعیت **Archived** منتقل می‌شود.
     * If not translated → deleted.
     * اگر ترجمه نشده باشد → حذف می‌شود.

This preserves valuable translation work while cleaning up obsolete entries.
این کار ضمن پاک‌سازی ورودی‌های منسوخ از کار ارزشمند ترجمه محافظت می‌کند.

---

## 9. Translation Tab in Component View
## ۹. زبانهٔ ترجمه در نمای کامپوننت

[00:12:14](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=734s)

Each component in JCB now includes a **Translation tab** under its settings.
اکنون هر کامپوننت در JCB دارای یک **زبانهٔ Translation** در تنظیمات خود است.

### Features:
### قابلیت‌ها:

* Displays all English strings related to that component.
* همهٔ رشته‌های انگلیسی مرتبط با آن کامپوننت را نمایش می‌دهد.
* Shows whether a translation exists.
* نشان می‌دهد که آیا ترجمه‌ای وجود دارد یا خیر.
* Lists how many components use each string.
* تعداد کامپوننت‌هایی را که از هر رشته استفاده می‌کنند فهرست می‌کند.
* Allows viewing but not editing English source strings.
* امکان مشاهدهٔ رشته‌های منبع انگلیسی را می‌دهد اما امکان ویرایش آن‌ها را نمی‌دهد.
* Enables adding or editing translations in any number of languages.
* امکان افزودن یا ویرایش ترجمه‌ها به هر تعداد زبان را فراهم می‌کند.

Once saved, the translations automatically propagate to all linked components.
پس از ذخیره، ترجمه‌ها به‌طور خودکار به همهٔ کامپوننت‌های پیوندشده منتقل می‌شوند.

---

## 10. Accessing Translation Data
## ۱۰. دسترسی به داده‌های ترجمه

### A. Via Component
### الف. از طریق کامپوننت

[00:13:21](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=801s)

Each component's Translation tab lets you:
زبانه ترجمه هر کامپوننت' به شما امکان می‌دهد:

* View component-specific strings.
* رشته‌های ویژه- هر کامپوننت را مشاهده کنید.
* Import/export translation sets for collaboration.
* مجموعه‌های ترجمه را برای همکاری وارد/ یا صادر کنید.

  * Useful for sending language packs to translators.
  * برای ارسال بسته‌های زبانی به مترجمان مفید است.
  * Returned translated files can be imported and automatically linked.
  * فایل‌های ترجمه‌شدهٔ برگشتی را می‌توان وارد کرد تا به‌طور خودکار پیوند داده شوند.

*(This feature is under ongoing development.)*
*(این قابلیت همچنان در دست توسعه است.)*

### B. Via Global "Language Translations"
### ب. از طریق "Language Translations" سراسری

[00:14:03](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=843s)

Alternatively, open **Components → Language Translations** to manage **all component strings together**.
همچنین، برای مدیریت **همهٔ رشته‌های کامپوننت با هم** **کامپوننت‌ها → ترجمه‌های زبان** را باز کنید.

* Displays thousands of entries efficiently (even 8000+ lines).
* هزاران ورودی را به‌صورت کارآمد نمایش می‌دهد (حتی 8000+ خط).
* Supports filtering by active/archived status.
* از فیلترکردن بر اساس وضعیت فعال/بایگانی‌شده پشتیبانی می‌کند.
* Enables bulk management of translations across components.
* مدیریت گروهی ترجمه‌ها را در کامپوننت‌ها امکان‌پذیر می‌کند.

---

## 11. Community Translation Sharing
## ۱۱. اشتراک‌گذاری ترجمه‌های جامعه

[00:15:15](https://www.youtube.com/watch?v=zzAcVkn_cWU&t=915s)

A future enhancement under consideration is a **community translation exchange**, allowing users to:
یکی از بهبودهای آینده که در دست بررسی است امکان **تبادل ترجمه در جامعه**، است که به کاربران امکان می‌دهد:

* Push English strings to a shared repository.
* رشته‌های انگلیسی را به یک مخزن مشترک ارسال کنند.
* Pull existing translations for reuse.
* ترجمه‌های موجود را برای استفادهٔ مجدد دریافت کنند.

Community input is encouraged - open suggestions and issues on [GitHub](https://github.com/vdm-io/Joomla-Component-Builder).
از مشارکت جامعه استقبال می‌شود - پیشنهادها و مشکلات را در [GitHub](https://github.com/vdm-io/Joomla-Component-Builder) مطرح کنید.

---

## Pro Tips
## نکته‌های حرفه‌ای

* Always mark UI text as translatable when defining fields or writing templates.
* هنگام تعریف فیلدها یا نوشتن قالب‌ها همیشه متن رابط کاربری را به‌عنوان قابل ترجمه علامت‌گذاری کنید.
* Use consistent and descriptive placeholder keys (e.g., `COM_YOURCOMPONENT_FIELD_LABEL`).
* از کلیدهای پلیس هولدر سازگار و توصیفی استفاده کنید (م.ث.، `COM_YOURCOMPONENT_FIELD_LABEL`).
* Regularly check the Translation tab for new or missing strings.
* برای یافتن رشته‌های جدید یا گمشده مرتباً زبانهٔ ترجمه را بررسی کنید.
* Before compiling large components, purge old strings to maintain efficiency.
* پیش از کامپایل کامپوننت‌های بزرگ، برای حفظ کارایی رشته‌های قدیمی را پاک کنید.
* Export translations before major updates for backup and collaboration.
* پیش از به‌روزرسانی‌های عمده برای پشتیبان‌گیری و همکاری از ترجمه‌ها خروجی بگیرید.

---

## Summary of Key JCB Classes & Methods
## مروری بر کلاس‌ها و متدهای کلیدی JCB &

| Class       | Key Functions                                                      | Purpose                                  |
| ----------- | ------------------------------------------------------------------ | ---------------------------------------- |
| `a_Get.php` | `setLangStrings`, `getMultipleLangStrings`, `purgeLanguageStrings` | Extract and manage multilingual strings  |
| Interpreter | `setLangAdmin`, `setLangSite`, `setLangSys`                        | Write strings to respective `.ini` files |
| Infusion    | Merges default and dynamic language data                           | Final compilation of translation files   |
| کلاس       | توابع کلیدی                                                      | هدف                                  |
| ----------- | ------------------------------------------------------------------ | ---------------------------------------- |
| `a_Get.php` | `setLangStrings`، `getMultipleLangStrings`، `purgeLanguageStrings` | استخراج و مدیریت رشته‌های چندزبانه  |
| مفسر | `setLangAdmin`، `setLangSite`، `setLangSys`                        | نوشتن رشته‌ها در فایل‌های `.ini` مربوطه |
| Infusion    | ادغام داده‌های زبان پیش‌فرض و پویا                           | کامپایل نهایی فایل‌های ترجمه   |

---

## Final Thoughts
## حرف پایانی

The **Translation Manager** in Joomla Component Builder automates one of the most time-consuming parts of multilingual component development.
By centralizing all translation logic, string detection, and purging within JCB, developers can focus on functionality while maintaining fully translatable extensions.
**مدیر ترجمه** در جوملا کامپوننت بیلدر یکی از زمان‌-برترین بخش‌های توسعه کامپوننت‌های چندزبانه را خودکار می‌کند.
با متمرکز کردن همه منطق ترجمه،، شناسایی رشته‌ها، و پاک‌سازی در JCB توسعه‌دهندگان می‌توانند بر قابلیت‌ها تمرکز کنند و در عین حال افزونه‌هایی کاملاً ترجمه‌پذیر داشته باشند.

---
