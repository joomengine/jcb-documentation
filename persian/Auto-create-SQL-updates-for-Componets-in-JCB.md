# Auto Create SQL Updates for Components in JCB
# ایجاد خودکار به‌روزرسانی‌های SQL برای کامپوننت‌ها در JCB

This tutorial demonstrates the **Auto SQL Update Generation** feature in **Joomla Component Builder (JCB)** - a major improvement that automatically creates SQL update scripts when new tables or fields are added to a component.
این آموزش قابلیت **تولید خودکار به‌روزرسانی SQL** در **جوملا کامپوننت بیلدر (JCB)** را نشان می‌دهد - پیشرفتی مهم که هنگام افزودن جدول‌ها یا فیلدهای جدید به یک کامپوننت اسکریپت‌های به‌روزرسانی SQL را به‌طور خودکار ایجاد می‌کند.

**Video Source:** [Watch on YouTube](https://www.youtube.com/watch?v=bRPJTRat158&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
**منبع ویدیو:** [تماشا در YouTube](https://www.youtube.com/watch?v=bRPJTRat158&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)

---

## 1. Understanding How JCB Manages Tables
## ۱. آشنایی با نحوه مدیریت جدول‌ها در JCB

[00:00:00](https://www.youtube.com/watch?v=bRPJTRat158&t=00h00m00s)

Every component in Joomla is built around a **set of views**, and each view is linked to a **database table**.
When you install a component, JCB automatically creates the necessary tables for these views. This is why when you create or edit items in the component backend, data is properly stored and retrieved from the database.
هر کامپوننت در جوملا بر پایهٔ **مجموعه‌ای از ویوها**، ساخته شده است و هر ویو به یک **جدول دیتابیس**.
هنگامی که کامپوننتی را نصب می‌کنید، JCB به‌طور خودکار جدول‌های لازم برای این ویوها را ایجاد می‌کند. به همین دلیل، هنگام ایجاد یا ویرایش آیتم‌ها در بخش مدیریت کامپوننت داده‌ها به‌درستی در دیتابیس ذخیره و از آن بازیابی می‌شوند.

---

## 2. Table Creation During Installation
## ۲. ایجاد جدول هنگام نصب

[00:00:38](https://www.youtube.com/watch?v=bRPJTRat158&t=00h00m38s)

When you install a JCB-generated component, the system:
وقتی یک کامپوننت تولیدشده با JCB- نصب می‌کنید، سیستم:

* Builds database tables for each view.
* برای هر ویو جدول‌های دیتابیس می‌سازد.
* Sets up field structures for data storage.
* ساختارهای فیلد را برای ذخیره‌سازی داده‌ها تنظیم می‌کند.
* Registers the component so Joomla recognizes and interacts with it properly.
* کامپوننت را ثبت می‌کند تا جوملا آن را شناسایی کند و به‌درستی با آن تعامل داشته باشد.

If later you modify the component (for example, adding new tables or fields), you traditionally needed to include **SQL update scripts** manually. This ensures the database schema updates correctly during reinstallation or upgrades.
اگر بعداً کامپوننت را تغییر دهید (برای مثال، با افزودن جدول‌ها یا فیلدهای جدید)، طبق روش سنتی باید **اسکریپت‌های به‌روزرسانی SQL** را به‌صورت دستی اضافه می‌کردید. این کار تضمین می‌کند که طرح‌واره دیتابیس هنگام نصب مجدد یا ارتقا به‌درستی به‌روزرسانی شود.

---

## 3. The Old Method - Manual SQL Updates
## ۳. روش قدیمی - به‌روزرسانی‌های دستی SQL

[00:01:47](https://www.youtube.com/watch?v=bRPJTRat158&t=00h01m47s)

Previously, JCB required developers to:
پیش‌تر، JCB از توسعه‌دهندگان می‌خواست که:

1. Open the **Version Updates** tab.
1. زبانه **به‌روزرسانی‌های نسخه** را باز کنید.
2. Manually add new **SQL statements** (e.g., `CREATE TABLE`, `ALTER TABLE`).
2. افزودن دستی دستورهای جدید **SQL** (e.g.، `CREATE TABLE`، `ALTER TABLE`).
3. Increment the component version manually.
3. نسخهٔ کامپوننت را به‌صورت دستی افزایش دهید.

During installation, JCB checked the version difference and executed any pending SQL updates.
While effective, this process was **time-consuming and error-prone**.
در طول نصب، JCB اختلاف نسخه را بررسی می‌کرد و هرگونه به‌روزرسانی SQL معوق را اجرا می‌کرد.
با اینکه این فرایند مؤثر بود، **زمان‌بر-و مستعد خطا-بود**.

---

## 4. Introducing Auto SQL Generation
## ۴. معرفی تولید خودکار SQL

[00:02:35](https://www.youtube.com/watch?v=bRPJTRat158&t=00h02m35s)

With this new feature, **JCB automatically detects and generates SQL update scripts** when:
با این قابلیت جدید، **JCB به‌طور خودکار اسکریپت‌های به‌روزرسانی SQL را شناسایی و تولید می‌کند** وقتی:

* A new **view** (and thus a new table) is added.
* یک **ویو** جدید (و در نتیجه یک جدول جدید) اضافه شود.
* A new **field** is added to an existing table.
* یک **فیلد** جدید به جدولی موجود اضافه شود.

Let's walk through a practical example.
بیایید یک نمونه کاربردی را بررسی کنیم'.

---

## 5. Adding a New View
## ۵. افزودن یک ویوی جدید

[00:03:14](https://www.youtube.com/watch?v=bRPJTRat158&t=00h03m14s)

### Steps:
### مراحل:

1. Open your component in JCB.
1. کامپوننت خود را در JCB باز کنید.
2. Add a new **Admin View** called **"Help Documents"**.
2. یک **ویوی مدیریتی** جدید با نام **"Help Documents"** اضافه کنید.
3. Adjust the defaults (set its order, label, etc.).
3. پیش‌فرض‌ها را تنظیم کنید (ترتیب آن را تعیین کنید، برچسب، و غیره.).
4. Click **Save**.
4. روی **ذخیره** کلیک کنید.

When saved, this automatically defines a new database table for the view.
با ذخیره، جدول دیتابیس جدیدی برای ویو به‌طور خودکار تعریف می‌شود.

Next:
سپس:

* Go to **Compile → Select your Component → Compile** again.
* به **کامپایل → انتخاب کامپوننت خود → کامپایل** دوباره بروید.
* The system will detect structural changes and **increment the version number automatically** (e.g., from `1.4.1` to `1.4.2`).
* سیستم تغییرات ساختاری را تشخیص می‌دهد و**شمارهٔ نسخه را به‌طور خودکار افزایش می‌دهد** (e.g.، از `1.4.1` به `1.4.2`).

---

## 6. Behind the Scenes: Auto Version Increment
## ۶. پشت صحنه: افزایش خودکار نسخه

[00:03:51](https://www.youtube.com/watch?v=bRPJTRat158&t=00h03m51s)

During compilation, JCB:
هنگام کامپایل، JCB:

* Checks the **component's change history**.
* تاریخچه تغییرات کامپوننت را بررسی می‌کند**'**.
* Identifies structural updates (new tables or fields).
* به‌روزرسانی‌های ساختاری (جدول‌ها یا فیلدهای جدید) را شناسایی می‌کند.
* Automatically generates the SQL required for these changes.
* SQL موردنیاز برای این تغییرات را به‌طور خودکار تولید می‌کند.
* Increments the **component version** accordingly.
* نسخهٔ **کامپوننت** را متناسب با آن افزایش می‌دهد.

Once the new component is installed, the new "Help Documents" view appears and its corresponding table is fully functional.
The **Version Updates** tab confirms that:
پس از نصب کامپوننت جدید، نمای جدید "Help Documents" ظاهر می‌شود و جدول متناظر آن کاملاً کاربردی است.
 برگهٔ **Version Updates** تأیید می‌کند که:

* Version `1.4.1` added the new table.
* نسخهٔ `1.4.1` جدول جدید را اضافه کرد.
* Version `1.4.2` was automatically created and linked with the generated SQL update script.
* نسخهٔ `1.4.2` به‌صورت خودکار ایجاد و با اسکریپت به‌روزرسانی SQL تولیدشده پیوند داده شد.

This reduces manual SQL management and ensures database integrity during upgrades.
این کار مدیریت دستی SQL را کاهش می‌دهد و یکپارچگی دیتابیس را هنگام ارتقا تضمین می‌کند.

---

## 7. Adding a New Field to an Existing View
## ۷. افزودن فیلد جدید به یک ویوی موجود

[00:05:44](https://www.youtube.com/watch?v=bRPJTRat158&t=00h05m44s)

JCB can also auto-generate updates when modifying existing tables.
JCB همچنین می‌تواند هنگام تغییر جدول‌های موجود به‌طور خودکار- به‌روزرسانی‌ها را ایجاد کند.

### Example:
### مثال:

1. Open the **Preacher View**.
1. ویوی **Preacher View** را باز کنید.
2. Add a new field, e.g.,
   **Name:** `Image`
   **Type:** `media` (selectable image upload).
2. یک فیلد جدید اضافه کنید، e.g.،
   **نام:** `Image`
   **نوع:** `media` (بارگذاری تصویر قابل انتخاب).
3. Click **Save & Close**.
3. روی **Save & Close** کلیک کنید.
4. Recompile the component.
4. کامپوننت را دوباره کامپایل کنید.

Upon compiling, JCB detects the new field addition, updates the schema automatically, and increments the version number again.
پس از کامپایل، JCB فیلد افزوده‌شدهٔ جدید را تشخیص می‌دهد، شِما را به‌طور خودکار به‌روزرسانی می‌کند، و دوباره شمارهٔ نسخه را افزایش می‌دهد.

---

## 8. Component History and Update Tracking
## ۸. تاریخچهٔ کامپوننت و ردیابی به‌روزرسانی

[00:07:23](https://www.youtube.com/watch?v=bRPJTRat158&t=00h07m23s)

To ensure auto SQL updates function correctly, JCB needs **component history**.
برای اطمینان از عملکرد صحیح به‌روزرسانی‌های خودکار SQL، JCB به **تاریخچهٔ کامپوننت** نیاز دارد.

### Important Notes:
### نکات مهم:

* New components automatically record history as you save each view and field.
* کامپوننت‌های جدید هنگام ذخیره هر ویو و فیلد تاریخچه را به‌طور خودکار ثبت می‌کنند.
* Imported or demo components **might lack history**.
  → In this case, open each view and **click "Save"** to initialize history tracking.
* کامپوننت‌های واردشده یا نمایشی **ممکن است تاریخچه نداشته باشند**.
  → در این صورت، هر ویو را باز کنید و برای راه‌اندازی ردیابی تاریخچه **روی "Save" کلیک کنید**.

History allows JCB to compare current and previous versions, so it knows what SQL changes to generate.
تاریخچه به JCB امکان می‌دهد نسخهٔ فعلی و نسخه‌های قبلی را مقایسه کند، بنابراین می‌داند چه تغییرات SQLای را ایجاد کند.

---

## 9. Verifying Auto SQL Update Functionality
## ۹. تأیید عملکرد به‌روزرسانی خودکار SQL

[00:08:14](https://www.youtube.com/watch?v=bRPJTRat158&t=00h08m14s)

After recompiling and reinstalling:
پس از کامپایل مجدد و نصب مجدد:

* The version increments again (e.g., to `1.4.3`).
* نسخه دوباره افزایش می‌یابد (e.g.، به `1.4.3`).
* New SQL statements are added automatically:
* عبارت‌های جدید SQL به‌صورت خودکار اضافه می‌شوند:

  * For the **Help Documents** table.
  * برای جدول **Help Documents**.
  * For the new **Image** field in the Preacher table.
  * برای فیلد **Image** جدید در جدول Preacher.

You can confirm this under the **Version Updates** section:
می‌توانید این مورد را در بخش **Version Updates** تأیید کنید:

* Version numbers are incremented correctly.
* شماره‌های نسخه به‌درستی افزایش می‌یابند.
* Corresponding SQL scripts are present for each change.
* اسکریپت‌های SQL متناظر برای هر تغییر موجود هستند.

---

## 10. Summary & Best Practices
## ۱۰. خلاصه & بهترین شیوه‌ها

[00:09:55](https://www.youtube.com/watch?v=bRPJTRat158&t=00h09m55s)

The **Auto SQL Update** feature simplifies JCB component evolution by:
قابلیت **Auto SQL Update** تکامل کامپوننت JCB را با این موارد ساده‌تر می‌کند:

* Automatically tracking schema changes.
* ردیابی خودکار تغییرات ساختار.
* Generating precise SQL update scripts.
* تولید اسکریپت‌های دقیق به‌روزرسانی SQL.
* Managing version increments seamlessly.
* مدیریت بی‌دردسر افزایش نسخه.

### Recommended Workflow:
### گردش‌کار پیشنهادی:

1. Always **save each view and field** before compiling.
1. همیشه پیش از کامپایل **هر ویو و فیلد را ذخیره کنید**.
2. **Recompile** after any structural change.
2. پس از هر تغییر ساختاری **دوباره کامپایل کنید**.
3. **Check the "Version Updates"** tab to verify SQL changes.
3. برای بررسی تغییرات SQL زبانهٔ **Check the "Version Updates"** را بررسی کنید.
4. **Test installation** to ensure the new fields and tables are working.
4. **نصب را آزمایش کنید** تا مطمئن شوید فیلدها و جدول‌های جدید کار می‌کنند.

---

## 11. Conclusion
## ۱۱. نتیجه‌گیری

This automation makes JCB even more powerful - capable of **writing your SQL updates for you**.
It saves time, prevents errors, and ensures your components remain consistent and upgradeable.
این خودکارسازی JCB را حتی قدرتمندتر می‌کند- و قادر می‌سازد **به‌روزرسانی‌های SQL را برایتان بنویسد**.
در زمان صرفه‌جویی می‌کند، از خطاها جلوگیری می‌کند، و تضمین می‌کند که کامپوننت‌هایتان سازگار و قابل ارتقا باقی بمانند.

> "Auto SQL generation makes JCB one of the most advanced Joomla development tools - handling database evolution dynamically and intelligently."
> "تولید خودکار SQL JCB را به یکی از پیشرفته‌ترین ابزارهای توسعه جوملا تبدیل می‌کند - و تکامل دیتابیس را به‌صورت پویا و هوشمندانه مدیریت می‌کند."

---
