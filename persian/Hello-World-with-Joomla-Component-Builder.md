# Building a "Hello World" Component with Joomla Component Builder
# ساخت یک کامپوننت "Hello World" با جوملا کامپوننت بیلدر

*(Complete Beginner Walkthrough)*
*(آموزش کامل برای مبتدیان)*

### [Tutorial Video](https://www.youtube.com/watch?v=1KBBtQUxMTc)
### [ویدیوی آموزش](https://www.youtube.com/watch?v=1KBBtQUxMTc)

---

## Introduction
## معرفی

[01:55](https://youtu.be/1KBBtQUxMTc?t=115)

This tutorial teaches you how to build a fully working Joomla component from scratch using **Joomla Component Builder (JCB)**.
You'll start with the simplest setup - a **"Hello World"** greeting - and end with a dynamic site view where you can list, view, and even edit those greetings from the frontend.
این آموزش به شما یاد می‌دهد چگونه با استفاده از **جوملا کامپوننت بیلدر (JCB)**.
با ساختار ساده شروع می‌کن'ید و یک کامپوننت کاملاً کاربردی جوملا را از ابتدا بسازید- یک **"سلام دنیا"** پیام خوشامدگویی - و با یک ویوی سایت پویا به پایان می‌رسانید که در آن می‌توانید این پیام‌های خوشامدگویی را فهرست کنید، ویو، و حتی از فرانت‌اند ویرایششان کنید.

**What you'll do:**
**کاری که انجام خواهید داد':**

1. Install JCB
1. JCB را نصب کنید
2. Create a new field (`greeting`)
2. یک فیلد جدید ایجاد کنید (`greeting`)
3. Build an admin view (`greetings`)
3. یک ویوی مدیریتی بسازید (`greetings`)
4. Create and compile a new component (`world`)
4. یک کامپوننت جدید ایجاد و کامپایل کنید (`world`)
5. Add frontend site views
5. ویوهای سایت فرانت‌اند را اضافه کنید
6. Link menu items and add edit links
6. آیتم‌های منو را پیوند دهید و پیوندهای ویرایش را اضافه کنید

Download or explore the latest JCB version from the [VDM GitHub Releases](https://github.com/vdm-io/Joomla-Component-Builder), then install it via **Extensions → Manage → Install**.
آخرین نسخه JCB را از [انتشارهای VDM در GitHub](https://github.com/vdm-io/Joomla-Component-Builder) دانلود یا بررسی کنید، سپس آن را از طریق **افزونه‌ها → مدیریت → نصب** نصب کنید.

---

## 1. Create the Greeting Field
## ۱. ایجاد فیلد پیام خوشامدگویی

[02:46](https://youtu.be/1KBBtQUxMTc?t=166)

Fields define the data columns your component will use. Here you'll create a simple text field that stores greetings.
فیلدها ستون‌های داده‌ای را تعریف می‌کنند که کامپوننت شما استفاده خواهد کرد. در اینجا'll یک فیلد متنی ساده ایجاد می‌کنید که درودها را ذخیره می‌کند.

### Steps
### مراحل

1. Go to **JCB → Fields → New**.
1. به **JCB → فیلدها → جدید** بروید.
2. Under **Set Properties** tab:
2. در زبانه **تنظیم ویژگی‌ها**:

   * **Name** → `greeting`
   * **نام** → `greeting`
   * **Label** → `Greeting`
   * **برچسب** → `Greeting`
   * **Type** → Select **Text**
   * **نوع** → **متن** را انتخاب کنید
3. Switch to the **Database** tab:
3. به زبانه **دیتابیس** بروید:

   * **Data Type** → `VARCHAR`
   * **نوع داده** → `VARCHAR`
   * **Length** → `255`
   * **طول** → `255`
   * **Null Switch** → `NOT NULL`
   * **کلید تهی** → `NOT NULL`
   * **Modelling Method** → `Default`
   * **روش مدل‌سازی** → `Default`
4. Leave **Category** and **Publishing** defaults unchanged.
4. پیش‌فرض‌های **دسته‌بندی** و **انتشار** را بدون تغییر بگذارید.
5. Click **Save & Close**.
5. روی **Save & Close**. کلیک کنید

> **Tip:**
> The Database tab defines the SQL column JCB will generate.
>
> * `VARCHAR(255)` stores short text.
> * `NOT NULL` makes it required.
> * `Modelling Method` controls data handling (JSON, base64, etc.) - "Default" is fine here.
> **نکته:**
> زبانه دیتابیس ستون SQL را تعریف می‌کند که JCB ایجاد خواهد کرد.
>
> * `VARCHAR(255)` متن کوتاه را ذخیره می‌کند.
> * `NOT NULL` آن را الزامی می‌کند.
> * `Modelling Method` نحوهٔ مدیریت داده را کنترل می‌کند (JSON، base64، و غیره.) - "Default" در اینجا مناسب است.

---

## 2. Create an Admin View
## ۲. ایجاد یک ویوی مدیریتی

[03:51](https://youtu.be/1KBBtQUxMTc?t=263)

The **Admin View** connects fields to a database table and creates Joomla's backend management screens.
**ویوی مدیریتی** فیلدها را به یک جدول دیتابیس متصل می‌کند و صفحه‌های مدیریت بک‌اند جوملا را ایجاد می‌کند'.

### Steps
### مراحل

1. Go to **Admin Views → New**.
1. به **ویوهای ادمین → جدید** بروید.
2. Configure basic info:
2. اطلاعات پایه را پیکربندی کنید:

   * **Name (Singular)** → `greeting`
   * **نام (مفرد)** → `greeting`
   * **Name (Plural)** → `greetings`
   * **نام (جمع)** → `greetings`
   * **System Name** → `greetings`
   * **نام سیستمی** → `greetings`
3. (Optional) Choose an icon.
3. (اختیاری) یک آیکون انتخاب کنید.
4. In the **Fields** tab, click **Add Field** and choose `greeting`.
4. در زبانهٔ **فیلدها**، روی **افزودن فیلد** کلیک کنید و `greeting` را انتخاب کنید.

   * Mark it as:
   * آن را به‌عنوان موارد زیر علامت بزنید:

     * **Show in list**
     * **نمایش در فهرست**
     * **First column**
     * **ستون اول**
     * **Title field**
     * **فیلد عنوان**
     * **Sortable**
     * **مرتب‌سازی‌پذیر**
     * **Searchable**
     * **قابل جستجو**
     * **Linked to edit view**
     * **پیوند به ویوی ویرایش**
5. Click **Save & Close**.
5. روی **Save & Close**. کلیک کنید

This admin view manages greeting records in the backend.
این ویوی ادمین رکوردهای سلام را در بخش پشتی مدیریت می‌کند.

---

## 3. Create the Component "World"
## ۳. ایجاد کامپوننت "World"

[04:55](https://youtu.be/1KBBtQUxMTc?t=295)

Now you tie everything together into a real Joomla component.
اکنون همه‌چیز را به یک کامپوننت واقعی جوملا پیوند می‌دهید.

### Steps
### مراحل

1. Open **Components → New**.
1. **کامپوننت‌ها → جدید** را باز کنید.
2. **Name** → `World` (system name auto-fills as `world`).
2. **نام** → `World` (نام سیستمی به‌طور خودکار- به‌شکل `world`). تکمیل می‌شود
3. (Optional) Select an icon or image.
3. (اختیاری) یک آیکون یا تصویر انتخاب کنید.
4. Under **Admin View Settings**:
4. در بخش **تنظیمات ویوی ادمین**:

   * Link the main admin view to `Greetings`.
   * ویوی اصلی ادمین را به `Greetings` پیوند دهید.
5. Enable the following options (as shown in video):
5. گزینه‌های زیر را فعال کنید (مطابق ویدیو):

   * Add to Main Menu
   * افزودن به منوی اصلی
   * Allow Sub-menu
   * زیر-منو را مجاز کن
   * Auto-checking
   * بررسی-خودکار
   * History
   * تاریخچه
   * Has Metadata
   * دارای فراداده
   * Has Access
   * دارای دسترسی
   * Allow Import / Export
   * اجازهٔ درون‌ریزی / برون‌بری
6. Under **Site View Options**, enable:
6. در بخش **گزینه‌های ویوی سایت**، موارد زیر را فعال کنید:

   * **Create Site View** → Yes
   * **ایجاد ویوی سایت** → بله
   * **Linked Admin View** → `Greetings`
   * **ویوی ادمین پیوندشده** → `Greetings`
   * **Has Edit View** → Yes
   * **دارای ویوی ویرایش** → بله
   * **Default View** → `Greetings`
   * **ویوی پیش‌فرض** → `Greetings`
7. **Save & Close.**
7. **ذخیره & بستن.**

---

## 4. Compile and Install the Component
## ۴. کامپوننت را کامپایل و نصب کنید

[07:25](https://youtu.be/1KBBtQUxMTc?t=445)

1. Go to **Compiler** in JCB.
1. در JCB به **کامپایلر** بروید.
2. Select your new component (**World**).
2. کامپوننت جدید خود (**World**) را انتخاب کنید.
3. Deselect any optional build items not needed.
3. هر مورد ساخت اختیاری را که نیاز ندارید از حالت انتخاب خارج کنید.
4. Click **Compile**.
4. روی **کامپایل** کلیک کنید.

JCB generates all required PHP, XML, and SQL files (≈ 8 000 lines, 160 files).
When done, click **Install** to add it directly to Joomla.
JCB تمام فایل‌های PHP، XML، و SQL موردنیاز را تولید می‌کند (≈ 8 000 خط، 160 فایل).
پس از اتمام، برای افزودن مستقیم آن به جوملا روی **Install** کلیک کنید.

### Verify the Admin Area
### ناحیهٔ ادمین را بررسی کنید

* Navigate to **Components → Hello World → Greetings**.
* به **کامپوننت‌ها → Hello World → Greetings** بروید.
* Click **New**, enter "Hi there James Sable", and **Save & Close**.
* روی **جدید**، کلیک کنید "Hi there James Sable"، را وارد کنید و **ذخیره & بستن**.
* Reopen, change to "Hi there Michael", save, and check **Versions**.
  [09:55](https://youtu.be/1KBBtQUxMTc?t=595)
* دوباره باز کنید، به "Hi there Michael"، تغییر دهید، ذخیره کنید و **نسخه‌ها**.
  [09:55](https://youtu.be/1KBBtQUxMTc?t=595)

You'll see version control and permissions working automatically.
شما' کنترل نسخه و مجوزها را خواهید دید که به‌طور خودکار کار می‌کنند.

---

## 5. Add Frontend (Site) Views
## ۵. افزودن ویوهای فرانت‌اند (سایت)

[12:15](https://youtu.be/1KBBtQUxMTc?t=737)

JCB lets you quickly build frontend pages (site views) to display data.
JCB به شما امکان می‌دهد به‌سرعت صفحه‌های فرانت‌اند (ویوهای سایت) برای نمایش داده‌ها بسازید.

---

### 5.1 Create Dynamic Gets
### ۵.۱ ایجاد Dynamic Getها

[13:34](https://youtu.be/1KBBtQUxMTc?t=814)

**A. List of Items**
**الف. فهرست آیتم‌ها**

1. **Dynamic Gets → New**
1. **Dynamic Getها → جدید**
2. **Type** → List Query
2. **نوع** → کوئری فهرست
3. **Admin View** → `Greetings`
3. **ویوی ادمین** → `Greetings`
4. **Pagination** → No
4. **صفحه‌بندی** → خیر
5. Add a WHERE filter:
5. یک فیلتر WHERE اضافه کنید:

   ```sql
   published = 1
   ```
6. **Save & Close**
6. **ذخیره & بستن**

**B. Single Item**
**ب. یک آیتم**

1. **Dynamic Gets → New**
1. **Dynamic Getها → جدید**
2. **Type** → Get Item
2. **نوع** → دریافت آیتم
3. **Admin View** → `Greetings`
3. **ویوی ادمین** → `Greetings`
4. WHERE filter:
4. فیلتر WHERE:

   ```sql
   id = {id}
   ```
5. **Save & Close**
5. **ذخیره & بستن**

---

### 5.2 Create Site Views
### ۵.۲ ایجاد ویوهای سایت

[17:05](https://youtu.be/1KBBtQUxMTc?t=1025)

**List View (`greetings`)**
**ویوی لیست (`greetings`)**

```php
<ul>
<?php foreach ($this->items as $item): ?>
  <li><?php echo $item->greeting; ?></li>
<?php endforeach; ?>
</ul>
```

**Single View (`greet`)**
**ویوی تکی (`greet`)**

```php
<h2><?php echo $this->item->greeting; ?></h2>
```

> **Tip:**
> Use `greet` for the single view to avoid conflicts with the edit view `greeting`.
> **نکته:**
> برای ویوی تکی از `greet` استفاده کنید تا از تداخل با ویوی ویرایش `greeting` جلوگیری شود.

---

### 5.3 Attach Site Views to Component
### ۵.۳ اتصال ویوهای سایت به کامپوننت

[20:30](https://youtu.be/1KBBtQUxMTc?t=1230)

1. In **Component → Settings → Site Views**:
1. در **کامپوننت → تنظیمات → ویوهای سایت**:

   * `greet` → no menu; metadata on
   * `greet` → بدون منو; فراداده روشن
   * `greetings` → menu on; metadata on; set default
   * `greetings` → منو روشن; فراداده روشن; به‌عنوان پیش‌فرض تنظیم شود
   * Access → Public for both
   * دسترسی → عمومی برای هر دو
2. **Save & Close**, then **Compile** and **Install** again.
2. **Save & Close** را بزنید، سپس دوباره **Compile** و **Install** را اجرا کنید.

---

## 6. Verify Frontend and Public Access
## ۶. بررسی دسترسی‌های فرانت‌اند و عمومی

[24:00](https://youtu.be/1KBBtQUxMTc?t=1440)

If your new views don't appear publicly:
اگر ویوهای جدیدتان به‌صورت عمومی نمایش داده نمی‌شوند':

1. Uninstall the component.
1. کامپوننت را حذف نصب کنید.
2. Reinstall it fresh - JCB applies public access on first install.
2. آن را از نو نصب کنید - JCB در نخستین نصب دسترسی عمومی را اعمال می‌کند.

To keep existing data:
برای حفظ داده‌های موجود:

* In **Admin View → MySQL Tab**, enable table backup.
* در **تب MySQL ویوی ادمین →**، پشتیبان‌گیری از جدول را فعال کنید.
* Exclude volatile fields (`created_by`, `modified_by`, `access`, `asset_id`).
* فیلدهای متغیر (`created_by`، `modified_by`، `access`، `asset_id`) را مستثنا کنید.
* Compile before uninstalling.
* پیش از حذف نصب کامپایل کنید.

---

## 7. Link a Menu Item
## ۷. پیوند دادن یک آیتم منو

[27:40](https://youtu.be/1KBBtQUxMTc?t=1660)

1. Joomla → **Menus → Main Menu → New**
1. جوملا → **منوها → منوی اصلی → جدید**
2. **Menu Item Type** → Component → Hello World → `Greeting`
2. **نوع آیتم منو** → کامپوننت → Hello World → `Greeting`
3. (Optional) Set as **Home**
3. (اختیاری) آن را به‌عنوان **خانه** تنظیم کنید
4. **Save & Close**, then view the site.
4. **Save & Close** را بزنید، سپس سایت را مشاهده کنید.

You'll see "Hi there Michael".
شما' خواهید دید "Hi there Michael".

---

## 8. Make List Items Clickable (Using Slug & Route Helper)
## ۸. قابل کلیک کردن موارد فهرست (با استفاده از Slug & هلپر مسیر)

[31:10](https://youtu.be/1KBBtQUxMTc?t=1870)

```php
<ul>
<?php foreach ($this->items as $item): ?>
  <li>
    <a href="<?php echo JRoute::_('index.php?option=com_world&view=greet&id=' . $item->slug); ?>">
      <?php echo $item->greeting; ?>
    </a>
  </li>
<?php endforeach; ?>
</ul>
```

> **Note:**
> JCB creates the `slug` automatically in the model (via `alias` + `id`).
> You can also use the helper route method:
> `WorldHelperRoute::getGreetRoute($slug)`
> **نکته:**
> JCB به‌طور خودکار `slug` را در مدل ایجاد می‌کند (از طریق `alias` + `id`).
> همچنین می‌توانید از متد مسیر هلپر استفاده کنید:
> `WorldHelperRoute::getGreetRoute($slug)`

Recompile and install.
دوباره کامپایل و نصب کنید.

---

## 9. Add Edit Links on Frontend
## ۹. افزودن پیوندهای ویرایش در فرانت‌اند

[34:55](https://youtu.be/1KBBtQUxMTc?t=2095)

In the **Custom PHP Tab** of the site view:
در **تب PHP سفارشی** ویوی سایت:

```php
$this->edit = JRoute::_('index.php?option=com_world&task=greeting.edit');
```

In the template:
در قالب:

```php
<a href="<?php echo $this->edit . '&id=' . $this->item->id; ?>">Edit</a>
```

Recompile and Install.
If you click **Edit** without permission, Joomla shows "Not permitted."
Login as an authorized user to see the edit form.
دوباره کامپایل و نصب کنید.
اگر بدون مجوز روی **ویرایش** کلیک کنید، جوملا پیام "مجاز نیست." را نشان می‌دهد
برای مشاهده فرم ویرایش با حساب کاربری مجاز وارد شوید.

---

## 10. Verify Permissions Logic
## ۱۰. بررسی منطق مجوزها

[38:40](https://youtu.be/1KBBtQUxMTc?t=2320)

The helper class (`/admin/helpers/world.php`) contains:
کلاس هلپر (`/admin/helpers/world.php`) شامل موارد زیر است:

```php
getActions($view, $id = 0)
```

This returns permissions such as:
این کار مجوزهایی مانند موارد زیر را برمی‌گرداند:

* `core.create`
* `core.edit`
* `core.delete`
* `core.edit.state`

Use these to show or hide buttons depending on user rights in your templates.
از این موارد برای نمایش یا پنهان کردن دکمه‌ها در قالب‌هایتان بسته به حقوق کاربر استفاده کنید.

---

## Result
## نتیجه

You've now built a Joomla component that supports:
شما' اکنون یک کامپوننت جوملا ساخته‌اید که از موارد زیر پشتیبانی می‌کند:

* Admin field definitions and database integration
* تعریف فیلدهای ادمین و یکپارچه‌سازی دیتابیس
* Dynamic Gets and site views
* Dynamic Getها و ویوهای سایت
* Versioning and permissions
* نسخه‌بندی و مجوزها
* Public frontend display and editing
* نمایش و ویرایش عمومی در فرانت‌اند

Your new **Hello World** component demonstrates how quickly JCB can generate powerful Joomla applications with just a few clicks.
کامپوننت جدید **Hello World** شما نشان می‌دهد که JCB با تنها چند کلیک چقدر سریع می‌تواند برنامه‌های قدرتمند جوملا ایجاد کند.

---
