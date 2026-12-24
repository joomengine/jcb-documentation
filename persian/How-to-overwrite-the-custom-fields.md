# How to Overwrite the Custom Fields
# چگونه فیلدهای سفارشی را بازنویسی کنیم

**Joomla Component Builder (JCB) Documentation**
*(Based on the tutorial "How to Overwrite the Custom Fields")*
**مستندات جوملا کامپوننت بیلدر (JCB)JCB**
*(بر اساس آموزش "How to Overwrite the Custom Fields")*

---

## Overview
## مرور

[00:00:00](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h00m00s)
In Joomla Component Builder (JCB), certain **default fields** are automatically added to every admin view. However, there are situations where you may want to **customize or reposition these default fields**-for example, showing the *Created By* or *Created Date* fields in a different tab or list view.
در جوملا کامپوننت بیلدر (JCB)، برخی **فیلدهای پیش‌فرض** به‌طور خودکار به هر ویوی ادمین اضافه می‌شوند. بااین‌حال، ممکن است در برخی موقعیت‌ها بخواهید **این فیلدهای پیش‌فرض را سفارشی‌سازی یا جابه‌جا کنید**-برای مثال، نمایش فیلدهای *ایجادشده توسط* یا *تاریخ ایجاد* در یک زبانه یا ویوی لیست متفاوت.

This guide explains how to safely overwrite these fields, update their placement, and maintain compatibility with JCB's compiler.
این راهنما توضیح می‌دهد که چگونه این فیلدها را با خیال راحت بازنویسی کنید، جایگاه آن‌ها را به‌روزرسانی کنید، و سازگاری با کامپایلر JCB's را حفظ کنید.

---

## 1. Understanding Default Fields
## ۱. آشنایی با فیلدهای پیش‌فرض

[00:00:12](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h00m12s)
When creating or editing an Admin View, JCB automatically includes a set of default fields:
هنگام ایجاد یا ویرایش یک ویوی ادمین، جوملا کامپوننت بیلدر به‌طور خودکار مجموعه‌ای از فیلدهای پیش‌فرض را اضافه می‌کند:

* `id`
* `asset_id`
* `state`
* `access`
* `ordering`
* `created_by`
* `date_created`
* `modified_by`
* `date_modified`
* `checked_out`
* `checked_out_time`
* `version`
* `hits`
* `metakey`
* `metadescription`
* `metadata`

These fields exist in every Admin View-even if you don't explicitly add them.
By default, **only the ID and State fields** appear in the List View.
این فیلدها در هر ویوی مدیریتی وجود دارند-حتی اگر آن‌ها را صریحاً اضافه نکنید'.
به‌طور پیش‌فرض، **فقط فیلدهای ID و State** در ویوی لیست نمایش داده می‌شوند.

---

## 2. Displaying More Default Fields
## ۲. نمایش فیلدهای پیش‌فرض بیشتر

[00:01:20](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h01m20s)
In some cases, clients may request additional details in list or edit views (for example, *Created Date* or *Created By*). JCB allows you to **overwrite these default fields** by recreating them manually.
در برخی موارد، مشتریان ممکن است جزئیات بیشتری را در ویوهای لیست یا ویرایش درخواست کنند (برای مثال، *تاریخ ایجاد* یا *ایجادشده توسط*). جوملا کامپوننت بیلدر به شما امکان می‌دهد با ایجاد مجدد این فیلدها به‌صورت دستی **این فیلدهای پیش‌فرض را بازنویسی کنید**.

### Example
### مثال

[00:01:45](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h01m45s)

In the "Experts" view:
در ویوی "Experts" :

* The `id`, `state`, and `ordering` fields are displayed by default.
* فیلدهای `id`، `state`، و `ordering` به‌طور پیش‌فرض نمایش داده می‌شوند.
* The ordering column is shown as up/down icons rather than numeric values.
* ستون ترتیب به‌صورت نمادهای بالا/پایین نمایش داده می‌شود نه مقادیر عددی.

If you wish to display more fields-like *Created By* or *Created Date*-you can overwrite the default ones by creating new fields with **the same names**.
اگر می‌خواهید فیلدهای بیشتری-مانند *ایجادشده توسط* یا *تاریخ ایجاد*-را نمایش دهید می‌توانید با ایجاد فیلدهای جدید با **همان نام‌ها** فیلدهای پیش‌فرض را بازنویسی کنید.

---

## 3. Overwriting Default Fields
## ۳. بازنویسی فیلدهای پیش‌فرض

[00:02:23](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h02m23s)
To overwrite any default field:
برای بازنویسی هر فیلد پیش‌فرض:

1. Create a new field in your **Admin View**.
1. یک فیلد جدید در **ویوی ادمین** خود ایجاد کنید.
2. Use the **exact same field name** as the one used by JCB.
   Example names:
2. از **نام دقیق فیلد** مورد استفادهٔ جوملا کامپوننت بیلدر استفاده کنید.
   نمونهٔ نام‌ها:

   * `created_by`
   * `created_date`
3. Define its **type**, **label**, and **description** according to your design.
3. **نوع**، **برچسب**، و **توضیحات** آن را مطابق با طراحی خود تعریف کنید.

### Example - "Created By" Field
### نمونه - "ایجادشده توسط" فیلد

[00:02:57](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h02m57s)

* Field type: `user`
* نوع فیلد: `user`
* Name: `created_by`
* نام: `created_by`
* Label: *Created by*
* برچسب: *ایجادشده توسط*
* Description: *The user who created this record*
* توضیحات: *کاربری که این رکورد را ایجاد کرده است*

### Example - "Created Date" Field
### مثال - "فیلد تاریخ ایجاد"

* Field type: `calendar`
* نوع فیلد: `calendar`
* Name: `created_date`
* نام: `created_date`
* Label: *Created Date*
* برچسب: *تاریخ ایجاد*
* Description: *The date when this record was created*
* توضیحات: *تاریخی که این رکورد ایجاد شده است*

> **Tip:**
> Always match the field names exactly. JCB identifies overwrites by comparing names-if they differ, your changes won't take effect.
> **نکته:**
> همیشه نام فیلدها را دقیقاً یکسان وارد کنید. JCB بازنویسی‌ها را با مقایسه نام‌ها شناسایی می‌کند-اگر متفاوت باشند، تغییرات شما'اعمال نخواهند شد.

---

## 4. Reviewing the Compiled Code
## ۴. بررسی کد کامپایل‌شده

[00:03:46](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h03m46s)
To confirm how JCB compiles your overwritten fields:
برای تأیید نحوهٔ کامپایل فیلدهای بازنویسی‌شده توسط جوملا کامپوننت بیلدر:

1. Open your component's **administrator folder**.
1. پوشه'های کامپوننتتان را در ادمین باز کنید****.
2. Navigate to `models/forms/`.
2. به `models/forms/` بروید.
3. Find the XML form matching your Admin View (e.g., `joborder.xml`).
3. فرم XML متناسب با ویوی مدیریتی خود را پیدا کنید(e.g.، `joborder.xml`).
4. Open it and scroll through to locate your field definitions.
4. آن را باز کنید و برای پیدا کردن تعریف‌های فیلدتان در آن پیمایش کنید.

You'll see both default and overwritten field definitions in XML format.
These are the values JCB uses when building your component.
هر دو تعریف فیلد پیش‌فرض و بازنویسی‌شده را در قالب XML خواهید دید'.
این‌ها مقادیری هستند که JCB هنگام ساخت کامپوننت شما استفاده می‌کند.

> **Important:**
> Do **not** rename the XML nodes for default fields directly in the compiled files.
> JCB relies on the field name to detect overwrites-modifying them may break this link.
> **مهم:**
> نام گره‌های XML مربوط به فیلدهای پیش‌فرض را مستقیماً در فایل‌های کامپایل‌شده تغییر نام **ندهید**. JCB برای تشخیص بازنویسی‌ها به نام فیلد متکی است
> تغییر آن‌ها ممکن است این پیوند را مختل کند-.

---

## 5. Adding Overwritten Fields in JCB
## ۵. افزودن فیلدهای بازنویسی‌شده در JCB

[00:05:06](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h05m06s)
Once you've created the custom fields in your Admin View, you need to **add them to the field list** and assign their positions.
پس از آن‌که فیلدهای سفارشی را ایجاد کردید' در نمای مدیریت، باید آن‌ها را به **فهرست فیلدها** اضافه کنید و موقعیت‌هایشان را تعیین کنید.

1. Go to **Admin Views → [Your View] → Fields tab**.
1. به **ویوهای ادمین → [ویوی شما] → برگه فیلدها**. بروید
2. Click **Add Field** and select the newly created ones (e.g., `created_date`, `created_by`).
2. روی **افزودن فیلد** کلیک کنید و مواردی را که به‌تازگی ایجاد کرده‌اید انتخاب کنید (مث.لا.، `created_date`، `created_by`).
3. Assign them to appear in a specific **tab** and determine whether they should display in list or form views.
3. تعیین کنید در کدام **زبانه** نمایش داده شوند و مشخص کنید که باید در ویوهای لیست یا فرم نمایش داده شوند یا نه.

---

## 6. Managing Field Placement in Tabs
## ۶. مدیریت جای‌گذاری فیلد در زبانه‌ها

[00:05:41](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h05m41s)
JCB organizes the edit form fields into numbered **tabs**.
Each tab corresponds to a logical grouping of form elements.
JCB فیلدهای فرم ویرایش را در **زبانه‌های**. شماره‌گذاری‌شده سازمان‌دهی می‌کند
هر زبانه با یک گروه‌بندی منطقی از عناصر فرم مطابقت دارد.

* The **15th tab** is reserved for system-related fields (the default placement for "Created By," "Modified By," etc.).
* **زبانه پانزدهم** برای فیلدهای مرتبط با سیستم- رزرو شده است (جایگاه پیش‌فرض برای "ایجادشده توسط،" "ویرایش‌شده توسط،" و غیره.).
* You can reassign the tab number to display these fields elsewhere.
* می‌توانید شماره زبانه را دوباره تعیین کنید تا این فیلدها در جای دیگری نمایش داده شوند.

### Example
### مثال

[00:06:14](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h06m14s)

* Set `Tab Number = 3` to move *Created By* to the third tab in the edit form.
* تنظیم کنید `Tab Number = 3` تا *ایجادشده توسط* به زبانه سوم در فرم ویرایش منتقل شود.
* Save and compile the component.
* کامپوننت را ذخیره و کامپایل کنید.
* After installation, the *Created By* field will now appear in the third tab.
* پس از نصب، فیلد *ایجادشده توسط* اکنون در زبانه سوم نمایش داده می‌شود.

To restore it to the default system tab:
برای بازگرداندن آن به زبانه پیش‌فرض سیستم:

* Change `Tab Number = 15`
* تغییر دهید `Tab Number = 15`
* Save, compile, and reinstall your component.
* ذخیره کنید، کامپایل کنید، و کامپوننت خود را دوباره نصب کنید.

> **Note:**
> Choosing tab 15 ensures JCB places the field in its default "Publishing" section.
> Any other tab number overrides that location.
> **نکته:**
> انتخاب زبانه 15 باعث می‌شود JCB فیلد را در بخش پیش‌فرض "انتشار" قرار دهد.
> هر شماره زبانه دیگری این جایگاه را بازنویسی می‌کند.

---

## 7. Compiling and Testing the Component
## ۷. کامپایل و آزمایش کامپوننت

[00:08:03](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h08m03s)
After making all changes:
پس از انجام همه تغییرات:

1. **Save** your view configuration.
1. **ذخیره کنید** پیکربندی ویوی خود را.
2. **Compile** the component using the JCB compiler.
2. **کامپایل کنید** کامپوننت را با استفاده از کامپایلر JCB.
3. **Install or update** it in Joomla.
3. **آن را در جوملا نصب یا به‌روزرسانی کنید**.
4. **Refresh** your Admin View to verify the new field placement.
4. **ویوی مدیریتی خود را تازه‌سازی کنید** تا جای‌گذاری فیلد جدید را بررسی کنید.

[00:08:49](https://www.youtube.com/watch?v=FHQfIhWHYyQ&t=00h08m49s)
You'll now see that:
اکنون خواهید دید که':

* The fields appear where you've placed them.
* فیلدها در جایی ظاهر می‌شوند که شما' آن‌ها را قرار داده‌اید.
* The overwritten defaults (e.g., *Created By* and *Created Date*) function normally.
* مقادیر پیش‌فرض بازنویسی‌شده (e.g.، *Created By* و *Created Date*) به‌طور معمول کار می‌کنند.
* Their default instances are suppressed, avoiding duplication.
* نمونه‌های پیش‌فرض آن‌ها سرکوب می‌شوند، تا از تکرار جلوگیری شود.

---

## Key Takeaways
## نکات کلیدی

* JCB automatically includes default system fields in each view.
* JCB به‌طور خودکار فیلدهای پیش‌فرض سیستم را در هر ویو می‌گنجاند.
* You can safely **overwrite** these fields by creating custom versions with the same names.
* می‌توانید با ایجاد نسخه‌های سفارشی با همان نام‌ها این فیلدها را با خیال راحت **بازنویسی** کنید.
* Use the **tab number** to control placement.
* از **شمارهٔ تب** برای کنترل جایگاه استفاده کنید.
* Always **compile and test** your component after overwriting.
* همیشه **کامپوننت خود را پس از بازنویسی** کامپایل و آزمایش کنید.
* Do **not** modify compiled XML directly - perform changes within JCB.
* **انجام** تغییرات را مستقیماً در XML کامپایل‌شده انجام ندهید - تغییرات را در JCB انجام دهید.

---

## Summary
## خلاصه

Overwriting default fields in Joomla Component Builder provides flexibility in how information is displayed across your component's backend views. Whether you need to reposition fields, show additional metadata, or customize their labels, following this structured method ensures your changes persist through future compiles and updates.
بازنویسی فیلدهای پیش‌فرض در جوملا کامپوننت بیلدر انعطاف‌پذیری لازم را برای نحوه نمایش اطلاعات در ویوهای بک‌اند کامپوننت شما فراهم می‌کند' چه بخواهید جای فیلدها را تغییر دهید. فراداده‌های بیشتری نمایش دهید، یا برچسب‌های آن‌ها را سفارشی‌سازی کنید، پیروی از این روش ساختاریافته تضمین می‌کند که تغییرات شما در کامپایل‌ها و به‌روزرسانی‌های آینده حفظ شوند،.

---
