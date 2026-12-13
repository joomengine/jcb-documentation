# Layout Setup
# راه‌اندازی Layout

> **Video Tutorial:** [Watch on YouTube](https://www.youtube.com/watch?v=52OLSZio0F8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
> (*Click timestamp links below to jump to specific sections in the tutorial.*)
> **آموزش ویدیویی:** [تماشا در YouTube](https://www.youtube.com/watch?v=52OLSZio0F8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
> (*برای رفتن به بخش‌های مشخص آموزش روی پیوندهای زمان‌نما در زیر کلیک کنید.*)

---

## Introduction to Layouts
## معرفی Layoutها

[00:00:00](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h00m00s)

In **Joomla Component Builder (JCB)**, layouts are used to **reuse display code** across multiple templates or site views. This helps maintain consistency and reduces duplication. The [JCB Layouts overview](./JCB-Layouts.md) explains how to initialise, reset, push, and fork layout repositories inside JCB so that the techniques in this walkthrough stay version-controlled across projects.
در **جوملا کامپوننت بیلدر (JCB)**، از لایه‌ها برای **استفادهٔ مجدد از کد نمایش** در چندین قالب یا ویوی سایت استفاده می‌شود. این کار به حفظ یکپارچگی و کاهش تکرار کمک می‌کند. مرور [لایه‌های JCB](./JCB-Layouts.md) توضیح می‌دهد چگونه مخازن لایه را در JCB مقداردهی اولیه،، بازنشانی، ارسال و انشعاب کنید تا تکنیک‌های این راهنمای گام‌به‌گام در پروژه‌ها تحت کنترل نسخه- باقی بمانند.

Layouts let you:
Layoutها به شما امکان می‌دهند:

* Share display logic between site views.
* منطق نمایش را میان ویوهای سایت به اشتراک بگذارید.
* Dynamically adapt to the context (view, data, and global parameters).
* به‌صورت پویا با زمینه(، ویو، داده‌ها و پارامترهای سراسری سازگار شوید).
* Simplify template management by separating logic from display.
* با جدا کردن منطق از نمایش مدیریت قالب را ساده کنید.

Before creating or using layouts, understand **which site view is calling the layout**, since global settings can vary per view.
پیش از ایجاد یا استفاده از Layoutها، **مشخص کنید کدام ویوی سایت Layout را فراخوانی می‌کند**، زیرا تنظیمات سراسری ممکن است برای هر ویو متفاوت باشند.

---

## How Layouts Work with Dynamic GETs
## نحوه کار Layoutها با Dynamic GETها

[00:00:34](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h00m34s)

Each **Dynamic GET** targets a specific **site view**.
For example, the `sermon (preacher.id)` dynamic get is designed for the **Preacher** view.
هر **Dynamic GET** یک **ویوی سایت** مشخص را هدف قرار می‌دهد.
برای مثال، Dynamic Get `sermon (preacher.id)` برای ویوی **Preacher** طراحی شده است.

Inside the custom script, you can define a **view key** - in this case, `"Preacher"`.
This ensures:
درون اسکریپت سفارشی، می‌توانید یک **کلید ویو** تعریف کنید - در این مورد، `"Preacher"`.
این کار تضمین می‌کند:

* Only the relevant item is passed to the layout (not the full list).
* فقط آیتم مرتبط به Layout فرستاده شود (نه کل فهرست).
* The layout adapts its display based on the calling view.
* Layout نمایش خود را بر اساس ویوی فراخواننده سازگار کند.

```php
// Example snippet from a layout context
$viewKey = 'preacher';
$item = $displayData; // the specific item passed from Dynamic Get
```

You can then customize the layout's output based on the `$viewKey`.
سپس می‌توانید خروجی لایه' را بر اساس `$viewKey`. سفارشی کنید

---

## How Templates Call Layouts
## قالب‌ها چگونه Layoutها را فراخوانی می‌کنند

[00:01:39](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h01m39s)

Templates can call layouts using `JLayoutHelper::render()`.
قالب‌ها می‌توانند با استفاده از `JLayoutHelper::render()` Layoutها را فراخوانی کنند.

Example - from the **sermon list** template:
مثال - از قالب **فهرست موعظه‌ها**:

[00:01:54](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h01m54s)

The template loops through items, prepares parameters, and passes the data to the layout.
قالب در میان آیتم‌ها حلقه می‌زند،، پارامترها را آماده می‌کند و داده‌ها را به لایه می‌فرستد.

```php
foreach ($this->items as $item) {
    $item->params = $this->params;
    $item->description = JHtmlString::truncate($item->description, 90);
    echo JLayoutHelper::render('sermonlist.item', $item);
}
```

[00:02:46](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h02m46s)

This `JLayoutHelper::render()` call will output each list item based on the selected layout.
این `JLayoutHelper::render()` فراخوانی هر آیتم فهرست را بر اساس لایهٔ انتخاب‌شده خروجی می‌دهد.

---

## Sermon List - Item Layout
## فهرست موعظه - لایهٔ آیتم

[00:03:08](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h03m08s)

Inside the **sermon list item layout**, JCB passes the `$displayData` object, which represents the current `$item`.
درون **لایهٔ آیتم فهرست موعظه**،، JCB شیء `$displayData` را می‌فرستد که نمایانگر `$item` فعلی است.

Example:
مثال:

```php
$item = $displayData;
$title = $item->get('title');
```

This allows layouts to access all fields, parameters, and global settings through `$displayData`.
این امکان را فراهم می‌کند که لایه‌ها به همه فیلدها، پارامترها، و تنظیمات سراسری از طریق `$displayData`. دسترسی داشته باشند

---

## 🗝 Using the View Key
## 🗝 استفاده از کلید ویو

[00:03:56](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h03m56s)

Layouts can use a **view key** to determine which view they are rendering (e.g., Preacher, Series, or Category).
لایه‌ها می‌توانند از یک **کلید ویو** برای تعیین ویویی که رندر می‌کنند استفاده کنند (مثلاً..، موعظه‌گر،، مجموعه یا دسته‌بندی).

By checking this key, you can create dynamic behavior:
با بررسی این کلید، می‌توانید رفتاری پویا ایجاد کنید:

* Show or hide specific data depending on the view.
* نمایش یا پنهان‌کردن داده‌های مشخص بر اساس ویو.
* Use different global settings based on `$viewKey`.
* استفاده از تنظیمات سراسری متفاوت بر اساس `$viewKey`.

This allows flexible reuse of the same layout across multiple contexts.
این کار امکان استفادهٔ مجدد و منعطف از همان لایه را در چندین زمینه فراهم می‌کند.

---

## Layout-Template Integration via Custom Script
## یکپارچه‌سازی لایه-قالب از طریق اسکریپت سفارشی

[00:05:11](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h05m11s)

In templates, JCB uses placeholders like `[[[sview]]]` to dynamically insert the **site view name**.
در قالب‌ها، JCB از پلیس هولدرهایی مانند `[[[sview]]]` برای درج پویای نام ویوی **سایت**. استفاده می‌کند

Example:
مثال:

```php
<div class="[[[sview]]]-list">
    <!-- Dynamic view-specific layout -->
</div>
```

This lets one template be reused for multiple site views without duplicating files.
این امکان می‌دهد یک قالب برای چندین ویوی سایت دوباره استفاده شود بدون آنکه فایل‌ها تکراری شوند.

---

## Dynamic Custom Views Using Templates
## ویوهای سفارشی پویا با استفاده از قالب‌ها

[00:05:46](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h05m46s)

The placeholder `[[[sview]]]` ensures dynamic insertion of the site view name.
It draws values from the **component's global parameters** - for example, `sermon_list_style`.
پلیس هولدر `[[[sview]]]` درج پویای نام ویوی سایت را تضمین می‌کند.
این مقادیر را از پارامترهای سراسری **کامپوننت'ها دریافت می‌کند** - برای مثال، `sermon_list_style`.

The template will then automatically adjust based on the current view (Preacher, Series, or Category).
سپس قالب به‌طور خودکار بر اساس ویوی فعلی تنظیم می‌شود (Preacher، Series، یا Category).

---

## config.xml and Global Parameters
## config.xml و پارامترهای سراسری

[00:07:17](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h07m17s)

These settings are defined in your component's **config.xml** file.
این تنظیمات در فایل 's **config.xml** کامپوننت شما تعریف شده‌اند.

Inside, you'll find parameters like:
درون، پارامترهایی مانند ': را خواهید یافت

* `preacher_list_style`
* `series_list_style`
* `category_list_style`

These determine the display behavior per view.
این‌ها رفتار نمایش را برای هر ویو تعیین می‌کنند.

By searching for `sermon_list_display`, you'll see how JCB uses the same logic for each view dynamically.
با جست‌وجوی `sermon_list_display`، شما'خواهید دید که JCB چگونه از منطق یکسان برای هر ویو به‌صورت پویا استفاده می‌کند.

---

## Layout Concept Explained
## توضیح مفهوم لایه

[00:09:26](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h09m26s)

Layouts work like templates but offer **more flexibility**:
لایه‌ها مانند قالب‌ها عمل می‌کنند اما **انعطاف‌پذیری بیشتری**: دارند

* You can include PHP and dynamic logic.
* می‌توانید PHP و منطق پویا را در آن‌ها بگنجانید.
* You can reuse them across multiple site views.
* می‌توانید آن‌ها را در چندین ویوی سایت دوباره استفاده کنید.
* They can handle any data passed in via `$displayData`.
* آن‌ها می‌توانند هر داده‌ای را که از طریق `$displayData`. ارسال می‌شود مدیریت کنند

 **Tip:** If you're unfamiliar with PHP, it's fine to handle display logic directly in the site view. Layouts are meant for cleaner, modular development.
 **نکته:** اگر با PHP آشنا نیستید'، اشکالی ندارد منطق نمایش را مستقیماً در ویوی سایت مدیریت کنید' لایه‌ها برای توسعه‌ای تمیزتر. و ماژولار طراحی شده‌اند،.

---

## Layout Custom Script Area
## ناحیه اسکریپت سفارشی لایه

[00:11:02](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h11m02s)

Each layout in JCB includes a **custom script area** (in the head of the layout file).
This lets you:
هر لایه در JCB شامل یک **ناحیه اسکریپت سفارشی** است (در سربرگ فایل لایه).
این امکان را به شما می‌دهد:

* Add inline PHP or JavaScript.
* PHP یا جاوااسکریپت درون‌خطی اضافه کنید.
* Modify `$displayData` dynamically.
* `$displayData` را به‌صورت پویا تغییر دهید.
* Access global settings.
* به تنظیمات سراسری دسترسی پیدا کنید.

```php
<?php
$global = $displayData;
$paramValue = $global->get('my_field');
?>
```

---

## Using a Layout Inside Another Layout
## استفاده از یک لایه درون لایه‌ای دیگر

[00:11:32](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h11m32s)

Layouts can **include other layouts** using:
لایه‌ها می‌توانند **لایه‌های دیگری را دربر بگیرند** با استفاده از:

```php
echo JLayoutHelper::render('sub.layout.name', $subData);
```

**Important:**
**مهم:**

* `$this` is not available inside layouts.
* `$this` درون لایه‌ها در دسترس نیست.
* Always rely on `$displayData` for passing data between them.
* برای انتقال داده بین آن‌ها همیشه به `$displayData` تکیه کنید.

---

## Summary
## خلاصه

| Concept            | Purpose                  | Key Reference                                                       |
| ------------------ | ------------------------ | ------------------------------------------------------------------- |
| **Layouts**        | Reusable display code    | [00:00:00](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h00m00s) |
| **Dynamic GET**    | Pass data to layouts     | [00:00:34](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h00m34s) |
| **Templates**      | Call layouts dynamically | [00:01:39](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h01m39s) |
| **View Key**       | Identify site view       | [00:03:56](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h03m56s) |
| **config.xml**     | Define global options    | [00:07:17](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h07m17s) |
| **Custom Scripts** | Add dynamic logic        | [00:11:02](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h11m02s) |
| **Nested Layouts** | Layouts inside layouts   | [00:11:32](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h11m32s) |
| مفهوم            | هدف                  | مرجع کلیدی                                                       |
| ------------------ | ------------------------ | ------------------------------------------------------------------- |
| **لایه‌ها**        | کد نمایش قابل‌استفادهٔ مجدد    | [00:00:00](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h00m00s) |
| **Dynamic GET**    | ارسال داده به لایه‌ها     | [00:00:34](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h00m34s) |
| **قالب‌ها**      | فراخوانی پویای لایه‌ها | [00:01:39](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h01m39s) |
| **کلید ویو**       | شناسایی ویوی سایت       | [00:03:56](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h03m56s) |
| **config.xml**     | تعریف گزینه‌های سراسری    | [00:07:17](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h07m17s) |
| **اسکریپت‌های سفارشی** | افزودن منطق پویا        | [00:11:02](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h11m02s) |
| **لایه‌های تو‌در‌تو** | لایه‌ها درون لایه‌ها   | [00:11:32](https://www.youtube.com/watch?v=52OLSZio0F8&t=00h11m32s) |

---

## Pro Tips
## نکته‌های حرفه‌ای

* Use **meaningful view keys** to manage logic per site view.
* از **کلیدهای ویوی معنادار** برای مدیریت منطق هر ویوی سایت. استفاده کنید
* Keep all **layout files modular** - one per display concept.
* همهٔ **فایل‌های لایه را ماژولار** - نگه دارید یکی برای هر مفهوم نمایشی.
* Reference **global parameters** in `config.xml` to standardize look and feel.
* برای یکسان‌سازی ظاهر و حس‌وحال به **پارامترهای سراسری** در `config.xml` ارجاع دهید.
* When in doubt, check `$displayData` to see what data is available.
* اگر شک دارید، `$displayData` را بررسی کنید تا ببینید چه داده‌هایی در دسترس هستند.
* Reuse layouts to maintain **DRY** (Don't Repeat Yourself) principles.
* برای حفظ اصول **DRY** (Don't Repeat Yourself) لایه‌ها را دوباره استفاده کنید.

---
