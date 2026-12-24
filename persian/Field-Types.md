# انواع فیلد در جوملا کامپوننت بیلدر

### [آموزش ویدیویی](https://youtu.be/OhLzvThDXls)

*برای رفتن به بخش‌های مرتبط، از پیوندهای زمان‌دار استفاده کنید.*

---

## ۱. مرور

جوملا کامپوننت بیلدر (Joomla! Component Builder یا JCB) کامپوننت‌های کامل جوملا را تولید می‌کند؛ شامل تعریف‌های فرم XML، مدل‌ها، ویوها و کنترلرها.
درک انواع فیلد (Field Types) ضروری است، زیرا آن‌ها تعیین می‌کنند چه المنتهای فرمی در ویوهای ادمین و سایت کامپوننت شما نمایش داده شوند. این فصل را همراه با [فیلدهای JCB](./JCB-Fields.md) بخوانید تا ببینید رکوردهای جداگانهٔ فیلد چگونه از این انواع فیلد استفاده می‌کنند، اسکیمای دیتابیس را تعریف می‌کنند و از طریق مخزن‌ها نسخه‌بندی می‌شوند.

یک **نوع فیلد (Field Type)** تعیین می‌کند که یک فیلد چگونه رفتار کند و چگونه نمایش داده شود؛ برای مثال، کادر متنی، چک‌باکس، انتخاب‌گر تاریخ، لیست یا ورودی تکرارشونده.
این موارد در قالب XML ذخیره می‌شوند و برای رندر پویای فرم، از طریق API جوملا پردازش می‌شوند.

علاوه بر تعریف‌های لوکال، جوملا کامپوننت بیلدر (JCB) با **مخزن‌های انواع فیلد** نیز یکپارچه است. انواع فیلد جداگانه نگه‌داری می‌شوند —درست مانند [پکیج‌ها](./How-to-install-jcb-packages.md) و [قطعه‌کدها](./General-overview-of-how-community-snippets-work.md)— بنابراین می‌توانید آن‌ها را در پروژه‌ها یا تیم‌های مختلف به‌اشتراک بگذارید، دوباره استفاده کنید و همگام‌سازی کنید.

> **مفهوم کلیدی:**
> همهٔ فیلدها درون ویوها قرار می‌گیرند - یا در **ویوهای لیست (List Views)** برای چند آیتم (plural) یا در **ویوهای ویرایش (Edit Views)** برای یک آیتم (single).
> جوملا کامپوننت بیلدر (JCB) با تعریف فیلدها در کامپوننت، این ویوها را به‌صورت خودکار می‌سازد.

---

## 1.1 Field Type Repositories & Global Syncing

## ۱.۱. مخزن‌های انواع فیلد و همگام‌سازی سراسری

JCB ships with full repository support for field types. A central, community-maintained repository keeps the canonical
definitions for every field type used across JCB projects. The official repository lives at
[`joomengine/joomla-fieldtypes`](https://github.com/joomengine/joomla-fieldtypes) and contains the latest versions of every core
type—ranging from **Text** and **List** to more advanced types such as **ModalSelect**, **Repeatable**, or **DynamicCheckboxes**.

جوملا کامپوننت بیلدر (JCB) از مخزن‌های انواع فیلد پشتیبانی کامل می‌کند. یک مخزن مرکزی که جامعه آن را نگه‌داری می‌کند، تعریف مرجع هر نوع فیلد مورد استفاده در پروژه‌های جوملا کامپوننت بیلدر را نگه می‌دارد. مخزن رسمی در نشانی
[`joomengine/joomla-fieldtypes`](https://github.com/joomengine/joomla-fieldtypes)
قرار دارد و تازه‌ترین نسخهٔ انواع اصلی را در خود جای می‌دهد؛ از انواع **Text** و **List** گرفته تا انواع پیشرفته‌تری مانند **ModalSelect**، **Repeatable** و **DynamicCheckboxes**.

### Why repositories matter

### چرا مخزن‌ها اهمیت دارند

* **Global reset** – Any local field type can be reset to the upstream definition directly from the JCB GUI using the **Reset**
  button. This ensures the metadata, XML attributes, and demo values match the authoritative version.
  **بازنشانی سراسری** — هر نوع فیلد محلی را می‌توان مستقیماً از رابط گرافیکی جوملا کامپوننت بیلدر (JCB) و با دکمهٔ **بازنشانی (Reset)** به تعریف بالادستی بازنشانی کرد. با این کار، فراداده، ویژگی‌های XML و مقادیر نمایشی با نسخهٔ مرجع هماهنگ می‌مانند.
* **Project bootstrap** – When you initialise a new JCB installation, you can immediately pull every field type from the global
  repository so that the component builder starts with the most up-to-date library.
  **آماده‌سازی پروژه** — هنگام راه‌اندازی یک نصب تازهٔ جوملا کامپوننت بیلدر (JCB)، می‌توانید همهٔ انواع فیلد را بلافاصله از مخزن سراسری دریافت کنید تا کامپوننت بیلدر با تازه‌ترین کتابخانه آغاز به کار کند.
* **Collaboration** – Teams can rely on a shared source of truth. Updates made in one project (and pushed to the repository) can
  be distributed to every other project through a pull.
  **همکاری** — تیم‌ها می‌توانند به یک مرجع مشترک تکیه کنند. به‌روزرسانی‌هایی که در یک پروژه انجام و به مخزن ارسال می‌شوند، از طریق عملیات دریافت در اختیار پروژه‌های دیگر قرار می‌گیرند.

### Repository operations

### عملیات مخزن

Field type repositories support the same workflow as snippets and packages:

مخزن‌های انواع فیلد از همان گردش کاریِ قطعه‌کدها و پکیج‌ها پشتیبانی می‌کنند:

| Action | Description |
| --- | --- |
| **Init** | Configure a local JCB installation to track a field type repository (community, organisational, or personal). |
| **Pull** | Import or refresh all field types from the remote repository. Use this when setting up a new environment or when new versions are published upstream. |
| **Push** | Publish your local updates back to the repository—ideal when you curate a custom library for your organisation. |

| عملیات | توضیحات |
| --- | --- |
| **Init** | نصب محلی جوملا کامپوننت بیلدر را طوری پیکربندی می‌کند که یک مخزن انواع فیلد را دنبال کند؛ این مخزن می‌تواند متعلق به جامعه، سازمان یا خود شما باشد. |
| **Pull** | همهٔ انواع فیلد را از مخزن راه‌دور وارد یا تازه‌سازی می‌کند. هنگام راه‌اندازی محیطی جدید یا انتشار نسخه‌های تازه در مخزن بالادستی از آن استفاده کنید. |
| **Push** | به‌روزرسانی‌های محلی شما را در مخزن منتشر می‌کند؛ این گزینه برای نگه‌داری کتابخانه‌ای سفارشی برای سازمانتان مناسب است. |

You can connect to the global community repository or point JCB to a fork/alternative remote, giving you full autonomy over the
definitions you distribute.

می‌توانید به مخزن سراسری جامعه متصل شوید یا جوملا کامپوننت بیلدر (JCB) را به یک فورک یا مخزن راه‌دور جایگزین متصل کنید. این کار اختیار کامل تعریف‌هایی را که توزیع می‌کنید در دست شما می‌گذارد.

> **Tip:** Fork the official repository if you need custom defaults while still benefiting from upstream improvements. You can
> merge updates into your fork whenever new field types are released.

> **نکته:** اگر به پیش‌فرض‌های سفارشی نیاز دارید و همچنان می‌خواهید از بهبودهای بالادستی بهره‌مند شوید، مخزن رسمی را فورک کنید. هر زمان نوع فیلد تازه‌ای منتشر شد، می‌توانید به‌روزرسانی‌ها را با فورک خود ادغام کنید.

---

## 2. Views, Field Types, and Fields

## ۲. ویوها، انواع فیلد و فیلدها

[01:05](https://youtu.be/OhLzvThDXls?t=65)

[01:05](https://youtu.be/OhLzvThDXls?t=65)

When creating or editing a Joomla article, you're interacting with a **view**.
The `view=article` parameter in the URL indicates that you're working inside the **article view**.

هنگام ساختن یا ویرایش یک مقالهٔ جوملا، با یک ویو (View) کار می‌کنید.
پارامتر `view=article` در URL نشان می‌دهد که درون ویوی مقاله هستید.

Each form element (like title, alias, or editor area) corresponds to a **field**.
Behind each field is a **field type** that defines its behavior.

هر عنصر فرم، مانند عنوان، الیاس یا بخش ویرایشگر، با یک فیلد (Field) متناظر است.
هر فیلد بر پایهٔ یک نوع فیلد (Field Type) ساخته می‌شود که رفتار آن را تعریف می‌کند.

Common Joomla field types include:

انواع رایج فیلد جوملا عبارت‌اند از:

* **Text** - For simple single-line input.
  نوع **Text** — برای ورودی سادهٔ تک‌خطی.
* **Editor** - For WYSIWYG content.
  نوع **Editor** — برای محتوای ویرایشگر WYSIWYG.
* **List / Radio / Checkbox** - For multiple choice or toggles.
  انواع **List / Radio / Checkbox** — برای انتخاب از چند گزینه یا تغییر وضعیت‌ها.
* **User / Date / Tag / Textarea / Label**, and more.
  انواع **User / Date / Tag / Textarea / Label** و موارد دیگر.

These are all defined as **field types** in Joomla and mapped into your JCB component.

همهٔ این موارد در جوملا به‌عنوان انواع فیلد تعریف شده‌اند و در کامپوننت جوملا کامپوننت بیلدر (JCB) شما نگاشت می‌شوند.

---

## 3. List and Edit Views

## ۳. ویوی لیست و ویوی ویرایش

[01:57](https://youtu.be/OhLzvThDXls?t=117)

[01:57](https://youtu.be/OhLzvThDXls?t=117)

In Joomla:

در جوملا:

* The **List View** displays a table of items (e.g., a list of articles).
  **ویوی لیست (List View)** جدولی از آیتم‌ها را نمایش می‌دهد؛ برای مثال، فهرستی از مقاله‌ها.
* The **Edit View** (or single view) opens when you click an item to edit it.
  **ویوی ویرایش (Edit View)** یا ویوی تکی، هنگام کلیک روی یک آیتم برای ویرایش آن باز می‌شود.

JCB automatically creates both list and edit views for each dataset you define in your component.
Each view includes fields mapped to the view, so the fields you define in JCB are rendered properly when compiled.

جوملا کامپوننت بیلدر (JCB) برای هر مجموعه‌داده‌ای که در کامپوننت تعریف می‌کنید، ویوهای لیست و ویرایش را به‌صورت خودکار می‌سازد.
هر ویو شامل فیلدهایی است که به آن نگاشت شده‌اند؛ بنابراین هنگام کامپایل، فیلدهای تعریف‌شده در جوملا کامپوننت بیلدر (JCB) به‌درستی رندر می‌شوند.

---

## 4. All Fields Live in Views

## ۴. همهٔ فیلدها درون ویوها قرار دارند

Even though a list view looks like a table, it still contains **fields** - for example:

با اینکه ویوی لیست شبیه جدول به نظر می‌رسد، همچنان فیلدهایی در خود دارد؛ برای مثال:

* The search box, filters, and table columns are all technically **fields**.
  کادر جستجو، فیلترها و ستون‌های جدول همگی از نظر فنی **فیلد** هستند.
* The edit view displays individual input fields, grouped in tabs or sections.
  ویوی ویرایش، فیلدهای ورودی جداگانه را در تب‌ها یا بخش‌ها گروه‌بندی و نمایش می‌دهد.

In JCB:

در جوملا کامپوننت بیلدر (JCB):

* You define fields inside a view.
  فیلدها را درون یک ویو تعریف می‌کنید.
* When compiled, JCB uses Joomla's form XML syntax to create the form layout automatically.
  هنگام کامپایل، جوملا کامپوننت بیلدر (JCB) از ساختار XML فرم جوملا استفاده می‌کند تا لایهٔ فرم (Layout) را به‌صورت خودکار بسازد.

> **Tip:**
> Field order and grouping can be managed directly within the JCB interface using drag-and-drop or tab assignments.

> **نکته:**
> ترتیب و گروه‌بندی فیلدها را می‌توان مستقیماً در رابط جوملا کامپوننت بیلدر (JCB)، با کشیدن و رها کردن یا تعیین تب‌ها، مدیریت کرد.

---

## 5. Compiling and Installing Your Component

## ۵. کامپایل و نصب کامپوننت

[05:45](https://youtu.be/OhLzvThDXls?t=345)

[05:45](https://youtu.be/OhLzvThDXls?t=345)

When compiling your component in JCB, make sure to configure the **Global Settings** properly:

هنگام کامپایل کامپوننت در جوملا کامپوننت بیلدر (JCB)، تنظیمات سراسری (Global Settings) را به‌درستی پیکربندی کنید:

* Ensure Git repository options are set (if using automatic pushing).
  اگر از ارسال خودکار استفاده می‌کنید، مطمئن شوید گزینه‌های مخزن Git تنظیم شده‌اند.
* If not, deselect repository actions before compiling.
  در غیر این صورت، پیش از کامپایل، عملیات مخزن را از حالت انتخاب خارج کنید.

If you encounter a warning like "Could not move file to Git repository," it usually indicates that repository paths are unset - not an actual compile error.

اگر با هشداری مانند "انتقال فایل به مخزن Git ممکن نشد" روبه‌رو شدید، معمولاً مسیرهای مخزن تنظیم نشده‌اند؛ این پیام به معنی خطای واقعی کامپایل نیست.

[06:35](https://youtu.be/OhLzvThDXls?t=395)
Once compiled, click **Install** to deploy the component directly into your Joomla instance.
The demo component will install successfully, though it may not include demo images.

[06:35](https://youtu.be/OhLzvThDXls?t=395)
پس از کامپایل، روی گزینهٔ **نصب (Install)** کلیک کنید تا کامپوننت مستقیماً در نمونهٔ جوملای شما نصب شود.
کامپوننت نمایشی با موفقیت نصب می‌شود، هرچند ممکن است تصویرهای نمایشی را دربر نداشته باشد.

---

## 6. Exploring the JCB Demo Component

## ۶. بررسی کامپوننت نمایشی JCB

The demo component demonstrates:

کامپوننت نمایشی این موارد را نشان می‌دهد:

* **Admin list and edit views**
  **ویوهای لیست و ویرایش ادمین**
* **Repeatable fields**
  **فیلدهای تکرارشونده**
* **Custom radio buttons and alias fields**
  **دکمه‌های رادیویی سفارشی و فیلدهای الیاس**
* **Import features** (not standard in core Joomla components)
  **قابلیت‌های واردات** که در کامپوننت‌های هستهٔ جوملا به‌صورت استاندارد وجود ندارند.

For an in-depth technical reference on the demo component, consult the
[JCB Wiki Appendix](https://github.com/vdm-io/Joomla-Component-Builder/wiki/Using-the-JCB-Demo-Component-While-Building-Your-Local-Development-System).

برای دسترسی به مرجع فنی کامل کامپوننت نمایشی، [پیوست ویکی JCB](https://github.com/vdm-io/Joomla-Component-Builder/wiki/Using-the-JCB-Demo-Component-While-Building-Your-Local-Development-System) را ببینید.

---

## 7. Admin Fields and Views

## ۷. فیلدها و ویوهای ادمین

[08:04](https://youtu.be/OhLzvThDXls?t=484)

[08:04](https://youtu.be/OhLzvThDXls?t=484)

Inside **Admin Views**, JCB displays the fields mapped to that view.
You can:

در بخش **ویوهای ادمین (Admin Views)**، جوملا کامپوننت بیلدر (JCB) فیلدهای نگاشت‌شده به آن ویو را نمایش می‌دهد.
می‌توانید:

* **Edit existing fields** directly in the view editor.
  **فیلدهای موجود را مستقیماً در ویرایشگر ویو ویرایش کنید.**
* **Add new fields** using the "Add Field" button.
  **با استفاده از دکمهٔ "Add Field" فیلد جدید اضافه کنید.**

This structure lets you manage many fields across multiple components efficiently.
JCB stores each field definition and links it to the corresponding view.

این ساختار به شما امکان می‌دهد تعداد زیادی فیلد را در چندین کامپوننت به‌طور کارآمد مدیریت کنید.
جوملا کامپوننت بیلدر (JCB) هر تعریف فیلد را ذخیره می‌کند و آن را به ویوی متناظر پیوند می‌دهد.

---

## 8. Field Types in Joomla's Core Library

## ۸. انواع فیلد در کتابخانهٔ هستهٔ جوملا

[09:26](https://youtu.be/OhLzvThDXls?t=566)

[09:26](https://youtu.be/OhLzvThDXls?t=566)

Each Joomla field type corresponds to specific XML attributes that define its structure and behavior.
Example attributes for a checkbox field might include:

هر نوع فیلد جوملا با ویژگی‌های مشخص XML متناظر است که ساختار و رفتار آن را تعریف می‌کنند.
ویژگی‌های نمونه برای یک فیلد چک‌باکس می‌توانند شامل این موارد باشند:

```xml
<field name="published" type="checkbox" default="1" label="Published" />
```

> **Important:**
> Unless you are creating or extending field types, avoid editing the defaults.
> JCB provides mappings for all common field types already.

> **مهم:**
> اگر نوع فیلد ایجاد یا گسترش نمی‌دهید، از ویرایش پیش‌فرض‌ها خودداری کنید.
> جوملا کامپوننت بیلدر (JCB) برای همهٔ انواع رایج فیلد، نگاشت‌های لازم را فراهم می‌کند.

---

## 9. Adding Custom Field Types

## ۹. افزودن انواع فیلد سفارشی

JCB allows developers to create **custom field types** mapped to Joomla's field library.

جوملا کامپوننت بیلدر (JCB) به توسعه‌دهندگان امکان می‌دهد انواع فیلد سفارشی بسازند که با کتابخانهٔ فیلد جوملا نگاشت می‌شوند.

### Example use cases:

### نمونه‌هایی از کاربرد:

* Extending Joomla's repeatable field.
  گسترش فیلد تکرارشوندهٔ جوملا.
* Adding custom attributes or logic (e.g., "Show On" conditions).
  افزودن ویژگی‌ها یا منطق سفارشی؛ برای مثال، شرط‌های **"Show On"**.

The **"Show On"** option controls field visibility based on other field values - a JCB enhancement on top of Joomla's native functionality.

گزینهٔ **"Show On"** نمایش فیلد را بر اساس مقدار فیلدهای دیگر کنترل می‌کند. این قابلیت، بهبود جوملا کامپوننت بیلدر (JCB) بر پایهٔ عملکرد بومی جوملا است.

> **Pro Tip:**
> When adding new field types, always match Joomla's standard naming and property conventions to ensure compatibility.

> **نکتهٔ حرفه‌ای:**
> هنگام افزودن نوع فیلد، برای اطمینان از سازگاری، همیشه از قراردادهای استاندارد نام‌گذاری و ویژگی‌های جوملا پیروی کنید.

---

## 10. Using Joomla Standard Form Fields

## ۱۰. استفاده از فیلدهای استاندارد فرم جوملا

[12:29](https://youtu.be/OhLzvThDXls?t=749)

[12:29](https://youtu.be/OhLzvThDXls?t=749)

Refer to Joomla's documentation for a complete list of [standard form field types](https://docs.joomla.org/Standard_form_field_types).

برای دیدن فهرست کامل [انواع فیلد استاندارد فرم](https://docs.joomla.org/Standard_form_field_types)، مستندات جوملا را ببینید.

Each field type includes:

هر نوع فیلد شامل این موارد است:

* **Type name** (e.g., `checkbox`, `list`)
  **نام نوع (Type name)**؛ برای مثال، `checkbox` یا `list`.
* **Mandatory / optional attributes**
  **ویژگی‌های الزامی یا اختیاری**.
* Example XML structure
  **ساختار نمونهٔ XML**.

JCB maps these definitions directly into your component forms.

جوملا کامپوننت بیلدر (JCB) این تعریف‌ها را مستقیماً در فرم‌های کامپوننت شما نگاشت می‌کند.

---

## 11. The XML Structure for Joomla Forms

## ۱۱. ساختار XML فرم‌های جوملا

[14:05](https://youtu.be/OhLzvThDXls?t=845)

[14:05](https://youtu.be/OhLzvThDXls?t=845)

When defining attributes in a field type, JCB builds XML strings that Joomla uses to render forms.
Example:

هنگام تعریف ویژگی‌های یک نوع فیلد، جوملا کامپوننت بیلدر (JCB) رشته‌های XML می‌سازد که جوملا برای رندر فرم‌ها به کار می‌برد.
نمونه:

```xml
<field name="title" type="text" label="Title" description="Enter a title" required="true" />
```

Adding new attributes in JCB automatically appends them to the XML string used during compilation.

افزودن ویژگی‌های جدید در جوملا کامپوننت بیلدر (JCB)، آن‌ها را به‌صورت خودکار به رشتهٔ XML مورد استفاده هنگام کامپایل اضافه می‌کند.

[14:45](https://youtu.be/OhLzvThDXls?t=885)
Each field type in JCB shows which **fields** use it - for instance, multiple text fields can share the "Text" field type definition.

[14:45](https://youtu.be/OhLzvThDXls?t=885)
هر نوع فیلد در جوملا کامپوننت بیلدر (JCB) نشان می‌دهد کدام **فیلدها** از آن استفاده می‌کنند؛ برای نمونه، چند فیلد متنی می‌توانند از تعریف نوع فیلد **Text** مشترکی استفاده کنند.

---

## 12. Example: Joomla XML for Text Field

## ۱۲. نمونه: XML جوملا برای فیلد متنی

[15:15](https://youtu.be/OhLzvThDXls?t=915)

[15:15](https://youtu.be/OhLzvThDXls?t=915)

The XML representation for a text field might look like this:

نمایش XML یک فیلد متنی می‌تواند به این شکل باشد:

```xml
<field name="alias" type="text" label="Alias" description="Unique alias for the item" />
```

This structure is automatically generated by JCB during compilation and stored in the XML file used by Joomla's form API.

جوملا کامپوننت بیلدر (JCB) این ساختار را هنگام کامپایل به‌صورت خودکار تولید می‌کند و در فایل XML مورد استفادهٔ API فرم جوملا ذخیره می‌کند.

---

## 13. Compiler and XML Generation

## ۱۳. کامپایلر و تولید XML

[17:43](https://youtu.be/OhLzvThDXls?t=1063)

[17:43](https://youtu.be/OhLzvThDXls?t=1063)

During compilation:

هنگام کامپایل:

* JCB reformats labels into **translatable strings**.
  جوملا کامپوننت بیلدر (JCB) برچسب‌ها را به **رشته‌های قابل‌ترجمه** تبدیل می‌کند.
* Adds metadata such as compiler line references and file sources.
  فراداده‌ای مانند ارجاع‌های خط در کامپایلر و منبع فایل را اضافه می‌کند.
* Inserts your field attributes into the correct XML context.
  ویژگی‌های فیلد را در بافت درست XML درج می‌کند.

This means that even if you modify attribute values slightly, JCB still interprets them correctly when rebuilding the XML.

یعنی حتی اگر مقدار ویژگی‌ها را کمی تغییر دهید، جوملا کامپوننت بیلدر (JCB) هنگام بازسازی XML همچنان آن‌ها را درست تفسیر می‌کند.

---

## 14. Demo Data and Field Value Population

## ۱۴. داده‌های نمایشی و پرکردن مقدار فیلد

When you create a new field in JCB, demo values (from the field type definition) are automatically pre-filled.
This speeds up field creation and ensures XML consistency.

وقتی در جوملا کامپوننت بیلدر (JCB) فیلد جدیدی می‌سازید، مقدارهای نمایشیِ تعریف نوع فیلد به‌صورت خودکار از پیش پر می‌شوند.
این کار ساخت فیلد را سریع‌تر می‌کند و سازگاری XML را حفظ می‌کند.

For example:

برای نمونه:

* Creating a new **text** field populates with sample XML attributes.
  ساخت یک فیلد **text**، ویژگی‌های نمونهٔ XML را در آن وارد می‌کند.
* You can modify these before saving or leave them as defaults.
  پیش از ذخیره می‌توانید این مقدارها را تغییر دهید یا آن‌ها را به‌صورت پیش‌فرض باقی بگذارید.

---

## 15. Best Practices

## ۱۵. بهترین روش‌ها

**Keep default field types intact.**
**Use Joomla naming conventions.**
**Group fields logically in views (tabs, sections).**
**Compile often** to catch XML or mapping errors early.
**Use demo data** to understand field structure before creating complex types.

**انواع فیلد پیش‌فرض را دست‌نخورده نگه دارید.**
**از قراردادهای نام‌گذاری جوملا پیروی کنید.**
**فیلدها را در ویوها به‌شکل منطقی گروه‌بندی کنید؛ مانند تب‌ها و بخش‌ها.**
**برای شناسایی زودهنگام خطاهای XML یا نگاشت، مرتب کامپایل کنید.**
**برای شناخت ساختار فیلد، پیش از ساخت انواع پیچیده از داده‌های نمایشی استفاده کنید.**

---

## 16. Conclusion

## ۱۶. نتیجه‌گیری

JCB automates the complex XML, MVC, and API mappings Joomla! needs to build robust components.
Field types are at the heart of this process - understanding how they link to fields, views, and XML output will help you design efficient and scalable components.

جوملا کامپوننت بیلدر (JCB) نگاشت‌های پیچیدهٔ XML، MVC و API را که جوملا برای ساخت کامپوننت‌های قابل‌اتکا به آن‌ها نیاز دارد، خودکار می‌کند.
انواع فیلد در مرکز این فرایند قرار دارند. درک ارتباط آن‌ها با فیلدها، ویوها و خروجی XML به شما کمک می‌کند کامپوننت‌هایی کارآمد و مقیاس‌پذیر طراحی کنید.

---
