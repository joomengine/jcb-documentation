# Adding Language Strings and Dynamic Placeholders in JCB
# افزودن رشته‌های زبان و پلیس هولدرهای پویا در JCB

## Overview
## مرور

[00:00:00](https://www.youtube.com/watch?v=_mXlbAO79J8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

This guide explains how to **add a language string** to your component in Joomla Component Builder (JCB) and how to generate a **language placeholder** for **dynamic use** - particularly useful when working within classes or arrays where the direct `JText` call cannot be used.
این راهنما توضیح می‌دهد که چگونه **یک رشتهٔ زبان** به کامپوننت خود در جوملا کامپوننت بیلدر (JCB) اضافه کنید و چگونه یک **پلیس هولدر زبان** برای **استفادهٔ پویا** تولید کنید - این کار به‌ویژه هنگام کار در کلاس‌ها یا آرایه‌هایی مفید است که در آن‌ها نمی‌توان از فراخوانی مستقیم `JText` استفاده کرد.

---

## Understanding Language Strings in JCB
## آشنایی با رشته‌های زبان در JCB

When developing Joomla components, you often use the `JText` function to translate strings dynamically. Normally, when JCB compiles your component:
هنگام توسعهٔ کامپوننت‌های جوملا، اغلب از تابع `JText` برای ترجمهٔ پویای رشته‌ها استفاده می‌کنید. معمولاً، وقتی JCB کامپوننت شما را کامپایل می‌کند:

* The string inside `JText` is added to your language file.
* رشتهٔ داخل `JText` به فایل زبان شما اضافه می‌شود.
* The placeholder replaces the string in the compiled code.
* پلیس هولدر جایگزین رشته در کد کامپایل‌شده می‌شود.
* The Joomla system translates that placeholder whenever it's displayed.
* سیستم جوملا هر بار که پلیس هولدر نمایش داده می‌شود آن را ترجمه می‌کند'.

Example:
مثال:

```php
echo JText::_('COM_MYCOMPONENT_HELLO_WORLD');
```

During compilation, JCB automatically ensures that `COM_MYCOMPONENT_HELLO_WORLD` is written into the component's language file with its translation text.
هنگام کامپایل، JCB به‌طور خودکار اطمینان حاصل می‌کند که `COM_MYCOMPONENT_HELLO_WORLD` در فایل زبان کامپوننت' نوشته شود.

---

## When You Need Only the Placeholder
## زمانی که فقط به پلیس هولدر نیاز دارید

[00:00:59](https://www.youtube.com/watch?v=_mXlbAO79J8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m59s)

Sometimes, you may need **only the language placeholder**, not the full translation at compile-time - for instance, when working inside a **class array**.
گاهی، ممکن است نیاز داشته باشید **فقط پلیس هولدر زبان**، را در زمان کامپایل -- برای نمونه، هنگام کار درون یک **آرایه کلاس**.

Example scenario:
You have a class with an array of field properties (like `listclass`, `escape`, `display`, or `validate`) and you want to reference the translated string later in runtime, not immediately when JCB compiles it.
سناریوی نمونه:
شما کلاسی با آرایه‌ای از ویژگی‌های فیلد (مانند `listclass`، `escape`، `display`، یا `validate`) دارید و می‌خواهید بعداً در زمان اجرا به رشته ترجمه‌شده ارجاع دهید، نه بلافاصله زمانی که JCB آن را کامپایل می‌کند.

In such cases, you can't directly use `JText` inside the array, because that would attempt to translate immediately. You need only the **placeholder string** to exist in the compiled code, ready for later translation.
در چنین مواردی، می‌توانید' مستقیماً از `JText` درون آرایه استفاده کنید، زیرا این کار باعث می‌شود ترجمه فوراً انجام شود. فقط لازم است **رشتهٔ پلیس هولدر** در کد کامپایل‌شده وجود داشته باشد، تا بعداً ترجمه شود.

---

## Using the `JustTEXT` Feature
## استفاده از قابلیت `JustTEXT`

[00:01:32](https://www.youtube.com/watch?v=_mXlbAO79J8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m32s)

To handle this use case, JCB introduces a special keyword:
برای رسیدگی به این مورد، JCB یک کلیدواژهٔ ویژه معرفی می‌کند:

### `JustTEXT`

This feature:
این قابلیت:

* Adds the string to your language file (as JCB normally does).
* رشته را به فایل زبان شما اضافه می‌کند (مانند کاری که JCB معمولاً انجام می‌دهد).
* Inserts **only the placeholder** (not the translation) into your PHP script.
* **فقط پلیس هولدر** (نه ترجمه) را در اسکریپت PHP شما درج می‌کند.
* Allows you to translate it **later in the code** when you decide to call `JText` on it.
* به شما امکان می‌دهد آن را **بعداً در کد** ترجمه کنید وقتی تصمیم گرفتید `JText` را روی آن فراخوانی کنید.

This is especially useful for dynamic translation workflows or when looping through arrays where translation occurs after certain conditions are met.
این قابلیت به‌ویژه برای جریان‌های کاری ترجمه پویا یا هنگام پیمایش آرایه‌هایی مفید است که ترجمه در آن‌ها پس از برآورده‌شدن شرایط خاص انجام می‌شود.

---

## How JCB Compiles It
## نحوهٔ کامپایل آن توسط JCB

[00:02:16](https://www.youtube.com/watch?v=_mXlbAO79J8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m16s)

`JustTEXT` looks similar to a class or function call, but it's not actually a PHP class or function.
It's a **marker** recognized by the JCB compiler, which processes it during compilation and replaces it appropriately.

For example:
برای مثال:

```php
JustTEXT::_('COM_MYCOMPONENT_VALIDATION_ERROR');
```

After compilation, JCB outputs:
پس از کامپایل، JCB خروجی زیر را تولید می‌کند:

```php
'COM_MYCOMPONENT_VALIDATION_ERROR'
```

This means the placeholder string is inserted, not translated yet. You can later use it like:
این یعنی رشتهٔ پلیس هولدر درج می‌شود، اما هنوز ترجمه نشده است. بعداً می‌توانید آن را به‌شکل زیر به‌کار ببرید:

```php
JText::_($value);
```

- where `$value` was the placeholder created by `JustTEXT`.
- که در آن `$value` پلیس هولدری بود که با `JustTEXT` ایجاد شده بود.

---

## Applying It in Your Class Arrays
## به‌کارگیری آن در آرایه‌های کلاس شما

[00:02:49](https://www.youtube.com/watch?v=_mXlbAO79J8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m49s)

Consider this common example within a class that defines field properties:
این مثال رایج را در کلاسی در نظر بگیرید که ویژگی‌های فیلد را تعریف می‌کند:

```php
$extra_field_properties = array(
    'listclass' => JustTEXT::_('COM_MYCOMPONENT_FIELD_LISTCLASS_DESC'),
    'escape'    => JustTEXT::_('COM_MYCOMPONENT_FIELD_ESCAPE_DESC'),
    'display'   => JustTEXT::_('COM_MYCOMPONENT_FIELD_DISPLAY_DESC'),
    'validate'  => JustTEXT::_('COM_MYCOMPONENT_FIELD_VALIDATE_DESC')
);
```

After compilation, this becomes:
پس از کامپایل، نتیجه به این شکل درمی‌آید:

```php
$extra_field_properties = array(
    'listclass' => 'COM_MYCOMPONENT_FIELD_LISTCLASS_DESC',
    'escape'    => 'COM_MYCOMPONENT_FIELD_ESCAPE_DESC',
    'display'   => 'COM_MYCOMPONENT_FIELD_DISPLAY_DESC',
    'validate'  => 'COM_MYCOMPONENT_FIELD_VALIDATE_DESC'
);
```

Later in your logic, when looping through this array, you can translate the values dynamically:
بعداً، هنگام پیمایش این آرایه در منطق برنامهٔ خود، می‌توانید مقادیر را به‌صورت پویا ترجمه کنید:

```php
foreach ($extra_field_properties as $key => $description) {
    echo JText::_($description);
}
```

This gives you clean, flexible translation handling while keeping placeholders intact until needed.
این کار امکان مدیریت تمیز و انعطاف‌پذیر ترجمه را برایتان فراهم می‌کند و در عین حال، پلیس هولدرها را تا زمان نیاز دست‌نخورده نگه می‌دارد.

---

## Compilation Result Example
## نمونهٔ نتیجهٔ کامپایل

[00:03:11](https://www.youtube.com/watch?v=_mXlbAO79J8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m11s)

When JCB compiles, you'll notice:
وقتی JCB کامپایل می‌کند، متوجه' خواهید شد:

* The `JustTEXT` entries are converted to plain string placeholders.
* ورودی‌های `JustTEXT` به پلیس هولدرهای رشته‌ای ساده تبدیل می‌شوند.
* The strings are still included in your language `.ini` file.
* این رشته‌ها همچنان در فایل زبان `.ini` شما درج می‌شوند.
* You can use those placeholders later anywhere within your component.
* بعداً می‌توانید از این پلیس هولدرها در هر جای کامپوننت خود استفاده کنید.

Example snippet before and after compilation:
نمونهٔ قطعه‌کد پیش و پس از کامپایل:

**Before Compilation:**
**پیش از کامپایل:**

```php
'display' => JustTEXT::_('COM_MYCOMPONENT_FIELD_DISPLAY_DESC'),
```

**After Compilation:**
**پس از کامپایل:**

```php
'display' => 'COM_MYCOMPONENT_FIELD_DISPLAY_DESC',
```

These placeholders remain available for later use with `JText::_()`.
این پلیس هولدرها برای استفادهٔ بعدی با `JText::_()` در دسترس می‌مانند.

---

## Summary
## خلاصه

[00:04:09](https://www.youtube.com/watch?v=_mXlbAO79J8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m09s)

To summarize:
به‌طور خلاصه:

* Use `JText::_()` normally when you want **immediate translation**.
* از `JText::_()` معمولاً زمانی استفاده کنید که می‌خواهید **ترجمه فوری** انجام دهید.
* Use `JustTEXT::_()` when you want **only the placeholder** added, and the **translation deferred**.
* از `JustTEXT::_()` استفاده کنید وقتی می‌خواهید **فقط پلیس هولدر** اضافه شود، و **ترجمه به تعویق بیفتد**.
* Both methods ensure your strings are safely written to the language file.
* هر دو روش تضمین می‌کنند که رشته‌های شما با امنیت در فایل زبان نوشته شوند.
* `JustTEXT` gives you more control when handling **arrays**, **dynamic content**, or **class-based logic** that processes strings later.
* `JustTEXT` هنگام کار با **آرایه‌ها**، **محتوای پویا**، یا **منطق مبتنی بر کلاس-** که رشته‌ها را بعداً پردازش می‌کند.

---

### Pro Tip
### نکته حرفه‌ای

If you have logic where language strings are used conditionally (for example, inside loops, arrays, or custom functions), `JustTEXT` keeps your code flexible and your translations organized - without forcing early interpretation during compilation.
اگر منطقی دارید که در آن رشته‌های زبان به‌صورت شرطی استفاده می‌شوند(برای مثال، درون حلقه‌ها، آرایه‌ها، یا توابع سفارشی)، `JustTEXT` کدتان را انعطاف‌پذیر و ترجمه‌هایتان را سازمان‌یافته نگه می‌دارد - بدون آن‌که تفسیر زودهنگام را هنگام کامپایل تحمیل کند.

---
