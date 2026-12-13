# Advanced Fields - Joomla Component Builder (JCB)
# فیلدهای پیشرفته - جوملا کامپوننت بیلدر (JCB)

### [Video Tutorial](https://www.youtube.com/watch?v=VpzYbifqv0M&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
### [آموزش ویدیویی](https://www.youtube.com/watch?v=VpzYbifqv0M&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

(*Click the timestamps below to watch specific sections in the tutorial.*)
(*برای تماشای بخش‌های مشخصی از آموزش روی زمان‌های زیر کلیک کنید.*)

---

## Overview
## مرور

Joomla Component Builder (JCB) supports a variety of field types, including **basic**, **dynamic**, and **custom advanced fields**.
This guide focuses on **advanced fields**, explaining how to extend Joomla's field functionality by building custom PHP-driven fields, handling global parameters, repeatable field sets, and linking data dynamically across views.
جوملا کامپوننت بیلدر (JCB) از انواع مختلف فیلد پشتیبانی می‌کند، ازجمله **پایه**، **پویا**، و **فیلدهای پیشرفتهٔ سفارشی**.
این راهنما بر **فیلدهای پیشرفته**، تمرکز دارد و توضیح می‌دهد چگونه با ساخت فیلدهای مبتنی بر PHP سفارشی قابلیت‌های فیلد جوملا' را گسترش دهید-، پارامترهای سراسری را مدیریت کنید،، مجموعه‌فیلدهای تکرارشونده بسازید و داده‌ها را به‌صورت پویا در ویوها به هم پیوند دهید.

Advanced fields allow you to:
فیلدهای پیشرفته امکان می‌دهند:

* Dynamically populate options using PHP logic
* گزینه‌ها را با استفاده از منطق PHP به‌صورت پویا پر کنید
* Reference global component settings
* به تنظیمات سراسری کامپوننت ارجاع دهید
* Extend Joomla's default field types
* انواع پیش‌فرض فیلد جوملا' را گسترش دهید
* Create repeatable structures
* ساختارهای تکرارشونده ایجاد کنید
* Restrict or filter data dynamically (e.g., user or preacher lists)
* داده‌ها را به‌صورت پویا محدود یا فیلتر کنید (مثلاً..، فهرست کاربران یا واعظان)

---

## 1. Setting Up a Local Folder Field
## ۱. راه‌اندازی فیلد پوشه محلی

[00:00:38](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h00m38s)

### Purpose
### هدف

This field type dynamically lists files from a **local directory**, based on your component's global settings.
این نوع فیلد فایل‌های یک **پوشهٔ محلی**، را بر اساس تنظیمات سراسری کامپوننت' شما به‌صورت پویا فهرست می‌کند.

### Steps
### مراحل

1. Create a **custom field** in JCB and set its type to extend the `list` field.
1. در JCB یک **فیلد سفارشی** ایجاد کنید و نوع آن را برای گسترش فیلد `list` تنظیم کنید.

2. In the **XML field definition**, write custom PHP to:
2. در **تعریف فیلد XML**، PHP سفارشی بنویسید تا:

   * Read the folder path from your component's **global settings** (e.g., `localfolder`).
   * مسیر پوشه را از تنظیمات سراسری کامپوننتتان بخوانید مثلاً 's **global settings** (e.g.، `localfolder`).
   * Check if the folder exists; if not, create it using Joomla's `JFolder` class.
   * بررسی کنید که پوشه وجود دارد; در غیر این صورت، آن را با استفاده از Joomla's `JFolder` class. ایجاد کنید
   * Retrieve all file names and populate them into an **options array**.
   * همه نام‌های فایل را بازیابی کرده و آن‌ها را در یک **آرایه گزینه‌ها** قرار دهید.

3. Return this array to Joomla for rendering as a drop-down list.
3. این آرایه را به جوملا برگردانید تا به‌صورت فهرست کشویی رندر شود-.

```php
$options = [];
$files = JFolder::files($path);
foreach ($files as $file) {
    $options[] = JHtml::_('select.option', $file, $file);
}
return $options;
```

**Tip:**
When enabling **multiple selections**, ensure that the field is stored as `JSON`. JCB will automatically detect multiple values and store them correctly.
**نکته:**
هنگام فعال کردن **انتخاب‌های چندگانه**، مطمئن شوید که فیلد به‌صورت `JSON` ذخیره شود. JCB به‌طور خودکار چندین مقدار را تشخیص می‌دهد و آن‌ها را به‌درستی ذخیره می‌کند.

---

## 2. Building a "Sermon Preacher" Custom Field
## ۲. ساخت یک فیلد سفارشی "واعظ موعظه"

[00:05:32](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h05m32s)

This example demonstrates a field that displays a list of **preachers** from the `preachers` list view.
این مثال فیلدی را نشان می‌دهد که فهرستی از **واعظان** را از ویوی لیست `preachers` نمایش می‌دهد.

### Key Conventions
### قراردادهای کلیدی

* **Type name**: plural view name (e.g., `preachers`)
* **نام نوع**: نام ویو به‌صورت جمع (e.g.، `preachers`)
* **Editing name**: singular (e.g., `preacher`)
* **نام ویرایش**: مفرد (e.g.، `preacher`)
* **Multiple**: set to `false` (single selection)
* **چندگانه**: روی `false` تنظیم شود (انتخاب تکی)
* Use a descriptive **label** and **tooltip** for user clarity.
* برای شفافیت کاربران از **برچسب** و **راهنمای ابزار** توصیفی استفاده کنید.

---

## 3. Understanding `JFormField` Extensions
## ۳. آشنایی با افزونه‌های `JFormField`

[00:07:02](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h07m02s)

Custom fields in JCB typically **extend Joomla's native `JFormField` classes** such as:
فیلدهای سفارشی در JCB معمولاً **کلاس‌های بومی' جوملا را `JFormField` گسترش می‌دهند** مانند:

* `JFormFieldList`
* `JFormFieldUser`
* `JFormFieldRadio`
* `JFormFieldCheckbox`

These are defined in **`administrator/components/com_componentbuilder/compiler/joomla_3`**.
You can explore or add new ones if your project requires unique behaviors.
این موارد در **`administrator/components/com_componentbuilder/compiler/joomla_3`** تعریف شده‌اند.
اگر پروژه شما به رفتارهای منحصربه‌فرد نیاز دارد می‌توانید آن‌ها را بررسی کنید یا موارد جدیدی بیفزایید.

---

## 4. Extending List Fields Dynamically
## ۴. گسترش پویای فیلدهای لیست

[00:09:16](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h09m16s)

When targeting data from another table (e.g., `preachers`), use placeholders to make your component **name-agnostic**.
هنگام هدف‌گیری داده‌ها از جدول دیگری (e.g.، `preachers`)، از پلیس هولدرها استفاده کنید تا کامپوننت شما **نام-مستقل باشد**.

### Placeholder Syntax
### نحو پلیس هولدر

* `###component###` → replaced by the actual component name during compilation.
* `###component###` → هنگام کامپایل با نام واقعی کامپوننت جایگزین می‌شود.
* Always use **lowercase view names**.
* همیشه از **نام‌های ویو با حروف کوچک** استفاده کنید.
* Use **key** (stored in DB) and **value** (displayed in UI) fields properly.
* از فیلدهای **key** (ذخیره‌شده در DB) و **value** (نمایش‌داده‌شده در UI) به‌درستی استفاده کنید.

### Example
### مثال

| Property    | Description                   |
| ----------- | ----------------------------- |
| Table       | `#__###component###_preacher` |
| Key Field   | `id`                          |
| Value Field | `name`                        |
| Field Name  | `preacher`                    |
| ویژگی    | توضیحات                   |
| ----------- | ----------------------------- |
| جدول       | `#__###component###_preacher` |
| فیلد کلید   | `id`                          |
| فیلد مقدار | `name`                        |
| نام فیلد  | `preacher`                    |

**Result:** When compiled, the list field dynamically shows all preachers for selection.
**نتیجه:** پس از کامپایل، فیلد فهرست به‌صورت پویا همه واعظان را برای انتخاب نمایش می‌دهد.

---

## 5. Adding Custom PHP in Field Definitions
## ۵. افزودن PHP سفارشی در تعریف‌های فیلد

[00:15:59](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h15m59s)

You can inject PHP directly in field definitions to fine-tune logic.
**Use single quotes only** inside your PHP to avoid escaping issues.
می‌توانید برای تنظیم دقیق منطق PHP را مستقیماً در تعریف فیلدها تزریق کنید-.
**در PHP خود فقط از نقل‌قول‌های تکی استفاده کنید** تا از مشکلات گریز جلوگیری شود.

```php
$options[] = array('value' => $file, 'text' => $file);
```

---

## 6. Compiling and Code Replacement
## ۶. کامپایل و جایگزینی کد

[00:16:51](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h16m51s)

When compiling, JCB replaces placeholders (like `###ID###`, `###name###`, and `###component###`) with actual component data.
This ensures reusable code across multiple components.
هنگام کامپایل، JCB پلیس هولدرها (مانند `###ID###`، `###name###`، و `###component###`) را با داده‌های واقعی کامپوننت جایگزین می‌کند.
این کار استفادهٔ مجدد از کد را در چندین کامپوننت ممکن می‌کند.

**Tip:**
You can inspect compiled files under:
**نکته:**
می‌توانید فایل‌های کامپایل‌شده را در این مسیر بررسی کنید:

```
administrator/components/com_componentbuilder/helpers/compiler
```

---

## 7. Dropbox File List - External Data Example
## ۷. فهرست فایل‌های Dropbox - مثال داده‌های خارجی

[00:22:31](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h22m31s)

Example of integrating a custom helper method (`getDropboxlinks`) to fetch data from external sources like Dropbox.
It dynamically builds a dropdown list based on retrieved links.
نمونه‌ای از یکپارچه‌سازی متد هلپر سفارشی (`getDropboxlinks`) برای دریافت داده از منابع خارجی مانند Dropbox.
این روش به‌صورت پویا فهرست کشویی‌ای بر اساس پیوندهای دریافت‌شده ایجاد می‌کند.

---

## 8. Component Helper Classes
## ۸. کلاس‌های هلپر کامپوننت

[00:23:32](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h23m32s)

Each JCB component includes **helper classes** located in:
هر کامپوننت JCB شامل **کلاس‌های هلپر** است که در این مسیر قرار دارند:

```
/administrator/helpers/
```

and
و

```
/site/helpers/
```

These can contain static functions used across custom fields.
این کلاس‌ها می‌توانند شامل توابع ایستایی باشند که در فیلدهای سفارشی استفاده می‌شوند.

Common built-in helper methods include:
متدهای هلپر رایجِ داخلی شامل-:

* `getVar()` and `getVars()` - Retrieve component variables.
* `getVar()` و `getVars()` - بازیابی متغیرهای کامپوننت.
* `isPublished()` - Check if an object is published.
* `isPublished()` - بررسی انتشار یک شیء.
* `jsonToString()` - Convert JSON objects to strings safely.
* `jsonToString()` - تبدیل ایمن اشیای JSON به رشته.

You can extend these helpers with your own logic.
می‌توانید این هلپرها را با منطق خود گسترش دهید.

---

## 9. Custom User Fields
## ۹. فیلدهای کاربری سفارشی

[00:31:02](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h31m02s)

### Purpose
### هدف

Display and filter Joomla users dynamically.
نمایش و فیلترکردن پویای کاربران جوملا.

### Features
### قابلیت‌ها

* Restrict users by **group** using global settings.
* محدودکردن کاربران بر اساس **گروه** با استفاده از تنظیمات سراسری.
* Exclude specific users already assigned to other records.
* حذف کاربران مشخصی که از قبل به رکوردهای دیگر اختصاص داده شده‌اند.
* Ensure **one record per user** logic using PHP inside `type_phpx`.
* اطمینان از منطق **یک رکورد برای هر کاربر** با استفاده از PHP درون `type_phpx`.

```php
$excluded = $this->getExcludedUsers();
$options = array_diff($allUsers, $excluded);
```

**Important:**
Define the group or restriction logic in your **Global Options**.
Access it in PHP using:
**مهم:**
منطق گروه یا محدودیت را در **گزینه‌های سراسری** خود تعریف کنید.
با استفاده از PHP به آن دسترسی پیدا کنید:

```php
$group = ComponentHelper::getParams('com_example')->get('user_group');
```

---

## 10. Naming Conventions
## ۱۰. قراردادهای نام‌گذاری

[00:38:08](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h38m08s)

When naming custom field types:
هنگام نام‌گذاری انواع فیلد سفارشی:

* **No underscores or spaces**
* **بدون زیرخط یا فاصله**
* Use only lowercase
* فقط از حروف کوچک استفاده کنید
* File names and field types must match
* نام فایل‌ها و انواع فیلد باید مطابقت داشته باشند

Example:
Field type `studentusers` → File name `studentusers.php`
مثال:
نوع فیلد `studentusers` → نام فایل `studentusers.php`

---

## 11. Repeatable Custom Fields
## ۱۱. فیلدهای سفارشی تکرارپذیر

[00:40:38](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h40m38s)

### Concept
### مفهوم

Repeatable fields are containers holding multiple sub-fields.
فیلدهای تکرارشونده محفظه‌هایی هستند که چندین زیر-فیلد. را در خود جای می‌دهند

### How to Create One
### نحوه ساخت

1. Create the fields you want to repeat.
1. فیلدهایی را که می‌خواهید تکرار شوند ایجاد کنید.
2. Note their **field IDs** from the right-hand column.
2. شناسه‌های فیلد آن‌ها را **از ستون** سمت راست- یادداشت کنید.
3. Add a new field of type **repeatable**, and list the IDs (comma-separated) in the **"Fields"** input.
3. یک فیلد جدید از نوع **تکرارشونده**، اضافه کنید و شناسه‌ها را (با ویرگول-جداشده) در ورودی **"فیلدها"** وارد کنید.

**Note:** You cannot nest repeatable fields, but you can include advanced custom fields inside them.
**توجه:** نمی‌توانید فیلدهای تکرارپذیر را تو در تو قرار دهید، اما می‌توانید فیلدهای سفارشی پیشرفته را درون آن‌ها بگنجانید.

---

## 12. Custom Icons for Buttons
## ۱۲. آیکون‌های سفارشی برای دکمه‌ها

[00:44:41](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h44m41s)

Use Joomla's [Icomoon font icons](https://docs.joomla.org/J3.x:Joomla_Standard_Icomoon_fonts) to customize buttons.
از آیکون‌های فونت Icomoon جوملا'[](https://docs.joomla.org/J3.x:Joomla_Standard_Icomoon_fonts) برای سفارشی‌سازی دکمه‌ها استفاده کنید.

Example:
مثال:

```xml
<field name="add" label="Add" icon="checkmark-circle" />
```

---

## 13. Radio Buttons in Repeatable Fields
## ۱۳. دکمه‌های رادیویی در فیلدهای تکرارشونده

[00:47:39](https://www.youtube.com/watch?v=VpzYbifqv0M&t=00h47m39s)

When using **radio buttons** in repeatable fields:
هنگام استفاده از **دکمه‌های رادیویی** در فیلدهای تکرارشونده:

* Remove the **CSS "button" class**.
* کلاس **CSS "button"** را حذف کنید.
* Use the **dot-style radio** (`Searchable Yes/No`) instead of button-style to avoid rendering issues.
* برای جلوگیری از مشکلات رندر به‌جای سبک دکمه از سبک دکمه رادیویی **نقطه‌ای-** (`Searchable Yes/No`) استفاده کنید-.

---

## Summary
## خلاصه

| Concept                   | Key Insight                                           |
| ------------------------- | ----------------------------------------------------- |
| **Custom Field Types**    | Extend Joomla's list fields for dynamic data          |
| **Global Integration**    | Access component-level settings using helpers         |
| **Repeatable Structures** | Combine multiple fields in one repeatable container   |
| **Dynamic PHP Logic**     | Populate dropdowns or filter data dynamically         |
| **Naming Rules**          | Lowercase, no underscores, consistent with view names |
| مفهوم                   | نکته کلیدی                                           |
| ------------------------- | ----------------------------------------------------- |
| **انواع فیلد سفارشی**    | فیلدهای لیست جوملا' را برای داده‌های پویا گسترش دهید          |
| **یکپارچه‌سازی سراسری**    | دسترسی به تنظیمات سطح کامپوننت- با استفاده از هلپرها         |
| **ساختارهای تکرارپذیر** | چندین فیلد را در یک ظرف تکرارپذیر ترکیب کنید   |
| **منطق پویای PHP**     | فهرست‌های کشویی را پر کنید یا داده‌ها را به‌صورت پویا فیلتر کنید         |
| **قواعد نام‌گذاری**          | حروف کوچک، بدون زیرخط، هماهنگ با نام‌های ویو |

---

### Final Notes
### یادداشت‌های پایانی

* Always **compile** your component after adding or editing custom fields.
* همیشه پس از افزودن یا ویرایش فیلدهای سفارشی کامپوننت خود را **کامپایل** کنید.
* Test your field logic by inspecting the compiled PHP files.
* منطق فیلد خود را با بررسی فایل‌های PHP کامپایل‌شده آزمایش کنید.
* Use JCB's placeholders (`###component###`) to maintain flexibility when renaming components.
* برای حفظ انعطاف‌پذیری هنگام تغییر نام کامپوننت‌ها از پلیس هولدرهای JCB'(`###component###`) استفاده کنید.
* For more examples or troubleshooting, refer to the JCB forums or GitHub discussions.
* برای نمونه‌های بیشتر یا عیب‌یابی، به انجمن‌های JCB یا گفتگوهای GitHub مراجعه کنید.

---
