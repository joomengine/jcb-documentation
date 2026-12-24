# Easy Validation Rules for Fields in Joomla Component Builder (JCB)
# قوانین اعتبارسنجی آسان برای فیلدها در جوملا کامپوننت بیلدر (JCB)

**Tutorial Source:** [YouTube - Easy Validation Rules for Fields in JCB](https://www.youtube.com/watch?v=gYcZvL3u2To)
**Timestamp References:** Included throughout this documentation.
**منبع آموزش:** [YouTube - Easy Validation Rules for Fields in JCB](https://www.youtube.com/watch?v=gYcZvL3u2To)
**ارجاعات زمانی:** در سراسر این مستندات گنجانده شده‌اند.

---

## Overview
## مرور

Adding **validation rules** to fields in **Joomla Component Builder (JCB)** ensures that data entered into your forms meets specific conditions before being stored in the database.
افزودن **قوانین اعتبارسنجی** به فیلدها در **جوملا کامپوننت بیلدر (JCB)** تضمین می‌کند که داده‌های واردشده در فرم‌های شما پیش از ذخیره‌شدن در دیتابیس شرایط مشخصی را برآورده کنند.

With the newer versions of JCB, this process has become **extremely simple**, thanks to the **dedicated Validation Rules area**.
You can now easily create, customize, and assign validation rules to any field in your components - without needing to manually edit PHP code in your component files.
با نسخه‌های جدیدتر JCB، این فرایند **بسیار ساده شده است**، به‌لطف بخش اختصاصی **قواعد اعتبارسنجی**.
اکنون می‌توانید به‌راحتی قواعد اعتبارسنجی را برای هر فیلد در کامپوننت‌های خود ایجاد،، سفارشی‌سازی و اختصاص دهید - بدون نیاز به ویرایش دستی کد PHP در فایل‌های کامپوننت خود.

---

## What Are Validation Rules?
## قوانین اعتبارسنجی چیستند?

> [00:00:36](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h00m36s)

A **validation rule** checks whether a field's value meets certain criteria before saving.
It runs on the **server side** and typically returns either:
یک **قاعدهٔ اعتبارسنجی** بررسی می‌کند که آیا مقدار فیلد' پیش از ذخیره‌سازی با معیارهای خاصی مطابقت دارد یا نه.
این قاعده در **سمت سرور** اجرا می‌شود و معمولاً یکی از این موارد را برمی‌گرداند:

* `true` → Value is valid, form proceeds to save.
* `true` → مقدار معتبر است، فرم برای ذخیره‌سازی ادامه می‌یابد.
* `false` → Value is invalid, form rejects submission with an error message.
* `false` → مقدار نامعتبر است، فرم با نمایش پیام خطا ارسال را رد می‌کند.

These rules are useful for ensuring values such as emails, numbers, unique fields, or existence in a database are valid before saving.
این قوانین برای اطمینان از معتبر بودن مقادیری مانند ایمیل‌ها، اعداد، فیلدهای یکتا، یا وجود در دیتابیس پیش از ذخیره‌سازی مفید هستند.

---

## 🧭 Where to Add Validation Rules in JCB
## 🧭 کجا می‌توان قوانین اعتبارسنجی را در JCB افزود

> [00:01:41](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h01m41s)

You can access validation rules in two ways:
می‌توانید از دو روش به قوانین اعتبارسنجی دسترسی داشته باشید:

1. From within a **Field configuration** (e.g., the "name" field).
1. از داخل پیکربندی **فیلد** (برای.مثال.، فیلد "name").
2. Directly via the **Validation Rules menu** in JCB.
2. مستقیماً از طریق **منوی قوانین اعتبارسنجی** در JCB.

Every field can have one or more validation rules applied.
هر فیلد می‌تواند یک یا چند قانون اعتبارسنجی داشته باشد.

---

## Step-by-Step: Creating a Custom Validation Rule
## مرحله-به-مرحله: ایجاد یک قانون اعتبارسنجی سفارشی

### Step 1: Open or Create a Field
### ۱. باز کردن یا ایجاد یک فیلد

Open any field (e.g., the `name` field). You'll see existing validation rules such as:
هر فیلدی را باز کنید (برای.مثال.، فیلد `name`). قوانین اعتبارسنجی موجود مانند موارد زیر را خواهید دید':

* `exists`
* `unique`
* Joomla core validation types like `email`, `url`, etc.
* انواع اعتبارسنجی هسته جوملا مانند `email`، `url`، و غیره.

> [00:02:04](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h02m04s)

These can serve as examples or templates for your own rule.
این موارد می‌توانند به‌عنوان نمونه یا قالبی برای قانون خودتان استفاده شوند.

---

### Step 2: Create a New Validation Rule
### ۲. ایجاد یک قانون اعتبارسنجی جدید

> [00:02:28](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h02m28s)

1. Click **Create New Validation Rule**.
1. روی **ایجاد قانون اعتبارسنجی جدید** کلیک کنید.
2. When prompted, click **OK** - you'll be redirected to the *New Validation Rule* form.
2. وقتی از شما خواسته شد، روی **OK** کلیک کنید-' به فرم *قانون اعتبارسنجی جدید* هدایت خواهید شد.
3. Enter a **unique rule name** (e.g., `myvalidation`).
3. یک نام قانون منحصربه‌فرد وارد کنید **نام قانون منحصربه‌فرد** (e.g.، `myvalidation`).
4. Optionally, add a **description** to explain its purpose.
4. در صورت تمایل، **توضیحی** برای شرح هدف آن اضافه کنید.

> **Tip:** Choose descriptive names such as `validateusername` or `checkcustomcode` to make your code easy to recognize later.
> **نکته:** نام‌های توصیفی مانند `validateusername` یا `checkcustomcode` انتخاب کنید تا بعداً کدتان به‌آسانی قابل‌شناسایی باشد.

---

### Step 3: Base It on an Existing Rule (Optional)
### ۳. استفاده از یک قانون موجود به‌عنوان پایه (اختیاری)

> [00:03:25](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h03m25s)

You can choose a **Joomla core rule** as a base.
This dropdown list helps you inspect existing implementations (like `email`, `url`, etc.) for reference.
می‌توانید یک قاعدهٔ هستهٔ جوملا را به‌عنوان پایه انتخاب کنید**قاعدهٔ هستهٔ جوملا** به‌عنوان پایه.
این فهرست کشویی به شما کمک می‌کند پیاده‌سازی‌های موجود را بررسی کنید (مانند `email`، `url`، و غیره.) برای مرجع.

Selecting one doesn't store any data - it just loads the code into your editor as a starting point.
با انتخاب آن هیچ داده‌ای ذخیره نمی‌شود' بلکه فقط کد را به‌عنوان نقطه شروع در ویرایشگر شما بارگذاری می‌کند-.

For example, select **email** to view Joomla's built-in email validation logic.
برای مثال، انتخاب کنید **email** تا منطق اعتبارسنجی ایمیلِ ساخته‌شده در جوملا را مشاهده کنید's built-in email validation logic.

---

### Step 4: Write Your PHP Validation Code
### ۴. نوشتن کد اعتبارسنجی PHP

> [00:04:12](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h04m12s)

Write your PHP code inside the editor.
You can extend the base logic, or build a completely custom check.
کد PHP خود را داخل ویرایشگر بنویسید.
می‌توانید منطق پایه را گسترش دهید، یا یک بررسی کاملاً سفارشی بسازید.

Validation rules are standard Joomla `FormRule` classes that:
قواعد اعتبارسنجی کلاس‌های استاندارد `FormRule` جوملا هستند که:

* Extend `Joomla\CMS\Form\FormRule`
* `Joomla\CMS\Form\FormRule` را گسترش می‌دهند
* Override the `test()` method
* متد `test()` را بازنویسی می‌کنند

Example structure (from Joomla core):
ساختار نمونه (از هسته جوملا):

```php
class JFormRuleMyValidation extends FormRule
{
    protected $regex = '^[A-Za-z0-9_]+$';
}
```

> **Note:** You must know some PHP to modify these rules effectively.
> **نکته:** برای تغییر مؤثر این قوانین باید کمی PHP بدانید.

---

### Step 5: Save and Close
### ۵. ذخیره و بستن

> [00:04:37](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h04m37s)

After saving, JCB automatically adds your new rule to the **Validation Rules list**, and it becomes available for assignment in any field.
پس از ذخیره، JCB قانون جدید شما را به‌طور خودکار به **فهرست قوانین اعتبارسنجی** اضافه می‌کند، و این قانون برای تخصیص به هر فیلدی در دسترس قرار می‌گیرد.

---

## Assigning the Validation Rule to a Field
## تخصیص قانون اعتبارسنجی به یک فیلد

> [00:05:01](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h05m01s)

1. Return to your field (e.g., `name`).
1. به فیلد خود بازگردید (برای.مثال.، `name`).
2. Scroll down to **Validation** options.
2. به گزینه‌های **اعتبارسنجی** بروید.
3. Click the **"+"** to add a rule.
3. برای افزودن یک قانون روی **"+"** کلیک کنید.
4. Select or paste the new rule name (e.g., `myvalidation`).
4. نام قانون جدید را انتخاب یا جای‌گذاری کنید (برای.مثال.، `myvalidation`).

> [00:05:48](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h05m48s)
> Even if the field is used in multiple places, the validation applies globally wherever that field is used.
> [00:05:48](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h05m48s)
> حتی اگر فیلد در چندین مکان استفاده شود، اعتبارسنجی در همه‌جاهایی که آن فیلد استفاده شده است به‌صورت سراسری اعمال می‌شود.

---

## Compiling and Verifying the Validation Rule
## کامپایل و تأیید قانون اعتبارسنجی

> [00:06:18](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h06m18s)

When you **compile** your component, JCB automatically:
هنگامی که کامپوننت خود را **کامپایل** می‌کنید، JCB به‌طور خودکار:

* Creates a file in `/admin/models/rules/`
* یک فایل در `/admin/models/rules/` ایجاد می‌کند
* Adds your PHP logic to that file
* منطق PHP شما را به آن فایل اضافه می‌کند

For example:
برای مثال:

```
admin/models/rules/myvalidation.php
```

This file will extend Joomla's `FormRule` and contain your code.
این فایل جوملا's `FormRule` را گسترش می‌دهد و کد شما را دربرمی‌گیرد.

---

### Step 1: Verify Rule File
### ۱. تأیید فایل قانون

Open the compiled file (`myvalidation.php`) and confirm your PHP code is included.
فایل کامپایل‌شده (`myvalidation.php`) را باز کنید و تأیید کنید که کد PHP شما در آن گنجانده شده است.

> [00:06:42](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h06m42s)

---

### Step 2: Check XML Form Reference
### ۲. بررسی ارجاع فرم XML

> [00:07:05](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h07m05s)

JCB also automatically links the rule in your XML form file, e.g.:
JCB همچنین قانون را به‌طور خودکار در فایل فرم XML شما پیوند می‌دهد، برای.مثال.:

```
admin/models/forms/customview.xml
```

Inside the field definition:
داخل تعریف فیلد:

```xml
<field name="name" type="text" label="Name" validate="myvalidation" />
```

At the top of the XML file, you'll see a reference to the rules path:
در بالای فایل XML، ارجاعی به مسیر قوانین خواهید دید':

```xml
<fields rules="components/com_yourcomponent/models/rules" />
```

---

### Step 3: Config File Setup
### ۳. راه‌اندازی فایل پیکربندی

> [00:07:56](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h07m56s)

JCB automatically adds the rule path to your **component config file**, ensuring that:
JCB مسیر قانون را به‌طور خودکار به **فایل پیکربندی کامپوننت** شما اضافه می‌کند، تا اطمینان حاصل شود که:

* The rule is recognized globally.
* قانون به‌صورت سراسری شناخته می‌شود.
* Configuration fields can also use the same validation.
* فیلدهای پیکربندی نیز می‌توانند از همان اعتبارسنجی استفاده کنند.

Example:
مثال:

```php
'formrules' => JPATH_ADMINISTRATOR . '/components/com_yourcomponent/models/rules',
```

---

## Managing Validation Rules
## مدیریت قوانین اعتبارسنجی

> [00:08:41](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h08m41s)

You can access all created rules from:
می‌توانید به همهٔ قوانین ایجادشده از این مسیر دسترسی داشته باشید:

> **Components → JCB → Validation Rules**
> **کامپوننت‌ها → JCB → قوانین اعتبارسنجی**

Here you can:
در اینجا می‌توانید:

* Edit existing rules.
* قوانین موجود را ویرایش کنید.
* Add new ones.
* قوانین جدید اضافه کنید.
* See where each rule is used across fields.
* ببینید هر قانون در کدام فیلدها استفاده شده است.

> [00:09:05](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h09m05s)
> Each rule can be tweaked, and any change will automatically propagate to all fields that use it once recompiled.
> [00:09:05](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h09m05s)
> هر قانون را می‌توان تنظیم کرد، و هر تغییری پس از کامپایل مجدد به‌طور خودکار در همهٔ فیلدهایی که از آن استفاده می‌کنند اعمال می‌شود.

---

## Key Takeaways
## نکات کلیدی

* JCB automates the entire validation rule process - from creation to integration.
* JCB کل فرایند قوانین اعتبارسنجی را خودکار می‌کند- از ایجاد تا یکپارچه‌سازی.
* You can base new rules on Joomla core rules.
* می‌توانید قوانین جدید را بر پایهٔ قوانین هستهٔ جوملا ایجاد کنید.
* All custom rules are stored in `/admin/models/rules/`.
* همهٔ قوانین سفارشی در `/admin/models/rules/` ذخیره می‌شوند.
* They are referenced automatically in XML forms and config files.
* آن‌ها به‌طور خودکار در فرم‌های XML و فایل‌های پیکربندی ارجاع داده می‌شوند.
* Recompiling the component updates all related fields automatically.
* کامپایل مجدد کامپوننت همه فیلدهای مرتبط را به‌طور خودکار به‌روزرسانی می‌کند.

---

## Example Workflow Summary
## خلاصهٔ گردش کار نمونه

1. Open any field (e.g., `name`).
1. هر فیلدی را باز کنید(e.g.، `name`).
2. Click **Create New Validation Rule**.
2. روی **ایجاد قانون اعتبارسنجی جدید** کلیک کنید.
3. Define a unique rule name and add your PHP code.
3. یک نام قانون منحصربه‌فرد تعریف کنید و کد PHP خود را اضافه کنید.
4. Save & assign the rule to the field.
4. ذخیره کنید & قانون را به فیلد اختصاص دهید.
5. Compile your component.
5. کامپوننت خود را کامپایل کنید.
6. Verify generated file and XML references.
6. فایل تولیدشده و ارجاع‌های XML را بررسی کنید.
7. Reuse and edit validation rules easily via the JCB interface.
7. قوانین اعتبارسنجی را به‌آسانی از طریق رابط JCB دوباره استفاده و ویرایش کنید.

---

## Conclusion
## نتیجه‌گیری

> [00:09:25](https://www.youtube.com/watch?v=gYcZvL3u2To&t=00h09m25s)

JCB's **Validation Rule** system streamlines validation logic across your component.
You can now create, reuse, and maintain validation rules efficiently - with full automatic integration during compilation.
سیستم قوانین اعتبارسنجی JCB's **Validation Rule** منطق اعتبارسنجی را در سراسر کامپوننت شما ساده می‌کند.
اکنون می‌توانید قوانین اعتبارسنجی را ایجاد، دوباره استفاده، و به‌طور کارآمد نگهداری کنید - با یکپارچه‌سازی کاملاً خودکار هنگام کامپایل.

This ensures clean, reliable data validation that follows Joomla's standards while remaining easy to extend and maintain.
این کار اعتبارسنجی داده‌های پاک، و قابل‌اعتمادی را تضمین می‌کند که از استانداردهای جوملا's پیروی می‌کند و در عین حال توسعه و نگهداری آن آسان است.

---
