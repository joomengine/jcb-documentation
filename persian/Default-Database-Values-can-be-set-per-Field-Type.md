# Default Database Values Can Be Set Per Field Type
# مقادیر پیش‌فرض دیتابیس را می‌توان برای هر نوع فیلد تنظیم کرد

This guide explains how to use the new Joomla Component Builder (JCB) feature that allows you to define **default database values** for specific field types. This improvement streamlines component development by automatically applying commonly used database settings whenever you create a new field of the same type.
این راهنما نحوهٔ استفاده از قابلیت جدید جوملا کامپوننت بیلدر (JCB) را توضیح می‌دهد که امکان تعریف **مقادیر پیش‌فرض دیتابیس** را برای انواع مشخصی از فیلد فراهم می‌کند. این بهبود با اعمال خودکار تنظیمات دیتابیس پرکاربرد هنگام ایجاد فیلد جدید از همان نوع توسعهٔ کامپوننت را ساده‌تر می‌کند.

---

## Overview
## مرور

When creating fields in JCB, developers often reuse similar database configurations for the same field types (for example, `VARCHAR(255)` for text fields or `INT(11)` for numbers). Previously, these values had to be set manually for every new field, which could be repetitive and time-consuming.
هنگام ایجاد فیلدها در JCB، توسعه‌دهندگان اغلب پیکربندی‌های مشابه دیتابیس را برای همان نوع فیلدها دوباره استفاده می‌کنند (برای مثال، `VARCHAR(255)` برای فیلدهای متنی یا `INT(11)` برای اعداد). پیش‌تر، این مقادیر باید برای هر فیلد جدید به‌صورت دستی تنظیم می‌شدند، که می‌توانست تکراری و زمان-بر باشد.

To solve this, JCB now allows you to define **default database values per field type**. Once set, these defaults automatically populate whenever you select that field type during field creation.
برای حل این مسئله، JCB اکنون به شما امکان می‌دهد **مقادیر پیش‌فرض دیتابیس را برای هر نوع فیلد** تعریف کنید. پس از تنظیم، این پیش‌فرض‌ها هر بار که هنگام ایجاد فیلد آن نوع فیلد را انتخاب می‌کنید به‌طور خودکار پر می‌شوند.

> **Note:** This feature is **not active by default**. You must manually set the default values for each field type you want to standardize.
> **توجه:** این قابلیت **به‌صورت پیش‌فرض فعال نیست**. باید مقادیر پیش‌فرض را برای هر نوع فیلدی که می‌خواهید استاندارد کنید به‌صورت دستی تنظیم کنید.

---

## Step-by-Step Guide
## راهنمای گام-به-گام

### 1. Creating a Field
### ۱. ایجاد یک فیلد

[00:00:16](https://www.youtube.com/watch?v=wGFqV63KzeA&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m16s)

1. In your Joomla Component Builder interface, go to **Fields** and click **New**.
1. در رابط جوملا کامپوننت بیلدر، به **فیلدها** بروید و روی **جدید** کلیک کنید.
2. Choose the desired **Field Type** - for example, `Text` or `List`.
2. **نوع فیلد** موردنظر را انتخاب کنید - برای مثال، `Text` یا `List`.
3. Configure the **properties** as usual:
3. **ویژگی‌ها** را مانند همیشه پیکربندی کنید:

   * Set the label
   * برچسب را تنظیم کنید
   * Define options (if applicable)
   * گزینه‌ها را تعریف کنید (در صورت کاربرد)
   * Remove any unused parameters
   * پارامترهای استفاده‌نشده را حذف کنید

Normally, you would now define the **Database Values** manually every time. With this new improvement, that step can now be automated.
معمولاً، اکنون باید هر بار **مقادیر دیتابیس** را به‌صورت دستی تعریف کنید. با این بهبود جدید، این مرحله اکنون می‌تواند خودکار شود.

---

### 2. Understanding the Default Database Values
### ۲. آشنایی با مقادیر پیش‌فرض دیتابیس

[00:00:43](https://www.youtube.com/watch?v=wGFqV63KzeA&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m43s)

Even though you might be using the same database structure for a given field type, JCB used to require re-entering these settings for each new field. The new feature lets you define a **one-time default** that will automatically populate for that field type.
با این‌که ممکن است برای یک نوع فیلد مشخص از همان ساختار دیتابیس استفاده کنید، JCB قبلاً لازم می‌دانست این تنظیمات را برای هر فیلد جدید دوباره- وارد کنید. قابلیت جدید به شما امکان می‌دهد یک پیش‌فرض **یک-باره** تعریف کنید که به‌طور خودکار برای آن نوع فیلد مقداردهی شود.

This helps standardize your database schema across multiple fields and components, while reducing repetitive setup work.
این کار ضمن کاهش کارهای تکراری راه‌اندازی، به استانداردسازی طرح‌وارهٔ دیتابیس در چندین فیلد و کامپوننت کمک می‌کند.

---

### 3. Enabling and Setting Default Database Values
### ۳. فعال‌سازی و تنظیم مقادیر پیش‌فرض دیتابیس

[00:01:20](https://www.youtube.com/watch?v=wGFqV63KzeA&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m20s)

To configure default values:
برای پیکربندی مقادیر پیش‌فرض:

1. Open the **Field Types** area in JCB.
1. بخش **انواع فیلد** را در JCB باز کنید.
2. Select the field type you want to modify - for example, `Number`.
2. نوع فیلدی را که می‌خواهید تغییر دهید انتخاب کنید - برای مثال، `Number`.
3. In the **Database Values** section, enter your preferred configuration.
3. در بخش **مقادیر دیتابیس**، پیکربندی دلخواه خود را وارد کنید.

**Example:**
For a "Number" field:
**مثال:**
برای یک فیلد "Number":

```text
Type: INT
Length: 11
Null: No
Default: 0
```

Click **Save** to store your configuration.
برای ذخیرهٔ پیکربندی خود روی **ذخیره** کلیک کنید.

Now, whenever you create a new field of type "Number," these database values will automatically appear.
اکنون، هر زمان که فیلد جدیدی از نوع "Number،" ایجاد کنید این مقادیر دیتابیس به‌طور خودکار ظاهر می‌شوند.

---

### 4. Testing the Defaults
### ۴. آزمایش پیش‌فرض‌ها

[00:01:49](https://www.youtube.com/watch?v=wGFqV63KzeA&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m49s)

To verify that your default settings are working:
برای اطمینان از عملکرد تنظیمات پیش‌فرض:

1. Create a **new field**.
1. یک **فیلد جدید** ایجاد کنید.
2. Select the field type you configured (e.g., `Number`).
2. نوع فیلدی را که پیکربندی کرده‌اید انتخاب کنید (e.g.، `Number`).
3. Observe that the database values are automatically filled with your defaults.
3. مشاهده کنید که مقادیر دیتابیس به‌طور خودکار با پیش‌فرض‌های شما پر شده‌اند.

You can still modify them for special cases, but the base configuration is already in place - saving time and ensuring consistency.
همچنان می‌توانید آن‌ها را برای موارد خاص تغییر دهید، اما پیکربندی پایه از قبل اعمال شده است - در زمان صرفه‌جویی می‌کند و یکپارچگی را تضمین می‌کند.

---

### 5. Applying Defaults to Other Field Types
### ۵. اعمال پیش‌فرض‌ها به انواع دیگر فیلد

[00:02:28](https://www.youtube.com/watch?v=wGFqV63KzeA&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m28s)

You can repeat the same setup for other field types. For example:
می‌توانید همین تنظیمات را برای انواع دیگر فیلد تکرار کنید. برای مثال:

| Field Type    | Typical Database Type | Example Default |
| ------------- | --------------------- | --------------- |
| **Telephone** | `VARCHAR`             | `VARCHAR(64)`   |
| **Text**      | `VARCHAR`             | `VARCHAR(255)`  |
| **Integer**   | `INT`                 | `INT(11)`       |
| **Date**      | `DATETIME`            | `NULL`          |
| نوع فیلد    | نوع معمول دیتابیس | پیش‌فرض نمونه |
| ------------- | --------------------- | --------------- |
| **تلفن** | `VARCHAR`             | `VARCHAR(64)`   |
| **متن**      | `VARCHAR`             | `VARCHAR(255)`  |
| **عدد صحیح**   | `INT`                 | `INT(11)`       |
| **تاریخ**      | `DATETIME`            | `NULL`          |

By defining these standards once, your field creation process becomes much more efficient and consistent.
با تعریف این استانداردها فقط یک‌بار، فرایند ایجاد فیلد بسیار کارآمدتر و یکپارچه‌تر می‌شود.

---

### 6. Example Workflow
### ۶. گردش‌کار نمونه

[00:02:54](https://www.youtube.com/watch?v=wGFqV63KzeA&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m54s)

Let's take the `Telephone` and `Text` examples:
بیایید ' `Telephone` و `Text` مثال‌ها:

* For **Telephone**, set the database type to `VARCHAR(64)`.
* برای **تلفن**، نوع دیتابیس را روی `VARCHAR(64)` تنظیم کنید.
* For **Text**, set the database type to `VARCHAR(255)`.
* برای **متن**، نوع دیتابیس را روی `VARCHAR(255)` تنظیم کنید.

Once saved, these configurations automatically apply each time you create new fields of these types.
پس از ذخیره، این پیکربندی‌ها هر بار که فیلدهای جدیدی از این انواع ایجاد کنید به‌طور خودکار اعمال می‌شوند.

---

## Tips and Best Practices
## نکته‌ها و بهترین روش‌ها

* **Keep it consistent:** Define sensible, standard defaults that reflect how you typically use each field type.
* **آن را سازگار نگه دارید:** مقادیر پیش‌فرض، معقولی تعریف کنید که نشان‌دهنده نحوه استفاده معمول شما از هر نوع فیلد باشد.
* **Use naming conventions:** Match database types to Joomla field expectations (e.g., `INT` for numeric values, `VARCHAR` for short text).
* **از قراردادهای نام‌گذاری استفاده کنید:** نوع‌های پایگاه داده را با انتظارات فیلدهای جوملا مطابقت دهید (e.g.، `INT` برای مقادیر عددی، `VARCHAR` برای متن کوتاه).
* **Review before saving:** Default values apply globally per field type - double-check your setup before saving.
* **پیش از ذخیره بازبینی کنید:** مقادیر پیش‌فرض برای هر نوع فیلد به‌صورت سراسری اعمال می‌شوند - double-پیش از ذخیره تنظیمات خود را دوباره بررسی کنید.
* **Override when needed:** You can still customize the database values in individual fields when exceptions arise.
* **در صورت نیاز بازنویسی کنید:** هرگاه موارد استثنا پیش آمد همچنان می‌توانید مقادیر دیتابیس را در فیلدهای جداگانه سفارشی کنید.

---

## Conclusion
## نتیجه‌گیری

[00:03:13](https://www.youtube.com/watch?v=wGFqV63KzeA&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m13s)

This feature makes it easy to maintain a **consistent and efficient workflow** when designing components in Joomla Component Builder. Setting **default database values per field type** eliminates repetitive setup work and ensures your database structures stay uniform across all components.
این قابلیت حفظ یک **گردش‌کار یکپارچه و کارآمد** را هنگام طراحی کامپوننت‌ها در جوملا کامپوننت بیلدر آسان می‌کند. تنظیم **مقادیر پیش‌فرض دیتابیس برای هر نوع فیلد** کارهای تکراری راه‌اندازی را حذف می‌کند و تضمین می‌کند ساختارهای دیتابیس شما در همهٔ کامپوننت‌ها یکدست بمانند.

By taking a few minutes to configure your most-used field types, you can significantly speed up component development in JCB.
با صرف چند دقیقه برای پیکربندی پراستفاده‌ترین نوع فیلدهای خود-، می‌توانید توسعهٔ کامپوننت را در JCB. به‌طور چشمگیری سرعت ببخشید

---
