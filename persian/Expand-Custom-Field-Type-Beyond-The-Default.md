# Expand Custom Field Type Beyond the Default
# گسترش نوع فیلد سفارشی فراتر از مقدار پیش‌فرض

> *Tutorial Timestamped Documentation based on JCB*
> *Video Reference: [YouTube Tutorial - Expand Custom Field Type Beyond the Default](https://www.youtube.com/watch?v=Mu9H0zgH9Lw)*
> *مستندات آموزش زمان‌بندی‌شده بر اساس JCB*
> *مرجع ویدئو: [آموزش یوتیوب - گسترش نوع فیلد سفارشی فراتر از مقدار پیش‌فرض](https://www.youtube.com/watch?v=Mu9H0zgH9Lw)*

---

## 1. Introduction
## ۱. معرفی

**[00:00:00](https://www.youtube.com/watch?v=Mu9H0zgH9Lw&t=0s)**
This tutorial introduces an exciting new option available in **Joomla Component Builder (JCB) version 2.9.3 (Beta)**.
It allows you to expand **custom field types** directly within JCB - **without modifying the core Joomla files**.
**[00:00:00](https://www.youtube.com/watch?v=Mu9H0zgH9Lw&t=0s)**
این آموزش گزینهٔ جدید و هیجان‌انگیزی را معرفی می‌کند که در **جوملا کامپوننت بیلدر (JCB) نسخهٔ 2.9.3 (بتا)** در دسترس است.
این گزینه به شما امکان می‌دهد **نوع‌های فیلد سفارشی** را مستقیماً در JCB گسترش دهید - **بدون تغییر فایل‌های اصلی جوملا**.

Previously, extending Joomla's field types required manual changes to the `/libraries/joomla/form/fields` directory. With this update, you can create new field types using the JCB interface alone.
پیش‌تر، گسترش انواع فیلد جوملا's مستلزم تغییرات دستی در پوشه `/libraries/joomla/form/fields`. بود با این به‌روزرسانی، می‌توانید فقط با استفاده از رابط JCB انواع فیلد جدید ایجاد کنید.

---

## 2. Understanding JCB's Field Type System
## ۲. آشنایی با سیستم نوع فیلد JCB's

**[00:00:36 → 00:02:15]**
In JCB, the **Field Type** list includes all Joomla core field types.
Among these is the **Custom** field type - a flexible, dynamic option capable of extending:
در JCB، فهرست **نوع فیلد** شامل همه انواع فیلد هسته جوملا است.
در میان آن‌ها نوع فیلد **سفارشی** قرار دارد گزینه‌ای انعطاف‌پذیر- و پویا، که قابلیت گسترش:

* `List`
* `Radio`
* `Checkbox`

The **Custom** field type acts as a foundation for creating new, specialized field types.
نوع فیلد **سفارشی**، مبنایی برای ایجاد انواع فیلد تخصصی جدید است.

With version 2.9.3, JCB adds the ability to **extend the Custom Field itself** - enabling deeper customization *without editing the core.*
در نسخه 2.9.3, JCB امکان **گسترش خود فیلد سفارشی** را اضافه می‌کند - که سفارشی‌سازی عمیق‌تر را *بدون ویرایش هسته.* ممکن می‌سازد

---

## 3. Joomla Field File Structure
## ۳. ساختار فایل فیلد جوملا

**[00:02:48 → 00:04:59]**
To understand how this works, look at Joomla's field definitions:
برای درک نحوه کارکرد این قابلیت، به تعریف‌های فیلد جوملا's نگاه کنید:

```
administrator/
└── components/
    └── libraries/
        └── joomla/
            └── form/
                └── fields/
```

Each file in this folder (like `list.php`, `radio.php`, etc.) extends a base Joomla form field (e.g. `JFormFieldList`, `JFormFieldRadio`).
هر فایل در این پوشه ( مانند `list.php`، `radio.php`، و غیره.) یک فیلد فرم پایه جوملا را گسترش می‌دهد (e.g. `JFormFieldList`، `JFormFieldRadio`).

You can view methods like `getLabel()` and `getInput()` within these classes.
Previously, extending one meant editing these files directly. JCB now allows you to **replicate and extend** these fields safely within the builder.
می‌توانید متدهایی مانند `getLabel()` و `getInput()` را در این کلاس‌ها ببینید.
پیش‌تر، گسترش هرکدام مستلزم ویرایش مستقیم این فایل‌ها بود. اکنون JCB به شما امکان می‌دهد این فیلدها را به‌صورت ایمن درون سازنده **تکثیر و گسترش** دهید.

---

## 4. Field Types vs. Fields
## ۴. انواع فیلد در برابر فیلدها.

**[00:05:33 → 00:06:07]**

> 🔹 **Field Type** - The structure or blueprint of a field (e.g., list, radio, custom).
> 🔹 **Field** - An instance used in your component that's built upon a field type.
> 🔹 **نوع فیلد** - ساختار یا طرح اولیه یک فیلد (e.g.، فهرست، رادیویی، سفارشی).
> 🔹 **فیلد** - یک نمونه که در کامپوننت شما استفاده می‌شود و بر پایه یک نوع فیلد's ساخته شده است.

This distinction is critical when customizing. You'll modify or extend *field types*, but the result will be seen in your actual *fields* within components.
این تمایز هنگام سفارشی‌سازی حیاتی است. شما'll انواع *فیلد را تغییر می‌دهید یا گسترش می‌دهید*، اما نتیجه در *فیلدهای* واقعی شما در کامپوننت‌ها دیده خواهد شد.

---

## 5. Creating a New Custom Field Type
## ۵. ایجاد نوع فیلد سفارشی جدید

**[00:07:13 → 00:09:35]**

### Step 1 - Open the Custom Field Type
### ۱. نوع فیلد سفارشی را باز کنید

In JCB:
در JCB:

* Go to **Component → Field Types**
* به **کامپوننت → نوع‌های فیلد** بروید
* Open the **Custom** field type.
* نوع فیلد **Custom** را باز کنید.

### Step 2 - Define the "Name" with `@`
### ۲. تعریف "نام" با `@`

Give your field a unique name using an **`@` symbol**.
This is how JCB identifies custom field types that extend others:
برای فیلد خود با استفاده از نماد **`@`** نامی یکتا انتخاب کنید.
به این ترتیب JCB نوع‌های فیلد سفارشی‌ای را که نوع‌های دیگر را گسترش می‌دهند شناسایی می‌کند:

```
list@mine
```

The placement of `@` can be anywhere in the name (beginning, middle, or end).
جایگاه `@` می‌تواند در هر بخشی از نام باشد (ابتدا، میانه، یا انتها).

> **Note:** Without the `@`, JCB will treat it as a standard field type and not a custom extension.
> **توجه:** بدون `@`، JCB آن را نوع فیلد استاندارد در نظر می‌گیرد و نه یک افزونه سفارشی.

### Step 3 - Keep Required Properties
### ۳. ویژگی‌های ضروری را حفظ کنید

You must preserve key values:
باید مقادیر کلیدی را حفظ کنید:

* **Type** - Must remain unique (e.g., `mylist`)
* **نوع** - باید یکتا بماند (e.g.، `mylist`)
* **Extends** - Defines which Joomla field type it inherits from (`list`, `radio`, etc.)
* **گسترش می‌دهد** - مشخص می‌کند که از کدام نوع فیلد جوملا ارث‌بری می‌کند (`list`، `radio`، و غیره.)
* **Label**, **Name**, and **Description** can be customized.
* **برچسب**، **نام**، و **توضیحات** قابل سفارشی‌سازی هستند.

Avoid using reserved type names like `list` or `radio` directly - they already exist.
از استفادهٔ مستقیم از نام‌های نوع رزروشده مانند `list` یا `radio` خودداری کنید - این نام‌ها از قبل وجود دارند.

---

## 6. PHP Field Array and Dynamic Code Segments
## ۶. آرایه فیلد PHP و بخش‌های کد پویا

**[00:11:04 → 00:13:50]**
Each line in the **Custom Field Type PHP editor** represents a line of code.
هر خط در **ویرایشگر PHP نوع فیلد سفارشی** نمایانگر یک خط کد است.

JCB provides up to **16 PHP code segment placeholders** (`typephp`, `typephp_a`, `typephp_b`, … `typephp_x`).
These segments allow you to inject PHP into various logical parts of your field class - for example:
JCB حداکثر **16 پلیس هولدر بخش کد PHP** ارائه می‌کند (`typephp`، `typephp_a`، `typephp_b`، … `typephp_x`).
این بخش‌ها به شما امکان می‌دهند PHP را به قسمت‌های منطقی مختلف کلاس فیلد خود تزریق کنید - برای مثال:

* `typephp` → default PHP section
* `typephp` → بخش پیش‌فرض PHP
* `typephp_a` → secondary logic
* `typephp_a` → منطق ثانویه
* `typephp_b` → alternative method or block
* `typephp_b` → متد یا بلوک جایگزین

This flexibility makes it possible to insert code into multiple parts of your field class (e.g., `getInput`, `getOptions`, `addOptions`).
این انعطاف‌پذیری امکان درج کد در بخش‌های مختلف کلاس فیلد شما را فراهم می‌کند(e.g.، `getInput`، `getOptions`، `addOptions`).

---

## 7. Example: Extending `List` Field Type
## ۷. مثال: گسترش نوع فیلد `List`

**[00:14:17 → 00:22:46]**

To demonstrate, the tutorial creates a field called **`list@mine`**, extending Joomla's List field.
برای نشان دادن، آموزش فیلدی به نام **`list@mine`**، ایجاد می‌کند که فیلد لیست جوملا را گسترش می‌دهد'.

### Step-by-Step:
### مرحله‌به‌مرحله--:

1. Add new PHP code lines to define a method such as `getOptions()`.
1. خطوط کد PHP جدیدی اضافه کنید تا متدی مانند `getOptions()` تعریف شود.
2. Use the **Type PHP** identifiers (`typephp_1`, `typephp_2`, etc.) for each line.
2. از شناسه‌های **Type PHP** (`typephp_1`، `typephp_2`، و غیره.) برای هر خط استفاده کنید.
3. Include comments and logic placeholders for readability.
3. برای خوانایی توضیحات و پلیس هولدرهای منطق را وارد کنید.
4. Save the field type under a new name (e.g., **My Custom List Field**).
4. نوع فیلد را با نامی جدید ذخیره کنید (e.g.، **My Custom List Field**).

> **Tip:** When creating reusable field types, keep the implementation generic. Avoid hardcoding project-specific values.
> **نکته:** هنگام ایجاد انواع فیلد قابل‌استفادهٔ مجدد، پیاده‌سازی را عمومی نگه دارید. از مقادیر خاص پروژه- پرهیز کنید.

---

## 8. Reusing Custom Field Types
## ۸. استفادهٔ مجدد از انواع فیلد سفارشی

**[00:22:10 → 00:24:52]**
Once created, your new field type can be reused across multiple components.
Ensure:
پس از ایجاد، نوع فیلد جدید شما را می‌توان در چندین کامپوننت دوباره استفاده کرد.
مطمئن شوید:

* It's **Adjustable** (checked)
* این' **قابل‌تنظیم** (علامت‌خورده) است
* Not **Mandatory** unless necessary
  Then **Save & Close** to finalize the new custom field type.
* **Mandatory** نباشد مگر در صورت نیاز
  سپس برای نهایی‌کردن نوع فیلد سفارشی جدید **Save & Close** را بزنید.

---

## 9. Adding a Field Using the Custom Type
## ۹. افزودن فیلد با استفاده از نوع سفارشی

**[00:24:52 → 00:27:17]**

1. Go to **Fields → New Field**
1. به **فیلدها → فیلد جدید** بروید
2. Select your new field type (`list@mine`)
2. نوع فیلد جدید خود را انتخاب کنید (`list@mine`)
3. JCB automatically loads the associated settings and code template.
3. JCB به‌طور خودکار تنظیمات مرتبط و قالب کد را بارگذاری می‌کند.
4. Adjust the database column type (e.g., `VARCHAR`) based on expected data.
4. نوع ستون دیتابیس را (e.g.، `VARCHAR`) بر اساس داده‌های مورد انتظار تنظیم کنید.
5. Add to an Admin View (e.g., *Demo Admin View*) and assign its position.
5. به یک ویوی ادمین اضافه کنید (e.g.، *Demo Admin View*) و موقعیت آن را تعیین کنید.

Then **Compile** your component.
سپس کامپوننت خود را **کامپایل** کنید.

---

## 10. How JCB Compiles Custom Field Types
## ۱۰. نحوهٔ کامپایل انواع فیلد سفارشی توسط JCB

**[00:27:50 → 00:29:54]**

During compilation, JCB calls the function
`setCustomFieldTypeFile()` within the compiler.
هنگام کامپایل، JCB تابع
`setCustomFieldTypeFile()` را در کامپایلر فراخوانی می‌کند.

This function:
این تابع:

* Collects all placeholders (like `{component}`, `{table}`, `{view}`)
* همهٔ پلیس هولدرها را جمع‌آوری می‌کند (مانند `{component}`، `{table}`، `{view}`)
* Replaces them with actual runtime values
* آن‌ها را با مقادیر زمان اجرای واقعی جایگزین می‌کند
* Merges PHP code segments into a generated file
* بخش‌های کد PHP را در یک فایل تولیدشده ادغام می‌کند
* Outputs it as part of your compiled component
* آن را به‌عنوان بخشی از کامپوننت کامپایل‌شدهٔ شما خروجی می‌دهد

---

## 11. Testing the New Field
## ۱۱. آزمایش فیلد جدید

**[00:29:54 → 00:31:01]**
After installation:
پس از نصب:

* Go to your component in Joomla's backend.
* به کامپوننت خود در بخش مدیریت جوملا' بروید.
* Create a new item in the view where you placed the custom field.
  If you see your new label and field structure, the compilation succeeded.
  If HTML or options are missing, ensure your PHP code returns a proper HTML output or options array.
* در ویویی که فیلد سفارشی را در آن قرار داده‌اید یک آیتم جدید ایجاد کنید.
  اگر برچسب جدید و ساختار فیلد را می‌بینید، کامپایل با موفقیت انجام شده است.
  اگر HTML یا گزینه‌ها وجود ندارند، مطمئن شوید که کد PHP شما خروجی HTML یا آرایهٔ گزینه‌های مناسب را برمی‌گرداند.

---

## 12. Improving and Expanding Your Field
## ۱۲. بهبود و گسترش فیلد

**[00:31:01 → 00:33:53]**
You can refine your field by:
می‌توانید فیلد خود را با این موارد بهبود دهید:

* Adding additional PHP code lines for readability.
* افزودن خطوط کد PHP بیشتر برای خوانایی.
* Returning structured HTML or option arrays.
* برگرداندن HTML ساختاریافته یا آرایه‌های گزینه.
* Testing placeholders dynamically (`{component}`, `{table}`, `{id}`, etc.).
* آزمایش پلیس هولدرها به‌صورت پویا (`{component}`، `{table}`، `{id}`، etc.).

Example shown: adding simple **Option 1** and **Option 2** to the field output to demonstrate `getOptions()` returning dynamic values.
مثال نشان‌داده‌شده: افزودن **گزینه 1** و **گزینه 2** ساده به خروجی فیلد برای نمایش اینکه `getOptions()` مقادیر پویا را برمی‌گرداند.

> Tip: Always keep `extends` set (e.g., `list`) - it determines inheritance.
> نکته: همیشه `extends` را تنظیم‌شده نگه دارید (e.g.، `list`) - این مورد وراثت را تعیین می‌کند.

---

## 13. Placeholder Replacement System
## ۱۳. سامانهٔ جایگزینی پلیس هولدر

**[00:37:21 → 00:41:22]**
Placeholders (e.g., `#component#`, `#table#`, `{id}`, `{text}`) are replaced dynamically during compilation.
They are defined within the **replace array** in the compiler and correspond to the **table**, **component**, and **field** definitions in JCB.
پلیس‌هولدرها (e.g.، `#component#`، `#table#`، `{id}`، `{text}`) در زمان کامپایل به‌صورت پویا جایگزین می‌شوند.
آن‌ها درون آرایه **replace array** در کامپایلر تعریف شده‌اند و با تعریف‌های **table**، **component**، و **field** در JCB مطابقت دارند.

You can view or dump this replace array to inspect available placeholders.
می‌توانید این آرایهٔ جایگزینی را مشاهده یا چاپ کنید تا پلیس هولدرهای موجود را بررسی کنید.

---

## 14. Final Notes
## ۱۴. نکات پایانی

**[00:42:04 → 00:42:44]**

* Always add an `@` in your field name to ensure JCB recognizes it as custom.
* همیشه در نام فیلد خود یک `@` اضافه کنید تا JCB آن را به‌عنوان فیلد سفارشی تشخیص دهد.
* You can start by duplicating the **default Custom Field**, renaming it, and expanding from there.
* می‌توانید با کپی‌کردن **فیلد سفارشی پیش‌فرض**، شروع کنید، نام آن را تغییر دهید و از آنجا گسترش دهید.
* Never edit Joomla's core `/libraries/joomla/form/fields` directly.
* هرگز هستهٔ جوملا's core `/libraries/joomla/form/fields` را مستقیماً ویرایش نکنید.
* JCB will safely generate new PHP field files under your component during compilation.
* JCB هنگام کامپایل فایل‌های فیلد PHP جدید را با خیال آسوده در کامپوننت شما تولید می‌کند.

---

## Summary
## خلاصه

| Concept              | Description                                              |
| -------------------- | -------------------------------------------------------- |
| **Version Required** | JCB 2.9.3 Beta or later                                  |
| **Purpose**          | Create extended custom field types without core edits    |
| **Base Fields**      | List, Radio, Checkbox (or any Joomla field type)         |
| **Identifier**       | Must contain `@` (e.g., `list@mine`)                     |
| **Compiler Role**    | Replaces placeholders and builds field files dynamically |
| **Reusable**         | Yes - can be used across multiple components             |
| **Best Practice**    | Keep field generic and well-commented for reuse          |
| مفهوم              | توضیحات                                              |
| -------------------- | -------------------------------------------------------- |
| **نسخه موردنیاز** | JCB 2.9.3 بتا یا جدیدتر                                  |
| **هدف**          | ایجاد انواع فیلد سفارشی توسعه‌یافته بدون ویرایش هسته    |
| **فیلدهای پایه**      | فهرست، رادیویی، چک‌باکس (یا هر نوع فیلد جوملا)         |
| **شناسه**       | باید شامل `@` (e.g.، `list@mine`)                     |
| **نقش کامپایلر**    | جایگزینی پلیس هولدرها و ساخت پویا فایل‌های فیلد |
| **قابل استفاده مجدد**         | بله - قابل استفاده در چندین کامپوننت است             |
| **بهترین شیوه**    | فیلد را عمومی و دارای توضیحات-کافی نگه دارید تا دوباره استفاده شود          |

---
