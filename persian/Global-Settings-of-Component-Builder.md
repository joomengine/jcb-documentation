# Global Settings of Joomla Component Builder (JCB)
# تنظیمات سراسری جوملا کامپوننت بیلدر (JCB)

The **Global Settings** panel in Joomla Component Builder provides the essential tools for configuring how your component behaves, manages records, handles permissions, and secures data.
Access to these settings is available through the **Options** button in the Component Builder dashboard.
پنل **تنظیمات سراسری** در جوملا کامپوننت بیلدر ابزارهای ضروری را برای پیکربندی نحوهٔ عملکرد کامپوننت، مدیریت رکوردها، رسیدگی به مجوزها، و ایمن‌سازی داده‌ها فراهم می‌کند.
دسترسی به این تنظیمات از طریق دکمهٔ **گزینه‌ها** در داشبورد کامپوننت بیلدر امکان‌پذیر است.

---

## 1. Accessing Global Configurations
## ۱. دسترسی به پیکربندی‌های سراسری

[00:00:00](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h00m00s)

1. Open the **Component Builder Dashboard**.
1. **داشبورد Component Builder** را باز کنید.
2. Click the **Options** button in the top toolbar.
2. روی دکمه **Options** در نوار ابزار بالایی کلیک کنید.
3. The **Global Configurations** window will open.
3. پنجره **Global Configurations** باز می‌شود.

Only users with proper permissions (usually Super Users or Administrators) can view and modify these options.
If the "Options" button is missing, adjust your Joomla user group permissions.
فقط کاربرانی که مجوزهای مناسب دارند (معمولاً کاربران Super Users یا Administrators) می‌توانند این گزینه‌ها را ببینند و تغییر دهند.
اگر دکمهٔ "Options" وجود ندارد، مجوزهای گروه کاربری جوملا را تنظیم کنید.

Inside the configuration window, you'll find several key tabs:
در پنجرهٔ پیکربندی، چندین زبانهٔ کلیدی پیدا خواهید کرد':

* **Global**
* **عمومی**
* **UiKit Settings**
* **تنظیمات UiKit**
* **Encryption Settings**
* **تنظیمات رمزنگاری**
* **Folder Paths**
* **مسیرهای پوشه**
* **Permissions**
* **مجوزها**

---

## 2. Check-in Timer
## ۲. بررسی-در تایمر

[00:01:16](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h01m16s)

The **Check-in Timer** determines how long an item remains locked when a user checks it out for editing.
Once the selected time passes, JCB automatically checks the item back in.
**Check-in Timer** تعیین می‌کند که وقتی کاربری آیتمی را برای ویرایش بررسی می‌کند آن آیتم چه مدت قفل بماند.
پس از گذشت زمان انتخاب‌شده، JCB به‌طور خودکار آیتم را دوباره بررسی می‌کند.

**Available intervals:**
**بازه‌های موجود:**

* 5 hours
* 5 ساعت
* 12 hours
* 12 ساعت
* 24 hours
* 24 ساعت
* Every second day
* یک روز در میان
* Once a week
* هفته‌ای یک‌بار
* Never
* هرگز

A 24-hour interval is generally recommended for most development workflows.
معمولاً برای بیشتر گردش‌کارهای توسعه بازهٔ 24-ساعته توصیه می‌شود.

---

## 3. Enable Versioning
## ۳. فعال‌سازی نسخه‌بندی

[00:01:55](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h01m55s)

Versioning allows JCB to track and store different versions of a record.
نسخه‌بندی به JCB امکان می‌دهد نسخه‌های مختلف یک رکورد را ردیابی و ذخیره کند.

* **Yes** - Enables versioning.
* **بله** - نسخه‌بندی را فعال می‌کند.
* **No** - Disables versioning.
* **خیر** - نسخه‌بندی را غیرفعال می‌کند.
* **Number of Versions to Keep** - Set a maximum number of versions (enter `0` to keep all).
* **تعداد نسخه‌های نگه‌داری‌شده** - حداکثر تعداد نسخه‌ها را تعیین کنید (برای نگه‌داشتن همه `0` را وارد کنید).

If your component is used frequently or stores large amounts of data, limiting stored versions helps maintain database performance.
اگر کامپوننت شما مکرراً استفاده می‌شود یا حجم زیادی از داده‌ها را ذخیره می‌کند، محدودکردن نسخه‌های ذخیره‌شده به حفظ کارایی دیتابیس کمک می‌کند.

---

## 4. Minify JavaScript (JS)
## ۴. کوچک‌سازی JavaScript (JS)

[00:02:25](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h02m25s)

JCB can automatically compress and minify all JavaScript files during the component's compilation.
JCB می‌تواند همه فایل‌های جاوااسکریپت را هنگام کامپایل' کامپوننت. به‌صورت خودکار فشرده و کوچک‌سازی کند

* **Yes** - Minify JS files (recommended for production environments).
* **بله** - فایل‌های JS را کوچک‌سازی کنید (برای محیط‌های عملیاتی توصیه می‌شود).
* **No** - Keep JS files unminified (recommended for development).
* **خیر** - فایل‌های JS را بدون کوچک‌سازی نگه دارید (برای توسعه توصیه می‌شود).

When minification is active, all JS assets in your compiled component are optimized to improve loading performance.
وقتی کوچک‌سازی فعال است، همه دارایی‌های JS در کامپوننت کامپایل‌شده شما برای بهبود عملکرد بارگذاری بهینه می‌شوند.

---

## 5. Contributor Information
## ۵. اطلاعات مشارکت‌کنندگان

[00:03:28](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h03m28s)

In this section, you can add the names of developers or contributors who worked on the component.
These names will appear under the **Contributors** section of the JCB dashboard.
در این بخش، می‌توانید نام توسعه‌دهندگان یا مشارکت‌کنندگانی را که روی کامپوننت کار کرده‌اند اضافه کنید.
این نام‌ها در بخش **مشارکت‌کنندگان** داشبورد JCB نمایش داده می‌شوند.

This feature helps in maintaining proper credit and tracking development collaboration within teams.
این قابلیت به ثبت اعتبار افراد و پیگیری همکاری در توسعه درون تیم‌ها کمک می‌کند.

---

## 6. UiKit Settings
## ۶. تنظیمات UiKit

[00:03:37](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h03m37s)

UiKit is a front-end framework that JCB optionally supports in both backend and frontend development.
UiKit یک چارچوب فرانت-اند است که JCB به‌صورت اختیاری در توسعه بک‌اند و فرانت‌اند پشتیبانی می‌کند.

Currently, UiKit is primarily implemented in limited backend areas.
It is intended for potential future use in JCB's frontend component structure (for example, when building frontend interfaces or dashboards).
در حال حاضر، UiKit عمدتاً در بخش‌های محدودی از بک‌اند پیاده‌سازی شده است.
این قابلیت برای استفاده احتمالی در آینده در ساختار کامپوننت فرانت‌اند JCB در نظر گرفته شده است '(برای مثال، هنگام ساخت رابط‌های فرانت‌اند یا داشبوردها).

You can safely leave these settings unchanged unless you are specifically working with UiKit-based front-end functionality.
می‌توانید این تنظیمات را با خیال راحت بدون تغییر بگذارید مگر اینکه به‌طور مشخص روی قابلیت‌های فرانت-اند مبتنی بر UiKit کار می‌کنید-.

---

## 7. Encryption Settings
## ۷. تنظیمات رمزگذاری

[00:04:44](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h04m44s)

Component Builder includes data encryption features that protect sensitive information stored in the database.
کامپوننت بیلدر شامل قابلیت‌های رمزگذاری داده است که از اطلاعات حساس ذخیره‌شده در دیتابیس محافظت می‌کنند.

To enable encryption:
برای فعال‌کردن رمزگذاری:

1. Enter a **Basic Encryption Key** in the field provided.
1. یک **کلید رمزگذاری پایه** در فیلد ارائه‌شده وارد کنید.
2. Save the configuration.
2. پیکربندی را ذخیره کنید.

Important notes:
نکات مهم:

* Once you set the key, do **not change or delete** it.
* پس از تنظیم کلید، آن را **تغییر ندهید یا حذف نکنید**.
* If the key is removed, encrypted data will become permanently inaccessible.
* اگر کلید حذف شود، داده‌های رمزگذاری‌شده برای همیشه غیرقابل‌دسترسی خواهند شد.
* Always store this key securely in an offline or backup location.
* همیشه این کلید را به‌صورت امن در مکانی آفلاین یا در نسخه پشتیبان ذخیره کنید.

This feature enhances the overall security of your component's stored data.
این قابلیت امنیت کلی داده‌های ذخیره‌شده کامپوننت شما را افزایش می‌دهد'.

---

## 8. Folder Paths
## ۸. مسیرهای پوشه

[00:05:42](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h05m42s)

Folder paths allow JCB to know where to store backup and compiler files used during component development.
مسیرهای پوشه به JCB امکان می‌دهند بداند فایل‌های پشتیبان و کامپایلر مورد استفاده در فرایند توسعه کامپوننت را کجا ذخیره کند.

Currently, only the following folder paths should be used:
در حال حاضر، فقط باید از مسیرهای پوشه زیر استفاده شود:

* **Backup Folder Path**
* **مسیر پوشه پشتیبان**
* **Git Folder Path**
* **مسیر پوشه Git**

The **Custom Folder Path** and **Compiler Folder Path** fields are placeholders for future development and should remain empty or unchanged.
These are designed for moving compiler-related folders outside of the web-accessible directory to improve security, though this feature is not yet fully implemented.
فیلدهای **مسیر پوشه سفارشی** و **مسیر پوشه کامپایلر** برای توسعه‌های آینده در نظر گرفته شده‌اند و باید خالی بمانند یا بدون تغییر باشند.
این گزینه‌ها برای انتقال پوشه‌های مرتبط با کامپایلر- به خارج از دایرکتوری قابل‌دسترسی از وب- و بهبود امنیت طراحی شده‌اند، هرچند این قابلیت هنوز به‌طور کامل پیاده‌سازی نشده است.

---

## 9. Permissions
## ۹. مجوزها

[00:06:50](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h06m50s)

JCB integrates with Joomla's Access Control List (ACL) system, providing extensive permission management for your components.
JCB با سیستم فهرست کنترل دسترسی جوملا' (ACL) یکپارچه می‌شود، و مدیریت گسترده مجوزها را برای کامپوننت‌های شما فراهم می‌کند.

Modern Joomla versions (3.5 and later) introduced Ajax-based saving, which allows JCB to update permissions without needing to reload the page or save the full configuration manually.
نسخه‌های جدید جوملا (3.5 و بالاتر) ذخیره‌سازی مبتنی بر Ajax- را معرفی کردند، که به JCB اجازه می‌دهد مجوزها را بدون بارگذاری مجدد صفحه یا ذخیره دستی کل پیکربندی به‌روزرسانی کند.

### Available Global Permissions
### مجوزهای سراسری موجود

* Create
* ایجاد
* Delete
* حذف
* Edit
* ویرایش
* Edit State
* ویرایش وضعیت
* Edit Own
* ویرایش موارد خود
* Edit Created By
* ویرایش ایجادکننده
* Edit Created Date
* ویرایش تاریخ ایجاد

You can also configure per-view permissions for:
همچنین می‌توانید مجوزهای هر ویو را برای-: پیکربندی کنید

* Admin views
* ویوهای ادمین
* Custom admin views
* ویوهای ادمین سفارشی
* Dynamic get views
* ویوهای Dynamic Get

If needed, assign specific groups the **Configure Options Only** permission, allowing them to manage configuration settings without full access to the component.
در صورت نیاز، گروه‌های مشخصی را به مجوز **فقط پیکربندی گزینه‌ها** اختصاص دهید، تا بتوانند تنظیمات پیکربندی را بدون دسترسی کامل به کامپوننت مدیریت کنند.

---

## 10. Example: Preacher Permissions
## ۱۰. مثال: مجوزهای واعظ

[00:10:05](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h10m05s)

The **Preacher** view in the *Sermon Distributor* component is an example of how JCB's permission structures operate.
ویوی **Preacher** در کامپوننت *Sermon Distributor* نمونه‌ای از نحوه عملکرد ساختارهای مجوز JCB است'.

In JCB, you can define whether permissions use:
در JCB، می‌توانید مشخص کنید که مجوزها از کدام‌یک استفاده کنند:

* `view.edit` - to create view-specific control (e.g., `preacher.edit`)
* `view.edit` - برای ایجاد کنترل اختصاصی ویو- (م.ث.، `preacher.edit`)
* `core.edit` - to apply Joomla's global edit/delete rules
* `core.edit` - برای اعمال قوانین ویرایش' و حذف سراسری جوملا/

After compiling and installing the component, open **Options → Permissions** in Joomla to confirm that these new permission rules appear for the relevant views.
پس از کامپایل و نصب کامپوننت، **Options → Permissions** را در جوملا باز کنید تا تأیید کنید این قوانین مجوز جدید برای ویوهای مربوطه نمایش داده می‌شوند.

---

## 11. Field Permission Switch
## ۱۱. کلید مجوز فیلد

[00:12:30](https://www.youtube.com/watch?v=LA2WDi8G79E&t=00h12m30s)

Field-level permissions provide precise control over who can modify individual fields.
مجوزهای سطح فیلد- کنترل دقیقی بر افرادی که می‌توانند فیلدهای منفرد را تغییر دهند فراهم می‌کنند.

To enable field-level control:
برای فعال‌کردن کنترل سطح فیلد-:

1. Go to the **Fields** tab in your component.
1. به زبانه **Fields** در کامپوننت خود بروید.
2. Select a specific field (for example, *Preacher Name*).
2. یک فیلد مشخص (برای مثال، *Preacher Name*) را انتخاب کنید.
3. Enable **Permissions Switch**.
3. **Permissions Switch** را فعال کنید.
4. Save and close.
4. ذخیره کنید و ببندید.
5. Recompile and install the component.
5. کامپوننت را دوباره کامپایل و نصب کنید.

After installation, a new permission entry appears in Joomla's **Permissions** tab (e.g., *Preacher edit name*).
This allows you to grant or restrict edit rights to specific user groups.
پس از نصب، یک ورودی مجوز جدید در زبانه '**مجوزها** جوملا ظاهر می‌شود (م.ث.، *ویرایش نام Preacher*).
این امکان را می‌دهد که حقوق ویرایش را به گروه‌های کاربری مشخص اعطا یا محدود کنید.

To remove a field-level permission:
برای حذف مجوز سطح فیلد-:

1. Return to the field in JCB.
1. به فیلد در JCB بازگردید.
2. Set **Permissions Switch** to **No**.
2. **Permissions Switch** را روی **No** تنظیم کنید.
3. Recompile and reinstall the component.
3. کامپوننت را دوباره کامپایل و نصب کنید.

Field permissions can be added or removed at any time and compiled into the component as needed.
مجوزهای فیلد را می‌توان در هر زمانی اضافه یا حذف کرد و در صورت نیاز در کامپوننت کامپایل کرد.

---

## Summary
## خلاصه

The **Global Settings** area of Joomla Component Builder provides developers with granular control over how components are configured, how users interact with them, and how securely they manage their data.
بخش **Global Settings** در جوملا کامپوننت بیلدر، کنترل دقیقی در اختیار توسعه‌دهندگان قرار می‌دهد تا نحوه پیکربندی کامپوننت‌ها، تعامل کاربران با آن‌ها و مدیریت امن داده‌هایشان را تعیین کنند.

By understanding and properly configuring these options-especially versioning, encryption, and permissions-you can ensure that your components are secure, efficient, and professionally structured for any project environment.
با درک و پیکربندی درست این گزینه‌ها-، به‌ویژه نسخه‌بندی، رمزنگاری و مجوزها-، می‌توانید اطمینان حاصل کنید که کامپوننت‌های شما برای هر محیط پروژه‌ای امن، کارآمد و با ساختاری حرفه‌ای هستند.

---
