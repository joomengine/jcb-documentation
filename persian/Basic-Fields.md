# Joomla Component Builder - Basic Fields
# جوملا کامپوننت بیلدر - فیلدهای پایه

### Tutorial Reference
### مرجع آموزش

[Video: Basic Fields](https://www.youtube.com/watch?v=9NO2rKnC6Ug&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
[ویدیو: فیلدهای پایه](https://www.youtube.com/watch?v=9NO2rKnC6Ug&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
---

## Overview
## مرور

[00:00:00](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=0s)

In this tutorial, we explore how to create **fields** in Joomla Component Builder (JCB).
Fields are fundamental to any component as they define the **data structure**, **form inputs**, and **database mappings** of your custom component. If you need a refresher on how much a single field controls—database schema, rendering, validation, ACL, and sharing—start with the [JCB Fields overview](./JCB-Fields.md) and then return here for the hands-on walkthrough.
در این آموزش، بررسی می‌کنیم که چگونه **فیلد**ها را در جوملا کامپوننت بیلدر (JCB). بسازیم
فیلدها برای هر کامپوننتی بنیادی هستند زیرا ساختار **داده**، **ورودی‌های فرم**، و **نگاشت‌های دیتابیس** کامپوننت سفارشی شما را تعریف می‌کنند. اگر می‌خواهید بدانید یک فیلد به‌تنهایی تا چه اندازه بر —طرح‌واره دیتابیس،، رندر،، اعتبارسنجی ACL و اشتراک‌گذاری— تأثیر می‌گذارد با [مرور فیلدهای JCB](./JCB-Fields.md) شروع کنید و سپس برای راهنمای گام‌به‌گام عملی به اینجا برگردید-.

There are two categories of fields in JCB:
در JCB دو دسته فیلد وجود دارد:

1. **Common (Basic) Field Types** - These are standard Joomla fields such as text, list, radio, editor, color, category, etc.
1. **انواع فیلد معمولی (پایه)** - این‌ها فیلدهای استاندارد جوملا مانند متن،، فهرست،، دکمه رادیویی،، ویرایشگر رنگ دسته‌بندی و غیره هستند.
2. **Advanced (Custom) Field Types** - These are specialized or dynamic fields that interact with other component data. These are covered in later tutorials after admin and site views are introduced.
2. **انواع فیلد پیشرفته (سفارشی)** - این‌ها فیلدهای تخصصی یا پویا هستند که با داده‌های دیگر کامپوننت تعامل دارند. این موارد در آموزش‌های بعدی پس از معرفی ویوهای ادمین و سایت پوشش داده می‌شوند.

> **Tip:** Before creating custom fields, it's important to understand how fields and views are connected within JCB.
> **نکته:** پیش از ایجاد فیلدهای سفارشی، درک نحوه ارتباط فیلدها و ویوها در JCB مهم است'.

---

## Creating a New Field Type (Text Field Example)
## ایجاد نوع فیلد جدید (نمونه فیلد متنی)

[00:01:04](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=64s)

To create a new field:
برای ایجاد فیلد جدید:

1. Go to **Joomla Administrator → Components → Component Builder → Fields**.
1. به **مدیریت جوملا → کامپوننت‌ها → کامپوننت بیلدر → فیلدها** بروید.
2. Click **New Field**.
2. روی **فیلد جدید** کلیک کنید.
3. Choose **Text** as your field type.
3. **متن** را به‌عنوان نوع فیلد انتخاب کنید.

Once selected, JCB will automatically load default field settings defined by the selected field type.
پس از انتخاب، JCB به‌طور خودکار تنظیمات پیش‌فرض فیلد را که برای نوع فیلد انتخاب‌شده تعریف شده‌اند بارگذاری می‌کند.

### Understanding MySQL Data Types
### آشنایی با انواع داده MySQL

[00:01:29](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=89s)

Each field corresponds to a MySQL column type, such as:
هر فیلد با یک نوع ستون MySQL مطابقت دارد، مانند:

* `VARCHAR`
* `TEXT`
* `MEDIUMTEXT`
* `LONGTEXT`

You can change these data types in JCB.
This flexibility allows developers to design more **complex and scalable** database structures.
می‌توانید این نوع‌های داده را در JCB تغییر دهید.
این انعطاف‌پذیری به توسعه‌دهندگان امکان می‌دهد ساختارهای دیتابیس **پیچیده‌تر و مقیاس‌پذیرتر** طراحی کنند.

> **Note:** This feature is meant for developers with SQL experience. JCB empowers advanced customization rather than limiting you to "no-code" constraints.
> **توجه:**این قابلیت برای توسعه‌دهندگانی در نظر گرفته شده است که تجربهٔ SQL دارند. JCB به‌جای محدودکردن شما به محدودیت‌های "no-code" سفارشی‌سازی پیشرفته را ممکن می‌سازد.

---

## Database Index and Null Options
## گزینه‌های نمایه و تهی بودن دیتابیس

[00:03:15](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=195s)

Each field can have:
هر فیلد می‌تواند شامل موارد زیر باشد:

* **Length:** Character limit for the field.
* **طول:** محدودیت نویسه برای فیلد.
* **Default Value:** Predefined value if no data is entered.
* **مقدار پیش‌فرض:** مقداری از پیش تعریف‌شده که در صورت وارد نشدن داده استفاده می‌شود.
* **Index Type:** `KEY` or `UNIQUE KEY`.
* **نوع نمایه:** `KEY` یا `UNIQUE KEY`.

> Setting a field as **Unique** means no duplicate values can exist in that column.
> Joomla usually manages uniqueness (for example, in aliases), so this is rarely needed.
> تنظیم یک فیلد به‌صورت **Unique** یعنی هیچ مقدار تکراری نمی‌تواند در آن ستون وجود داشته باشد.
> جوملا معمولاً یکتایی را مدیریت می‌کند (برای مثال، در نام‌های مستعار)، بنابراین به‌ندرت به این گزینه نیاز است.

The **Null Switch** determines whether the database column can be empty.
**کلید تغییر Null** تعیین می‌کند که ستون دیتابیس می‌تواند خالی باشد یا نه.

---

## Store Method (Default, JSON, Base64, Encryption)
## روش ذخیره‌سازی (پیش‌فرض، JSON، Base64، رمزگذاری)

[00:04:28](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=268s)

The **store method** defines how data is stored in the database:
**روش ذخیره‌سازی** تعیین می‌کند داده‌ها چگونه در دیتابیس ذخیره شوند:

* **Default:** Standard method for most fields.
* **پیش‌فرض:** روش استاندارد برای بیشتر فیلدها.
* **JSON:** Used for storing arrays (e.g., multiple selections in list fields or checkboxes).
* **JSON:** برای ذخیرهٔ آرایه‌ها استفاده می‌شود (e.g.، انتخاب‌های چندگانه در فیلدهای لیست یا چک‌باکس‌ها).
* **Base64:** Encodes data-often used for storing custom code or scripts.
* **Base64:** داده‌ها را رمزگذاری می‌کند-اغلب برای ذخیره‌سازی کد سفارشی یا اسکریپت‌ها استفاده می‌شود.
* **Encryption:** For advanced security needs (optional, complex to implement).
* **رمزگذاری:** برای نیازهای امنیتی پیشرفته (اختیاری، پیاده‌سازی پیچیده).

> **Example:**
>
> * A checkbox field with multiple values should use JSON.
> * Tag fields are handled differently and don't require JSON encoding.
> **مثال:**
>
> *یک فیلد چک‌باکس با چندین مقدار باید از JSON استفاده کند.
> * فیلدهای برچسب به‌شکلی متفاوت مدیریت می‌شوند و نیازی به کدگذاری JSON ندارند't.

JCB automatically ensures checkbox data is stored as valid JSON, even if Joomla does not handle it correctly natively.
JCB به‌طور خودکار تضمین می‌کند که داده‌های چک‌باکس به‌صورت JSON معتبر ذخیره شوند، حتی اگر جوملا به‌طور بومی آن‌ها را به‌درستی مدیریت نکند.

---

## Inspecting Compiled Fields in the UI
## بررسی فیلدهای کامپایل‌شده در رابط کاربری

[00:07:42](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=462s)

When JCB compiles your component, it includes detailed comments in the XML and PHP model files indicating **where each field is implemented**.
هنگامی که JCB کامپوننت شما را کامپایل می‌کند، توضیحات دقیقی در فایل‌های XML و مدل PHP قرار می‌دهد که نشان می‌دهند **هر فیلد کجا پیاده‌سازی شده است**.

If a field is not working as expected, open the compiled files to locate and inspect the relevant code lines. This helps developers debug or customize behavior precisely.
اگر فیلدی مطابق انتظار کار نمی‌کند، فایل‌های کامپایل‌شده را باز کنید تا خطوط کد مربوطه را پیدا و بررسی کنید. این کار به توسعه‌دهندگان کمک می‌کند رفتار را دقیق اشکال‌زدایی یا سفارشی‌سازی کنند.

---

## Example: Email Field Creation
## مثال: ایجاد فیلد ایمیل

[00:10:28](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=628s)

Let's create an **email field** as an example:
بیایید یک فیلد '**ایمیل** را به‌عنوان مثال ایجاد کنیم:

| Setting      | Value          |
| ------------ | -------------- |
| Field Type   | `Text`         |
| Name         | `email`        |
| Label        | `Enter Email`  |
| Data Type    | `VARCHAR(255)` |
| Required     | No             |
| Store Method | Default        |
| Validation   | `Email`        |
| تنظیم      | مقدار          |
| ------------ | -------------- |
| نوع فیلد   | `Text`         |
| نام         | `email`        |
| برچسب        | `Enter Email`  |
| نوع داده    | `VARCHAR(255)` |
| الزامی     | خیر             |
| روش ذخیره‌سازی | پیش‌فرض        |
| اعتبارسنجی   | `Email`        |

> **Validation Tip:**
> Joomla includes built-in validation types (like `email`, `url`, `number`).
> Custom validation can be added by writing a PHP validator and mapping it via the JCB custom files system.
> **نکتهٔ اعتبارسنجی:**
> جوملا انواع اعتبارسنجی داخلی- دارد (مانند `email`، `url`، `number`).
> اعتبارسنجی سفارشی را می‌توان با نوشتن یک اعتبارسنج PHP و نگاشت آن از طریق سیستم فایل‌های سفارشی JCB اضافه کرد.

---

## Targeting Fields with CSS and JavaScript
## هدف‌گیری فیلدها با CSS و جاوااسکریپت

[00:14:10](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=850s)

Each field in JCB has a unique **HTML ID** following this structure:
هر فیلد در JCB دارای یک **شناسه HTML** یکتا با ساختار زیر است:

```
#jform_FIELDNAME
```

For example, to target the `email` field:
برای مثال، برای هدف‌گیری فیلد `email`:

```css
#jform_email {
  color: red;
}
```

Or with jQuery:
یا با jQuery:

```javascript
jQuery('#jform_email').val('example@domain.com');
```

### Adding Scripts or Styles in Fields
### افزودن اسکریپت یا استایل به فیلدها

You can add custom **CSS** or **JavaScript** directly in the field configuration under the **Script** area.
These scripts follow the field wherever it is used in views, allowing reusable dynamic behavior.
می‌توانید **CSS** یا **JavaScript** سفارشی را مستقیماً در پیکربندی فیلد در بخش **Script** قرار دهید.
این اسکریپت‌ها هرجا که فیلد در ویوها استفاده شود همراه آن خواهند بود، و رفتار پویا و قابل‌استفادهٔ مجدد را ممکن می‌سازند.

---

## Repeatable Fields with Custom Scripts
## فیلدهای تکرارشونده با اسکریپت‌های سفارشی

[00:17:49](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=1069s)

Joomla's default system doesn't support certain field types (like Date) inside **Repeatable Fields**.
However, JCB allows advanced customization using inline PHP and JS in the **field script area**.
سیستم پیش‌فرض جوملا' از برخی انواع فیلد 'مانند Date( در )**فیلدهای تکرارشونده**.
بااین‌حال، JCB با استفاده از PHP و JS درون‌خطی در **بخش اسکریپت فیلد**. سفارشی‌سازی پیشرفته را ممکن می‌سازد

Example (simplified):
مثال (ساده‌شده):

```php
<?php
// Inside the field script
JHtml::_('jquery.framework');
?>
<script>
  jQuery(function() {
    jQuery('#course_date_fields_date').datepicker();
  });
</script>
```

> **Important:**
> This script is attached to the repeatable field, not the text field itself, ensuring it applies across all repeated items dynamically.
> **مهم:**
> این اسکریپت به فیلد تکرارشونده متصل است، نه به خود فیلد متنی، و به این ترتیب تضمین می‌کند که به‌صورت پویا روی همهٔ موارد تکرارشونده اعمال شود.

---

## List Field (Static Options)
## فیلد List (گزینه‌های ثابت)

[00:20:26](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=1226s)

To create a **List** field:
برای ایجاد فیلد **List**:

* Field Type: `List`
* نوع فیلد: `List`
* Options Format: `value|label,value2|label2,...`
* قالب گزینه‌ها: `value|label,value2|label2,...`

Example:
مثال:

```
0|Select an option,1|Option One,2|Option Two
```

If the value and label are the same, you can omit the pipe (`|`).
اگر مقدار و برچسب یکسان باشند، می‌توانید علامت پایپ (`|`) را حذف کنید.

> **Dynamic Lists:**
> Later tutorials will show how to make lists populate dynamically from other tables using JCB's advanced field features.
> **فهرست‌های پویا:**
> آموزش‌های بعدی نشان می‌دهند که چگونه با استفاده از قابلیت‌های پیشرفتهٔ فیلد JCB فهرست‌ها را به‌صورت پویا از جدول‌های دیگر پر کنید'.

---

## Radio Button Example
## مثال دکمهٔ رادیویی

[00:24:38](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=1478s)

Radio buttons work similarly to list fields but are ideal for **two to four options**.
دکمه‌های رادیویی مانند فیلدهای فهرست عمل می‌کنند اما برای **دو تا چهار گزینه** مناسب هستند.

Use the same syntax:
از همان نحو استفاده کنید:

```
1|Yes,0|No
```

Avoid quotation marks inside values. Use HTML entities instead (e.g., `&quot;`).
از گذاشتن گیومه در مقادیر خودداری کنید. به‌جای آن از موجودیت‌های HTML استفاده کنید (e.g.، `&quot;`).

---

## Color Field Example
## مثال فیلد رنگ

[00:26:54](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=1614s)

The color field allows color picking with a default value.
فیلد رنگ امکان انتخاب رنگ را با یک مقدار پیش‌فرض فراهم می‌کند.

* Type: `Color`
* نوع: `Color`
* Label: e.g., "Select Color"
* برچسب: e.g.، "انتخاب رنگ"
* Name: lowercase identifier (e.g., `text_color`)
* نام: شناسهٔ حروف کوچک (e.g.، `text_color`)

If you change the type manually, JCB ignores it because the color field is **locked** to its predefined settings.
اگر نوع را به‌صورت دستی تغییر دهید، JCB آن را نادیده می‌گیرد زیرا فیلد رنگ به تنظیمات ازپیش‌تعریف‌شده خود **قفل** شده است.

---

## Showon Attribute Example
## نمونه ویژگی Showon

[00:27:46](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=1666s)

The **Showon** attribute allows conditional visibility of fields.
For example, to show a field only when another field has a certain value:
ویژگی **Showon** امکان نمایش مشروط فیلدها را فراهم می‌کند.
برای مثال، برای نمایش یک فیلد فقط زمانی که فیلد دیگری مقدار مشخصی دارد:

```
view:1
```

Or for multiple values:
یا برای چندین مقدار:

```
view:[1,4]
```

> JCB also extends Joomla's default *showon* with its own **advanced conditional system**, allowing more complex dependencies between fields.
> JCB همچنین سیستم پیش‌فرض 'جوملا را با قابلیت *showon* گسترش می‌دهد و سیستم شرطی پیشرفتهٔ **خود را ارائه می‌کند**، که وابستگی‌های پیچیده‌تری میان فیلدها را ممکن می‌سازد.

---

## Category Field Example
## نمونه فیلد دسته‌بندی

[00:29:18](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=1758s)

To add Joomla's native **Category** support:
برای افزودن پشتیبانی بومی 'جوملا از **دسته‌بندی**:

* Field Type: `Category`
* نوع فیلد: `Category`
* Extension: Your component's name (e.g., `com_example`)
* افزونه: نام کامپوننت شما '(e.g.، `com_example`)

You can also target a specific view:
همچنین می‌توانید یک ویوی مشخص را هدف قرار دهید:

```
com_example.viewname
```

> This automatically integrates Joomla's category management system into your component.
> این کار به‌طور خودکار سیستم مدیریت دسته‌بندی 'جوملا را با کامپوننت شما یکپارچه می‌کند.

---

## Editor Field Example
## نمونه فیلد ویرایشگر

[00:32:10](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=1930s)

The **Editor Field** embeds the Joomla content editor (TinyMCE or alternative) into your form.
**فیلد ویرایشگر** ویرایشگر محتوای جوملا (TinyMCE یا جایگزین آن) را در فرم شما جاسازی می‌کند.

You can configure:
می‌توانید پیکربندی کنید:

* Which editor to load
* کدام ویرایشگر بارگذاری شود
* Whether to show or hide editor buttons
* دکمه‌های ویرایشگر نمایش داده شوند یا پنهان شوند
* Filter options
* گزینه‌های فیلتر

These settings follow Joomla's standard form behavior.
این تنظیمات از رفتار استاندارد فرم 'جوملا پیروی می‌کنند.

---

## Media Field Example
## نمونه فیلد رسانه

[00:33:26](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=2006s)

The **Media Field** allows image selection.
**فیلد رسانه** امکان انتخاب تصویر را فراهم می‌کند.

* Default Directory: `/images/`
* پوشه پیش‌فرض: `/images/`
* Custom Directory: `/images/yourfolder/`
* پوشه سفارشی: `/images/yourfolder/`
* Optional Preview: Hover preview can be enabled
* پیش‌نمایش اختیاری: پیش‌نمایش با نگه‌داشتن نشانگر می‌تواند فعال شود
* Supports `showon` and standard attributes
* از `showon` و ویژگی‌های استاندارد پشتیبانی می‌کند

> Joomla currently limits Media fields to the `/images/` directory.
> جوملا در حال حاضر فیلدهای Media را به پوشه `/images/` محدود می‌کند.

---

## Notes Field Example
## نمونه فیلد یادداشت‌ها

[00:34:42](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=2082s)

**Notes** are non-input elements used to display informational text between fields.
You can position notes before or after other fields using the **Field Information** section.
**یادداشت‌ها** عناصر غیر-ورودی هستند که برای نمایش متن اطلاعاتی بین فیلدها استفاده می‌شوند.
می‌توانید یادداشت‌ها را با استفاده از بخش **اطلاعات فیلد** پیش یا پس از فیلدهای دیگر قرار دهید.

---

## Translation and Language Strings
## ترجمه و رشته‌های زبان

[00:36:31](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=2191s)

Each field attribute can be marked as **Translatable**.
When enabled, JCB automatically:
هر ویژگی فیلد را می‌توان به‌عنوان **قابل‌ترجمه** علامت‌گذاری کرد.
هنگامی که فعال باشد، JCB به‌طور خودکار:

1. Converts the label or value into a language constant.
1. برچسب یا مقدار را به یک ثابت زبان تبدیل می‌کند.
2. Adds it to your component's language file.
2. آن را به فایل زبان کامپوننت'تان اضافه می‌کند.
3. Replaces the XML label/value with the language string.
3. برچسب/مقدار XML را با رشته زبان جایگزین می‌کند.

Example:
مثال:

Label: `Acronym`
→ JCB converts it to `COM_EXAMPLE_FIELD_ACRONYM_LABEL`.
برچسب: `Acronym`
→ JCB آن را به `COM_EXAMPLE_FIELD_ACRONYM_LABEL` تبدیل می‌کند.

> **Tip:** This ensures your component supports multi-language translations seamlessly.
> **نکته:** این کار تضمین می‌کند که کامپوننت شما به‌راحتی از ترجمه‌های چند-زبانه پشتیبانی کند.

---

## Summary
## خلاصه

[00:38:59](https://www.youtube.com/watch?v=9NO2rKnC6Ug&t=2339s)

You have now learned how to create and configure **basic fields** in Joomla Component Builder, including:
اکنون نحوه ایجاد و پیکربندی **فیلدهای پایه** در جوملا کامپوننت بیلدر را آموخته‌اید، از جمله:

* Text, Email, List, Radio, Color, Category, Editor, Media, and Notes fields.
* فیلدهای متن، ایمیل، فهرست، رادیویی، رنگ، دسته‌بندی، ویرایشگر، رسانه، و یادداشت.
* Data storage methods (Default, JSON, Base64).
* روش‌های ذخیره‌سازی داده (Default، JSON، Base64).
* Conditional visibility (Showon).
* نمایش شرطی (Showon).
* Adding scripts and translations.
* افزودن اسکریپت‌ها و ترجمه‌ها.

---
