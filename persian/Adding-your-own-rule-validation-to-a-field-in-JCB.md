# Adding Your Own Rule Validation to a Field in Joomla Component Builder (JCB)
# افزودن اعتبارسنجی قانون دلخواه به یک فیلد در جوملا کامپوننت بیلدر (JCB)

## Overview
## مرور

Validation rules ensure that field values meet certain conditions **before being saved** to the database. JCB supports Joomla's built-in validation system and allows developers to add **custom rules** using JFormRule classes.
قواعد اعتبارسنجی تضمین می‌کنند که مقادیر فیلدها شرایط مشخصی را برآورده کنند **پیش از ذخیره‌شدن** در دیتابیس. JCB از سیستم اعتبارسنجی داخلی جوملا's- پشتیبانی می‌کند و به توسعه‌دهندگان امکان می‌دهد **قواعد سفارشی** را با استفاده از کلاس‌های JFormRule اضافه کنند.

In this guide, we will:
در این راهنما، ما:

* Add a custom validation property to a field type.
* یک ویژگی اعتبارسنجی سفارشی به یک نوع فیلد اضافه می‌کنیم.
* Create a custom validation rule file (`strlenTen`).
* یک فایل قانون اعتبارسنجی سفارشی ایجاد می‌کنیم (`strlenTen`).
* Integrate the rule into the Hello World component.
* این قاعده را در کامپوننت Hello World ادغام کنید.
* Test the rule and display custom validation messages.
* قاعده را آزمایش کنید و پیام‌های اعتبارسنجی سفارشی را نمایش دهید.

---

## 1. Open the Admin View and Locate the Target Field
## ۱. ویوی مدیریتی را باز کنید و فیلد هدف را پیدا کنید

[00:00:32](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m32s)

1. Open **Joomla Component Builder (JCB)** and select your **Hello World** component.
1. **جوملا کامپوننت بیلدر (JCB)** را باز کنید و کامپوننت **Hello World** خود را انتخاب کنید.
2. Go to the **Admin Views** tab and open the **Greetings** view.
2. به زبانه **ویوهای ادمین** بروید و ویوی **Greetings** را باز کنید.
3. Locate the **Greetings** field (usually of type `Textarea`).
3. فیلد **Greetings** را پیدا کنید (معمولاً از نوع `Textarea` است).
4. Check the field attributes - if the `validation` option is missing, it can be added manually in the Fieldtype configuration.
4. ویژگی‌های فیلد را بررسی کنید - اگر گزینه `validation` وجود ندارد، می‌توان آن را به‌صورت دستی در پیکربندی نوع فیلد اضافه کرد.

> *Tip: If your JCB version doesn't have the "validation" property available, you can edit the field type directly to add it.*
> *نکته: اگر نسخه JCB شما ویژگی '"اعتبارسنجی" ،را در دسترس ندارد می‌توانید نوع فیلد را مستقیماً ویرایش کنید تا آن را اضافه کنید.*

---

## 2. Add the Validation Attribute to a Field Type
## ۲. ویژگی اعتبارسنجی را به یک نوع فیلد اضافه کنید

[00:01:55](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m55s)

1. In JCB, go to **Fieldtypes** in the Admin View.
1. در JCB، در ویوی مدیریتی به **Fieldtypes** بروید.
2. Select a **Fieldtype** to modify (e.g., `Textarea`).
2. برای ویرایش یک نوع فیلد انتخاب کنید **Fieldtype** (e.g.، `Textarea`).
3. Add a new attribute:
3. یک ویژگی جدید اضافه کنید:

   * **Name:** `validate`
   * **نام:** `validate`
   * **Adjustable:** Yes
   * **Adjustable:** بله
   * **Required:** No
   * **Required:** خیر
   * **Translatable:** No
   * **Translatable:** خیر
   * **Description:** *(A rule to validate this field before saving.)*
   * **Description:** *(قاعده‌ای برای اعتبارسنجی این فیلد پیش از ذخیره.)*
4. Save and close.
4. ذخیره کنید و ببندید.

Now, when editing a field using this fieldtype, you'll see a **Validate** option available.
اکنون، هنگام ویرایش یک فیلد با استفاده از این نوع فیلد، شما'گزینهٔ **Validate** را در دسترس خواهید دید.

---

## 3. Set a Custom Validation Rule
## ۳. یک قاعده اعتبارسنجی سفارشی تنظیم کنید

[00:03:03](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m03s)

1. Go back to your **Admin View → Greetings**.
1. به **ویوی ادمین → Greetings** خود برگردید.

2. Edit the `Greeting` field.
2. فیلد `Greeting` را ویرایش کنید.

3. In the **Validate** property, enter your custom rule name - for example:
3. در ویژگی **Validate**، نام قاعده سفارشی خود را وارد کنید - برای مثال:

   ```xml
   validate="strlenTen"
   ```

4. Save and close.
4. ذخیره کنید و ببندید.

> JCB supports Joomla's built-in validation rules (like `email`, `url`, etc.), but custom rules can be defined as **form rules** by adding your own PHP class.
> JCB از قواعد اعتبارسنجی درون‌ساخت جوملا's built-in validation rules (like `email`، `url`، etc.)، اما می‌توان قواعد سفارشی را به‌صورت **قواعد فرم** با افزودن کلاس PHP خود تعریف کرد.

---

## 4. Create a Custom Validation Rule File
## ۴. یک فایل قاعده اعتبارسنجی سفارشی ایجاد کنید

[00:04:14](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m14s)

1. In your local JCB installation, open the **Custom** folder:
1. در نصب محلی JCB خود، پوشه **Custom** را باز کنید:

   ```
   administrator/components/com_componentbuilder/custom/
   ```

2. Create a new PHP file named `strlenTen.php`.
2. یک فایل PHP جدید با نام `strlenTen.php` ایجاد کنید.

3. Add the following rule code (from the tutorial):
3. کد قاعده زیر را اضافه کنید (از آموزش):

   ```php
   <?php
   defined('_JEXEC') or die('Restricted access');

   class JFormRuleStrlenTen extends JFormRule
   {
       public function test(&$element, $value, $group = null, &$input = null, &$form = null)
       {
           return strlen($value) > 10;
       }
   }
   ```

4. Save the file.
   This file defines a simple rule that checks if the input string has **more than 10 characters**.
4. فایل را ذخیره کنید.
   این فایل قاعده ساده‌ای را تعریف می‌کند که بررسی می‌کند آیا رشته ورودی **بیش از 10 نویسه** دارد یا خیر.

---

## 5. Register the Rule in JCB's Custom Files
## ۵. ثبت قانون در فایل‌های سفارشی'

[00:06:03](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m03s)

1. In JCB, open your **Hello World** component again.
1. در JCB، دوباره کامپوننت **Hello World** خود را باز کنید.
2. Go to **Settings → Add Custom Files & Folders**.
2. به **Settings → Add Custom Files & Folders** بروید.
3. Click **Create component files and folders for this Joomla Component**.
3. روی **Create component files and folders for this Joomla Component** کلیک کنید.
4. Locate your custom file (`strlenTen.php`) in the list.
4. فایل سفارشی خود (`strlenTen.php`) را در فهرست پیدا کنید.
5. Set its **Target Path** to:
5. **Target Path** آن را روی این مقدار تنظیم کنید:

   ```
   admin/models/rules/
   ```
6. Enable **Update this file** = **Yes**.
6. **Update this file** را روی = **Yes** تنظیم کنید.
7. Save and close.
7. ذخیره کنید و ببندید.

> JCB automatically handles file placement during compilation, using the `admin/models/rules` path for rule files.
> JCB هنگام کامپایل، جای‌گذاری فایل را به‌طور خودکار مدیریت می‌کند و برای فایل‌های قاعده از مسیر `admin/models/rules` استفاده می‌کند.

---

## 6. Add License and Component Tags
## ۶. مجوز و برچسب‌های کامپوننت را اضافه کنید

[00:07:34](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m34s)

Add these placeholders to your rule file for automatic branding during compilation:
این پلیس هولدرها را برای برندسازی خودکار هنگام کامپایل به فایل قانون خود اضافه کنید:

```php
###BOM###
/**
 * @license ###LICENSE###
 * @package ###component###
 */
```

* `###BOM###` - ensures the correct file header format.
* `###BOM###` - قالب سربرگ فایل صحیح را تضمین می‌کند.
* `###component###` - replaced with the actual component name.
* `###component###` - با نام واقعی کامپوننت جایگزین می‌شود.
* `###LICENSE###` - replaced with your component's license text.
* `###LICENSE###` - جایگزین‌شده با متن مجوز کامپوننت'ها.

---

## 7. Compile and Test the Rule
## ۷. قاعده را کامپایل و آزمایش کنید

[00:08:54](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m54s)

1. Go to the **Compiler** in JCB and compile your component.
1. به **Compiler** در JCB بروید و کامپوننت خود را کامپایل کنید.
2. Install the generated package in Joomla.
2. بسته تولیدشده را در جوملا نصب کنید.
3. Navigate to:
3. به این مسیر بروید:

   ```
   administrator/components/com_hello_world/models/rules/
   ```

   You should now see your file `strlenten.php` (automatically lowercased).
   اکنون باید فایل `strlenten.php` خود را ببینید (که به‌طور خودکار به حروف کوچک تبدیل شده است).
4. Open the file - note that your license header and component tags have been applied.
4. فایل را باز کنید - توجه کنید که سربرگ مجوز و برچسب‌های کامپوننت شما اعمال شده‌اند.

### Test in the Admin View:
### در ویوی مدیریتی آزمایش کنید:

* Go to **Components → Hello World → Greetings → New**.
* به **Components → Hello World → Greetings → New** بروید.
* Enter a short string (less than 10 characters).
* یک رشته کوتاه وارد کنید (کمتر از 10 نویسه).
* Click **Save** - you'll see:
  `Warning: Invalid Field: Greetings`
* روی **Save** - خواهید دید':
  `Warning: Invalid Field: Greetings`

If this doesn't trigger:
اگر این کار'فعال نشد:

* Ensure the validation name and filename are **all lowercase** (`strlenten`).
* مطمئن شوید که نام اعتبارسنجی و نام فایل **تماماً با حروف کوچک** هستند (`strlenten`).

---

## 8. Add a Custom Validation Message
## ۸. یک پیام اعتبارسنجی سفارشی اضافه کنید

[00:12:33](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m33s)

You can show a custom error message instead of Joomla's default.
می‌توانید به‌جای پیام خطای پیش‌فرض جوملا's. یک پیام خطای سفارشی نمایش دهید

### Option A - Add Message Inside PHP Rule:
### گزینه A - افزودن پیام درون قاعده PHP:

Edit `strlenten.php`:
`strlenten.php` را ویرایش کنید:

```php
$element->addAttribute('message', 'Field must have more than 10 characters!');
return false;
```

### Option B - Add Message in XML Field Definition:
### گزینه B - افزودن پیام در تعریف فیلد XML:

[00:13:45](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h13m45s)

1. In JCB, go to **Fieldtypes** → `Textarea`.
1. در JCB، به **Fieldtypes** → `Textarea` بروید.
2. Add a new attribute:
2. یک ویژگی جدید اضافه کنید:

   * **Name:** `message`
   * **نام:** `message`
   * **Changeable:** Yes
   * **Changeable:** بله
   * **Translatable:** Yes
   * **Translatable:** بله
   * **Optional:** Yes
   * **Optional:** بله
   * **Description:** *(Displayed when validation fails.)*
   * **Description:** *(هنگام ناموفق بودن اعتبارسنجی نمایش داده می‌شود.)*
3. Save and close.
3. ذخیره کنید و ببندید.
4. In your **Greetings** field XML, add:
4. در XML فیلد **Greetings** خود، این مورد را اضافه کنید:

   ```xml
   message="COM_HELLO_WORLD_GREETING_GREETING_MESSAGE"
   ```
5. Compile and reinstall your component.
5. کامپوننت خود را کامپایل و دوباره نصب کنید.

> The XML method is preferable when you only need one translated error message.
> روش XML زمانی ترجیح دارد که فقط به یک پیام خطای ترجمه‌شده نیاز دارید.

---

## 9. Verify the Final Behavior
## ۹. رفتار نهایی را بررسی کنید

[00:15:00](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h15m00s)

1. Open **Greetings → New** in Joomla Admin.
1. **Greetings → New** را در ادمین جوملا باز کنید.
2. Enter a short string and save - you should see your custom message:
2. یک رشته کوتاه وارد و ذخیره کنید - باید پیام سفارشی خود را ببینید:

   ```
   Warning: Field must have more than 10 characters!
   ```
3. Enter a valid string (>10 chars) and save - the record saves successfully.
3. یک رشته معتبر وارد کنید (>10 نویسه) و ذخیره کنید - رکورد با موفقیت ذخیره می‌شود.

---

## 10. Summary
## ۱۰. خلاصه

[00:16:56](https://www.youtube.com/watch?v=Z6-ggKtX35o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h16m56s)

You have successfully:
شما با موفقیت:

* Added a new `validate` property to a field type.
* ویژگی جدیدی به نام `validate` به یک نوع فیلد اضافه کردید.
* Created a **custom Joomla rule class** (`JFormRuleStrlenTen`).
* یک **کلاس قانون سفارشی جوملا** (`JFormRuleStrlenTen`) ایجاد کردید.
* Registered it in JCB as a custom file.
* آن را به‌عنوان یک فایل سفارشی در JCB ثبت کردید.
* Compiled and tested it inside your component.
* آن را داخل کامپوننت خود کامپایل و آزمایش کردید.
* Added a **custom translatable error message**.
* یک **پیام خطای قابل ترجمه سفارشی** اضافه کردید.

---

### Best Practices
### بهترین شیوه‌ها

* Always name rule files in **lowercase**.
* همیشه نام فایل‌های قانون را با **حروف کوچک** بنویسید.
* Place all custom rule files in:
* همه فایل‌های قانون سفارشی را در این مسیر قرار دهید:

  ```
  administrator/components/com_componentbuilder/custom/
  ```
* Keep your JCB **custom file mapping updated** when file names change.
* هنگام تغییر نام فایل‌ها **نگاشت فایل سفارشی** JCB را به‌روز نگه دارید.
* Use XML-based messages for multilingual components.
* از پیام‌های مبتنی بر XML- برای کامپوننت‌های چندزبانه استفاده کنید.

---
