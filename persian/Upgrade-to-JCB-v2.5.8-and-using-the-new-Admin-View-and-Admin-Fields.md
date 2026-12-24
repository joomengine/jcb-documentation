# **Upgrading to JCB v2.5.8 and Using the New Admin View and Admin Fields**
# **ارتقا به JCB v2.5.8 و استفاده از ویوی ادمین و فیلدهای ادمین جدید**

**Video Tutorial Reference:** [Watch on YouTube](https://www.youtube.com/watch?v=YaycQcsMpOs&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
**مرجع آموزش ویدیویی:** [تماشا در YouTube](https://www.youtube.com/watch?v=YaycQcsMpOs&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)

---

## **Overview**
## **مرور**

With the release of **JCB v2.5.8**, Joomla Component Builder (JCB) introduced a major update replacing the old **Repeatable Field system** with the new **Subform Field layout** throughout the Admin View and Admin Fields.
This upgrade improves performance, simplifies data management, and aligns with Joomla 4 standards.
با انتشار **JCB v2.5.8**، جوملا کامپوننت بیلدر (JCB) به‌روزرسانی عمده‌ای را معرفی کرد که سیستم قدیمی **فیلد تکرارشونده** را با لایهٔ جدید **فیلد زیر‌فرم** در سراسر ویوی مدیریتی و فیلدهای ادمین جایگزین کرد.
این ارتقا کارایی را بهبود می‌بخشد، مدیریت داده‌ها را ساده می‌کند، و با استانداردهای جوملا 4 همسو است.

This document explains the transition process, what changes to expect, and how to use the new Subform-based Admin View effectively.
این سند فرایند انتقال را توضیح می‌دهد، تغییراتی را که باید انتظار داشته باشید، و نحوه استفاده مؤثر از ویوی مدیریتی مبتنی بر Subform جدید را-.

---

## **1. Removal of Repeatable Fields**
## **1. حذف فیلدهای تکرارشونده**

[00:00:00](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h00m00s)

In previous JCB versions, Repeatable Fields were used to manage multiple sets of related data across Admin Views, Custom Buttons, and Conditions. Joomla has deprecated these fields due to structural limitations and performance concerns.
در نسخه‌های پیشین JCB، فیلدهای تکرارشونده برای مدیریت چندین مجموعه از داده‌های مرتبط در ویوهای ادمین، دکمه‌های سفارشی، و شرط‌ها. استفاده می‌شدند. جوملا این فیلدها را به‌دلیل محدودیت‌های ساختاری و نگرانی‌های مربوط به کارایی منسوخ کرده است

In JCB 2.5.8:
در JCB 2.5.8:

* All Repeatable Field structures are replaced by **Subform Fields**.
* همه ساختارهای فیلد تکرارشونده با **فیلدهای زیر‌فرم** جایگزین می‌شوند.
* The change improves data storage, reliability, and future compatibility.
* این تغییر، ذخیره‌سازی داده‌ها، قابلیت اطمینان و سازگاری آینده را بهبود می‌بخشد.

**Tip:** The pop-up modal Repeatable Fields are gone. Subforms now provide inline editing and a more stable data structure.
**نکته:** فیلدهای تکرارشوندهٔ پنجرهٔ مودال بازشو دیگر وجود ندارند- ساب‌فرم‌ها اکنون ویرایش درون‌خطی و ساختار دادهٔ پایدارتری فراهم می‌کنند..

---

## **2. Migration of the Admin View to Subform Layout**
## **2. انتقال ویوی ادمین به لایه زیر‌فرم**

[00:01:59](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h01m59s)

The entire Admin View area has been converted to use the Subform layout.
This includes:
کل بخش ویوی ادمین برای استفاده از لایه زیر‌فرم تبدیل شده است.
این موارد را شامل می‌شود:

* Permissions
* مجوزها
* Fields
* فیلدها
* Conditions
* شرط‌ها
* Linked Views
* ویوهای پیوندشده
* Custom Buttons
* دکمه‌های سفارشی
* MySQL (Add Tables) connections
* اتصال‌های MySQL (افزودن جدول)

Each of these previously used repeatable structures. They are now fully integrated into the Subform format, eliminating the need for modal pop-ups.
هر یک از این ساختارهای تکرارپذیر که پیش‌تر استفاده می‌شدند. اکنون به‌طور کامل در قالب Subform ادغام شده‌اند، و نیاز به پنجره‌های بازشوی مودال را از بین می‌برند-.

---

## **3. Field Organization and New Tabs**
## **3. سازمان‌دهی فیلدها و زبانه‌های جدید**

[00:03:13](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h03m13s)

The field organization in the Admin View has been improved:
سازمان‌دهی فیلدها در ویوی ادمین بهبود یافته است:

* The **Fields** and **Conditions** buttons are now under a unified **Fields Tab**.
* دکمه‌های **فیلدها** و **شرط‌ها** اکنون زیر یک **زبانه فیلدها** قرار دارند.
* A new **Settings Tab**, renamed **Details**, holds other previous repeatable elements.
* یک **زبانه تنظیمات** جدید، با نام **جزئیات**، سایر عناصر تکرارشونده قبلی را در خود جای می‌دهد.

These adjustments make the interface cleaner and better organized. The upgrade handles all of this automatically, with no manual input required.
این تنظیمات رابط کاربری را تمیزتر و سازمان‌یافته‌تر می‌کنند. ارتقا همه این کارها را به‌طور خودکار انجام می‌دهد، و نیازی به ورودی دستی نیست.

---

## **4. Automatic Conversion Scripts**
## **4. اسکریپت‌های تبدیل خودکار**

[00:04:19](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h04m19s)

JCB 2.5.8 includes automated scripts that convert all old Repeatable Field data into the new Subform structure.
These scripts are available on GitHub under the **staging branch**.
JCB 2.5.8 اسکریپت‌های خودکاری دارد که همه داده‌های فیلد تکرارشونده قدیمی را به ساختار زیر‌فرم جدید تبدیل می‌کنند.
این اسکریپت‌ها در GitHub و در شاخه **staging** در دسترس هستند.

The conversion process is handled by the **`convertRepeatable`** function, which:
فرایند تبدیل توسط تابع **`convertRepeatable`** انجام می‌شود، که:

* Scans for fields such as `ajax`, `custom_button`, and `addtables`.
* فیلدهایی مانند `ajax`، `custom_button`، و `addtables`. را اسکن می‌کند
* Converts old JSON data to Subform-compatible arrays.
* داده‌های قدیمی JSON را به آرایه‌های سازگار با Subform تبدیل می‌کند-.
* Updates database entries accordingly.
* ورودی‌های دیتابیس را بر همین اساس به‌روزرسانی می‌کند.

This ensures seamless migration without user intervention.
این کار انتقالی بی‌وقفه و بدون دخالت کاربر را تضمین می‌کند.

---

## **5. Model Updates for Conversion**
## **5. به‌روزرسانی‌های مدل برای تبدیل**

[00:06:30](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h06m30s)

To guarantee that every field is properly converted, updates were made to the following models:
برای تضمین تبدیل صحیح هر فیلد، مدل‌های زیر به‌روزرسانی شدند:

* `admin_field_conditions.php`
* `admin_view.php`

Within the `getItem()` method of these models:
در متد `getItem()` این مدل‌ها:

1. The system checks whether fields have been converted.
1. سیستم بررسی می‌کند که آیا فیلدها تبدیل شده‌اند یا خیر.
2. If not, it converts them during loading.
2. اگر تبدیل نشده باشند، هنگام بارگذاری آن‌ها را تبدیل می‌کند.
3. Once converted, they are flagged so the conversion does not run again.
3. پس از تبدیل، آن‌ها علامت‌گذاری می‌شوند تا تبدیل دوباره اجرا نشود.

These model changes ensure that the upgrade does not cause conflicts and that the process completes automatically.
این تغییرات مدل تضمین می‌کنند که ارتقا باعث تداخل نشود و فرایند به‌طور خودکار کامل شود.

---

## **6. Compiler Adaptation**
## **6. سازگارسازی کامپایلر**

[00:09:09](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h09m09s)

The JCB compiler has been updated to use the new Subform data structure.
Even if you do not manually open any Admin Views before compiling, the compiler will automatically check and convert data where necessary. This ensures components compile correctly using the latest field format.
کامپایلر JCB برای استفاده از ساختار داده جدید Subform به‌روزرسانی شده است.
حتی اگر پیش از کامپایل هیچ‌یک از ویوهای ادمین را به‌صورت دستی باز نکنید، کامپایلر به‌طور خودکار داده‌ها را بررسی و در صورت نیاز تبدیل می‌کند. این کار تضمین می‌کند که کامپوننت‌ها با استفاده از جدیدترین قالب فیلد به‌درستی کامپایل شوند.

---

## **7. Installing the Upgrade to v2.5.8**
## **7. نصب ارتقا به v2.5.8**

[00:11:50](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h11m50s)

To install the upgrade:
برای نصب ارتقا:

1. Download **JCB v2.5.8** from GitHub or your local source.
1. **JCB v2.5.8** را از GitHub یا منبع محلی خود دانلود کنید.
2. Go to **Extensions → Manage → Install** in Joomla.
2. در جوملا به **افزونه‌ها → مدیریت → نصب** بروید.
3. Upload and install the new JCB package.
3. بسته جدید JCB را بارگذاری و نصب کنید.
4. Wait for the process to complete.
4. منتظر بمانید تا فرایند کامل شود.

After installation, JCB will begin updating its internal data structures automatically.
Once finished, open any Admin View and refresh to confirm that new tabs and Subform layouts are visible.
پس از نصب، JCB به‌طور خودکار به‌روزرسانی ساختارهای داده داخلی خود را آغاز می‌کند.
پس از پایان، هر ویوی ادمینی را باز و تازه‌سازی کنید تا نمایان‌بودن زبانه‌های جدید و لایه‌های Subform را تأیید کنید.

---

## **8. New Field and Conditions View**
## **8. نمای جدید فیلدها و شرایط**

[00:12:55](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h12m55s)

The Field and Conditions views have been redesigned to use the Subform layout.
All data has been updated and stored in Subform values.
ویوهای فیلدها و شرایط برای استفاده از لایه Subform بازطراحی شده‌اند.
همه داده‌ها به‌روزرسانی و در مقادیر Subform ذخیره شده‌اند.

Performance improvements are noticeable, but large datasets may still take longer to load.
It is recommended to avoid more than **50 Admin Fields per view**, as each field line can contain up to 13 subfields.
بهبودهای عملکرد محسوس هستند، اما بارگذاری مجموعه‌داده‌های بزرگ ممکن است همچنان بیشتر طول بکشد.
توصیه می‌شود در هر ویو بیش از **50 فیلد ادمین** نداشته باشید، زیرا هر سطر فیلد می‌تواند حداکثر 13 زیرفیلد داشته باشد.

---

## **9. Editing Fields and Conditions**
## **9. ویرایش فیلدها و شرایط**

[00:14:15](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h14m15s)

Editing is now more direct:
ویرایش اکنون مستقیم‌تر است:

* Use **Edit Linked Fields** or **Edit Field Conditions** buttons.
* از دکمه‌های **ویرایش فیلدهای پیوندشده** یا **ویرایش شرایط فیلد** استفاده کنید.
* Save your work before proceeding.
* پیش از ادامه کار خود را ذخیره کنید.
* Make changes and save or close the window when done.
* تغییرات را اعمال کنید و پس از پایان ذخیره کنید یا پنجره را ببندید.

Only the fields linked to the current Admin View are loaded, which makes editing faster and more focused.
فقط فیلدهای پیوندخورده به ویوی مدیریتی فعلی بارگذاری می‌شوند، که ویرایش را سریع‌تر و متمرکزتر می‌کند.

---

## **10. Creating New Fields**
## **10. ایجاد فیلدهای جدید**

[00:15:42](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h15m42s)

To create a new field:
برای ایجاد فیلد جدید:

1. Open **Admin Fields**.
1. **فیلدهای ادمین** را باز کنید.
2. Click **Create** or **Create Admin Fields for This Admin View**.
2. روی **ایجاد** یا **ایجاد فیلدهای ادمین برای این ویوی ادمین** کلیک کنید.
3. Confirm the save, then click the plus icon (+) to add a field.
3. ذخیره را تأیید کنید، سپس برای افزودن فیلد روی نماد بعلاوه (+) کلیک کنید.
4. Save and close when done.
4. پس از پایان ذخیره کنید و ببندید.

Creating a field adds it to the available field list. You can then link it to any Admin View.
ایجاد یک فیلد آن را به فهرست فیلدهای موجود اضافه می‌کند. سپس می‌توانید آن را به هر ویوی ادمینی پیوند دهید.

There are also shortcut buttons for quick access to **Admin Fields** and **Conditions** directly from the Admin View list.
همچنین دکمه‌های میان‌بری برای دسترسی سریع به **فیلدهای ادمین** و **شرایط** مستقیماً از فهرست ویوهای ادمین وجود دارد.

---

## **11. Creating a New Admin View**
## **11. ایجاد ویوی ادمین جدید**

[00:17:35](https://www.youtube.com/watch?v=YaycQcsMpOs&t=00h17m35s)

When creating a new Admin View:
هنگام ایجاد ویوی ادمین جدید:

1. Fill in the following fields:
1. فیلدهای زیر را پر کنید:

   * Single Record Name
   * نام رکورد تکی
   * List Record Name
   * نام رکورد فهرست
   * Short Description
   * توضیح کوتاه
   * System Name
   * نام سیستم
2. Save once to generate an ID for the view.
2. یک‌بار ذخیره کنید تا شناسه‌ای برای ویو ایجاد شود.
3. Open **Fields and Conditions** to create and link fields.
3. برای ایجاد و پیوند دادن فیلدها **فیلدها و شرایط** را باز کنید.

Saving once is necessary before you can attach fields, as the Admin View must have an ID assigned.
پیش از آنکه بتوانید فیلدها را پیوست کنید، یک‌بار ذخیره‌کردن ضروری است زیرا باید برای ویوی ادمین شناسه‌ای تعیین شده باشد.

---

## **12. Summary of Key Changes**
## **12. خلاصه تغییرات کلیدی**

| Change                             | Description                                    |
| ---------------------------------- | ---------------------------------------------- |
| Repeatable Fields → Subform Fields | Upgraded to a modern, reliable data structure. |
| New Admin Layout                   | Tabs for Fields, Settings, and Conditions.     |
| Automatic Migration                | Scripts and compiler handle data conversion.   |
| Performance Enhancements           | Faster load times, better scalability.         |
| Joomla 4 Compatibility             | Subforms align with Joomla 4 core standards.   |
| تغییر                             | توضیحات                                    |
| ---------------------------------- | ---------------------------------------------- |
| فیلدهای تکرارپذیر → فیلدهای Subform | ارتقا به یک ساختار داده مدرن، و قابل‌اعتماد. |
| لایه جدید ادمین                   | زبانه‌هایی برای فیلدها، تنظیمات، و شرایط.     |
| مهاجرت خودکار                | اسکریپت‌ها و کامپایلر تبدیل داده را انجام می‌دهند.   |
| بهبودهای عملکرد           | زمان بارگذاری سریع‌تر، مقیاس‌پذیری بهتر.         |
| سازگاری جوملا 4             | Subformها با استانداردهای هسته 4 جوملا هم‌راستا هستند.   |

---

## **13. Conclusion**
## **13. نتیجه‌گیری**

The upgrade to **JCB 2.5.8** marks a significant milestone in improving performance, reliability, and compatibility.
By fully adopting Subform Fields, JCB becomes more stable and future-ready for Joomla 4 and beyond.
ارتقا به **JCB 2.5.8** نقطه عطف مهمی در بهبود عملکرد، قابلیت اطمینان، و سازگاری. است
با پذیرش کامل فیلدهای Subform، JCB پایدارتر می‌شود و برای آینده- آماده است هم برای جوملا 4 و هم فراتر از آن.

---
