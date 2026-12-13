# Adding None Database Fields to an Admin View
# افزودن فیلدهای بدون دیتابیس به یک ویوی ادمین

### Overview
### مرور

Joomla Component Builder (JCB) introduces a **"None DB"** field option that enables you to add fields to your **Admin View** without saving them to the database. This enhancement allows for flexible, script-driven interfaces where some fields exist only for logic, interaction, or computation, without altering database structure.
جوملا کامپوننت بیلدر (JCB) گزینه فیلد **"None DB"** را معرفی می‌کند که امکان افزودن فیلدها به **ویوی مدیریتی** را بدون ذخیره‌سازی آن‌ها در دیتابیس فراهم می‌کند. این بهبود امکان ایجاد رابط‌های انعطاف‌پذیر و مبتنی بر ،اسکریپت- را فراهم می‌کند که در آن برخی فیلدها فقط برای منطق، تعامل، یا محاسبه، وجود دارند بدون آنکه ساختار دیتابیس تغییر کند.

---

## 1. When to Use None Database Fields
## ۱. زمان استفاده از فیلدهای بدون دیتابیس

**[00:00:00](https://www.youtube.com/watch?v=6OTRDIgxgq0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)**

This new JCB function allows developers to **add a field to a view without creating a corresponding database column**. This is particularly useful when:
این تابع جدید JCB به توسعه‌دهندگان امکان می‌دهد **فیلدی را بدون ایجاد ستون متناظر در دیتابیس به یک ویو اضافه کنند**. این قابلیت به‌ویژه در موارد زیر مفید است:

* The field **retrieves or manipulates data** from another table.
* فیلد **داده‌ها را از جدول دیگری بازیابی یا دست‌کاری می‌کند**.
* You want to **change page behavior dynamically** based on user selection or conditions.
* می‌خواهید **رفتار صفحه را به‌صورت پویا** و بر اساس انتخاب کاربر یا شرایط تغییر دهید.
* You need a field only to **combine or process multiple values** before saving to a single database field.
* به فیلدی نیاز دارید که فقط برای **ترکیب یا پردازش چندین مقدار** پیش از ذخیره آن‌ها در یک فیلد دیتابیس استفاده شود.
* The field is used for **temporary or computed data**, not for persistent storage.
* فیلد برای **داده‌های موقت یا محاسبه‌شده** به کار می‌رود، نه برای ذخیره‌سازی پایدار.

For example, you might want to use two fields on the admin page to capture different inputs, combine them in your `save` function, and only store one merged value in the database.
برای مثال، ممکن است بخواهید از دو فیلد در صفحه ادمین برای دریافت ورودی‌های متفاوت استفاده کنید، آن‌ها را در تابع `save` خود ترکیب کنید، و فقط یک مقدار ادغام‌شده را در دیتابیس ذخیره کنید.

---

## 2. How It Works in Practice
## ۲. نحوه کار در عمل

**[00:00:41](https://www.youtube.com/watch?v=6OTRDIgxgq0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m41s)**

When using a **None DB field**, you can handle its data through:
هنگام استفاده از یک فیلد **None DB**، می‌توانید داده‌های آن را از طریق موارد زیر مدیریت کنید:

* **Custom PHP code** inside the Admin View's save method.
* **کد PHP سفارشی** در متد ذخیره‌سازی ویوی ادمین'های.
* **JavaScript logic** that manipulates the form before submission.
* **منطق جاوااسکریپت** که فرم را پیش از ارسال دست‌کاری می‌کند.

Example workflow:
روند کار نمونه:

1. Create a `None DB` field to accept temporary input.
1. یک فیلد `None DB` ایجاد کنید تا ورودی موقت را دریافت کند.
2. Use JavaScript to gather its value during form submission.
2. از جاوااسکریپت برای گردآوری مقدار آن هنگام ارسال فرم استفاده کنید.
3. In your PHP save logic, merge that input with another field's value.
3. در منطق ذخیره PHP، آن ورودی را با مقدار فیلد دیگری ادغام کنید'.
4. Store the merged data into a real database field.
4. داده‌های ادغام‌شده را در یک فیلد واقعی دیتابیس ذخیره کنید.

This allows **full flexibility** in how form data is processed and saved.
این کار **انعطاف‌پذیری کامل** را در نحوه پردازش و ذخیره داده‌های فرم فراهم می‌کند.

---

## 3. Implementation Example: Hidden Behavior and External Tables
## ۳. نمونه پیاده‌سازی: رفتار پنهان و جدول‌های خارجی

**[00:01:16](https://www.youtube.com/watch?v=6OTRDIgxgq0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m16s)**

Another common use case is when a field's values are used to **populate or update another table**. In this setup:
یکی دیگر از موارد کاربرد رایج زمانی است که مقادیر یک فیلد برای '**پر کردن یا به‌روزرسانی جدول دیگری**. استفاده می‌شوند در این پیکربندی:

* The **None DB** field collects user input.
* فیلد **None DB** ورودی کاربر را دریافت می‌کند.
* On save, your script writes that data into another table.
* هنگام ذخیره، اسکریپت شما آن داده‌ها را در جدول دیگری می‌نویسد.
* After saving, the form can **hide these fields** based on logic or value conditions.
* پس از ذخیره، فرم می‌تواند بر اساس منطق یا شرایط مقدار **این فیلدها را پنهان کند**.

This method is ideal for **multi-table interactions** or **conditional display logic** in complex admin interfaces.
این روش برای **تعاملات چند-جدولی** یا **منطق نمایش شرطی** در رابط‌های ادمین پیچیده. ایده‌آل است

---

## 4. Integration with Subforms
## ۴. یکپارچه‌سازی با زیر‌فرم‌ها

**[00:01:34](https://www.youtube.com/watch?v=6OTRDIgxgq0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m34s)**

The None DB feature is also helpful for working with **subforms** or **reusable form field types**.
قابلیت None DB برای کار با **زیر‌فرم‌ها** یا **نوع‌های فیلد فرم قابل استفاده مجدد** نیز مفید است.

For example:
برای مثال:

* You might have a subform whose data is only used for processing during save.
* ممکن است زیر‌فرمی داشته باشید که داده‌های آن فقط برای پردازش هنگام ذخیره استفاده شوند.
* Using **None DB fields** ensures these temporary fields are not written into your main table.
* استفاده از **فیلدهای None DB** تضمین می‌کند که این فیلدهای موقت در جدول اصلی شما نوشته نشوند.

Before this feature, JCB automatically assumed that **every field in an Admin View** should be stored in the database. Now, developers can build **dynamic, non-persistent form structures**.
پیش از این قابلیت، JCB به‌طور خودکار فرض می‌کرد که **هر فیلد در یک ویوی ادمین** باید در دیتابیس ذخیره شود. اکنون، توسعه‌دهندگان می‌توانند ساختارهای فرم **پویا، غیر-ماندگار بسازند**.

---

## 5. Setting Up the None DB Field Option
## ۵. راه‌اندازی گزینه فیلد None DB

**[00:02:24](https://www.youtube.com/watch?v=6OTRDIgxgq0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m24s)**

In your JCB Admin View Field configuration, locate the new **"None DB"** option next to the usual *"Show in list"* and *"Default"* settings.
در پیکربندی فیلد ویوی ادمین JCB، گزینه جدید **"None DB"** را در کنار تنظیمات معمول *"Show in list"* و *"Default"* پیدا کنید.

| Setting           | Description                                                                  |
| ----------------- | ---------------------------------------------------------------------------- |
| **Show in list**  | Determines if the field appears in the admin list view.                      |
| **Default (1/0)** | Controls the default database value (previously the only toggle).            |
| **None DB**       | Marks the field as non-database; its value will not be stored automatically. |
| تنظیم           | توضیحات                                                                  |
| ----------------- | ---------------------------------------------------------------------------- |
| **نمایش در لیست**  | تعیین می‌کند که فیلد در ویوی لیست ادمین نمایش داده شود یا خیر.                      |
| **پیش‌فرض (1/0)** | مقدار پیش‌فرض دیتابیس را کنترل می‌کند (پیش‌تر تنها کلید تغییر وضعیت).            |
| **بدون DB**       | فیلد را به‌عنوان غیر-دیتابیس; مشخص می‌کند مقدار آن به‌طور خودکار ذخیره نخواهد شد. |

This **third option** allows you to define fields that are used solely in logic or display contexts.
این **گزینه سوم** به شما امکان می‌دهد فیلدهایی را تعریف کنید که صرفاً در منطق یا زمینه‌های نمایشی استفاده می‌شوند.

---

## 6. Example: Conditional Validation with a None DB Field
## ۶. مثال: اعتبارسنجی شرطی با یک فیلد None DB

**[00:02:49](https://www.youtube.com/watch?v=6OTRDIgxgq0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m49s)**

You can use **None DB** fields for internal validation logic.
For instance, the tutorial uses a field named **"Not Required"**, which is manipulated through JavaScript to adapt form validation dynamically.
می‌توانید از فیلدهای **بدون DB** برای منطق اعتبارسنجی داخلی استفاده کنید.
برای نمونه، آموزش از فیلدی با نام **"الزامی نیست"**، استفاده می‌کند که از طریق جاوااسکریپت دست‌کاری می‌شود تا اعتبارسنجی فرم به‌صورت پویا تنظیم شود.

* The field stores temporary values used to decide if other fields are required or hidden.
* این فیلد مقادیر موقتی را ذخیره می‌کند که برای تصمیم‌گیری درباره اجباری یا پنهان بودن فیلدهای دیگر به کار می‌روند.
* These values never need to be stored permanently, making `None DB` ideal.
* این مقادیر هرگز نیازی به ذخیره دائمی ندارند، بنابراین `None DB` ایده‌آل است.

**[00:03:18](https://www.youtube.com/watch?v=6OTRDIgxgq0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m18s)**
When you enable **None DB**, JCB will display two notices:
**[00:03:18](https://www.youtube.com/watch?v=6OTRDIgxgq0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m18s)**
وقتی **None DB** را فعال می‌کنید، JCB دو اعلان نمایش می‌دهد:

1. "This field will be removed from being saved in the database."
1. "این فیلد از ذخیره‌شدن در دیتابیس حذف خواهد شد."
2. "Only use the None DB option if you plan to target this field with JavaScript or PHP to move its value into another field that gets saved."
2. "فقط در صورتی از گزینه None DB استفاده کنید که قصد دارید با جاوااسکریپت یا PHP مقدار این فیلد را به فیلد دیگری منتقل کنید که ذخیره می‌شود."

These warnings help prevent misuse.
این هشدارها به جلوگیری از استفاده نادرست کمک می‌کنند.

---

## 7. What Happens Behind the Scenes
## ۷. آنچه در پشت صحنه رخ می‌دهد

**[00:04:21](https://www.youtube.com/watch?v=6OTRDIgxgq0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m21s)**

When a field is marked as **None DB**, JCB:
وقتی فیلدی به‌عنوان **None DB** علامت‌گذاری می‌شود، JCB:

* **Excludes** it from database migrations and SQL schema creation.
* آن را از مهاجرت‌های دیتابیس و ایجاد شِمای SQL **حذف می‌کند**.
* **Removes** any form-related save logic that writes to the database.
* **حذف می‌کند** هرگونه منطق ذخیره مرتبط با فرم- که در دیتابیس می‌نویسد.
* **Clears** incompatible configuration options (like filters, indexes, and DB default values).
* **پاک می‌کند** گزینه‌های پیکربندی ناسازگار (مانند فیلترها، ایندکس‌ها، و مقادیر پیش‌فرض DB).

After saving, the field's value **exists only in memory** (via form POST data or scripts) and disappears unless you explicitly handle it.
پس از ذخیره، مقدار فیلد' **فقط در حافظه وجود دارد** (از طریق داده‌های POST فرم یا اسکریپت‌ها) و ناپدید می‌شود مگر اینکه صریحاً آن را مدیریت کنید.

---

## 8. Tip: Using Automated Field Counters
## ۸. نکته: استفاده از شمارنده‌های خودکار فیلد

**[00:05:08](https://www.youtube.com/watch?v=6OTRDIgxgq0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m08s)**

JCB automatically assigns a **field counter** when managing multiple fields within your script logic. Each time you add or modify a field, it updates and increments the counter for consistency in form scripts and field indexing.
JCB هنگام مدیریت چند فیلد در منطق اسکریپت شما به‌طور خودکار یک **شمارنده فیلد** اختصاص می‌دهد. هر بار که فیلدی اضافه یا ویرایش می‌کنید، این شمارنده را به‌روزرسانی و افزایش می‌دهد تا سازگاری در اسکریپت‌های فرم و نمایه‌سازی فیلد حفظ شود.

---

## 9. Summary
## ۹. خلاصه

The **None DB** field type provides developers with **greater control** over form logic and data handling within JCB.
It is best used for:
نوع فیلد **None DB** به توسعه‌دهندگان **کنترل بیشتری** بر منطق فرم و مدیریت داده‌ها در JCB می‌دهد.
بهترین کاربرد آن برای موارد زیر است:

* Conditional logic fields.
* فیلدهای منطق شرطی.
* Calculated or display-only values.
* مقادیر محاسبه‌شده یا نمایشی-فقط.
* Data transfer between tables.
* انتقال داده بین جدول‌ها.
* Advanced UI interactions or subforms.
* تعامل‌های پیشرفته رابط کاربری یا زیر‌فرم‌ها.

If your use case doesn't involve these scenarios, you can safely continue using standard database fields.
اگر مورد استفادهٔ شما این سناریوها را شامل نمی‌شود' می‌توانید با خیال راحت به استفاده از فیلدهای استاندارد دیتابیس ادامه دهید،.

---

### Key Takeaways
### نکات کلیدی

* Use `None DB` when a field's data shouldn't persist in the database.
* وقتی داده‌های یک فیلد نباید در دیتابیس ذخیره شوند از `None DB` استفاده کنید''.
* Always handle its value manually using **JavaScript** or **custom PHP**.
* همیشه مقدار آن را با استفاده از **جاوااسکریپت** یا **PHP سفارشی** به‌صورت دستی مدیریت کنید.
* Remember: these fields are **excluded** from database schema generation and must be **explicitly processed** during save.
* به‌خاطر داشته باشید: این فیلدها از تولید شِمای دیتابیس **مستثنا هستند** و باید هنگام ذخیره **صریحاً پردازش شوند**.

---
