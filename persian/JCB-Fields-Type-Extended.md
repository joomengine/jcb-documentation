# JCB Fields Type Extended
# نوع فیلدهای توسعه‌یافتهٔ JCB

*(Based on the tutorial: "JCB Custom Fields Type Extended")*  
*(بر اساس آموزش: "نوع فیلد سفارشی توسعه‌یافتهٔ JCB")*  

*(Click timestamp links to open the corresponding YouTube segments.)*  
*(برای باز کردن بخش‌های متناظر در YouTube، روی پیوندهای زمان‌دار کلیک کنید.)*  

---

## Introduction

## مقدمه

[00:00:00](https://www.youtube.com/watch?v=91iIAuHZj38&t=00h00m00s)  
This tutorial provides a detailed walkthrough of how **Custom Field Types** work in Joomla Component Builder (JCB). While previous tutorials introduced basic field concepts, this updated explanation reflects improvements made in JCB's newer versions - both in interface design and compiler behavior.

این آموزش، شرحی مفصل از نحوهٔ کارکرد **انواع فیلد سفارشی** در جوملا کامپوننت بیلدر (JCB) ارائه می‌دهد. درحالی‌که آموزش‌های پیشین مفاهیم پایهٔ فیلد را معرفی کردند، این توضیح به‌روزشده بازتاب‌دهندهٔ بهبودهایی است که در نسخه‌های جدیدتر JCB اعمال شده‌اند - هم در طراحی رابط کاربری و هم در رفتار کامپایلر.

Custom Fields are among the most flexible and powerful field types in JCB, enabling you to connect data across tables, create dynamic relationships, and even add custom button actions that interact directly with other views.

فیلدهای سفارشی از انعطاف‌پذیرترین و قدرتمندترین انواع فیلد در JCB هستند، و امکان اتصال داده‌ها میان جدول‌ها، ایجاد رابطه‌های پویا، و حتی افزودن کنش‌های دکمهٔ سفارشی را فراهم می‌کنند که مستقیماً با ویوهای دیگر تعامل دارند.

---

## Understanding Custom Fields

## درک فیلدهای سفارشی

### What Are Custom Fields?

### فیلدهای سفارشی چیستند?

[00:01:31](https://www.youtube.com/watch?v=91iIAuHZj38&t=00h01m31s)  
Custom Fields allow you to **connect one table to another** - linking data between views. They can build one-to-one or one-to-many relationships and generate dynamic lists that pull data from other tables.

فیلدهای سفارشی به شما امکان می‌دهند **یک جدول را به جدول دیگر متصل کنید** - و داده‌ها را میان ویوها پیوند دهید. آن‌ها می‌توانند رابطه‌های یک‌به‌یک یا یک‌به‌چند ایجاد کنند و فهرست‌های پویایی بسازند که داده‌ها را از جدول‌های دیگر می‌گیرند.

They're not just dropdowns; they can become the backbone of interrelated component structures. Because of their flexibility, Custom Fields are often used for entity linking, dynamic select options, or interactive field types.

آن‌ها فقط منوهای کشویی نیستند; می‌توانند ستون فقرات ساختارهای به‌هم‌مرتبط کامپوننت شوند. به‌دلیل انعطاف‌پذیری‌شان، فیلدهای سفارشی اغلب برای پیوند موجودیت‌ها، گزینه‌های انتخاب پویای فیلد، یا انواع فیلد تعاملی به‌کار می‌روند.

---

## Joomla Concept of Custom Fields

## مفهوم جوملا از فیلدهای سفارشی

[00:02:24](https://www.youtube.com/watch?v=91iIAuHZj38&t=00h02m24s)  
Custom Fields are rooted in Joomla's own field system. In your component's **`models/fields/`** folder, each field type corresponds to a PHP file defining its behavior.

فیلدهای سفارشی ریشه در سیستم فیلد خود جوملا دارند. در پوشهٔ **`models/fields/`** کامپوننت شما، هر نوع فیلد با یک فایل PHP متناظر است که رفتار آن را تعریف می‌کند.

When JCB compiles your component, it creates these files automatically - for example, `preachers.php` - and ensures the XML form references them via the `<addfieldpath>` directive.

وقتی JCB کامپوننت شما را کامپایل می‌کند، این فایل‌ها را به‌طور خودکار ایجاد می‌کند - برای مثال، `preachers.php` - و اطمینان می‌دهد که فرم XML از طریق دستورالعمل `<addfieldpath>` به آن‌ها ارجاع می‌دهد.

```xml
<addfieldpath path="administrator/components/com_example/models/fields" />

---
