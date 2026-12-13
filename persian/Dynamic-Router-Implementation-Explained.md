# Dynamic Router Implementation Explained
# توضیح پیاده‌سازی مسیریاب پویا

**Video Reference:** [Dynamic Router Implementation Explained on YouTube](https://www.youtube.com/watch?v=hYycPLbaMos)
**مرجع ویدئو:** [توضیح پیاده‌سازی مسیریاب پویا در YouTube](https://www.youtube.com/watch?v=hYycPLbaMos)
---

## Overview
## مرور

In this tutorial, we explore JCB's **new dynamic router implementation**, a system enhancement designed to reduce complexity and improve how URLs are built for your Joomla site views. This update primarily addresses issues in the **router's parsing and building processes**, especially for components that use **Dynamic Gets** in their **Site Views**.
در این آموزش، JCB's **پیاده‌سازی جدید مسیریاب پویا**، را بررسی می‌کنیم بهبودی در سیستم که برای کاهش پیچیدگی و بهبود نحوهٔ ساخته‌شدن URLها برای ویوهای سایت جوملای شما طراحی شده است. این به‌روزرسانی عمدتاً به مشکلات فرایندهای تجزیه و ساخت **router's می‌پردازد**، به‌ویژه برای کامپوننت‌هایی که از **Dynamic Gets** در **ویوهای سایت**. خود استفاده می‌کنند

---

## 1. Understanding Router Complexity
## ۱. درک پیچیدگی مسیریاب

**[00:00:00 → 00:00:49]**

When a Joomla Component Builder component includes **Site Views** (frontend views), those views typically use **Dynamic Gets** to fetch data.
The router then uses this data-combined with the view name-to construct **search engine friendly (SEF) URLs**.
وقتی یک کامپوننت جوملا کامپوننت بیلدر شامل **ویوهای سایت** (ویوهای فرانت‌اند) باشد، این ویوها معمولاً برای دریافت داده از **Dynamic Getها** استفاده می‌کنند.
سپس مسیریاب از این داده‌ها-همراه با نام ویو-برای ساخت **نشانی‌های اینترنتی سازگار با موتورهای جست‌وجو (SEF)** استفاده می‌کند.

For example:
برای مثال:

```
index.php?option=com_sermondistributor&view=preacher&id=12
```

can become:
می‌تواند به این تبدیل شود:

```
/sermondistributor/preacher/john-doe
```

JCB automatically generates a `router.php` file for each component, attempting to "guess" the relationships needed for URL parsing and building. While often correct, it can make incorrect assumptions when Dynamic Gets become complex.
JCB برای هر کامپوننت به‌طور خودکار یک فایل `router.php` تولید می‌کند، تا تلاش کند روابط موردنیاز برای تجزیه و ساخت URL را "حدس بزند". اگرچه اغلب درست است، اما وقتی Dynamic Getها پیچیده می‌شوند ممکن است فرض‌های نادرستی داشته باشد.

---

## 2. The Router File and Its Methods
## ۲. فایل مسیریاب و متدهای آن

**[00:01:26 → 00:02:08]**

After compiling your component, navigate to:
پس از کامپایل کامپوننت خود، به این مسیر بروید:

```
/components/com_sermondistributor/router.php
```

This file contains two key methods inside a router class:
این فایل شامل دو متد کلیدی درون یک کلاس مسیریاب است:

* `build($query)` - Converts URL parameters into SEF segments.
* `build($query)` - پارامترهای URL را به بخش‌های SEF تبدیل می‌کند.
* `parse($segments)` - Interprets SEF segments back into query variables.
* `parse($segments)` - بخش‌های SEF را دوباره به متغیرهای کوئری تفسیر می‌کند.

Inside `parse()`, a `switch` statement evaluates the first segment, usually representing the **view name**.
درون `parse()`، یک دستور `switch` نخستین بخش را ارزیابی می‌کند، که معمولاً نشان‌دهندهٔ نام **ویو**.

Example:
مثال:

```php
switch ($segments[0]) {
    case 'preacher':
        $vars['view'] = 'preacher';
        break;
    case 'preachers':
        $vars['view'] = 'preachers';
        break;
}
```

---

## 3. Understanding Default Router Behavior
## ۳. آشنایی با رفتار پیش‌فرض روتر

**[00:02:33 → 00:03:44]**

The **List View (`preachers`)** retrieves data directly from the database without requiring URL input.
Therefore, the router only needs:
**ویوی لیست (`preachers`)** داده‌ها را مستقیماً از دیتابیس بازیابی می‌کند و نیازی به ورودی URL ندارد.
بنابراین، روتر فقط به موارد زیر نیاز دارد:

```php
$vars['view'] = 'preachers';
```

The rest of the auto-generated code (for IDs, aliases, etc.) is redundant and can be safely removed.
باقی کدهای تولیدشدهٔ خودکار- برای شناسه‌ها(، نام‌های مستعار، و غیره.) اضافی هستند و می‌توان آن‌ها را با خیال راحت حذف کرد.

However, for the **Single View (`preacher`)**, the router may misinterpret Dynamic Get relationships-for instance, incorrectly pulling data from the `sermon` table instead of the `preacher` table.
بااین‌حال، برای **ویوی تکی (`preacher`)**، روتر ممکن است روابط Dynamic Get را نادرست تفسیر کند-برای نمونه، به‌اشتباه داده‌ها را از جدول `sermon` به‌جای جدول `preacher` دریافت کند.

---

## 4. Identifying and Correcting Router Errors
## ۴. شناسایی و اصلاح خطاهای روتر

**[00:04:09 → 00:06:25]**

In the `preacher` model's query, JCB mistakenly builds logic referencing the `sermon` table when it should reference the `preacher` table.
The fix involves modifying what value the router checks during parsing:
در کوئری مدل`preacher`'ها، JCB به‌اشتباه منطقی می‌سازد که به جدول `sermon` ارجاع می‌دهد در حالی که باید به جدول `preacher` ارجاع دهد.
راه‌حل تغییر مقداری است که روتر هنگام تجزیه بررسی می‌کند:

**Incorrect:**
**نادرست:**

```php
$getVar('sermon', $id);
```

**Correct:**
**درست:**

```php
$getVar('preacher', $id);
```

You can verify what `getVar()` does at the bottom of `router.php` - it's responsible for retrieving and validating URL values dynamically.
می‌توانید در پایین `getVar()` بررسی کنید که `router.php` - مسئول بازیابی و اعتبارسنجی پویای مقادیر URL است'.

The same adjustment applies to other misidentified site views like **Categories** and **Series**.
همین تغییر برای سایر ویوهای سایت که به‌اشتباه شناسایی شده‌اند مانند **دسته‌بندی‌ها** و **سری‌ها** نیز کاربرد دارد.

---

## 5. Implementing Fixes via Dynamic Gets
## ۵. پیاده‌سازی اصلاحات از طریق Dynamic Get

**[00:07:14 → 00:08:48]**

Rather than editing router code manually, JCB now allows you to dynamically inject fixes directly from the **Dynamic Get interface**.
به‌جای ویرایش دستی کد روتر، JCB اکنون به شما امکان می‌دهد اصلاحات را به‌صورت پویا مستقیماً از **رابط Dynamic Get** تزریق کنید.

### Steps:
### مراحل:

1. Open **Dynamic Gets** in JCB.
1. **Dynamic Gets** را در JCB باز کنید.
2. Select the related **Site View** (e.g., `Preacher`, `Series`, `Category`).
2. **ویوی سایت مرتبط را انتخاب کنید** (م.ث.، `Preacher`، `Series`، `Category`).
3. Under each, locate the **Custom Script tab**.
3. در هرکدام، **زبانه Custom Script** را پیدا کنید.
4. Enable **"Add PHP (parse Method) in Router"**.
4. گزینه **"Add PHP (parse Method) in Router"** را فعال کنید.
5. Adjust placeholders as needed.
5. پلیس هولدرها را در صورت نیاز تنظیم کنید.

This feature allows you to override and target specific views without rewriting the entire router.
این قابلیت به شما امکان می‌دهد ویوهای مشخص را بدون بازنویسی کل روتر بازنویسی و هدف‌گیری کنید.

---

## 6. Working with Custom Placeholders
## ۶. کار با پلیس هولدرهای سفارشی

**[00:10:06 → 00:11:32]**

When enabling the "Add PHP (parse Method)" option, JCB injects a default snippet that includes **placeholders**:
با فعال‌کردن گزینه "Add PHP (parse Method)"، JCB یک قطعه‌کد پیش‌فرض تزریق می‌کند که شامل **پلیس هولدرها** است:

Example:
مثال:

```php
case '[sview]':
    $vars['view'] = '[sview]';
    $vars['id']   = $this->getVar('[sview]', $segments[1]);
    break;
```

* `[sview]` automatically resolves to the **Site View name**.
* `[sview]` به‌طور خودکار به **نام ویوی سایت** تبدیل می‌شود.
* This makes the router dynamic across multiple Site Views.
* این کار روتر را در چندین ویوی سایت پویا می‌کند.
* If the URL includes multiple variables, placeholders can handle them all dynamically.
* اگر URL شامل چندین متغیر باشد، پلیس هولدرها می‌توانند همهٔ آن‌ها را به‌صورت پویا مدیریت کنند.

**Tip:** Always ensure that your `[sview]` value matches your actual Site View name to prevent mismatched routing.
**نکته:** همیشه مطمئن شوید که مقدار `[sview]` با نام واقعی ویوی سایت شما مطابقت دارد تا از مسیریابی ناهماهنگ جلوگیری شود.

---

## 7. Adjusting Specific Site Views
## ۷. تنظیم ویوهای سایت مشخص

**[00:11:56 → 00:13:59]**

You'll need to apply this custom router logic for the following Site Views:
'برای ویوهای سایت زیر باید این منطق مسیریاب سفارشی را اعمال کنید:

* **Sermon (Series ID)** - Correct "sermon" → "series".
* **موعظه (شناسه مجموعه)** - اصلاح "موعظه" → "مجموعه".
* **Sermon (Preacher ID)** - Ensure both values match (`preacher`).
* **موعظه (شناسهٔ واعظ)** - مطمئن شوید هر دو مقدار با هم مطابقت دارند (`preacher`).
* **Category** - Add `true` to the `getVar` call to identify it as a category lookup.
* **دسته‌بندی** - `true` را به فراخوانی `getVar` اضافه کنید تا به‌عنوان جست‌وجوی دسته‌بندی شناسایی شود.

Example for Category:
نمونه برای دسته‌بندی:

```php
$vars['id'] = $this->getVar('category', $segments[1], true);
```

This ensures that JCB checks the `#__categories` table correctly instead of the main data table.
این کار تضمین می‌کند که جوملا کامپوننت بیلدر جدول `#__categories` را به‌درستی بررسی کند نه جدول داده‌های اصلی را.

---

## 8. Compiling and Verifying the Changes
## ۸. کامپایل و تأیید تغییرات

**[00:14:21 → 00:14:49]**

After saving and closing your Dynamic Get changes:
پس از ذخیره و بستن تغییرات Dynamic Get:

1. Recompile your component in JCB.
1. کامپوننت خود را در JCB دوباره کامپایل کنید.
2. Install or update it on your Joomla site.
2. آن را در سایت جوملای خود نصب یا به‌روزرسانی کنید.
3. Reopen `router.php` to verify the modifications:
3. `router.php` را دوباره باز کنید تا تغییرات را بررسی کنید:

   ```php
   case 'preacher':
       $vars['id'] = $this->getVar('preacher', $segments[1]);
       break;
   case 'category':
       $vars['id'] = $this->getVar('category', $segments[1], true);
       break;
   case 'series':
       $vars['id'] = $this->getVar('series', $segments[1]);
       break;
   ```

If the code matches your intended logic, your router is now correctly handling SEF URLs.
اگر کد با منطق موردنظر شما مطابقت داشته باشد، روتر شما اکنون URLهای SEF را به‌درستی مدیریت می‌کند.

---

## 9. Future Improvements and Collaboration
## ۹. بهبودهای آینده و همکاری

**[00:15:16 → End]**
**[00:15:16 → پایان]**

This implementation represents the **first phase** of JCB's router improvements.
Future updates aim to make the dynamic guessing logic more intelligent.
این پیاده‌سازی نشان‌دهندهٔ **نخستین مرحله** از بهبودهای مسیریاب JCB' است.
به‌روزرسانی‌های آینده با هدف هوشمندتر کردن منطق حدس پویا انجام می‌شوند.

Developers are encouraged to contribute via JCB's **GitHub repository** to refine these routing methods.
توسعه‌دهندگان تشویق می‌شوند از طریق '**مخزن GitHub** JCB در اصلاح این روش‌های مسیریابی مشارکت کنند.

---

## Summary
## خلاصه

| Problem                             | Cause                                       | Solution                                         |
| ----------------------------------- | ------------------------------------------- | ------------------------------------------------ |
| Incorrect router variable mapping   | JCB guessed wrong Dynamic Get relationships | Override with Custom Parse Method in Dynamic Get |
| Redundant router code in list views | Generated defaults not needed               | Remove redundant `id` logic                      |
| Category view not recognized        | Router didn't detect category context       | Use `getVar('category', $id, true)`              |
| Inconsistent SEF URL generation     | Placeholder mismatch                        | Use `[sview]` placeholders for consistency       |
| مشکل                             | علت                                       | راه‌حل                                         |
| ----------------------------------- | ------------------------------------------- | ------------------------------------------------ |
| نگاشت نادرست متغیر روتر   | JCB روابط Dynamic Get را اشتباه حدس زد | با استفاده از Custom Parse Method در Dynamic Get آن را بازنویسی کنید |
| کد روتر تکراری در ویوهای لیست | پیش‌فرض‌های تولیدشده لازم نیستند               | منطق `id` اضافی را حذف کنید                      |
| ویوی دسته‌بندی شناسایی نشد        | روتر زمینه دسته‌بندی را تشخیص نداد'       | از `getVar('category', $id, true)` استفاده کنید              |
| تولید ناسازگار URLهای SEF     | عدم تطابق پلیس هولدر                        | برای سازگاری از پلیس هولدرهای `[sview]` استفاده کنید       |

---

## Final Notes
## نکات پایانی

* Use **Dynamic Get → Custom Script → Add PHP (parse Method)** to fix routers dynamically.
* برای اصلاح پویا روترها از **Dynamic Get → اسکریپت سفارشی → افزودن PHP (متد parse)** استفاده کنید.
* Avoid editing `router.php` manually unless necessary.
* از ویرایش دستی `router.php` خودداری کنید مگر در صورت نیاز.
* Always recompile and reinstall to apply changes.
* برای اعمال تغییرات همیشه دوباره کامپایل و نصب کنید.
* Stay updated with new JCB releases for smarter routing logic.
* با نسخه‌های جدید JCB به‌روز بمانید تا منطق مسیریابی هوشمندتری داشته باشید.

---
