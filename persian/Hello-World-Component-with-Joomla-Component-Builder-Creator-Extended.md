# Building a Hello World Component with Joomla Component Builder v2.6.0
# ساخت یک کامپوننت Hello World با جوملا کامپوننت بیلدر نسخه ۲.6.0

*Based on tutorial: "Hello World Component with Joomla Component Builder Creator - Extended"* 
*(Updated for JCB v2.6.0)* 
*بر اساس آموزش: "Hello World Component with Joomla Component Builder Creator - Extended"* 
*(به‌روزرسانی‌شده برای JCB v2.6.0)* 

---

## Overview
## مرور

[00:00:00](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s) 
This guide explains how to create a **Hello World Component** using **Joomla Component Builder (JCB)** version **2.6.0**. 
JCB is a comprehensive framework for building Joomla components visually, automating repetitive code, and maintaining uniform conventions across projects.
این راهنما توضیح می‌دهد چگونه با استفاده از جوملا کامپوننت بیلدر JCB یک کامپوننت **Hello World Component** بسازید**()** نسخه **2.6.0**. 
JCB چارچوبی جامع برای ساخت کامپوننت‌های جوملا به‌صورت بصری است، که کدنویسی تکراری را خودکار می‌کند، و قراردادهای یکنواخت را در سراسر پروژه‌ها حفظ می‌کند.

---

## 1. Introduction to Joomla Component Builder
## ۱. معرفی جوملا کامپوننت بیلدر

### Purpose
### هدف

[00:00:41](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m41s) 
JCB automates the creation of Joomla components by compiling standardized, boilerplate structures into installable extensions. 
Changes made in the JCB compiler are instantly applied across all components.
JCB با کامپایل ساختارهای استاندارد و آماده در قالب افزونه‌های قابل‌نصب، ایجاد کامپوننت‌های جوملا را خودکار می‌کند. 
تغییرات ایجادشده در کامپایلر JCB فوراً در همهٔ کامپوننت‌ها اعمال می‌شوند.

### Key Concept
### مفهوم کلیدی

- Make **one change**, recompile, and apply it to all components.
- **یک تغییر**، دوباره کامپایل کنید، و آن را روی همهٔ کامپوننت‌ها اعمال کنید.
- Maintain consistent **object-oriented conventions**.
- **شیء-گرا**.
- JCB automatically handles boilerplate code generation for Joomla components.
- JCB تولید خودکار کدهای آماده برای کامپوننت‌های جوملا را انجام می‌دهد.

---

## 2. Requirements and Setup
## ۲. پیش‌نیازها و راه‌اندازی

### Prerequisites
### پیش‌نیازها

[00:04:08](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m08s) 
- Basic knowledge of **PHP** and the **Joomla API**. 
- آشنایی اولیه با **PHP** و **API جوملا**. 
- Familiarity with **database structures** (tables, fields, and relationships).
- آشنایی با ساختارهای دیتابیس**database structures** (tables، fields، و روابط).

> **Tip:** If you're new to Joomla development, review Joomla's *Article Manager XML structures* for examples of database field mappings.
> **نکته:** اگر'تازه‌کار توسعهٔ جوملا هستید، ساختارهای XML مدیریت مقالهٔ جوملا's *Article Manager XML structures* را برای نمونه‌هایی از نگاشت فیلدهای دیتابیس. بررسی کنید

### Recommended Environment
### محیط پیشنهادی

[00:08:01](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m01s) 
- Install Joomla locally or on a private development server.
- جوملا را به‌صورت محلی یا روی یک سرور توسعهٔ خصوصی نصب کنید.
- Use an IDE (such as PhpStorm or VS Code) for editing JCB-generated code.
- برای ویرایش کد تولیدشدهٔ JCB(از یک IDE) مانند PhpStorm یا VS Code- استفاده کنید.

> A local setup makes it easier to extract custom code and re-import it during compilation.
> یک راه‌اندازی محلی استخراج کد سفارشی و وارد کردن مجدد آن هنگام کامپایل را آسان‌تر می‌کند-.

---

## 3. Installing Joomla Component Builder
## ۳. نصب جوملا کامپوننت بیلدر

### Step 1: Access Joomla Admin
### ۱. دسترسی به ادمین جوملا

[00:09:56](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m56s) 
Navigate to **System → Manage → Install**.
به **System → Manage → Install** بروید.

### Step 2: Choose Installation Method
### ۲. انتخاب روش نصب

- **From Package:** Download JCB's `.zip` from GitHub or the official site. 
- **از بسته:** JCB's `.zip` از گیت‌هاب یا وب‌سایت رسمی. 
- **From URL:** Paste the GitHub repository URL. 
- **از URL:** نشانی مخزن GitHub را جای‌گذاری کنید. 
- **From Web:** Find "Component Builder" under *Tools → Developing Tools* and click **Install**.
- **از وب:** "کامپوننت بیلدر" را در *ابزارها → ابزارهای توسعه* پیدا کنید و روی **نصب**. کلیک کنید

> The JCB package is large; installation speed depends on your internet connection.
> بستهٔ JCB حجیم است; سرعت نصب به اتصال اینترنت شما بستگی دارد.

---

## 4. Understanding JCB's Structure
## ۴. درک ساختار JCB'

### Components, Admin Views, and Fields
### کامپوننت‌ها، ویوهای ادمین، و فیلدها

[00:11:57](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h11m57s) 
To create a component:
برای ایجاد یک کامپوننت:
1. Define **Field Types**.
1. **انواع فیلد** را تعریف کنید.
2. Create **Fields** using those Field Types.
2. با استفاده از آن انواع فیلد **فیلدها** را ایجاد کنید.
3. Create **Admin Views**, which act as database tables.
3. **ویوهای ادمین** را ایجاد کنید، که مانند جدول‌های دیتابیس عمل می‌کنند.
4. Link Admin Views to your **Component**.
4. ویوهای ادمین را به **کامپوننت** خود پیوند دهید.

**Relationships:**
**روابط:**
- **Admin Views** → Database Tables 
- **ویوهای ادمین** → جدول‌های دیتابیس 
- **Fields** → Database Columns 
- **فیلدها** → ستون‌های دیتابیس 
- **Field Types** → XML field definitions
- **انواع فیلد** → تعریف‌های فیلد XML

### Backend Before Frontend
### ابتدا بک‌اند سپس فرانت‌اند

[00:13:34](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h13m34s) 
Always build the backend (Admin Views and database structure) before creating frontend Site Views.
همیشه پیش از ایجاد ویوهای سایت فرانت‌اند بک‌اند (ویوهای ادمین و ساختار دیتابیس) را بسازید.

---

## 5. Creating Field Types
## ۵. ایجاد انواع فیلد

[00:14:15](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h14m15s) 
JCB comes preloaded with many **Field Types** (e.g., Text, Radio, Checkbox, Date, List). 
You can extend or modify them as Joomla evolves.
JCB با تعداد زیادی نوع فیلد از پیش بارگذاری شده است**** (..، متن، رادیویی، چک‌باکس، تاریخ، فهرست). 
با تکامل جوملا می‌توانید آن‌ها را گسترش دهید یا تغییر دهید.

> **Note:** Joomla deprecated *Repeatable Fields*; use **Subform Fields** instead.
> **توجه:** جوملا *فیلدهای تکرارشونده* را منسوخ کرده است; به‌جای آن از **فیلدهای ساب‌فرم** استفاده کنید.

### Example: Adding a Custom Field Type
### مثال: افزودن یک نوع فیلد سفارشی

1. Go to **Fieldtypes → New**.
1. به **انواع فیلد → جدید** بروید.
2. Define its **properties**:
2. **ویژگی‌های** آن را تعریف کنید:
   - Name 
   - نام 
   - Default value 
   - مقدار پیش‌فرض 
   - Adjustable / Mandatory / Translatable 
   - قابل تنظیم / اجباری / قابل ترجمه 
   - Description 
   - توضیحات 

Example of XML definition inside a Field Type:
نمونه‌ای از تعریف XML درون یک نوع فیلد:

```xml
<field
    name="example_text"
    type="text"
    label="Example Text"
    description="Add your text here."
    required="true"
    default=""
/>
```

---

## 6. Creating Fields
## ۶. ایجاد فیلدها

[00:17:42](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h17m42s)
We'll create a **Text Field** named "Greetings".
ما یک فیلد '**Text Field** با نام "Greetings". ایجاد می‌کنیم

### Steps
### مراحل

1. Go to **Fields → New**.
1. به **Fields → New** بروید.
2. Select **Field Type: Text**.
2. **Field Type: Text** را انتخاب کنید.
3. Fill in details:
3. جزئیات را وارد کنید:

   * **Label:** `Greetings`
   * **برچسب:** `Greetings`
   * **Name:** `greeting`
   * **نام:** `greeting`
   * **Hint:** `Add greeting here`
   * **نکته:** `Add greeting here`
   * **Type:** Text
   * **نوع:** متن
   * **Default:** (leave empty)
   * **Default:** (خالی بگذارید)
4. Save & Close.
4. ذخیره & بستن.

---

## 7. Creating an Admin View
## ۷. ایجاد یک ویوی مدیریتی

[00:24:46](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h24m46s)
Admin Views represent your backend database tables.
ویوهای ادمین نمایانگر جدول‌های دیتابیس بک‌اند شما هستند.

### Step-by-Step
### مرحله-به-مرحله

1. Go to **Admin Views → New**.
1. به **Admin Views → New** بروید.
2. **System Name:** `greetings_first`
2. **نام سیستم:** `greetings_first`
3. **Single Record View:** `Greeting`
3. **ویوی تک‌رکورد:** `Greeting`
4. **List Record View:** `Greetings`
4. **ویوی رکورد لیست:** `Greetings`
5. **Type:** `Read & Write`
5. **نوع:** `Read & Write`
6. **Short Description:** `Manages greetings records`
6. **توضیح کوتاه:** `Manages greetings records`
7. Save the view once (this creates the database structure).
7. ویو را یک‌بار ذخیره کنید (این کار ساختار دیتابیس را ایجاد می‌کند).

### Linking Fields
### پیوند دادن فیلدها

[00:29:45](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h29m45s)

1. Open **Fields and Conditions** tab.
1. زبانهٔ **Fields and Conditions** را باز کنید.
2. Click **Create Linked Fields** → Add the Fields you've created.
2. روی **Create Linked Fields** → فیلدهایی را که've created. اضافه کنید
3. Configure field properties:
3. ویژگی‌های فیلد را پیکربندی کنید:

   * Show in Admin List View.
   * در ویوی لیست ادمین نمایش داده شود.
   * Order (e.g., "Name" first, "Greetings" second).
   * ترتیب (e.g.، "نام" اول، "درودها" دوم).
   * Set sortable, searchable, and linkable as needed.
   * در صورت نیاز، مرتب‌سازی، جست‌وجو و پیوندپذیری را فعال کنید.

Example configuration:
نمونه پیکربندی:

```json
{
  "field": "greetings",
  "list_order": 2,
  "sortable": true,
  "searchable": true,
  "linkable": false
}
```

Save and close the Admin View.
ویوی ادمین را ذخیره کنید و ببندید.

---

## 8. Creating the Component
## ۸. ایجاد کامپوننت

[00:33:11](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h33m11s)
Now create the **Hello World Component**.
اکنون **کامپوننت Hello World** را ایجاد کنید.

### Steps
### مراحل

1. Go to **Components → New**.
1. به **Components → New** بروید.
2. **System Name:** `hello_world_v2`
2. **نام سیستم:** `hello_world_v2`
3. **Code Name:** `Hello World`
3. **نام کد:** `Hello World`
4. **Version:** `2.0.0`
4. **نسخه:** `2.0.0`
5. Add company name, author, and description.
5. افزودن نام شرکت، نویسنده، و توضیحات.
6. Save once.
6. یک بار ذخیره کنید.

### Link the Admin View
### پیوند دادن ویوی ادمین

[00:34:01](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h34m01s)
In the component settings:
در تنظیمات کامپوننت:

* Click **Create Component Admin View**.
* روی **Create Component Admin View** کلیک کنید.
* Select the previously created **Greetings** view.
* ویوی **Greetings** که قبلاً ایجاد کرده‌اید را انتخاب کنید.
* Choose an icon (Icomoon default) and assign it to the Main Menu.
* یک آیکون انتخاب کنید (پیش‌فرض Icomoon) و آن را به منوی اصلی اختصاص دهید.
* Enable "Add Record" on Dashboard.
* فعال‌کردن "افزودن رکورد" در داشبورد.

Enable the following:
موارد زیر را فعال کنید:

* Auto Check-in
* بررسی خودکار-داخل
* Keep History
* نگه‌داری تاریخچه
* Has Metadata
* دارای فراداده
* Access Control (Public / Registered / Special)
* کنترل دسترسی (عمومی / ثبت‌نام‌شده / ویژه)

Save and close.
ذخیره کنید و ببندید.

---

## 9. Compiling and Installing the Component
## ۹. کامپوننت را کامپایل و نصب کنید

[00:43:04](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h43m04s)

1. Go to **Compiler**.
1. به **کامپایلر** بروید.
2. Select your component.
2. کامپوننت خود را انتخاب کنید.
3. Click **Compile**.
3. روی **کامپایل** کلیک کنید.

JCB will generate:
JCB موارد زیر را تولید می‌کند:

* ~9,000 lines of PHP
* ~9,000 خط PHP
* 51 folders
* 51 پوشه
* 122 files
* 122 فایل

[00:44:17](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h44m17s)
Once compiled, click **Install on this Joomla site** or use the `.zip` package via Joomla's installer.
پس از کامپایل، کلیک کنید **Install on this Joomla site** یا از بستهٔ `.zip` از طریق نصب‌کنندهٔ جوملا's. استفاده کنید

---

## 10. Adding Icons and Images
## ۱۰. افزودن آیکون‌ها و تصاویر

[00:44:42](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h44m42s)
If your component lacks an icon:
اگر کامپوننت شما آیکون ندارد:

1. Edit the Admin View → assign icons for "List" and "Add".
1. آیکون‌های ویوی مدیریتی را برای → "List" و "Add". اختصاص دهید
2. Recompile and reinstall.
2. دوباره کامپایل و نصب کنید.

You'll now see the new icons in the Joomla admin.
اکنون آیکون‌های جدید را در ادمین جوملا می‌بینید'.

---

## 11. Adding Dynamic GETs
## ۱۱. افزودن Dynamic GETها

[00:48:42](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h48m42s)
Dynamic GETs are queries that define what data is fetched from your component's database for frontend use.
Dynamic GETها کوئری‌هایی هستند که مشخص می‌کنند برای استفاده در فرانت‌اند چه داده‌هایی از دیتابیس کامپوننت شما دریافت شوند'.

### Create Two Dynamic GETs
### دو Dynamic GET ایجاد کنید

* **ListGreetings:** returns all published greetings.
* **ListGreetings:** همه پیام‌های خوشامدگویی منتشرشده را برمی‌گرداند.
* **Greeting:** returns one greeting by ID.
* **Greeting:** یک پیام خوشامدگویی را بر اساس شناسه برمی‌گرداند.

Example configuration for **ListGreetings**:
نمونه پیکربندی برای **ListGreetings**:

```php
WHERE a.published = 1
ORDER BY a.ordering ASC
```

For **Greeting**, add:
برای **Greeting**، این مورد را اضافه کنید:

```php
WHERE a.id = :id
```

and pass the ID via URL.
و شناسه را از طریق URL ارسال کنید.

You can also join Joomla's user table:
همچنین می‌توانید جدول کاربران جوملا را پیوند دهید':

```sql
JOIN #__users AS b ON a.created_by = b.id
```

Save both Dynamic GETs.
هر دو Dynamic GET را ذخیره کنید.

---

## 12. Creating Site Views
## ۱۲. ایجاد ویوهای سایت

### Site View 1: List View ("Greetings")
### ویوی سایت 1: ویوی لیست ("Greetings")

[00:58:30](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h58m30s)

1. Go to **Site Views → New**.
1. به **ویوهای سایت → جدید** بروید.
2. **System Name:** `greetings`
2. **نام سیستم:** `greetings`
3. **Code Name:** `greetings`
3. **نام کد:** `greetings`
4. **Main Get:** `ListGreetings`
4. **دریافت اصلی:** `ListGreetings`
5. Save.
5. ذخیره کنید.

#### Snippet Example
#### نمونه قطعه‌کد

```php
<?php foreach ($this->items as $item) : ?>
    <p><?php echo $item->name; ?></p>
<?php endforeach; ?>
```

---

### Site View 2: Single View ("Greeted")
### ویوی سایت 2: ویوی تکی ("Greeted")

[01:23:56](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=01h23m56s)

1. Create another Site View called **Greeted**.
1. یک ویوی سایت دیگر با نام **Greeted** ایجاد کنید.
2. **Main Get:** `Greeting`
2. **دریافت اصلی:** `Greeting`
3. Add simple panel display.
3. یک نمایش ساده در پنل اضافه کنید.

Example:
مثال:

```php
<div class="uk-panel">
  <h3><?php echo $this->item->name; ?></h3>
  <p><?php echo $this->item->greeting; ?></p>
</div>
```

Link both Site Views to the component under **Component → Site Views**.
هر دو ویوی سایت را در بخش **کامپوننت → ویوهای سایت** به کامپوننت پیوند دهید.

---

## 13. Adding the Component to the Frontend Menu
## ۱۳. افزودن کامپوننت به منوی فرانت‌اند

[01:09:53](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=01h09m53s)

1. Create several greetings in the backend.
1. چند سلام در بک‌اند ایجاد کنید.
2. Go to **Menus → Main Menu → New Menu Item**.
2. به **منوها → منوی اصلی → آیتم منوی جدید** بروید.
3. Choose **Menu Type: Hello World → Greetings (site)**.
3. **نوع منو: Hello World → Greetings (site)** را انتخاب کنید.
4. Save and close.
4. ذخیره کنید و ببندید.

If "Page not redirecting properly" occurs, check the **Access Control** on the Site View:
اگر ""صفحه به‌درستی تغییر مسیر نمی‌دهد، رخ می‌دهد **کنترل دسترسی** را در ویوی سایت بررسی کنید:

* Ensure `Public` is selected.
* مطمئن شوید که `Public` انتخاب شده است.

---

## 14. Adding the Alias Field for SEO-Friendly URLs
## ۱۴. افزودن فیلد مستعار برای نشانی‌های دوستانه برای سئو-

[01:14:11](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=01h14m11s)

1. Go to the **Admin View** → click the **Linked Fields** icon.
1. به **ویوی ادمین** بروید → روی نماد **فیلدهای پیوندشده** کلیک کنید.
2. Add the existing **Alias** field to the Greetings Admin View.
2. فیلد **Alias** موجود را به ویوی ادمین Greetings اضافه کنید.
3. Save and close.
3. ذخیره کنید و ببندید.

This creates slug-based URLs for each greeting.
این کار نشانی‌های مبتنی بر اسلاگ را برای هر پیام خوشامدگویی ایجاد می‌کند-.

---

## 15. Testing Data and Display
## ۱۵. آزمایش داده‌ها و نمایش

[01:20:46](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=01h20m46s)
Use a PHP var_dump in the site view to confirm:
برای تأیید در ویوی سایت از var_dump در PHP استفاده کنید:

```php
<?php var_dump($this->items); ?>
```

Recompile and reinstall. You'll see slugs for each item.
کامپایل مجدد و نصب مجدد کنید. پیام‌های خوشامدگویی هر آیتم را با اسلاگ خواهید دید'.

---

## 16. Linking Records Using Helper Route
## ۱۶. پیوند دادن رکوردها با استفاده از مسیر هلپر

[01:22:36](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=01h22m36s)
Each Site View has a helper route.
Use the following pattern to create links dynamically:
هر ویوی سایت یک مسیر هلپر دارد.
برای ایجاد پیوندها به‌صورت پویا از الگوی زیر استفاده کنید:

```php
<a href="<?php echo JRoute::_(
  Hello_worldHelperRoute::getGreetedRoute($item->slug)
); ?>">
  <?php echo $item->name; ?>
</a>
```

Compile and reinstall.
کامپایل و دوباره نصب کنید.

---

## 17. Managing Permissions
## ۱۷. مدیریت مجوزها

[01:41:03](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=01h41m03s)
Set permissions to control **Edit**, **Create**, and **View** access.
مجوزها را برای کنترل دسترسی **Edit**، **Create**، و **View**. تنظیم کنید

Go to:
به این بخش بروید:

* **Component Options → Permissions**
* **گزینه‌های کامپوننت → مجوزها**
* Adjust per group:
* برای هر گروه تنظیم کنید:

  * `Greetings (site) access`
  * `Greeted (site) access`
  * `core.edit`
  * `core.create`

When permission is granted:
هنگامی که مجوز اعطا می‌شود:

* Edit buttons appear.
* دکمه‌های ویرایش نمایش داده می‌شوند.
* Create buttons are visible.
* دکمه‌های ایجاد قابل مشاهده هستند.
* Unauthorized users see access restriction messages.
* کاربران غیرمجاز پیام‌های محدودیت دسترسی را می‌بینند.

Example PHP snippet for permission-controlled edit button:
نمونه قطعه‌کد PHP برای دکمه ویرایش با کنترل مجوز-:

```php
<?php if ($canDo->get('core.edit')) : ?>
  <a href="<?php echo $editLink; ?>">
    <i class="icon-pencil"></i>
  </a>
<?php endif; ?>
```

---

## 18. Editing and Creating Items from the Frontend
## ۱۸. ویرایش و ایجاد آیتم‌ها از فرانت‌اند

[01:34:52](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=01h34m52s)
Enable frontend editing:
ویرایش از فرانت‌اند را فعال کنید:

1. Add PHP checks for user authority in your List and Single Site Views.
1. بررسی‌های PHP برای اختیار کاربر را در ویوهای لیست و تکی سایت خود اضافه کنید.
2. Insert an edit link icon if permissions allow.
2. اگر مجوزها اجازه می‌دهند نماد پیوند ویرایش را درج کنید.

Example snippet:
نمونه قطعه‌کد:

```php
<?php if ($this->user->authorise('core.edit', 'com_hello_world')) : ?>
  <a href="<?php echo $editLink; ?>"><i class="icon-pencil"></i></a>
<?php endif; ?>
```

Add "Create" button with similar permission checks.
دکمه "Create" را با بررسی‌های مجوز مشابه اضافه کنید.

---

## 19. Compile and Test Again
## ۱۹. کامپایل و آزمایش دوباره

[01:43:17](https://www.youtube.com/watch?v=IQfsLYIeblk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=01h43m17s)
Recompile after each change and reinstall the component.
Test the following:
پس از هر تغییر کامپایل کنید و کامپوننت را دوباره نصب کنید.
موارد زیر را آزمایش کنید:

* View greetings list.
* فهرست سلام‌ها را مشاهده کنید.
* Open a single greeting.
* یک سلام را باز کنید.
* Edit and create new greetings.
* سلام‌های جدید ایجاد و ویرایش کنید.
* Confirm that permissions behave as expected.
* تأیید کنید که مجوزها مطابق انتظار عمل می‌کنند.

---
