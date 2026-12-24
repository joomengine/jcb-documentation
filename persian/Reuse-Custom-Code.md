# Reusing Custom Code in Joomla Component Builder (JCB)
# استفادهٔ مجدد از کد سفارشی در جوملا کامپوننت بیلدر (JCB)

## Overview
## مرور

[00:00:00](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h00m00s)

This tutorial demonstrates how to reuse and manage **custom PHP code** across different parts of your Joomla Component Builder (JCB) projects. It highlights how to centralize your scripts, functions, and helpers for efficiency and maintainability.
این آموزش نشان می‌دهد که چگونه می‌توان **کد PHP سفارشی** را در بخش‌های مختلف پروژه‌های جوملا کامپوننت بیلدر (JCB) خود دوباره استفاده و مدیریت کرد. همچنین نشان می‌دهد که چگونه اسکریپت‌ها، تابع‌ها، و هلپرهای خود را برای افزایش کارایی و قابلیت نگهداشت متمرکز کنید.

JCB includes several powerful features that make it possible to:
JCB چندین قابلیت قدرتمند دارد که امکان انجام این کارها را فراهم می‌کنند:

* Write generic helper functions once and use them across multiple components.
* تابع‌های هلپر عمومی را یک بار بنویسید و در چندین کامپوننت به‌کار ببرید.
* Insert reusable code snippets dynamically into component templates.
* قطعه‌کدهای قابل استفادهٔ مجدد را به‌صورت پویا در قالب‌های کامپوننت درج کنید.
* Maintain custom logic from a central location instead of editing multiple files.
* منطق سفارشی را از یک مکان مرکزی مدیریت کنید به‌جای آن‌که چندین فایل را ویرایش کنید.

---

## Scenario: The Need for Code Reuse
## سناریو: نیاز به استفادهٔ مجدد از کد

[00:00:33](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h00m33s)

A developer (Alex Dings) posed a question on the JCB forum:
یک توسعه‌دهنده (Alex Dings) پرسشی در انجمن JCB مطرح کرد:

> "I have several admin views that share generic code, but some views require specific variations. How can I efficiently maintain this structure?"
> "من چندین ویوی ادمین دارم که کد عمومی مشترکی دارند، اما بعضی ویوها به گونه‌های خاصی نیاز دارند. چگونه می‌توانم این ساختار را به‌طور کارآمد نگه‌داری کنم?"

### Common Challenges:
### چالش‌های رایج:

* Duplicating PHP helper functions across different admin views.
* تکرار تابع‌های هلپر PHP در ویوهای ادمین مختلف.
* Updating multiple component files whenever logic changes.
* به‌روزرسانی چندین فایل کامپوننت در هر بار تغییر منطق.
* Managing both **generic** and **specific** functionality within multiple JCB-generated views.
* مدیریت قابلیت‌های **عمومی** و **خاص** در چندین ویوی تولیدشده توسط JCB-.

JCB solves this through **Custom Code Blocks** and **Helper Class Injections**.
JCB این مشکل را از طریق **بلوک‌های کد سفارشی** و **تزریق‌های کلاس هلپر**. حل می‌کند

---

## Setting Up the JCB Environment
## راه‌اندازی محیط JCB

[00:01:12](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h01m12s)

To follow along, use a Joomla test environment. You can quickly spin up a **Docker-based Joomla instance** for testing.
برای همراهی، از یک محیط آزمایشی جوملا استفاده کنید. می‌توانید به‌سرعت یک نمونه جوملا مبتنی بر **Docker- ایجاد کنید** برای آزمایش.

### Steps:
### مراحل:

1. Pull a Joomla Docker image:
1. یک ایمیج Docker جوملا دریافت کنید:

   ```bash
   docker pull joomla
   docker run -p 8080:80 joomla
   ```
2. Access Joomla at `http://localhost:8080`
2. از طریق `http://localhost:8080` به جوملا دسترسی پیدا کنید
3. Log in as an admin and go to:
   **Extensions → Install → Web → Search "JCB"**
3. به‌عنوان ادمین وارد شوید و به:
   **افزونه‌ها → نصب → وب → جستجو "JCB"** بروید
4. Install **Joomla Component Builder** from the Joomla Extensions Directory (JED).
4. **جوملا کامپوننت بیلدر** را از فهرست افزونه‌های جوملا (JED). نصب کنید

[00:02:22](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h02m22s)

Initialise the [repository index](./JCB-Packaging-Engine.md) and use **Init** on the Components view to
import the demo blueprints that ship with JCB. They provide real-world examples of how custom code is
structured inside full projects.
نمایهٔ مخزن [ را مقداردهی اولیه کنید](./JCB-Packaging-Engine.md) و از **Init** در ویوی کامپوننت‌ها برای
وارد کردن طرح‌های نمایشی همراه JCB استفاده کنید. آن‌ها نمونه‌های واقعی- از چگونگی ساختاربندی کد سفارشی درون
پروژه‌های کامل ارائه می‌کنند.

> **Tip:** Always click **Force Local Update** to ensure your local JCB fields and structure are up to date.
> **نکته:** برای اطمینان از به‌روز بودن فیلدها و ساختار JCB محلی خود همیشه روی **Force Local Update** کلیک کنید.

Once installed, you can explore JCB's internal components and study its **demo data**.
پس از نصب، می‌توانید کامپوننت‌های داخلی JCB' را بررسی و داده‌های **نمایشی**. آن را مطالعه کنید

---

## Understanding Custom Code in JCB
## درک کد سفارشی در JCB

[00:03:00](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h03m00s)

JCB includes a **Custom Code Manager** under:
JCB شامل یک **مدیر کد سفارشی** در مسیر:

> **Component → Custom Code**
> **کامپوننت → کد سفارشی**

This area allows you to define reusable code blocks that are injected during compilation. The UI now labels two complementary workflows:
این بخش به شما امکان می‌دهد بلوک‌های کد قابل‌استفادهٔ مجددی تعریف کنید که هنگام کامپایل تزریق می‌شوند. رابط کاربری اکنون دو روند کاری مکمل را مشخص می‌کند:

1. **JCB (manual)** – Write a reusable snippet once, inject it anywhere with `[CUSTOMCODE=...]`, and optionally pass arguments that map to `[[[arg0]]]`, `[[[arg1]]]`, etc. Remember to encode reserved characters such as `,` or `+` (`&#44;`, `&#43;`) when sending them as arguments.
1. **راهنمای JCB (دستی)** – یک قطعه‌کد قابل‌استفادهٔ مجدد را یک‌بار بنویسید، آن را با `[CUSTOMCODE=...]`، در هرجایی تزریق کنید و در صورت تمایل آرگومان‌هایی ارسال کنید که به `[[[arg0]]]`، `[[[arg1]]]`، و غیره نگاشت می‌شوند. به خاطر داشته باشید هنگام ارسال نویسه‌های رزروشده‌ای مانند `,` یا `+` (`&#44;`، `&#43;`) را به‌عنوان آرگومان آن‌ها را کدگذاری کنید.
2. **Hash (automation)** – Surround code inside a compiled component with insert or replace tags (e.g. `/***[INSERT<>123]***/`) so JCB can import the block, track its location, and reapply it on future builds.
2. **هش (خودکارسازی)** – کد را درون یک کامپوننت کامپایل‌شده با برچسب‌های درج یا جایگزینی احاطه کنید (برای.مثال. `/***[INSERT<>123]***/`) تا JCB بتواند بلوک را وارد کند، مکان آن را ردیابی کند، و در ساخت‌های آینده دوباره آن را اعمال کند.

Both types live in the same manager so you can mix reusable helper logic with on-disk overrides without losing the relationship to their target files.
هر دو نوع در یک مدیر قرار دارند بنابراین می‌توانید منطق هلپر قابل‌استفادهٔ مجدد را با بازنویسی‌های روی-دیسک ترکیب کنید بی‌آنکه ارتباطشان با فایل‌های مقصد از بین برود.

---

## Example 1: Using the `getViewID()` Custom Code
## مثال 1: استفاده از `getViewID()` کد سفارشی

[00:03:40](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h03m40s)

A good example from JCB's demo data is the **`getViewID()`** function.
نمونهٔ خوبی از داده‌های نمایشی JCB' تابع **`getViewID()`** است.

This function is created as a reusable snippet in **Custom Code** and is applied across multiple **Admin Views**.
این تابع به‌عنوان یک قطعه‌کد قابل‌استفادهٔ مجدد در **کد سفارشی** ایجاد شده و در چندین **ویوی ادمین**. به‌کار گرفته می‌شود

### Example Workflow:
### نمونه گردش‌کار:

1. Open **Custom Code → getViewID**
1. باز کنید **کد سفارشی Custom Code → getViewID**
2. Observe where it is used (e.g., in Admin Views).
2. محل استفاده از آن را بررسی کنید (برای مثال..، در ویوهای ادمین).
3. The snippet might look like:
3. قطعه‌کد ممکن است به این شکل باشد:

   ```php
   public static function getViewID($view)
   {
       // Function logic
   }
   ```
4. In your admin view, call the function like:
4. در ویوی ادمین خود، تابع را به این شکل فراخوانی کنید:

   ```php
   $id = HelperClass::getViewID('myview');
   ```

[00:04:55](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h04m55s)

If your function includes variables like `vdm`, you can make them dynamic using argument placeholders.
اگر تابع شما شامل متغیرهایی مانند `vdm`، باشد می‌توانید با استفاده از پلیس‌هولدرهای آرگومان آن‌ها را پویا کنید.

### Passing Arguments to Custom Code
### ارسال آرگومان‌ها به کد سفارشی

You can replace variables using the **argument placeholder syntax**:
می‌توانید متغیرها را با استفاده از **نحو پلیس‌هولدر آرگومان**: جایگزین کنید

```php
[[[[arg0]]]]
```

Then, pass arguments during use:
سپس، هنگام استفاده آرگومان‌ها را ارسال کنید:

* `arg0` → `value1`
* `arg1` → `value2`

This makes your snippets more flexible across different contexts.
این کار قطعه‌کدهای شما را در زمینه‌های مختلف انعطاف‌پذیرتر می‌کند.

---

## Example 2: Helper Function Reuse - `getFilePath()`
## نمونه 2: استفادهٔ مجدد از تابع هلپر - `getFilePath()`

[00:05:55](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h05m55s)

The second method of code reuse involves adding functions to your **Helper Classes**.
روش دوم استفادهٔ مجدد از کد افزودن توابع به **کلاس‌های هلپر**. شماست

In JCB, you can define code to be automatically added to:
در JCB، می‌توانید کدی تعریف کنید که به‌طور خودکار به موارد زیر افزوده شود:

* **Admin Helper Class**
* **کلاس هلپر ادمین**
* **Site Helper Class**
* **کلاس هلپر سایت**
* **Both simultaneously**
* **هر دو به‌طور هم‌زمان**

### Example:
### نمونه:

The `getFilePath()` function can be defined once and reused in multiple components.
تابع `getFilePath()` را می‌توان یک‌بار تعریف کرد و در چندین کامپوننت دوباره استفاده کرد.

```php
public static function getFilePath($file)
{
    // Return the full path to a given file
}
```

[00:06:20](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h06m20s)

In JCB:
در JCB:

1. Open **Custom Code → PHP Helper (Both Admin & Site)**
1. باز کنید **کد سفارشی (Custom Code → هلپر PHP ادمین & سایت)**
2. Add your reusable function there.
2. تابع قابل استفادهٔ مجدد خود را در آنجا اضافه کنید.
3. JCB automatically includes this in both helper classes during compilation.
3. JCB هنگام کامپایل این مورد را به‌طور خودکار در هر دو کلاس هلپر می‌گنجاند.

> **Best Practice:** Use the "Both" helper class option when a function applies globally.
> **بهترین رویه:** وقتی یک تابع به‌صورت سراسری کاربرد دارد از گزینه کلاس هلپر "Both" استفاده کنید.

You can later view where each custom code block is used at the bottom of its detail page.
بعداً می‌توانید در پایین صفحه جزئیات هر بلوک کد سفارشی ببینید که در کجا استفاده شده است.

---

## Managing Reuse Across Components
## مدیریت استفادهٔ مجدد در کامپوننت‌ها

[00:07:45](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h07m45s)

Because custom code snippets are tracked centrally in JCB:
ازآنجاکه قطعه‌کدهای کد سفارشی به‌صورت مرکزی در JCB پیگیری می‌شوند:

* You can easily modify or update them once.
* می‌توانید به‌آسانی آن‌ها را یک‌بار تغییر دهید یا به‌روزرسانی کنید.
* Any components that use the snippet will get the updated code after recompilation.
* هر کامپوننتی که از قطعه‌کد استفاده می‌کند پس از کامپایل مجدد کد به‌روزشده را دریافت خواهد کرد.

This is especially useful for maintaining **shared libraries** of logic that appear in multiple JCB-generated components.
این قابلیت به‌ویژه برای نگه‌داری **کتابخانه‌های مشترک** منطق که در چندین کامپوننت تولیدشده با JCB- ظاهر می‌شوند مفید است.

---

## Understanding Automation and IDE-Linked Code
## درک خودکارسازی و IDE-کد پیوندی

[00:08:28](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h08m28s)

JCB distinguishes between:
JCB میان این موارد تمایز قائل می‌شود:

* **Hash (Automated) Custom Code:** Managed by JCB and inserted automatically into specific files (linked to IDE edits).
* **کد سفارشی (خودکار) Hash:** که توسط JCB مدیریت می‌شود و به‌صورت خودکار در فایل‌های مشخص درج می‌شود (و به ویرایش‌های IDE پیوند دارد).
* **Manual Custom Code:** Standalone snippets created for reuse in different parts of components.
* **کد سفارشی دستی:** قطعه‌کدهای مستقلی که برای استفادهٔ مجدد در بخش‌های مختلف کامپوننت‌ها ایجاد می‌شوند.

### Key Differences:
### تفاوت‌های کلیدی:

| Type                 | Purpose               | Control           |
| -------------------- | --------------------- | ----------------- |
| **Automated (Hash)** | One file/one location | IDE-tracked       |
| **Manual (Snippet)** | Multiple uses         | Developer-managed |
| نوع                 | هدف               | کنترل           |
| -------------------- | --------------------- | ----------------- |
| **خودکار (Hash)** | یک فایل/یک مکان | IDE-ردیابی‌شده       |
| **دستی (قطعه‌کد)** | استفاده‌های متعدد         | توسعه‌دهنده-مدیریت‌شده |

> **Note:** Both use the term "Custom Code," but serve distinct purposes. Don't confuse the two when managing snippets.
> **توجه:** هر دو از اصطلاح "کد سفارشی، استفاده می‌کنند" اما اهداف متفاوتی دارند. این دو را هنگام مدیریت قطعه‌کدها با هم اشتباه نگیرید't.

---

## Summary
## خلاصه

[00:09:25](https://www.youtube.com/watch?v=8Yl4lAAAWMQ&t=00h09m25s)

**Custom Code Reuse** is one of the most powerful time-saving tools in Joomla Component Builder.
By properly structuring your reusable logic using:
**استفادهٔ مجدد از کد سفارشی** یکی از قدرتمندترین ابزارهای صرفه‌جویی در زمان در جوملا کامپوننت بیلدر است-.
با ساختاربندی درست منطق قابل‌استفادهٔ مجدد خود با استفاده از:

* **Helper Class injections**, and
* **تزریق کلاس‌های هلپر**، و
* **Manual custom snippets**,
* **قطعه‌کدهای سفارشی دستی**،

you can dramatically improve efficiency and reduce maintenance overhead.
می‌توانید بهره‌وری را به‌طور چشمگیری افزایش دهید و سربار نگه‌داری را کاهش دهید.

---

## Key Takeaways
## نکات کلیدی

* Use **Custom Code (Manual)** for flexible, multi-use snippets.
* **راهنمای (کد سفارشی Custom Code)** برای قطعه‌کدهای انعطاف‌پذیر، چند-کاربردی.
* Use **Helper Class (Both)** for reusable logic shared between admin and site areas.
* برای منطق قابل‌استفادهٔ مجدد که بین بخش‌های ادمین و سایت مشترک است از **کلاس هلپر (هر دو)** استفاده کنید.
* Use **Automated (Hash)** only for one-off inline code.
* از **خودکار (Hash)** فقط برای کد درون‌خطی یک‌بارمصرف استفاده کنید-.
* Always **recompile your component** after updating custom code to apply changes.
* برای اعمال تغییرات پس از به‌روزرسانی کد سفارشی همیشه **کامپوننت خود را دوباره کامپایل کنید**.

---
