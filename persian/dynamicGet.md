# DynamicGet

*(Using Sermon Distributor - Preacher Get Example)*
*(استفاده از توزیع‌کننده موعظه - نمونه دریافت واعظ)*

[00:00:00](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
*Click on the timestamp links to view the relevant section in the video.*
*برای مشاهده بخش مرتبط در ویدیو روی پیوندهای زمان‌نما کلیک کنید.*

---

## Overview
## مرور

In this tutorial, we explore how to create and configure a **Dynamic Get** in **Joomla Component Builder (JCB)**. Dynamic Gets are graphically designed database queries that define how data should be fetched, joined, filtered, and structured through an easy selection query builder interface. They form a visual abstraction layer over SQL joins and filters, similar to a visual query builder, an ORM relationship graph, or a custom query composition engine.
در این آموزش، شیوه ایجاد و پیکربندی یک **Dynamic Get** را در **Joomla Component Builder (JCB)**. بررسی می‌کنیم Dynamic Getها کوئری‌های دیتابیسی هستند که به‌صورت گرافیکی طراحی می‌شوند و چگونگی واکشی،، اتصال، فیلتر و ساختاربندی داده‌ها را از طریق یک رابط آسانِ سازندهٔ کوئری انتخابی تعریف می‌کنند. آن‌ها لایه‌ای انتزاعی و بصری روی اتصال‌ها و فیلترهای SQL هستند،، مشابه یک سازندهٔ کوئری بصری، یک گراف روابط ORM یا یک موتور ترکیب کوئری سفارشی.

### What Are Dynamic Gets?
### Dynamic Getها چه هستند?

Dynamic Gets allow you to:
Dynamic Getها به شما امکان می‌دهند:

- Choose a **primary table**
- یک **جدول اصلی** انتخاب کنید
- Join **multiple related tables**
- **چندین جدول مرتبط** را پیوند دهید
- Select fields from across those joins
- فیلدها را از میان این پیوندها انتخاب کنید
- Apply **filters**, **WHERE clauses**, **ordering**, and **grouping** — all within the GUI
- **فیلترها**، را اعمال کنید **عبارت‌های WHERE**، **مرتب‌سازی**، و **گروه‌بندی** — را همگی در رابط گرافیکی

JCB then auto-generates the complete **SQL JOIN** logic, any **Joomla-compliant API interaction**, and the **PHP model code** required to support the query. As you progress through the steps below, keep this conceptual model in mind: every field you select and every join you create feeds into a maintainable, standards-compliant query without hand-written SQL.
سپس JCB به‌طور خودکار- منطق کامل **SQL JOIN** را تولید می‌کند، هرگونه **Joomla-تعامل API سازگار**، و کد مدل **PHP** موردنیاز برای پشتیبانی از کوئری. را هنگام پیش‌رفتن در مراحل زیر، این مدل مفهومی را در نظر داشته باشید: هر فیلدی که انتخاب می‌کنید و هر اتصالی که ایجاد می‌کنید، در کوئری‌ای قابل نگهداری و سازگار با استانداردها- نقش دارد که بدون SQL دست-نویس. تولید می‌شود

Using the *Sermon Distributor* component as an example, this guide demonstrates how to create a `preacher` get method, configure joins, filters, and pagination, and see how it translates into PHP code during compilation.
با استفاده از کامپوننت *Sermon Distributor* به‌عنوان مثال،، این راهنما نشان می‌دهد چگونه یک متد `preacher` get ایجاد کنید،، پیوندها، فیلترها و صفحه‌بندی را پیکربندی کنید و ببینید که هنگام کامپایل به کد PHP تبدیل می‌شود.

### How Do Dynamic Gets Integrate Into Views?
### Dynamic Getها چگونه با ویوها یکپارچه می‌شوند?

Each **Site View** or **Custom Admin View** requires a **main Dynamic Get** that defines how its item or list data is fetched from the database. You can also attach multiple additional Dynamic Gets to a single view, enabling you to merge data from different tables dynamically, cleanly, and consistently. JCB embeds this logic directly into your component's models so that the resulting component uses secure Joomla API calls, avoids repetitive code, and keeps your dataset definitions centralised.
هر **ویوی سایت** یا **ویوی ادمین سفارشی** به یک **Dynamic Get اصلی** نیاز دارد که چگونگی واکشی داده‌های آیتم یا لیست آن از دیتابیس را تعریف می‌کند. همچنین می‌توانید چند Dynamic Get اضافی را به یک ویو پیوند دهید، و داده‌ها را به‌صورت پویا،، تمیز و یکپارچه. از جدول‌های مختلف ادغام کنید JCB این منطق را مستقیماً در مدل‌های کامپوننت' شما جای می‌دهد تا کامپوننت حاصل از فراخوانی‌های امن API جوملا استفاده کند،، از کد تکراری جلوگیری کند و تعریف مجموعه‌داده‌های شما را متمرکز نگه دارد.

This architecture means the steps later in this document—assigning main and custom gets, previewing dynamic values, and wiring the results into templates—aren't ad-hoc tricks. They're the culmination of a structured workflow where every view pulls data through its declared Dynamic Gets.
این معماری به این معناست که مراحل بعدی این سند—اختصاص‌دادن دریافت‌های اصلی و سفارشی، پیش‌نمایش مقادیر پویا، و اتصال نتایج به قالب‌ها—ترفندهای فی‌البداهه نیستند'-. آن‌ها' نقطهٔ اوج یک گردش‌کار ساختاریافته هستند که در آن هر ویو داده‌ها را از طریق Dynamic Getهای تعریف‌شدهٔ خود دریافت می‌کند.

### Reset, Fork, or Customise
### بازنشانی، فورک، یا سفارشی‌سازی

Just like other JCB entities, Dynamic Gets support a Git-based update workflow. You can initialise (`Init`) from a remote repository, keep in sync via `Reset`, share improvements with `Push`, or maintain a tailored variant using `Fork`. Treat Dynamic Gets as part of your component's version-controlled assets so that complex query logic can evolve without copy-paste drift.
همانند دیگر موجودیت‌های JCB، Dynamic Gets از گردش‌کار به‌روزرسانی Git-محور پشتیبانی می‌کنند. می‌توانید (`Init`) را از یک مخزن راه‌دور مقداردهی اولیه کنید، با استفاده از `Reset` همگام بمانید، بهبودها را با `Push` به‌اشتراک بگذارید، یا با استفاده از `Fork` گونه‌ای سفارشی نگه دارید. Dynamic Gets را بخشی از دارایی‌های مؤلفه' خود بدانید که نسخه-کنترل‌شده هستند تا منطق پیچیدهٔ کوئری بتواند بدون رانشِ کپی-پیست تکامل یابد.

---

## Step 1: Selecting the Data Source
## ۱. انتخاب منبع داده

[00:00:25](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m25s)

1. Go to **Dynamic Get Builder** in JCB.
1. در JCB به **سازنده Dynamic Get** بروید.
2. Begin with a new or existing Dynamic Get.
2. با یک Dynamic Get جدید یا موجود شروع کنید.
3. Select your **Source** type. Usually, you'll start with **"Back-end view"**, as it provides the most direct integration with your component's data.
3. نوع **Source** خود را انتخاب کنید. معمولاً، شما' کار را با **"نمای پشتیبان-" شروع می‌کنید**، زیرا مستقیم‌ترین یکپارچگی را با داده‌های کامپوننت' شما فراهم می‌کند.

> **Tip:** Selecting "Back-end view" ensures stability since the "Joomla Database" option may not yet be fully reliable for all components.
> **نکته:** انتخاب نمای "پشتیبان-" پایداری را تضمین می‌کند زیرا گزینهٔ "پایگاه‌دادهٔ جوملا" ممکن است هنوز برای همهٔ کامپوننت‌ها کاملاً قابل‌اعتماد نباشد.

---

## Step 2: Understanding the Source Options
## ۲. آشنایی با گزینه‌های منبع

[00:00:50](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m50s)

There are three main data source options:
سه گزینه اصلی منبع داده وجود دارد:

1. **Back-end View** - Recommended. Pulls data directly from one of your component's views.
1. **پشتیبان- ویو** - پیشنهادی. داده‌ها را مستقیماً از یکی از ویوهای کامپوننت' شما دریافت می‌کند.
2. **Joomla Database** - Enables fetching data from *any* component's database tables.
2. **پایگاه‌دادهٔ جوملا** - دریافت داده از جدول‌های پایگاه‌دادهٔ *هر* کامپوننت' را امکان‌پذیر می‌کند.

   * Use with caution: complex table structures or relationships can cause issues.
   * با احتیاط استفاده کنید: ساختارها یا روابط پیچیده جدول‌ها ممکن است مشکل‌ساز شوند.
3. **Custom Get** - Lets you add your own PHP logic manually or let JCB generate it for you.
3. **دریافت سفارشی** - به شما امکان می‌دهد منطق PHP خود را دستی اضافه کنید یا بگذارید JCB آن را برایتان تولید کند.

[00:02:55](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m55s)

When using **Custom Get**, you can either:
هنگام استفاده از **دریافت سفارشی**، می‌توانید:

* Write the PHP code yourself, or
* کد PHP را خودتان بنویسید، یا
* Use "Custom - dropdown" to have JCB generate the structure for you automatically.
* از فهرست کشویی "سفارشی -" استفاده کنید تا JCB ساختار را به‌طور خودکار برایتان ایجاد کند.

---

## Step 3: Loading the View Fields
## ۳. بارگذاری فیلدهای ویو

[00:03:20](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m20s)

1. After selecting the **Back-end view** (for example, *Preacher*),
   JCB automatically loads all the field names of that view.
1. پس از انتخاب نمای **Back-end view** (برای مثال، *Preacher*)،
   JCB به‌طور خودکار نام همهٔ فیلدهای آن ویو را بارگذاری می‌کند.
2. Each row represents a field that will be retrieved when the Get is executed.
2. هر ردیف نمایانگر فیلدی است که هنگام اجرای Get بازیابی می‌شود.
3. The variable name column defines how the data will appear in the model.
3. ستون نام متغیر مشخص می‌کند داده‌ها چگونه در مدل نمایش داده شوند.

> **Note:** Avoid changing system fields like `asset_id`. You can remove unneeded rows, but leave key identifiers intact.
> **توجه:** از تغییر فیلدهای سیستمی مانند `asset_id` خودداری کنید. می‌توانید ردیف‌های غیرضروری را حذف کنید، اما شناسه‌های کلیدی را دست‌نخورده نگه دارید.

---

## Step 4: Get Types and Their Purpose
## ۴. انواع Get و کاربرد آن‌ها

[00:04:23](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m23s)

JCB provides four **Get Types**:
JCB چهار **نوع Get** ارائه می‌دهد:

| Get Type       | Description                       | Typical Use         |
| -------------- | --------------------------------- | ------------------- |
| `getitem`      | Retrieves a single record         | Detail view         |
| `getlistquery` | Retrieves multiple records        | List or table view  |
| `getcustom`    | Custom secondary query (single)   | Supplementary data  |
| `getcustoms`   | Custom secondary query (multiple) | Additional datasets |
| نوع Get       | توضیحات                       | کاربرد معمول         |
| -------------- | --------------------------------- | ------------------- |
| `getitem`      | یک رکورد را بازیابی می‌کند         | ویوی جزئیات         |
| `getlistquery` | چندین رکورد را بازیابی می‌کند        | ویوی لیست یا جدول  |
| `getcustom`    | کوئری ثانویه سفارشی (تکی)   | داده‌های تکمیلی  |
| `getcustoms`   | کوئری ثانویه سفارشی (چندتایی) | مجموعه‌داده‌های اضافی |

Only **one** `getitem` or `getlistquery` can exist per view.
You may, however, add multiple `getcustom` or `getcustoms` methods.
فقط **یک** `getitem` یا `getlistquery` می‌تواند در هر ویو وجود داشته باشد.
بااین‌حال، می‌توانید، چندین متد `getcustom` یا `getcustoms` اضافه کنید.

> **Tip:**
> Think of `getitem` / `getlistquery` as your **main methods**, while the `getcustom` ones are **secondary**, used to fetch supporting data.
> **نکته:**
> به `getitem` / `getlistquery` به‌عنوان متدهای **اصلی**، خود فکر کنید درحالی‌که متدهای `getcustom` برای دریافت داده‌های پشتیبان به‌کار می‌روند**ثانویه**،.

---

## Step 5: Pagination in List Queries
## ۵. صفحه‌بندی در کوئری‌های لیست

[00:06:29](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m29s)

When using `getlistquery`, you can enable or disable pagination.
هنگام استفاده از `getlistquery`، می‌توانید صفحه‌بندی را فعال یا غیرفعال کنید.

* **Yes** → Limits the results based on Joomla's **Global List Limit** (set under *System → Global Configuration → Default List Limit*).
* **بله** → نتایج را بر اساس Joomla'های **محدودیت سراسری فهرست** (تنظیم‌شده در *سیستم →پیکربندی سراسری →محدودیت پیش‌فرض فهرست*).
* **No** → Returns all results (useful for AJAX calls).
* **خیر** → همه نتایج را برمی‌گرداند (برای فراخوانی‌های AJAX مفید است).

If pagination is enabled, JCB automatically generates pagination code for both the **model** and **view**, producing standard page navigation such as `1, 2, 3`.
اگر صفحه‌بندی فعال باشد، JCB کد صفحه‌بندی را هم برای **مدل** و هم برای **ویو**، به‌طور خودکار تولید می‌کند و پیمایش استاندارد صفحات، مانند `1, 2 3`. را فراهم می‌آورد

> **Note:**
> If Bootstrap or UIkit is not active on your template, the pagination styling may need adjustment.
> **توجه:**
> اگر Bootstrap یا UIkit در قالب شما فعال نباشد، ممکن است لازم باشد سبک صفحه‌بندی را تنظیم کنید.

---

## Step 6: Joining Other Tables or Views
## ۶. پیوند دادن جدول‌ها یا ویوهای دیگر

### 6.1 - Join Data Views
### ۶.۱ - پیوند دادن ویوهای داده

[00:08:47](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m47s)

You can join your main data source with:
می‌توانید منبع داده اصلی خود را به موارد زیر پیوند دهید:

* **Categories (cb_categories)**
* **دسته‌بندی‌ها (cb_categories)**
* **Other component views**
* **ویوهای دیگر کامپوننت**

For instance, adding a *category field* automatically integrates Joomla's category system into your component.
برای نمونه، افزودن یک فیلد *category field* سیستم دسته‌بندی جوملا' را به‌طور خودکار در کامپوننت شما ادغام می‌کند.

### 6.2 - Joint View Tables
### ۶.۲ - جدول‌های ویوی پیوندی

[00:10:23](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h10m23s)

You can:
می‌توانید:

* Join single or multiple rows from other views
* یک یا چند ردیف از ویوهای دیگر را پیوند دهید
* Rename field prefixes (e.g., `series_name`) to avoid conflicts
* پیشوندهای فیلد را تغییر دهید (e.g.، `series_name`) تا از تداخل جلوگیری شود
* Use **AS** aliases (limited from `a` to `zz`) to map joined tables uniquely
* برای نگاشت یکتای جدول‌های پیوندی از نام‌های مستعار **AS** (محدود به `a` تا `zz`) استفاده کنید

The *Return Row Type* can be:
*نوع ردیف برگشتی* می‌تواند چنین باشد:

* **Single** → One record joined
* **تکی** → یک رکورد پیوندخورده
* **Multiple** → Multiple related records joined
* **چندتایی** → چندین رکورد مرتبط پیوندخورده

Define the relationship using the **On Field** mapping (e.g., `a.series = c.id`).
رابطه را با استفاده از نگاشت **On Field** تعریف کنید (e.g.، `a.series = c.id`).

---

## Step 7: Reviewing the Generated Code
## ۷. بررسی کد تولیدشده

[00:14:52](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h14m52s)

After compiling the component:
پس از کامپایل کامپوننت:

* The generated model method will include your Get logic.
* متد مدل تولیدشده شامل منطق Get شما خواهد بود.
* You can find it inside the **frontend model** (since Gets are typically used there).
* می‌توانید آن را در **مدل فرانت‌اند** پیدا کنید (زیرا معمولاً از Getها در آنجا استفاده می‌شود).

Observe how JCB writes:
نحوه نوشتن موارد زیر توسط JCB را بررسی کنید:

* The main query
* کوئری اصلی
* Joins (`series`, `preacher`, `statistics`)
* پیوندها (`series`، `preacher`، `statistics`)
* Aliases and return objects
* نام‌های مستعار و اشیای برگشتی

It uses Joomla's **Database API** to safely quote and join values, creating an array of selected fields and their aliases.
این از جوملا' **API پایگاه داده** استفاده می‌کند تا مقادیر را به‌صورت امن نقل‌قول و به هم پیوند دهد، و آرایه‌ای از فیلدهای انتخاب‌شده و نام‌های مستعار آن‌ها ایجاد کند.

---

## Step 8: Custom Script Area
## ۸. بخش اسکریپت سفارشی

[00:21:48](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h21m48s)

Within **Dynamic Get**, JCB offers a *Custom Script* area where you can insert PHP code that executes:
در **Dynamic Get**، JCB بخشی به نام *اسکریپت سفارشی* ارائه می‌دهد که می‌توانید در آن کد PHP وارد کنید تا اجرا شود:

* **Before getting items**, or
* **پیش از دریافت آیتم‌ها**، یا
* **After getting items**
* **پس از دریافت آیتم‌ها**

This enables you to manipulate or validate the data once the Get query has run.
این قابلیت به شما امکان می‌دهد پس از اجرای کوئری Get داده‌ها را دست‌کاری یا اعتبارسنجی کنید.

> **Example Use Case:**
> Modify or extend the dataset after fetching the items, or filter results dynamically before retrieval.
> **نمونه کاربرد:**
> مجموعه‌داده را پس از دریافت آیتم‌ها تغییر دهید یا گسترش دهید، یا پیش از بازیابی نتایج را به‌صورت پویا فیلتر کنید.

---

## Step 9: Filters, Where Clauses, and Global Settings
## ۹. فیلترها، بندهای Where، و تنظیمات سراسری

[00:24:04](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h24m04s)

The **Filter** and **Where** configuration defines how your data is restricted.
پیکربندی **فیلتر** و **Where** نحوه محدود شدن داده‌های شما را تعیین می‌کند.

### Filter Types
### انواع فیلتر

Supported filters include:
فیلترهای پشتیبانی‌شده عبارت‌اند از:

* Categories
* دسته‌بندی‌ها
* User, Group, or Access Level
* کاربر، گروه، یا سطح دسترسی
* Variable or Array
* متغیر یا آرایه
* Value and Repeatable Value
* مقدار و مقدار تکرارشونده

Some (like *Date*) are not yet fully implemented.
برخی موارد (مانند *تاریخ*) هنوز به‌طور کامل پیاده‌سازی نشده‌اند.

### Global Variables
### متغیرهای سراسری

Set **Global** or **State** variables to reuse Get values in other model areas.
Globals are most effective with `getitem`, since the return is a single record.
متغیرهای **سراسری** یا **State** را تنظیم کنید تا بتوانید از مقادیر Get در بخش‌های دیگر مدل دوباره استفاده کنید.
متغیرهای سراسری هنگام استفاده از `getitem` بیشترین کارایی را دارند، زیرا نتیجه یک رکورد است.

> **Example:**
> Use `JRequest::getInt('id')` as a filter to load data based on the URL parameter.
> **مثال:**
> از `JRequest::getInt('id')` به‌عنوان فیلتر برای بارگذاری داده‌ها بر اساس پارامتر URL استفاده کنید.

---

## Step 10: Default Access and Authorization
## ۱۰. دسترسی پیش‌فرض و مجوزدهی

[00:27:38](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h27m38s)

JCB automatically injects access control logic into every Get model:
JCB منطق کنترل دسترسی را به‌طور خودکار به هر مدل Get اضافه می‌کند:

* User ID
* شناسه کاربر
* Group
* گروه
* Authorized View Levels
* سطوح مجاز ویو
* Application and Input values
* مقادیر برنامه و ورودی

You can use these global variables in your PHP code without manually retrieving them.
می‌توانید از این متغیرهای سراسری در کد PHP خود استفاده کنید بی‌آنکه آن‌ها را به‌صورت دستی بازیابی کنید.

---

## Step 11: "Where" and "Ordering" Logic
## ۱۱. "Where" و منطق "Ordering"

[00:29:48](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h29m48s)

### Where:
### کجا:

Add conditional logic, such as:
منطق شرطی، مانند مورد زیر اضافه کنید:

```
a.state = 1
```

This ensures only published items are returned.
این کار تضمین می‌کند که فقط آیتم‌های منتشرشده برگردانده شوند.

### Ordering:
### مرتب‌سازی:

[00:30:32](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h30m32s)

Define the ordering of items in the query:
ترتیب آیتم‌ها را در کوئری تعریف کنید:

* Field: `a.ordering`
* فیلد: `a.ordering`
* Direction: Ascending / Descending
* جهت: صعودی / نزولی

You can add multiple order statements as needed.
در صورت نیاز می‌توانید چندین دستور مرتب‌سازی اضافه کنید.

---

## Step 12: Dynamic Get in Use (Preacher Example)
## ۱۲. استفاده از Dynamic Get (مثال واعظ)

[00:31:45](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h31m45s)

In this example:
در این مثال:

* The `getpreacher` function (a `getcustom`) retrieves a single preacher.
* تابع `getpreacher` (a `getcustom`) یک واعظ را بازیابی می‌کند.
* It includes filters for publication state and access levels.
* این شامل فیلترهایی برای وضعیت انتشار و سطوح دسترسی است.
* It integrates with **UIkit**, dynamically loading required CSS/JS components when the view renders.
* این با **UIkit**، ادغام می‌شود و هنگام نمایش ویو CSS موردنیاز را به‌صورت پویا بارگذاری می‌کند/اجزای JS.

[00:36:00](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h36m00s)

Component Builder automatically adds the necessary helper methods to identify and load these UIkit components dynamically based on your content.
کامپوننت بیلدر به‌طور خودکار متدهای هلپر لازم را برای شناسایی و بارگذاری پویای این اجزای UIkit بر اساس محتوای شما اضافه می‌کند.

---

## Step 13: Applying Dynamic Get in Views
## ۱۳. اعمال Dynamic Get در ویوها

[00:39:12](https://www.youtube.com/watch?v=OPuCoxPW35s&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h39m12s)

Once configured, your **Dynamic Get** can be assigned to:
پس از پیکربندی، **Dynamic Get** شما می‌تواند به این موارد اختصاص داده شود:

* **Site Views**, or
* **ویوهای سایت**، یا
* **Custom Admin Views**
* **ویوهای ادمین سفارشی**

They are responsible for fetching the data that populates your views.
Essentially, the Dynamic Get defines **what** data to pull and **how** it is structured before being rendered in your component.
آن‌ها مسئول دریافت داده‌هایی هستند که ویوهای شما را پر می‌کنند.
در اصل، Dynamic Get تعیین می‌کند **چه** داده‌ای دریافت شود و **چگونه** پیش از نمایش در کامپوننت شما ساختاربندی شود.

---

## Summary
## خلاصه

| Feature               | Description                                  |
| --------------------- | -------------------------------------------- |
| **Main Types**        | `getitem`, `getlistquery`                    |
| **Custom Extensions** | `getcustom`, `getcustoms`                    |
| **Pagination**        | Optional automatic inclusion                 |
| **Join Tables**       | Supports single/multiple joins with aliasing |
| **Filters/Where**     | Build advanced query logic                   |
| **Global Access**     | Automatic injection of Joomla ACL context    |
| **Custom Script**     | Add pre/post-query PHP code                  |
| قابلیت               | توضیحات                                  |
| --------------------- | -------------------------------------------- |
| **انواع اصلی**        | `getitem`، `getlistquery`                    |
| **افزونه‌های سفارشی** | `getcustom`، `getcustoms`                    |
| **صفحه‌بندی**        | گنجاندن خودکار اختیاری                 |
| **جداول پیوندی**       | پشتیبانی از پیوندهای تکی/چندگانه با نام مستعار |
| **فیلترها/شرط**     | ایجاد منطق کوئری پیشرفته                   |
| **دسترسی سراسری**     | تزریق خودکار زمینه ACL جوملا    |
| **اسکریپت سفارشی**     | افزودن کد PHP پیش/پس- از کوئری                  |

---

### Key Takeaways
### نکات کلیدی

* Always start with **Back-end view** for stability.
* همیشه برای پایداری با **Back-end view** شروع کنید.
* Use **pagination** when dealing with large datasets.
* هنگام کار با مجموعه‌داده‌های بزرگ از **صفحه‌بندی** استفاده کنید.
* Properly set **joins** and **aliases** to avoid conflicts.
* برای جلوگیری از تداخل **پیوندها** و **نام‌های مستعار** را به‌درستی تنظیم کنید.
* Leverage **custom scripting** for advanced data manipulation.
* برای دست‌کاری پیشرفته داده‌ها از **اسکریپت‌نویسی سفارشی** بهره ببرید.
* JCB automates much of the model code - focus on configuring logic rather than writing it manually.
* JCB بخش زیادی از کد مدل را خودکار می‌کند - به‌جای نوشتن دستی منطق روی پیکربندی آن تمرکز کنید.

---
