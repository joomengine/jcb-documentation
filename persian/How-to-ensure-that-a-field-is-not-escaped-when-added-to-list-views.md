# How to Ensure That a Field Is Not Escaped When Added to List Views
# چگونه مطمئن شویم فیلدی هنگام افزودن به ویوهای لیست Escape نمی‌شود

[Watch Tutorial](https://www.youtube.com/watch?v=bfl0l3AoLKU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
[مشاهده آموزش](https://www.youtube.com/watch?v=bfl0l3AoLKU&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)

---

## Overview
## مرور

Sometimes, when working with **List Views** in **Joomla Component Builder (JCB)**, you may want to add **custom styling** or **HTML formatting** directly into a field output.
However, by default, JCB **escapes all field values** for security reasons - meaning HTML is rendered as plain text.
گاهی، هنگام کار با **ویوهای لیست** در **جوملا کامپوننت بیلدر (JCB) **، ممکن است بخواهید **استایل‌دهی سفارشی** یا **قالب‌بندی HTML** را مستقیماً به خروجی یک فیلد اضافه کنید.
با این حال، به‌طور پیش‌فرض، JCB **تمام مقادیر فیلدها را escape می‌کند** به دلایل امنیتی -یعنی HTML به‌صورت متن ساده نمایش داده می‌شود.

This guide demonstrates how to safely disable field escaping for specific fields, allowing you to include HTML output such as colored labels or stylized dates in your list views.
این راهنما نشان می‌دهد چگونه Escape شدن فیلدها را برای فیلدهای مشخص به‌طور ایمن غیرفعال کنید تا بتوانید خروجی HTML، مانند برچسب‌های رنگی یا تاریخ‌های استایل‌دهی‌شده را در ویوهای لیست خود وارد کنید.

---

## 1. Understanding Field Escaping
## ۱. آشنایی با Escape شدن فیلدها

[00:00:06](https://www.youtube.com/watch?v=bfl0l3AoLKU&t=00h00m06s)

By default, Joomla automatically **escapes** field values in list views to prevent malicious code injection (XSS).
When you want to display **HTML-based styling** (e.g., `<span class="danger">Overdue</span>`), this escaping prevents the HTML from rendering properly.
به‌طور پیش‌فرض، جوملا به‌طور خودکار مقادیر فیلدها را در ویوهای لیست **escape می‌کند** تا از تزریق کد مخرب جلوگیری کند (XSS).
اگر می‌خواهید استایل‌دهی مبتنی بر **HTML- را نمایش دهید** (مانند..، `<span class="danger">Overdue</span>`)، این escape شدن مانع از نمایش درست HTML می‌شود.

If you notice that your styled content appears as text rather than HTML, escaping is likely enabled on that field.
اگر محتوای استایل‌دهی‌شده شما به‌جای HTML به‌صورت متن نمایش داده می‌شود، احتمالاً Escape شدن آن فیلد فعال است.

---

## 2. Example Scenario: Adding Extra Styling to Fields
## ۲. سناریوی نمونه: افزودن استایل‌دهی بیشتر به فیلدها

[00:00:31](https://www.youtube.com/watch?v=bfl0l3AoLKU&t=00h00m31s)

In this tutorial, the **Job Order Admin View** is used as an example.
Within the `getItems()` method (before translation fix and decryption), a PHP snippet is added to apply color-based styling depending on time-sensitive values.
در این آموزش، از **ویوی ادمین سفارش کار** به‌عنوان نمونه استفاده می‌شود.
در متد `getItems()` (پیش از ترجمه و رمزگشایی)، یک قطعه‌کد PHP برای اعمال سبک‌دهی مبتنی بر رنگ- بسته به مقادیر حساس به زمان- افزوده می‌شود.

However, this is **not the ideal location** to modify the data for HTML rendering because escaping will still occur later in the compilation.
بااین‌حال، این **مکان ایده‌آلی** برای تغییر داده‌ها به‌منظور رندر HTML نیست زیرا Escape شدن همچنان بعداً در فرایند کامپایل انجام می‌شود.

---

## 3. Working with Configuration Values
## ۳. کار با مقادیر پیکربندی

[00:00:58](https://www.youtube.com/watch?v=bfl0l3AoLKU&t=00h00m58s)

The setup involves **configuration fields** that define "warning" and "danger" time thresholds (for example, *3 weeks* and *1 week*).
These configuration values are used in logic that determines when a field's display should change visually - for instance, changing a job date to red when overdue.
این پیکربندی شامل **فیلدهای پیکربندی** است که آستانه‌های زمانی "هشدار" و "خطر" را تعریف می‌کنند (برای مثال، *3 هفته* و *1 هفته*).
این مقادیر پیکربندی در منطقی به کار می‌روند که تعیین می‌کند نمایش یک فیلد' چه زمانی باید از نظر بصری تغییر کند - برای نمونه، تغییر رنگ تاریخ یک کار به قرمز هنگام سررسیدگذشتن.

This logic typically involves:
این منطق معمولاً شامل موارد زیر است:

* Fetching the current date.
* دریافت تاریخ جاری.
* Comparing it with configured time thresholds.
* مقایسه آن با آستانه‌های زمانی پیکربندی‌شده.
* Adding corresponding CSS class names like `"warning"` or `"danger"`.
* افزودن نام کلاس CSS متناظر مانند `"warning"` یا `"danger"`.

---

## 4. Looping Through Data and Applying Styling
## ۴. پیمایش داده‌ها و اعمال استایل‌دهی

[00:01:44](https://www.youtube.com/watch?v=bfl0l3AoLKU&t=00h01m44s)

Next, iterate through the dataset and determine which records should be visually marked.
For example, you might:
در مرحله بعد، مجموعه‌داده را پیمایش کنید و تعیین کنید کدام رکوردها باید از نظر بصری علامت‌گذاری شوند.
برای مثال، می‌توانید:

* Add a red class for overdue jobs.
* برای کارهای سررسیدگذشته کلاس قرمز اضافه کنید.
* Add a yellow class for upcoming deadlines.
* برای مهلت‌های نزدیک کلاس زرد اضافه کنید.

The code uses a **helper class method** called `fancyDate()` to format SQL dates (e.g., `2025-04-02`) into readable formats like "2 April 2025".
کد از **متد کلاس هلپر** با نام `fancyDate()` برای قالب‌بندی تاریخ‌های SQL (e.g.، `2025-04-02`) به قالب‌های خوانایی مانند "2 April 2025". استفاده می‌کند

However, once the component is compiled and loaded, the HTML tags applied by this method are **escaped** and displayed as plain text (e.g., `&lt;span class="danger"&gt;Overdue&lt;/span&gt;`).
بااین‌حال، پس از کامپایل و بارگذاری کامپوننت، تگ‌های HTML اعمال‌شده با این متد **escape می‌شوند** و به‌صورت متن ساده نمایش داده می‌شوند (مثلاً..، `&lt;span class="danger"&gt;Overdue&lt;/span&gt;`).

This happens because the **Joomla escape method** (`htmlspecialchars()`) runs on all list field outputs by default.
این اتفاق می‌افتد زیرا **متد Escape جوملا** (`htmlspecialchars()`) به‌طور پیش‌فرض روی خروجی همه فیلدهای لیست اجرا می‌شود.

---

## 5. Preventing HTML Escaping
## ۵. جلوگیری از Escape شدن HTML

[00:03:27](https://www.youtube.com/watch?v=bfl0l3AoLKU&t=00h03m27s)

To allow HTML output in your list view:
برای مجاز کردن خروجی HTML در ویوی لیست خود:

1. Open your **component's backend view** in JCB.
1. ویوی ادمین **کامپوننت'های خود** را در JCB. باز کنید

   * Navigate to **Admin Views → Fields**.
   * به **ویوهای ادمین → فیلدها** بروید.
   * Locate the relevant field (e.g., `job_status`).
   * فیلد مرتبط را پیدا کنید (e.g.، `job_status`).

2. Edit the field and scroll to the **advanced configuration area**.
2. فیلد را ویرایش کنید و به **بخش پیکربندی پیشرفته** بروید.

3. In the **code section**, add the attribute:
3. در **بخش کد**، ویژگی زیر را اضافه کنید:

```php
escape="false"
```

4. Save your changes.
4. تغییرات خود را ذخیره کنید.

[00:04:09](https://www.youtube.com/watch?v=bfl0l3AoLKU&t=00h04m09s)

During compilation, JCB will now instruct Joomla not to escape that field's output, allowing your HTML to render correctly.
در هنگام کامپایل، JCB اکنون به جوملا دستور می‌دهد که خروجی آن فیلد را escape نکند's output، و این امکان را فراهم می‌کند که HTML شما به‌درستی نمایش داده شود.

---

## 6. Recompiling the Component
## ۶. کامپایل مجدد کامپوننت

[00:04:37](https://www.youtube.com/watch?v=bfl0l3AoLKU&t=00h04m37s)

After adding the `escape="false"` attribute:
پس از افزودن ویژگی `escape="false"`:

1. Recompile your component in JCB.
1. کامپوننت خود را در JCB دوباره کامپایل کنید.
2. Install or update the generated ZIP in your Joomla site.
2. فایل ZIP تولیدشده را در سایت جوملای خود نصب یا به‌روزرسانی کنید.
3. Refresh your list view to see the formatted HTML display.
3. ویوی لیست خود را تازه‌سازی کنید تا نمایش HTML قالب‌بندی‌شده را ببینید.

You should now see proper visual output - for example, dates highlighted in red or warning labels showing with their intended styles.
اکنون باید خروجی بصری درست را ببینید - برای مثال، تاریخ‌هایی که با رنگ قرمز برجسته شده‌اند یا برچسب‌های هشدار که با استایل‌های موردنظرشان نمایش داده می‌شوند.

---

## 7. Key Takeaways
## ۷. نکات کلیدی

[00:05:15](https://www.youtube.com/watch?v=bfl0l3AoLKU&t=00h05m15s)

* Joomla escapes field outputs by default to enhance security.
* جوملا برای افزایش امنیت به‌طور پیش‌فرض خروجی فیلدها را Escape می‌کند.
* To display HTML safely, set `escape="false"` on that specific field in JCB.
* برای نمایش ایمن HTML، `escape="false"` را روی آن فیلد مشخص در JCB تنظیم کنید.
* This setting tells Joomla to output the field value *as-is*, without running it through the escape filter.
* این تنظیم به جوملا می‌گوید مقدار فیلد را *as-is*، خروجی دهد بدون اینکه آن را از فیلتر escape عبور دهد.
* Use this feature selectively, ensuring that only trusted, system-generated content is displayed unescaped.
* از این قابلیت به‌صورت گزینشی استفاده کنید، و مطمئن شوید که فقط محتوای تولیدشده توسط سیستم، مورداعتماد- بدون escaping نمایش داده شود.

---

## Tips for Safe Use
## نکاتی برای استفاده ایمن

* **Avoid unescaped user input.** Only disable escaping for fields whose content is system-controlled (e.g., generated programmatically or from trusted sources).
* **از ورودی کاربرِ بدون escape اجتناب کنید.** فقط برای فیلدهایی escape را غیرفعال کنید که محتوای آن‌ها تحت کنترل سیستم است-شده (e.g.، به‌صورت برنامه‌نویسی‌شده تولید می‌شود یا از منابع مورداعتماد می‌آید).
* **Use helper classes** like `fancyDate()` to format and sanitize data before output.
* **از کلاس‌های هلپر** مانند `fancyDate()` برای قالب‌بندی و پاک‌سازی داده‌ها پیش از خروجی استفاده کنید.
* **Test thoroughly** to confirm that your HTML renders correctly and doesn't introduce layout issues.
* **به‌طور کامل آزمایش کنید** تا مطمئن شوید که HTML شما به‌درستی رندر می‌شود و مشکلی در چیدمان ایجاد نمی‌کند'.

---

## Conclusion
## نتیجه‌گیری

You have now learned how to make a Joomla Component Builder field render HTML output directly in the list view by disabling escaping.
This technique is useful for visual indicators such as colored statuses, badges, or other styled data representations within your Joomla admin interface.
اکنون یاد گرفته‌اید که با غیرفعال‌کردن escaping یک فیلد جوملا کامپوننت بیلدر چطور خروجی HTML را مستقیماً در ویوی لیست نمایش می‌دهد.
این روش برای نشانگرهای بصری مانند وضعیت‌های رنگی، نشان‌ها، یا دیگر نمایش‌های داده‌ای استایل‌دار در رابط ادمین جوملای شما مفید است.

---
