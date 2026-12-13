# New Placeholders Feature in Joomla Component Builder
# قابلیت جدید پلیس هولدرها در جوملا کامپوننت بیلدر

---

## Introduction
## معرفی

*(Timestamp: [00:00:00](https://www.youtube.com/watch?v=USVLYu4ZLCc&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m26s))*
*(مهر زمانی: [00:00:00](https://www.youtube.com/watch?v=USVLYu4ZLCc&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m26s))*

In **JCB version 2.9.14**, a new feature was introduced: **Global and Component-Level Placeholders**.
This feature allows you to define and reuse placeholders dynamically across your components - enhancing flexibility, reusability, and maintainability of your generated Joomla code.
در نسخه **JCB 2.9.14**، قابلیت جدیدی معرفی شد: **Global and Component-Level Placeholders**.
این قابلیت به شما امکان می‌دهد پلیس هولدرها را به‌صورت پویا در سراسر کامپوننت‌های خود تعریف و دوباره استفاده کنید - و انعطاف‌پذیری، قابلیت استفادهٔ مجدد، و نگهداشت‌پذیری کد تولیدشدهٔ جوملا را افزایش دهید.

Before diving into the new functionality, it's important to understand JCB's existing placeholders system.
پیش از پرداختن به قابلیت جدید، مهم است که با سیستم پلیس هولدرهای موجود در JCB' آشنا شوید'.

---

## Existing (Core) Placeholders
## پلیس هولدرهای موجود (هسته)

### 1. Component-Level Placeholders
### ۱. کامپوننت-پلیس‌هولدرهای سطح

*(Timestamp: [00:00:26](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h00m26s))*
*(مهر زمانی: [00:00:26](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h00m26s))*

JCB already includes a set of **default placeholders** that you can use throughout the system.
Examples include:
JCB از پیش مجموعه‌ای از **پلیس هولدرهای پیش‌فرض** دارد که می‌توانید در سراسر سیستم از آن‌ها استفاده کنید.
از جمله:

* `[[[component]]]` - Lowercase component name
* `[[[component]]]` - نام کامپوننت با حروف کوچک
* `[[[Component]]]` - Capitalized first letter
* `[[[Component]]]` - حرف اول بزرگ‌شده
* `[[[COMPONENT]]]` - Uppercase
* `[[[COMPONENT]]]` - حروف بزرگ
* `###component###` - Wrapped in hashes
* `###component###` - محصورشده در علامت‌های هش
* `<<<component>>>` - Wrapped in angle brackets
* `<<<component>>>` - محصورشده در براکت‌های زاویه‌دار

These placeholders are automatically replaced during compilation with the relevant component name in the correct format.
این پلیس هولدرها هنگام کامپایل به‌طور خودکار با نام کامپوننت مربوطه در قالب صحیح جایگزین می‌شوند.

---

### 2. View-Level Placeholders
### ۲. ویو-پلیس‌هولدرهای سطح

*(Timestamp: [00:02:02](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h02m02s))*
*(مهر زمانی: [00:02:02](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h02m02s))*

Similarly, **views** have their own set of placeholders. Depending on where they're used (admin or site), they vary slightly.
به‌طور مشابه، **ویوها** مجموعهٔ مختص خودشان از پلیس‌هولدرها را دارند. بسته به اینکه کجا استفاده می‌شوند' ادمین یا سایت()، کمی متفاوت هستند.

Common forms include:
شکل‌های رایج عبارت‌اند از:

* `[[[view]]]`, `[[[View]]]`, `[[[VIEW]]]`
* `###view###`
* `[[[views]]]` - for list views (plural)
* `[[[views]]]` - برای ویوهای لیست (جمع)

**Note:**
**نکته:**

* In the backend (admin area), placeholders such as `view` and `views` correspond to **list** and **edit** views.
* در بخش بک‌اند (ناحیهٔ ادمین)، پلیس هولدرهایی مانند `view` و `views` به ویوهای **لیست** و **ویرایش** اشاره دارند.
* In the site area, the view placeholders begin with a lowercase or uppercase **S** (e.g., `[[[SView]]]`), representing the site context.
* در بخش سایت، پلیس‌هولدرهای ویو با یک **S** کوچک یا بزرگ آغاز می‌شوند (برای مثال..، `[[[SView]]]`)، که زمینهٔ سایت را نشان می‌دهد.

---

## Introduction of Custom Placeholders
## معرفی پلیس هولدرهای سفارشی

*(Timestamp: [00:04:36](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h04m36s))*
*(مهر زمانی: [00:04:36](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h04m36s))*

The new **Placeholder Manager** in JCB allows you to define **your own placeholders** within the GUI, giving developers the same flexibility as custom code snippets - but for **text strings** instead of code.
Placeholder Manager جدید**** در JCB به شما امکان می‌دهد **پلیس‌هولدرهای خودتان را** در رابط کاربری گرافیکی تعریف کنید، و به توسعه‌دهندگان همان انعطاف‌پذیری قطعه‌کدهای سفارشی را می‌دهد - اما برای **رشته‌های متنی** به‌جای کد.

Unlike custom code:
برخلاف کد سفارشی:

* Placeholders do **not** use an IDE-style editor.
* پلیس‌هولدرها **استفاده نمی‌کنند** از ویرایشگری با سبک IDE-.
* They perform **in-place string replacement** during compilation.
* آن‌ها **در- جایگزینی رشته انجام می‌دهند** هنگام کامپایل.
* They can be applied globally or overridden per component.
* می‌توان آن‌ها را به‌صورت سراسری اعمال کرد یا در هر کامپوننت بازنویسی کرد.

---

## Using the Placeholder Manager
## استفاده از مدیر پلیس هولدر

*(Timestamp: [00:05:03](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h05m03s))*
*(مهر زمانی: [00:05:03](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h05m03s))*

### Accessing the Manager
### دسترسی به مدیر

1. In JCB, navigate to **Placeholders** in the admin menu.
1. در JCB، از منوی ادمین به **پلیس هولدرها** بروید.
2. You'll see a list of existing placeholders. If you've imported components, some may already be defined; otherwise, the list will be empty.
2. 'شما فهرستی از پلیس هولدرهای موجود را خواهید دید. اگر' کامپوننت‌ها را وارد کرده‌اید، ممکن است برخی از آن‌ها از قبل تعریف شده باشند; در غیر این صورت، فهرست خالی خواهد بود.

### Creating a New Placeholder
### ایجاد پلیس هولدر جدید

*(Timestamp: [00:05:29](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h05m29s))*
*(مهر زمانی: [00:05:29](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h05m29s))*

1. Click **New** to create a new placeholder.
1. برای ایجاد پلیس هولدر جدید روی **جدید** کلیک کنید.

2. Enter a **name** - JCB will automatically enclose it in triple square brackets, e.g.:
2. یک **نام** وارد کنید - JCB به‌طور خودکار آن را در سه کروشهٔ مربعی قرار می‌دهد، برای مثال..:

   ```
   [[[MyPlaceholder]]]
   ```

3. In the **Value** field, enter the string or variable you want to substitute.
3. در فیلد **مقدار**، رشته یا متغیری را که می‌خواهید جایگزین شود وارد کنید.

   * The value can include:
   * مقدار می‌تواند شامل موارد زیر باشد:

     * Dollar signs (`$`)
     * علامت دلار (`$`)
     * Brackets (`[ ]`), braces (`{ }`)
     * براکت‌ها (`[ ]`)، آکولادها (`{ }`)
     * Any single-line string
     * هر رشتهٔ تک-خطی
   * Example:
   * مثال:

     ```
     $myVariableName
     ```

4. JCB automatically searches across all components to detect if this placeholder is already in use.
4. JCB به‌طور خودکار همهٔ کامپوننت‌ها را جست‌وجو می‌کند تا تشخیص دهد آیا این پلیس هولدر از قبل استفاده شده است یا خیر.

5. Click **Save & Close** to finalize.
5. برای نهایی‌کردن **Save & Close** را کلیک کنید.

> **Tip:**
> If your placeholder's value causes errors (for example, due to special characters), report it on GitHub - placeholders are designed to handle nearly all valid string patterns.
> **نکته:**
> اگر مقدار پلیس‌هولدر' شما خطا ایجاد می‌کند (، برای مثال به‌دلیل نویسه‌های ویژه)، آن را در GitHub گزارش دهید - پلیس‌هولدرها برای مدیریت تقریباً همهٔ الگوهای معتبر رشته طراحی شده‌اند.

---

## Using Custom Placeholders in Components
## استفاده از پلیس هولدرهای سفارشی در کامپوننت‌ها

*(Timestamp: [00:08:26](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h08m26s))*
*(مهر زمانی: [00:08:26](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h08m26s))*

Once a placeholder is created, it can be inserted in multiple areas - helper classes, custom code snippets, or dynamic GET methods.
پس از ایجاد یک پلیس هولدر، می‌توان آن را در بخش‌های مختلفی قرار داد - کلاس‌های هلپر، قطعه‌کدهای سفارشی، یا متدهای Dynamic Get.

### Example: Adding a Placeholder to a Helper Class
### مثال: افزودن پلیس هولدر به یک کلاس هلپر

1. Open a component (e.g., `Anthropometry`).
1. یک کامپوننت را باز کنید (برای مثال..، `Anthropometry`).
2. Add your placeholder to the **Helper Class**.
2. پلیس هولدر خود را به **کلاس هلپر** اضافه کنید.

   ```php
   [[[AnyWord]]]
   ```
3. Save and close.
3. ذخیره کنید و ببندید.

You can reuse the same placeholder in another component (e.g., `MedicalAid`).
می‌توانید از همان پلیس‌هولدر در کامپوننت دیگری استفادهٔ مجدد کنید (برای مثال..، `MedicalAid`).

This allows shared logic or code snippets to dynamically adjust based on component-level overrides.
این امکان می‌دهد منطق مشترک یا قطعه‌کدها بر اساس بازنویسی‌های سطح کامپوننت- به‌صورت پویا تنظیم شوند.

---

## Advanced Example: Combining with Custom Code
## مثال پیشرفته: ترکیب با کد سفارشی

*(Timestamp: [00:09:17](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h09m17s))*
*(مهر زمانی: [00:09:17](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h09m17s))*

Consider a reusable **custom code snippet** like a JavaScript loader animation (`Little Dot Trick`).
If multiple components use this same snippet but require slightly different text or behavior, you can insert placeholders inside it:
یک **قطعه‌کد سفارشی** قابل استفادهٔ مجدد مانند انیمیشن بارگذاری جاوااسکریپت را در نظر بگیرید (`Little Dot Trick`).
اگر چندین کامپوننت از همین قطعه‌کد استفاده کنند، اما به متن یا رفتاری کمی متفاوت نیاز داشته باشند می‌توانید پلیس‌هولدرهایی درون آن درج کنید:

```javascript
console.log("[[[AnyWord]]]");
```

Then, for each component:
سپس، برای هر کامپوننت:

* Override the placeholder in **Component → Placeholders**:
* پلیس‌هولدر را در **کامپوننت → پلیس‌هولدرها**: بازنویسی کنید

  * For one component: `[[[AnyWord]]] = "not like the other"`
  * برای یک کامپوننت: `[[[AnyWord]]] = "not like the other"`
  * For another: `[[[AnyWord]]] = "default string"`
  * برای کامپوننتی دیگر: `[[[AnyWord]]] = "default string"`

During compilation, JCB replaces these dynamically - ensuring component-specific variations without duplicating code.
هنگام کامپایل، JCB این موارد را به‌صورت پویا جایگزین می‌کند - و تغییرات مختص کامپوننت- را بدون تکرار کد تضمین می‌کند.

---

## Compiling and Verifying
## کامپایل و راستی‌آزمایی

*(Timestamp: [00:12:43](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h12m43s))*
*(مهر زمانی: [00:12:43](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h12m43s))*

After setting placeholders:
پس از تنظیم پلیس هولدرها:

1. Compile your components (e.g., `Anthropometry`, `Medical Aid`).
1. کامپوننت‌های خود را کامپایل کنید (e.g.، `Anthropometry`، `Medical Aid`).
2. Install them into your Joomla site.
2. آن‌ها را در سایت جوملای خود نصب کنید.
3. Open the compiled **helper class** or **custom code snippet** in the IDE.
3. کلاس هلپر کامپایل‌شده **helper class** یا **custom code snippet** را در IDE باز کنید.
4. Verify that the placeholders were replaced with the correct component-level or global values.
4. بررسی کنید که پلیس هولدرها با مقادیر صحیح در سطح کامپوننت- یا سراسری جایگزین شده باشند.

Example:
مثال:

* In `AnthropometryHelper`, `[[[AnyWord]]]` → "not like the other"
* در `AnthropometryHelper`، `[[[AnyWord]]]` → "نه مثل بقیه"
* In `MedicalAidHelper`, `[[[AnyWord]]]` → global string
* در `MedicalAidHelper`، `[[[AnyWord]]]` → رشته سراسری

This confirms successful context-aware replacement.
این موضوع جایگزینی آگاه از زمینه را با موفقیت تأیید می‌کند-.

---

## Key Benefits of the Placeholder System
## مزایای کلیدی سامانه پلیس هولدر

*(Timestamp: [00:15:09](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h15m09s))*
*(مهر زمانی: [00:15:09](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h15m09s))*

* **Dynamic Reusability** - Write one snippet of code or string logic, reuse it across components with unique contextual differences.
* **استفاده مجدد پویا** - یک قطعه‌کد یا منطق رشته‌ای بنویسید، و آن را در کامپوننت‌های مختلف با تفاوت‌های زمینه‌ای منحصربه‌فرد دوباره استفاده کنید.
* **Simplified Maintenance** - Centralize updates; one placeholder definition updates everywhere it's used.
* **نگه‌داری ساده‌شده** - به‌روزرسانی‌ها را متمرکز کنید; با به‌روزرسانی یک تعریف پلیس هولدر هر جایی که از آن استفاده شده است به‌روز می‌شود's استفاده.
* **Component-Level Overrides** - Different behavior for the same placeholder across components.
* **بازنویسی‌های سطح کامپوننت-** - رفتار متفاوت برای یک پلیس هولدر یکسان در کامپوننت‌های مختلف.
* **Seamless Integration** - Works within helpers, custom code, dynamic GET, or any JCB text area.
* **یکپارچه‌سازی بی‌وقفه** - در هلپرها، کد سفارشی، Dynamic Get، یا هر ناحیه متنی JCB کار می‌کند.
* **Cross-Component Compatibility** - Perfect for large projects with interdependent components (e.g., the "Coral" core project example).
* **سازگاری میان- کامپوننت‌ها** - برای پروژه‌های بزرگی با کامپوننت‌های وابسته به یکدیگر عالی است (e.g.، مانند "Coral" نمونه پروژه هسته‌ای).

---

## Conclusion
## نتیجه‌گیری

*(Timestamp: [00:16:48](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h16m48s))*
*(مهر زمانی: [00:16:48](https://www.youtube.com/watch?v=USVLYu4ZLCc&t=00h16m48s))*

The **New Placeholder Feature** represents a major step forward in JCB's evolution.
It empowers developers to:
قابلیت پلیس هولدر جدید **New Placeholder Feature** گامی مهم در تکامل JCB's به‌شمار می‌رود.
این قابلیت به توسعه‌دهندگان امکان می‌دهد:

* Write cleaner, more maintainable code,
* کدی تمیزتر، و نگه‌داری‌پذیرتر بنویسند،
* Reuse snippets effectively across components, and
* قطعه‌کدها را به‌شکلی مؤثر در کامپوننت‌ها دوباره استفاده کنند، و
* Dynamically adjust text or code values based on context.
* مقادیر متن یا کد را بر اساس زمینه به‌صورت پویا تنظیم کنند.

As JCB continues to evolve, placeholders will play a key role in improving component interoperability and developer productivity.
با ادامه تکامل JCB، پلیس هولدرها نقشی کلیدی در بهبود قابلیت همکاری کامپوننت‌ها و بهره‌وری توسعه‌دهندگان خواهند داشت.

---
