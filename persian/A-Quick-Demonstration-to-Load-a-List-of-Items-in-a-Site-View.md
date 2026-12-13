# A Quick Demonstration to Load a List of Items in a Site View
# نمایشی سریع برای بارگذاری فهرستی از آیتم‌ها در یک ویوی سایت

This tutorial demonstrates how to build and configure a **List View** in Joomla Component Builder (JCB) using both **Dynamic GET** and **AJAX (FooTable)** methods. It also covers how to integrate the list into a Site View, adjust templates, and manage configuration fields - following the exact Joomla Component Builder workflow.
این آموزش نشان می‌دهد چگونه با استفاده از هر دو روش **Dynamic GET** و **AJAX (FooTable)**، یک **ویوی لیست** در جوملا کامپوننت بیلدر (JCB) بسازید و پیکربندی کنید. همچنین نحوهٔ ادغام این فهرست در یک ویوی سایت، تنظیم قالب‌ها و مدیریت فیلدهای پیکربندی را پوشش می‌دهد - مطابق با گردش‌کار دقیق جوملا کامپوننت بیلدر.

>  **Goal:** Load a list of items (sermons, in this case) in a Joomla Site View without filters, complete with pagination and layout control.
>  **هدف:** بارگذاری فهرستی از آیتم‌ها (در این مورد، موعظه‌ها) در یک ویوی سایت جوملا، بدون فیلتر و همراه با صفحه‌بندی و کنترل لایه‌بندی.

---

## Overview
## مرور
In Joomla Component Builder, **Site Views** define what users see on the frontend. You can use **Dynamic GET queries** to pull data from your database tables and display it in lists, grids, or tables.  
This tutorial extends the Sermon Distributor example component to demonstrate loading **all sermons** in a single site view, with flexible display options.
در جوملا کامپوننت بیلدر، **ویوهای سایت** آنچه کاربران در فرانت‌اند می‌بینند را تعریف می‌کنند. می‌توانید از **کوئری‌های Dynamic GET** برای دریافت داده از جدول‌های دیتابیس و نمایش آن‌ها در فهرست‌ها، شبکه‌ها، یا جدول‌ها استفاده کنید.  
این آموزش کامپوننت نمونه Sermon Distributor را گسترش می‌دهد تا بارگذاری **همه موعظه‌ها** را در یک ویوی سایت، با گزینه‌های نمایش انعطاف‌پذیر نشان دهد.

---

## Step 1: Review Existing Site Views  
## ۱. مرور ویوهای سایت موجود  
[00:00:35](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h00m35s)

Begin by examining your existing Site Views inside JCB.  
In this example, the Sermon Distributor component already includes several views:
با بررسی ویوهای سایت موجود خود در JCB شروع کنید.  
در این مثال، کامپوننت Sermon Distributor از قبل چندین ویو دارد:

- Sermons  
- موعظه‌ها  
- Preachers  
- واعظان  
- Series  
- مجموعه‌ها  
- Categories  
- دسته‌بندی‌ها  
- API  

For this tutorial, we'll modify the **Preachers** view because it's a **List Query**, suitable for demonstration.
برای این آموزش، ما' ویوی **Preachers** را تغییر می‌دهیم چون این' یک **کوئری فهرست**، مناسب برای نمایش است.

---

## Step 2: Understand the Two List-Building Methods  
## ۲. آشنایی با دو روش ساخت فهرست-  
[00:01:05](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h01m05s)

There are **two main approaches** to load a list of items in a site view:
برای بارگذاری فهرستی از آیتم‌ها در یک ویوی سایت **دو روش اصلی** وجود دارد:

1. **Dynamic GET (standard method)**  
1. **Dynamic GET (روش استاندارد)**  
   - Built directly within JCB.  
   - مستقیماً در JCB ساخته می‌شود.  
   - Good for small to medium datasets (~100 items per page).  
   - برای مجموعه‌داده‌های کوچک تا متوسط (~100 آیتم در هر صفحه) مناسب است.  
   - Uses pagination.  
   - از صفحه‌بندی استفاده می‌کند.  

2. **AJAX (advanced method using FooTable)**  
2. **AJAX (روش پیشرفته با استفاده از FooTable)**  
   - Loads large datasets (up to 10,000 items).  
   - مجموعه‌داده‌های بزرگ (تا 10,000 آیتم) را بارگذاری می‌کند.  
   - Uses asynchronous loading via JavaScript and JSON endpoints.  
   - از بارگذاری ناهمگام از طریق جاوااسکریپت و نقطه‌های پایانی JSON استفاده می‌کند.  
   - Ideal for responsive and editable tables.
   - برای جدول‌های واکنش‌گرا و قابل‌ویرایش ایده‌آل است.

> **Tip:** If your dataset exceeds ~100 records per page, prefer the AJAX + FooTable approach for better performance and user experience.
> **نکته:** اگر مجموعه‌داده‌تان از ~100 رکورد در هر صفحه بیشتر است، برای عملکرد و تجربه کاربری بهتر روش AJAX + FooTable را ترجیح دهید.

---

## Step 3: Review the AJAX FooTable Example  
## ۳. مرور نمونه AJAX FooTable  
[00:02:35](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h02m35s)

FooTable dynamically loads data into an HTML table with only minimal JavaScript:
FooTable داده‌ها را به‌صورت پویا در یک جدول HTML و با حداقل جاوااسکریپت بارگذاری می‌کند:

- A **URL for the column headers** (JSON source)  
- یک **نشانی اینترنتی برای سرستون‌ها** (منبع JSON)  
- A **URL for the item data** (JSON endpoint)  
- یک **نشانی اینترنتی برای داده‌های آیتم‌ها** (نقطه پایانی JSON)  

```html
<table id="sermons-table" class="footable"></table>
<script>
  $('#sermons-table').footable({
      "columns": "path/to/columns.json",
      "rows": "path/to/items.json"
  });
</script>
````

This method supports:
این روش از موارد زیر پشتیبانی می‌کند:

* **Responsive layouts**
* **لایه‌های واکنش‌گرا**
* **Instant editing**
* **ویرایش فوری**
* **Pagination within the table**
* **صفحه‌بندی درون جدول**

> ⚙️ Joomla also provides similar table libraries, but FooTable remains a reliable, lightweight solution that integrates smoothly with JCB.
> ⚙️ جوملا همچنین کتابخانه‌های جدولی مشابهی ارائه می‌دهد،، اما FooTable همچنان راهکاری مطمئن و سبک‌وزن است که به‌خوبی با JCB یکپارچه می‌شود.

---

## Step 4: Build a Dynamic GET Query
## ۴. ساخت کوئری Dynamic GET

[00:06:00](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h06m00s)

Navigate to **Dynamic GETs** in JCB.
You'll see existing queries - for example, fetching sermons or preachers. Each "List Query" retrieves multiple records from the database.
در JCB به **Dynamic GETs** بروید.
کوئری‌های موجود را' می‌بینید-، برای مثال کوئری‌هایی برای دریافت موعظه‌ها یا موعظه‌گران. هر "کوئری فهرست" چندین رکورد را از دیتابیس دریافت می‌کند.

We'll create a new one called **`Sermons All`**.
ما' مورد جدیدی با نام **`Sermons All`**. ایجاد می‌کنیم

1. **Duplicate** an existing Sermons GET query.
1. یک کوئری GET موجود برای موعظه‌ها را **تکثیر** کنید.
2. Rename it to **`Sermons All`**.
2. نام آن را به **`Sermons All`** تغییر دهید.
3. Remove unnecessary filters (like `preacher_id`).
3. فیلترهای غیرضروری (مانند `preacher_id`) را حذف کنید.
4. Keep only the **access level** filter for good practice.
4. برای رعایت رویه‌های درست فقط فیلتر **سطح دسترسی** را نگه دارید.

This ensures that all sermons are loaded, respecting Joomla access permissions.
با این کار، همه موعظه‌ها بارگذاری می‌شوند و مجوزهای دسترسی جوملا رعایت می‌شوند.

---

## 🔗 Step 5: Understanding Helper Routes
## 🔗 مرحله ۵: آشنایی با مسیرهای هلپر

[00:08:01](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h08m01s)

JCB auto-generates helper classes (e.g., `/helpers/route.php`) that build frontend URLs dynamically.
Each list or item link uses route helpers like:
JCB کلاس‌های هلپر را به‌طور خودکار- تولید می‌کند (مثلاً..، `/helpers/route.php`) که URLهای فرانت‌اند را به‌صورت پویا می‌سازند.
هر پیوند فهرست یا آیتم از هلپرهای مسیر مانند این استفاده می‌کند:

```php
SermondistributorHelperRoute::getSermonRoute($slug);
SermondistributorHelperRoute::getSeriesRoute($slug);
```

These static methods:
این متدهای ایستا:

* Create SEO-friendly URLs based on the item's slug (`alias:id`).
* ایجاد URLهای سازگار با SEO بر اساس اسلاگ آیتم-'s slug (`alias:id`).
* Append the correct `Itemid` for menu context.
* `Itemid` درست را برای زمینه منو اضافه می‌کنند.
* Use `JRoute::_()` to convert URLs according to Joomla's SEF settings.
* از `JRoute::_()` برای تبدیل URLها مطابق با تنظیمات SEF جوملا' استفاده کنید.

> **Note:** You rarely need to manually modify these - JCB handles their generation dynamically.
> **یادداشت:** به‌ندرت لازم است این موارد را به‌صورت دستی تغییر دهید - JCB تولید آن‌ها را به‌صورت پویا مدیریت می‌کند.

---

## Step 6: Create the Site View "All Sermons"
## ۶. ایجاد ویوی سایت "همه موعظه‌ها"

[00:14:27](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h14m27s)

Now that we have a working query, create a new **Site View** called **"All Sermons"**:
حالا که یک کوئری کارآمد داریم، یک **ویوی سایت** جدید با نام **"All Sermons"** ایجاد کنید:

1. Duplicate the existing **Preachers** or **Sermons** site view.
1. ویوی سایت موجود **واعظان** یا **موعظه‌ها** را تکثیر کنید.
2. Rename it to **All Sermons**.
2. نام آن را به **همه موعظه‌ها** تغییر دهید.
3. Update the **Dynamic GET** source to `sermons_all`.
3. منبع **Dynamic GET** را به `sermons_all` به‌روزرسانی کنید.
4. Update `params` keys and references from `preacher` to `all`.
4. کلیدها و ارجاع‌های `params` را از `preacher` به `all` به‌روزرسانی کنید.
5. Adjust context values to use `sermon` for permissions.
5. مقادیر زمینه را برای استفاده از `sermon` جهت مجوزها تنظیم کنید.
6. Remove preacher-specific areas (like hit counters or preacher info).
6. بخش‌های مختص موعظه‌گر- را( مانند شمارنده بازدید یا اطلاعات موعظه‌گر). حذف کنید

This ensures the new view cleanly represents all sermons without filters.
با این کار ویوی جدید بدون فیلتر همه موعظه‌ها را به‌درستی نمایش می‌دهد.

---

## Step 7: Adjust Templates and Layouts
## ۷. تنظیم قالب‌ها و لایه‌ها

[00:19:08](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h19m08s)

In your JCB **Templates** area, locate and update the following layouts:
در بخش **قالب‌ها**ی JCB، لایه‌های زیر را پیدا کرده و به‌روزرسانی کنید:

* `sermons_table`
* `sermons_grid`
* `sermons_list`

Within each:
در هرکدام:

* Replace any `SView` placeholder with `all`.
* هر پلیس هولدر `SView` را با `all` جایگزین کنید.
* Update params for sermon description, category, and hits.
* پارامترهای توضیحات موعظه،، دسته‌بندی و بازدیدها را به‌روزرسانی کنید.

> **Tip:** If params aren't defined yet in the component config, they'll fall back to `0` - meaning no data loads. You'll fix this in the next step.
> **نکته:** اگر پارامترها هنوز در پیکربندی کامپوننت تعریف نشده باشند'، آن‌ها به' مقدار پیش‌فرض `0` - برمی‌گردند یعنی هیچ داده‌ای بارگذاری نمی‌شود. این مورد را در مرحله بعد برطرف می‌کنید'.

---

## Step 8: Extend Component Configuration Fields
## ۸. گسترش فیلدهای پیکربندی کامپوننت

[00:31:52](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h31m52s)

The component's configuration defines global display options such as:
پیکربندی کامپوننت' گزینه‌های سراسری نمایش را تعریف می‌کند مانند:

* List style (table/grid/list)
* سبک فهرست (جدول/شبکه/فهرست)
* Show/Hide description, hits, downloads, etc.
* نمایش/پنهان‌کردن توضیحات،، بازدیدها، دانلودها و غیره.

To support the new "All Sermons" view:
برای پشتیبانی از ویوی جدید "همه موعظه‌ها":

1. Go to **Component Config** in JCB.
1. در JCB به **پیکربندی کامپوننت** بروید.
2. Duplicate the relevant "Preacher" fields.
2. فیلدهای مرتبط با "موعظه‌گر" را کپی کنید.
3. Rename each to use the prefix `all_` (e.g., `all_display`, `all_hits`, `all_description`).
3. نام هرکدام را طوری تغییر دهید که از پیشوند `all_` استفاده کند (مثلاً..، `all_display`، `all_hits`، `all_description`).
4. Mark them as **Global**.
4. آن‌ها را به‌عنوان **سراسری** علامت‌گذاری کنید.
5. Add them under a new tab: **All**.
5. آن‌ها را زیر یک زبانهٔ جدید اضافه کنید: **همه**.

This ensures your "All Sermons" view has its own customizable options.
این کار تضمین می‌کند که ویوی "همه موعظه‌ها" گزینه‌های قابل‌سفارشی‌سازی مختص به خود را داشته باشد.

---

## Example: Adding Config Fields
## مثال: افزودن فیلدهای پیکربندی

Example duplicated field:
فیلد تکراری نمونه:

```
Label: Show Sermon Description
Name: all_description
Type: Radio (Yes/No)
Default: Yes
```

Add others for:
موارد دیگری برای این‌ها اضافه کنید:

* `all_table_grid_list`
* `all_hits`
* `all_icon`
* `all_colour`

After saving, JCB will include them in your component's `/config.xml`.
پس از ذخیره، JCB آن‌ها را در کامپوننت‌تان قرار می‌دهد' `/config.xml`.

---

## Step 9: Compile and Install the Component
## ۹. کامپوننت را کامپایل و نصب کنید

[00:25:38](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h25m38s)

1. Click **Compile Component**.
1. روی **کامپایل کامپوننت** کلیک کنید.
2. Install the generated ZIP file through Joomla's Extension Manager.
2. فایل ZIP تولیدشده را از طریق مدیر افزونه‌های جوملا نصب کنید'.
3. Verify the new **All Sermons** site view appears in your menu item options.
3. بررسی کنید که ویوی سایت جدید **همه موعظه‌ها** در گزینه‌های آیتم منوی شما نمایش داده شود.
4. Set appropriate **permissions** under *Options → Permissions* (e.g., allow public access).
4. مجوزهای مناسب را در **مجوزها** زیر *Options → Permissions* (e.g.، تنظیم کنید تا دسترسی عمومی مجاز شود).

---

## Step 10: Test the Frontend Display
## ۱۰. نمایش فرانت‌اند را آزمایش کنید

[00:29:38](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h29m38s)

After creating and publishing sermons, refresh the frontend.
پس از ایجاد و انتشار موعظه‌ها، فرانت‌اند را تازه‌سازی کنید.

You should now see:
اکنون باید این موارد را ببینید:

* All sermons listed in a paginated table.
* همه موعظه‌ها در یک جدول صفحه‌بندی‌شده فهرست شده‌اند.
* Correct series, category, and hit data.
* سری،، دسته‌بندی و داده‌ها را اصلاح کنید.
* Working pagination (up to 100 items per page).
* صفحه‌بندی فعال (تا 100 مورد در هر صفحه).
* Configurable layouts (grid/table/list) via backend options.
* لایه‌های قابل‌پیکربندی (شبکه‌ای/جدولی/فهرستی) از طریق گزینه‌های بک‌اند.

---

## Step 11: Verify Config Options
## ۱۱. گزینه‌های پیکربندی را بررسی کنید

[00:37:10](https://www.youtube.com/watch?v=tiTIG0RZLDQ&t=00h37m10s)

Open your component's backend → **Options**.
You'll now see a new **All** tab with settings such as:
کامپوننت خود را باز کنید's backend → **Options**.
اکنون یک 'll جدید خواهید دید **All** زبانه‌ای با تنظیماتی مانند:

* Display Style (Table / Grid / List)
* سبک نمایش (جدول / شبکه‌ای / فهرست)
* Show Hits
* نمایش بازدیدها
* Show Description
* نمایش توضیحات

Adjust and test these to confirm the view updates dynamically.
این موارد را تنظیم و آزمایش کنید تا مطمئن شوید ویو به‌صورت پویا به‌روزرسانی می‌شود.

---

## Summary
## خلاصه

You've successfully:
شما با موفقیت':

* Created a **Dynamic GET** query to load all items.
* یک کوئری **Dynamic GET** برای بارگذاری همه موارد ایجاد کردید.
* Built a **new Site View** called *All Sermons*.
* یک **ویوی سایت جدید** با نام *همه موعظه‌ها* ساختید.
* Updated **templates and params** for the new view.
* **قالب‌ها و پارامترها** را برای ویوی جدید به‌روزرسانی کردید.
* Added **component configuration fields** for custom layout control.
* **فیلدهای پیکربندی کامپوننت** را برای کنترل لایه سفارشی اضافه کردید.
* Compiled and tested your component in Joomla.
* کامپوننت خود را در جوملا کامپایل و آزمایش کردید.

This same process can be used to create similar "All Items" views for any entity in your JCB-built components.
از همین فرایند می‌توان برای ایجاد ویوهای مشابه "همهٔ موارد" برای هر موجودیتی در کامپوننت‌های ساخته‌شده با JCB-. استفاده کرد

---

## Developer Notes
## یادداشت‌های توسعه‌دهنده

* Dynamic GETs are stored under `/admin/models/get/` after compile.
* Dynamic GETها پس از کامپایل در `/admin/models/get/` ذخیره می‌شوند.
* Template overrides can be added under `/site/views/[view]/tmpl/`.
* جایگزین‌های قالب را می‌توان در `/site/views/[view]/tmpl/` اضافه کرد.
* Config fields map to XML definitions in `/admin/config.xml`.
* فیلدهای پیکربندی به تعاریف XML در `/admin/config.xml` نگاشت می‌شوند.
* Use `JRoute::_()` for SEF-compliant links.
* برای پیوندهای سازگار با SEF از `JRoute::_()` استفاده کنید-.
* Pagination defaults are managed through Joomla's core `pagination.php`.
* مقادیر پیش‌فرض صفحه‌بندی از طریق هستهٔ جوملا' مدیریت می‌شوند `pagination.php`.

---
