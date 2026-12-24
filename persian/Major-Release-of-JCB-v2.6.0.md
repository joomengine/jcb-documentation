# **Major Release of Joomla Component Builder (JCB) v2.6.0**
# **انتشار عمده جوملا کامپوننت بیلدر (JCB) نسخهٔ 2.6.0**

## Overview
## مرور

**JCB v2.6.0** marks a significant upgrade that modernizes how components are structured and managed. The most notable change is the **complete removal of all Repeatable Fields** within the Joomla Component area. This improvement ensures better data handling, performance, and compatibility with Joomla 4 and beyond.
**JCB نسخهٔ 2.6.0** ارتقایی مهم است که شیوهٔ ساختاربندی و مدیریت کامپوننت‌ها را مدرن می‌کند. مهم‌ترین تغییر **حذف کامل همهٔ فیلدهای تکرارشونده** در بخش کامپوننت جوملا است. این بهبود، مدیریت بهتر داده‌ها، عملکرد و سازگاری با جوملا 4 و نسخه‌های بعدی را تضمین می‌کند.

This documentation explains the key changes, provides upgrade guidance, and clarifies how the new system works to maintain backward compatibility while offering a more robust architecture.
این مستندات تغییرات کلیدی را توضیح می‌دهد، راهنمایی‌هایی برای ارتقا ارائه می‌کند و نحوهٔ کارکرد سیستم جدید را روشن می‌سازد تا ضمن حفظ سازگاری با نسخه‌های پیشین، معماری مستحکم‌تری فراهم شود.

---

## **1. Removal of Repeatable Fields**
## **1. حذف فیلدهای تکرارشونده**

[00:00:00](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h00m00s)

Repeatable fields were once widely used in JCB's Component Area to manage collections of related values. However, these fields have now been **entirely replaced** with **SubForm fields** and dedicated tables.
فیلدهای تکرارشونده زمانی به‌طور گسترده در بخش کامپوننت JCB' برای مدیریت مجموعه‌های مقادیر مرتبط استفاده می‌شدند. بااین‌حال، این فیلدها اکنون **به‌طور کامل جایگزین شده‌اند** با **فیلدهای SubForm** و جدول‌های اختصاصی.

### Why the Change Was Necessary
### چرا این تغییر ضروری بود

[00:00:43](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h00m43s)

Previously, Repeatable Fields used JavaScript to combine multiple values into a single string for storage. While efficient, this approach had drawbacks:
پیش‌تر، فیلدهای تکرارشونده با استفاده از جاوااسکریپت چندین مقدار را برای ذخیره‌سازی در یک رشته ترکیب می‌کردند. این رویکرد با وجود کارآمد بودن، معایبی داشت:

* It stored data as a single string, limiting database normalization.
* داده‌ها را به‌صورت یک رشته ذخیره می‌کرد، و نرمال‌سازی دیتابیس را محدود می‌کرد.
* Validation was less precise compared to structured SubForms.
* اعتبارسنجی در مقایسه با SubFormهای ساختاریافته دقت کمتری داشت.
* Joomla 4 officially deprecated Repeatable Fields, requiring a new solution.
* جوملا 4 فیلدهای تکرارشونده را رسماً منسوخ اعلام کرد، و راهکار جدیدی را ضروری ساخت.

### New Approach
### رویکرد جدید

[00:01:13](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h01m13s)

The new **SubForm** structure:
ساختار جدید **SubForm**:

* Creates **dedicated tables** for previously repeatable datasets.
* برای مجموعه‌داده‌هایی که پیش‌تر تکرارشونده بودند **جدول‌های اختصاصی** ایجاد می‌کند.
* Improves **data validation** and **integrity**.
* **اعتبارسنجی داده‌ها** و **یکپارچگی** را بهبود می‌بخشد.
* Reduces **page load weight** by handling complex data through relational structures.
* با مدیریت داده‌های پیچیده از طریق ساختارهای رابطه‌ای **حجم بارگذاری صفحه** را کاهش می‌دهد.

This change required the addition of approximately **nine new database tables** to support the new architecture.
این تغییر مستلزم افزودن حدود **نه جدول دیتابیس جدید** برای پشتیبانی از معماری جدید بود.

---

## **2. Impact Scope - Only the Component Area**
## **2. دامنهٔ تأثیر - فقط بخش کامپوننت**

[00:02:03](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h02m03s)

The restructuring primarily affects the **Joomla Component Area**. However, because JCB is highly dynamic and interconnected, the impact extends to several other areas that depend on these data structures. The upgrade process ensures compatibility across the entire system.
بازساختاردهی عمدتاً بر **بخش کامپوننت جوملا** تأثیر می‌گذارد. با این حال، از آنجا که JCB بسیار پویا و به‌هم‌پیوسته است، این تأثیر به چندین بخش دیگر که به این ساختارهای داده وابسته‌اند نیز گسترش می‌یابد. فرایند ارتقا سازگاری را در سراسر سیستم تضمین می‌کند.

---

## **3. Compiler and Package Import/Export Upgrades**
## **3. به‌روزرسانی‌های کامپایلر و واردات/صادرات بسته**

[00:02:20](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h02m20s)

The **Compiler** and **Package Import/Export** systems have been upgraded to align with the new SubForm data model. All import/export actions now handle data more reliably.
سیستم‌های **کامپایلر** و **واردات/صادرات بسته** برای هماهنگی با مدل دادهٔ جدید SubForm به‌روزرسانی شده‌اند. اکنون همهٔ عملیات واردات/صادرات داده‌ها را قابل‌اعتمادتر مدیریت می‌کنند.

**Testing results** show a smooth transition with minimal user intervention needed. Users upgrading from older versions should experience no data loss or corruption.
**نتایج آزمایش** نشان‌دهندهٔ انتقالی روان است که به حداقل دخالت کاربر نیاز دارد. کاربرانی که از نسخه‌های قدیمی‌تر ارتقا می‌دهند نباید با از دست رفتن یا خراب‌شدن داده‌ها مواجه شوند.

---

## **4. Clear Browser Cache and Memory**
## **4. پاک‌کردن حافظهٔ پنهان مرورگر و حافظه**

[00:02:47](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h02m47s)

After upgrading:
پس از ارتقا:

* **Clear your browser cache and memory**.
  Residual JavaScript from the old Repeatable Field system can conflict with the new scripts.
* **حافظهٔ پنهان مرورگر و حافظه را پاک کنید**.
  باقی‌ماندهٔ جاوااسکریپت از سیستم قدیمی فیلدهای تکرارشونده ممکن است با اسکریپت‌های جدید تداخل داشته باشد.
* Clear **browser history** specific to your JCB domain if you prefer not to clear all history.
* اگر نمی‌خواهید کل تاریخچه را پاک کنید **تاریخچهٔ مرورگر** مربوط به دامنهٔ JCB خود را پاک کنید.

This ensures new scripts load properly, preventing any UI or functionality issues.
این کار باعث می‌شود اسکریپت‌های جدید به‌درستی بارگذاری شوند، و از هرگونه مشکل در رابط کاربری یا عملکرد جلوگیری می‌کند.

---

## **5. Dynamic GET Builder Conflicts**
## **5. تداخل‌های سازندهٔ Dynamic GET**

[00:03:29](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h03m29s)

Some users may encounter temporary issues with the **Dynamic GET Area**, which fetches data dynamically from Admin Views.
برخی کاربران ممکن است با مشکلات موقتی در **ناحیه Dynamic GET**، مواجه شوند که داده‌ها را به‌صورت پویا از ویوهای ادمین دریافت می‌کند.

If this feature does not work as expected:
اگر این قابلیت مطابق انتظار کار نمی‌کند:

1. Clear the **browser memory**.
1. **حافظهٔ مرورگر** را پاک کنید.
2. Reload the page and try again.
   Most issues are due to cached JavaScript conflicts and not bugs in the system.
2. صفحه را دوباره بارگذاری کنید و دوباره امتحان کنید.
   بیشتر مشکلات ناشی از تداخل جاوااسکریپت ذخیره‌شده در حافظهٔ پنهان هستند نه اشکال در سیستم.

---

## **6. Upgrading via Joomla's Management Area**
## **6. ارتقا از طریق بخش مدیریت جوملا'**

[00:05:13](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h05m13s)

To perform the upgrade:
برای انجام ارتقا:

1. Navigate to **Components → Joomla Component Builder → Updates**.
1. به **کامپوننت‌ها → جوملا کامپوننت بیلدر → به‌روزرسانی‌ها** بروید.
2. Confirm that the **v2.6.0** update is available.
2. تأیید کنید که به‌روزرسانی **نسخهٔ 2.6.0** در دسترس است.
3. Click **Update**.
3. روی **به‌روزرسانی** کلیک کنید.
4. Once complete, return to JCB and verify that it shows **"up-to-date."**
4. پس از اتمام، به JCB برگردید و بررسی کنید که وضعیت آن **"به‌روز--است."**

No manual migration steps are necessary - the upgrade process handles conversions automatically.
هیچ مرحلهٔ انتقال دستی لازم نیست - فرایند ارتقا تبدیل‌ها را به‌طور خودکار انجام می‌دهد.

---

## **7. Editing Components After Upgrade**
## **7. ویرایش کامپوننت‌ها پس از ارتقا**

[00:06:09](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h06m09s)

While the layout of the Component Edit area remains familiar, interaction patterns have changed.
اگرچه چیدمان بخش ویرایش کامپوننت آشنا باقی مانده است، الگوهای تعامل تغییر کرده‌اند.

### Key UI Updates
### به‌روزرسانی‌های کلیدی رابط کاربری

* **Modal-based editors** (used for updates, views, etc.) are now replaced by **dedicated views**.
* **ویرایشگرهای مبتنی بر-مودال** (که برای ویوهای به‌روزرسانی، و غیره، استفاده می‌شدند.) اکنون با **ویوهای اختصاصی**. جایگزین شده‌اند
* When editing updates, admin views, or site views, JCB will open these in full-page views for better control.
* هنگام ویرایش ویوهای به‌روزرسانی،، ویوهای ادمین، یا ویوهای سایت JCB آن‌ها را برای کنترل بهتر در ویوهای تمام-صفحه باز می‌کند.
* You'll be prompted to save all changes before switching views.
* ' پیش از جابه‌جایی بین ویوها از شما خواسته می‌شود همه تغییرات را ذخیره کنید.

This improves stability and editing precision across multiple areas.
این کار پایداری و دقت ویرایش را در چندین بخش بهبود می‌بخشد.

---

## **8. Contributors and Component Files**
## **8. مشارکت‌کنندگان و فایل‌های کامپوننت**

[00:07:00](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h07m00s)

* **Contributors**: Now editable directly within the main Component page.
* **مشارکت‌کنندگان**: اکنون می‌توان آن‌ها را مستقیماً در صفحهٔ اصلی کامپوننت ویرایش کرد.
* **Component Files and Folders**:
  These have been moved to a **joint table**, improving performance and simplifying file management.
  Use the "Edit component files/folders" button to manage these resources directly.
* **فایل‌ها و پوشه‌های کامپوننت**:
  این موارد به یک **جدول مشترک**، منتقل شده‌اند که عملکرد را بهبود می‌دهد و مدیریت فایل را ساده‌تر می‌کند.
  برای مدیریت مستقیم این منابع از دکمه "ویرایش فایل‌ها/ و پوشه‌های کامپوننت" استفاده کنید.

---

## **9. Admin Views - New Tab**
## **9. ویوهای ادمین - زبانهٔ جدید**

[00:07:42](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h07m42s)

**Admin Views** now have their **own dedicated tab** and can be edited directly from within the component.
اکنون **ویوهای ادمین** **زبانهٔ اختصاصی خود** را دارند و می‌توان آن‌ها را مستقیماً از داخل کامپوننت ویرایش کرد.

Buttons such as:
دکمه‌هایی مانند:

* **Edit component admin views**
* **ویرایش ویوهای ادمین کامپوننت**
* **Linked Admin View - Edit**
* **ویوی ادمین پیوندشده - ویرایش**

allow you to access and modify admin views instantly without returning to the main component list.
به شما امکان می‌دهند بدون بازگشت به فهرست اصلی کامپوننت فوراً به ویوهای ادمین دسترسی پیدا کنید و آن‌ها را تغییر دهید.

During upgrades, JCB automatically checks each view for old field formats and converts them to the new SubForm layout. If a view hasn't been opened or compiled since upgrading, you can trigger this process manually:
هنگام ارتقا، JCB به‌طور خودکار هر ویو را برای یافتن قالب‌های قدیمی فیلد بررسی می‌کند و آن‌ها را به لایه جدید SubForm تبدیل می‌کند. اگر ویویی از زمان ارتقا باز یا کامپایل نشده' باشد، می‌توانید این فرایند را به‌صورت دستی اجرا کنید:

> Go to **Compiler → Compile Component**
> JCB will re-scan all fields and apply necessary format conversions.
> به **کامپایلر → کامپایل کامپوننت**
> JCB همه فیلدها را دوباره اسکن می‌کند و تبدیل‌های قالب‌بندی لازم را اعمال می‌کند-.

---

## **10. New Feature - Translation Checker**
## **10. قابلیت جدید - بررسی‌کنندهٔ ترجمه**

[00:09:19](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h09m19s)

A **Translation Checker** (Warning System) has been introduced to help manage multilingual components.
یک **بررسی‌کننده ترجمه** (سامانه هشدار) برای کمک به مدیریت کامپوننت‌های چندزبانه معرفی شده است.

### How It Works
### نحوه کار

* Counts the total number of language strings in your component.
* تعداد کل رشته‌های زبانی در کامپوننت شما را می‌شمارد.
* Shows how many are translated for each view:
* نمایش می‌دهد که برای هر ویو چه تعداد ترجمه شده‌اند:

  * Admin View
  * ویوی مدیریتی
  * Admin System View
  * ویوی سیستمی ادمین
  * Site View
  * ویوی سایت
* Displays completion progress for each language.
* پیشرفت تکمیل را برای هر زبان نمایش می‌دهد.

This tool activates only when **languages are configured** and the component has been compiled **at least once**.
این ابزار تنها زمانی فعال می‌شود که **زبان‌ها پیکربندی شده باشند** و کامپوننت **حداقل یک‌بار**. کامپایل شده باشد

---

## **11. Translation and Backup Configuration**
## **11. پیکربندی ترجمه و پشتیبان‌گیری**

[00:10:48](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h10m48s)

If you encounter a message about the **Backup folder**, it likely means the **Backup** and **Temporary** directories are the same.
This is **not an error**, but a **misconfiguration**.
To fix it:
اگر با پیامی درباره پوشهٔ **Backup folder**، مواجه شدید احتمالاً به این معناست که دایرکتوری‌های **Backup** و **Temporary** یکسان هستند.
این **خطا نیست**، بلکه یک **پیکربندی نادرست**. است
برای رفع آن:

1. Go to JCB's **Options → Folder Paths**.
1. به مسیرهای پوشهٔ JCB's **گزینه‌ها → Folder Paths**.
2. Set a distinct path for the **Backup Folder**.
2. یک مسیر مجزا برای **Backup Folder**. تعیین کنید

---

## **12. Adjusting Translation Requirements**
## **12. تنظیم الزامات ترجمه**

[00:11:39](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h11m39s)

You can set the **percentage threshold** for translation completion before JCB flags missing translations:
می‌توانید **آستانهٔ درصدی** تکمیل ترجمه را پیش از آن‌که JCB ترجمه‌های ناقص را علامت‌گذاری کند تنظیم کنید:

* Default: **50%**
* پیش‌فرض: **50%**
* To adjust: Go to **Options → Translations → Completion Requirement**
* برای تنظیم: به **گزینه‌ها → ترجمه‌ها → الزام تکمیل**

This gives teams control over when a translation is considered sufficiently complete.
این به تیم‌ها امکان می‌دهد زمان کافی‌بودن ترجمه را کنترل کنند.

---

## **13. Final Notes and Best Practices**
## **13. نکات پایانی و بهترین روش‌ها**

[00:12:18](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h12m18s)

* Always clear browser memory after upgrading.
* همیشه پس از ارتقا حافظهٔ مرورگر را پاک کنید.
* If you encounter issues, **report them on GitHub** with your browser and JCB version details.
* اگر با مشکلی روبه‌رو شدید، **آن را در گیت‌هاب گزارش کنید** همراه با جزئیات نسخه مرورگر و JCB خود.
* As of v2.6.0, **Repeatable Fields have been fully replaced by SubForms**, making JCB more compatible, efficient, and future-proof.
* از نسخهٔ v2.6.0, **فیلدهای تکرارشونده به‌طور کامل با SubForms جایگزین شده‌اند**،، و این JCB را سازگارتر، کارآمدتر و آینده-نگر. می‌کند

### Productivity Enhancements
### بهبودهای بهره‌وری

[00:13:19](https://www.youtube.com/watch?v=MQrLBYhvGyA&t=00h13m19s)
You can now:
اکنون می‌توانید:

* Access **decoupled areas** directly (e.g., Admin Views, Dashboards) via shortcut buttons.
* دسترسی مستقیم به **بخش‌های مستقل** مانند (e.g.، ویوهای ادمین، داشبوردها) از طریق دکمه‌های میان‌بر.
* Edit core structures without navigating through the main Component area.
* ساختارهای هسته را بدون پیمایش در بخش اصلی کامپوننت ویرایش کنید.

---

## **Summary**
## **خلاصه**

| Area                 | Change                 | Benefit                                          |
| -------------------- | ---------------------- | ------------------------------------------------ |
| Repeatable Fields    | Replaced with SubForms | Better data structure and Joomla 4 compatibility |
| Compiler             | Updated                | Smooth handling of new architecture              |
| Dynamic GET          | Refined                | Fewer conflicts with Admin Views                 |
| Translation Checker  | New feature            | Track and manage language progress               |
| Admin Views          | Separated into own tab | Easier access and direct editing                 |
| Contributors & Files | New joint table        | Simplified and optimized management              |
| ناحیه                 | تغییر                 | مزیت                                          |
| -------------------- | ---------------------- | ------------------------------------------------ |
| فیلدهای تکرارشونده    | با SubForms جایگزین شدند | ساختار داده بهتر و سازگاری با جوملا 4 |
| کامپایلر             | به‌روزرسانی شد                | مدیریت روان معماری جدید              |
| Dynamic GET          | بهینه‌سازی شد                | تعارض کمتر با ویوهای ادمین                 |
| بررسی‌کننده ترجمه  | قابلیت جدید            | پیگیری و مدیریت پیشرفت زبان               |
| ویوهای ادمین          | به برگه‌ای جداگانه منتقل شدند | دسترسی آسان‌تر و ویرایش مستقیم                 |
| مشارکت‌کنندگان & فایل‌ها | جدول مشترک جدید        | مدیریت ساده‌تر و بهینه‌شده              |

---

### **Upgrade Complete**
### **ارتقا کامل شد**

Your Joomla Component Builder installation should now be operating with **SubForms**, optimized performance, and new translation management tools.
If all fields and relationships appear correct, your upgrade to **JCB v2.6.0** was successful.
اکنون نصب جوملا کامپوننت بیلدر شما باید با **SubForms**، عملکرد بهینه، و ابزارهای جدید مدیریت ترجمه. کار کند
اگر همه فیلدها و روابط درست به نظر می‌رسند، ارتقای شما به **JCB v2.6.0** موفقیت‌آمیز بوده است.

---
