# The New Fields Area in Joomla Component Builder
# ناحیه فیلدهای جدید در جوملا کامپوننت بیلدر

### Introduction
### معرفی

[00:00:08](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m08s)

In Joomla Component Builder (JCB), the **Field Area** plays a vital role in how your component behaves and interacts with data. It defines much of the functionality and logic across your views. Over time, this area has undergone important changes to improve stability, usability, and efficiency.
در جوملا کامپوننت بیلدر (JCB)، **ناحیه فیلد** نقش مهمی در نحوه عملکرد کامپوننت شما و تعامل آن با داده‌ها دارد. این ناحیه بخش عمده‌ای از قابلیت‌ها و منطق را در ویوهای شما تعریف می‌کند. با گذشت زمان، این ناحیه دستخوش تغییرات مهمی شده است تا پایداری، کاربردپذیری، و کارایی بهبود یابد.

The latest update introduces a new sub-form layout that replaces the old XML definition method, making it easier and safer to manage fields without risking accidental misconfigurations.
آخرین به‌روزرسانی یک طرح‌بندی زیر-فرم جدید معرفی می‌کند که جایگزین روش قدیمی تعریف XML می‌شود، و مدیریت فیلدها را بدون خطر پیکربندی نادرست تصادفی آسان‌تر و ایمن‌تر می‌کند.

---

## 1. How the Field Area Used to Work
## ۱. نحوه عملکرد ناحیه فیلد در گذشته

[00:00:46](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m46s)

In earlier versions of JCB, each field used an **XML field definition area**. Developers could freely edit or omit elements directly, which gave flexibility but also caused instability - accidental changes or missing XML tags could break functionality.
در نسخه‌های قبلی JCB، هر فیلد دارای **ناحیه تعریف فیلد XML** بود. توسعه‌دهندگان می‌توانستند عناصر را مستقیماً و آزادانه ویرایش یا حذف کنند این کار انعطاف‌پذیری ایجاد می‌کرد، اما باعث ناپایداری نیز می‌شد - تغییرات ناخواسته یا برچسب‌های XML جاافتاده می‌توانستند قابلیت‌ها را مختل کنند.

While this flexibility was useful for advanced users, it posed challenges for ensuring consistent, error-free components. To address this, JCB's team restructured the system to make it more robust and user-friendly.
اگرچه این انعطاف‌پذیری برای کاربران پیشرفته مفید بود،، چالش‌هایی برای اطمینان از ایجاد کامپوننت‌های سازگار و عاری از خطا- ایجاد می‌کرد. برای رسیدگی به این موضوع، تیم JCB' سیستم را بازساختاربندی کرد تا مقاوم‌تر و کاربر-پسندتر شود.

---

## 2. Transition to the Sub-form Layout
## ۲. گذار به طرح‌بندی زیر-فرم

[00:01:55](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m55s)

Starting in version **2.7.5**, the XML field definition area was replaced with a **structured sub-form interface**. This update introduced:
با شروع نسخه **2.7.5**، بخش تعریف فیلد XML با یک **فرم فرعی ساختاریافته- جایگزین شد**. این به‌روزرسانی معرفی کرد:

* A dedicated **Database tab** for managing database values.
* یک **زبانه دیتابیس** اختصاصی برای مدیریت مقادیر دیتابیس.
* A **Field Information tab** with clearly organized options.
* یک **زبانه اطلاعات فیلد** با گزینه‌هایی که به‌روشنی سازمان‌دهی شده‌اند.
* A consistent, tabbed layout that groups related settings logically.
* یک چیدمان تب‌بندی‌شدهٔ یکدست، که تنظیمات مرتبط را به‌صورت منطقی گروه‌بندی می‌کند.

When you open a field like *Alias*, the new sub-form shows pre-defined field values and allows adding new properties that aren't already present.
وقتی فیلدی مانند *Alias*، را باز می‌کنید زیر-فرم جدید مقادیر از-پیش‌تعریف‌شده فیلد را نشان می‌دهد و امکان افزودن ویژگی‌های جدیدی را فراهم می‌کند که از'قبل وجود ندارند.

**Example:**
If you want to add a new property like `size`, simply select it from the dropdown list - JCB automatically loads its default description and value.
**مثال:**
اگر می‌خواهید ویژگی جدیدی مانند `size` اضافه کنید، کافی است آن را از فهرست کشویی انتخاب کنید - JCB به‌طور خودکار توضیحات و مقدار پیش‌فرض آن را بارگذاری می‌کند.

**Tip:**
Even though mandatory fields can technically be left empty, it's best practice to always provide valid values to ensure clean compiles.
**نکته:**
با اینکه از نظر فنی می‌توان فیلدهای اجباری را خالی گذاشت، بهتر' است برای اطمینان از کامپایل‌های تمیز همیشه مقادیر معتبر ارائه کنید.

---

## 3. Improved Validation and Compilation Behavior
## ۳. اعتبارسنجی و رفتار کامپایل بهبودیافته

[00:03:31](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m31s)

If a mandatory field is left out during compilation, JCB detects this and automatically reverts to the default value. However, you should always confirm that your field values are correct before compiling.
اگر هنگام کامپایل فیلد الزامی خالی بماند، JCB این موضوع را تشخیص می‌دهد و به‌طور خودکار مقدار پیش‌فرض را جایگزین می‌کند. بااین‌حال، همیشه باید پیش از کامپایل از درست‌بودن مقادیر فیلدهای خود اطمینان حاصل کنید.

This improvement reduces common XML-related errors and streamlines the process of building stable, production-ready components.
این بهبود خطاهای رایج مرتبط با XML- را کاهش می‌دهد و فرایند ساخت کامپوننت‌های پایدار، آماده- تولید را ساده‌تر می‌کند.

---

## 4. New Implementation for Custom Fields and Users
## ۴. پیاده‌سازی جدید برای فیلدهای سفارشی و کاربران

[00:05:00](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m00s)

In version **2.7.6**, JCB introduced a **new implementation for Custom Fields** and **Custom Users**.
در نسخه **2.7.6**، JCB پیاده‌سازی **جدیدی برای فیلدهای سفارشی** و **کاربران سفارشی** معرفی کرد.

When creating a new custom field, JCB now automatically organizes related PHP code (such as `getOptions`) into a dedicated text area - making it much easier to read and modify.
هنگام ایجاد یک فیلد سفارشی جدید، JCB اکنون کد PHP مرتبط (مانند `getOptions`) را به‌طور خودکار در یک ناحیه متنی اختصاصی سازمان‌دهی می‌کند -و خواندن و ویرایش آن را بسیار آسان‌تر می‌سازد.

For the **User** field type, two new methods are clearly separated:
برای نوع فیلد **User**، دو متد جدید به‌وضوح از هم جدا شده‌اند:

* `getExclude`
* `getGroup`

This improves clarity and helps developers understand the underlying logic more quickly.
این کار وضوح را افزایش می‌دهد و به توسعه‌دهندگان کمک می‌کند منطق زیربنایی را سریع‌تر درک کنند.

---

## 5. Extra Properties: Enhanced Flexibility
## ۵. ویژگی‌های اضافی: انعطاف‌پذیری بیشتر

[00:06:05](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m05s)

JCB now supports **extra field properties** that extend customization without needing to alter core code.
JCB اکنون از **ویژگی‌های اضافی فیلد** پشتیبانی می‌کند که بدون نیاز به تغییر کد هسته سفارشی‌سازی را گسترش می‌دهند.

### `listclass` Property
### `listclass` ویژگی

This property lets you apply custom CSS classes to field values in list views.
For example, you can add a class such as `my-class-dean` to style a field differently in the admin list view.
این ویژگی به شما امکان می‌دهد کلاس‌های CSS سفارشی را برای مقادیر فیلد در ویوهای لیست اعمال کنید.
برای مثال، می‌توانید کلاسی مانند `my-class-dean` اضافه کنید تا فیلدی را در ویوی لیست ادمین متفاوت سبک‌دهی کنید.

**Steps:**
**مراحل:**

1. Open your desired field in JCB.
1. فیلد موردنظر خود را در JCB باز کنید.
2. In the "Extra Properties" section, select **listclass**.
2. در بخش "ویژگی‌های اضافی"، **listclass**. را انتخاب کنید
3. Enter your CSS class name (e.g., `highlight-row`).
3. نام کلاس CSS خود را وارد کنید (برای.مثال.، `highlight-row`).

This property adds that class dynamically to the HTML output of the list view.
این ویژگی آن کلاس را به‌صورت پویا به خروجی HTML ویوی لیست اضافه می‌کند.

---

## 6. Escape Option
## ۶. گزینه Escape

[00:07:19](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m19s)

By default, JCB escapes field values to prevent unwanted HTML rendering. However, if you intentionally want HTML elements (like `<span>` or `<div>`) in your field output, set **Escape** to `false`.
به‌طور پیش‌فرض، JCB مقادیر فیلد را Escape می‌کند تا از نمایش ناخواسته HTML جلوگیری شود. بااین‌حال، اگر عمداً می‌خواهید عناصر HTML (مانند `<span>` یا `<div>`) در خروجی فیلد شما نمایش داده شوند، **Escape** را روی `false`. تنظیم کنید

**Use Case Example:**
When you want to display formatted text or icons in a list view without it being stripped out.
**نمونه مورد استفاده:**
وقتی می‌خواهید متن قالب‌بندی‌شده یا آیکون‌ها را در ویوی لیست نمایش دهید بدون اینکه حذف شوند.

---

## 7. Display Option
## ۷. گزینه نمایش

[00:08:06](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m06s)

The **Display Option** controls when and where fields appear in your component configuration.
For example, fields can be set to display:
**گزینه نمایش** تعیین می‌کند فیلدها چه زمانی و کجا در پیکربندی کامپوننت شما ظاهر شوند.
برای مثال، می‌توان تنظیم کرد فیلدها نمایش داده شوند:

* In the **Component Options** area.
* در بخش **گزینه‌های کامپوننت**.
* Within **Menu Item configuration panels**.
* در پنل‌های پیکربندی **آیتم منو**.

This makes it easy to manage component behavior across different interface areas.
Additional documentation for this feature is planned in future updates.
این کار مدیریت رفتار کامپوننت را در بخش‌های مختلف رابط کاربری آسان می‌کند.
مستندات بیشتر برای این قابلیت در به‌روزرسانی‌های آینده برنامه‌ریزی شده است.

---

## 8. Validate Option
## ۸. اعتبارسنجی گزینه

[00:08:53](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m53s)

Not all field types come with built-in validation. The **Validate Option** allows you to define a validation rule for any field.
همهٔ نوع‌های فیلد اعتبارسنجی داخلی ندارند- .گزینهٔ **Validate Option** به شما امکان می‌دهد برای هر فیلدی یک قانون اعتبارسنجی تعریف کنید.

If the selected field type already supports validation, it's better to use its native property. Otherwise, this extra property ensures your data integrity by applying a custom rule.
اگر نوع فیلد انتخاب‌شده از قبل از اعتبارسنجی پشتیبانی می‌کند، بهتر است از ویژگی بومی آن استفاده کنید' در غیر این صورت.، این ویژگی اضافی با اعمال یک قاعده سفارشی یکپارچگی داده‌های شما را تضمین می‌کند.

---

## 9. Field Restoration and Default Management
## ۹. بازیابی فیلد و مدیریت پیش‌فرض

[00:10:00](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h10m00s)

One of the most user-friendly additions is the **auto-restore feature**.
If you modify or remove a property and decide to revert it, JCB restores the previous or default value automatically.
یکی از افزوده‌های کاربر-پسند قابلیت **بازیابی خودکار- است**.
اگر ویژگی‌ای را تغییر دهید یا حذف کنید و تصمیم بگیرید آن را بازگردانید، JCB مقدار قبلی یا پیش‌فرض را به‌طور خودکار بازیابی می‌کند.

This ensures you never lose your work by mistake - even when experimenting with different settings.
این تضمین می‌کند که حتی هنگام آزمایش تنظیمات مختلف هرگز کارتان را سهواً از دست ندهید- .

**Example Workflow:**
**گردش کار نمونه:**

1. Add or modify a property.
1. افزودن یا ویرایش یک ویژگی.
2. Change your mind and click to restore.
2. نظرتان را عوض کردید برای بازگردانی کلیک کنید.
3. JCB reinstates the original value instantly.
3. JCB فوراً مقدار اصلی را بازمی‌گرداند.

---

## 10. Summary and Best Practices
## ۱۰. خلاصه و بهترین روش‌ها

[00:12:02](https://www.youtube.com/watch?v=26x_Sc8jbp8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m02s)

The new Fields Area in JCB simplifies the process of building and managing fields, making it more intuitive and less error-prone.
ناحیه جدید فیلدها در JCB فرایند ساخت و مدیریت فیلدها را ساده‌تر می‌کند، و آن را شهودی‌تر و کم‌خطاتر می‌سازد-.

**Key Takeaways:**
**نکات کلیدی:**

* XML editing is no longer required - use structured sub-forms instead.
* دیگر نیازی به ویرایش XML نیست - به‌جای آن از زیر-فرم‌های ساختاریافته استفاده کنید.
* Mandatory values are auto-validated during compilation.
* مقادیر الزامی هنگام کامپایل به‌صورت خودکار-اعتبارسنجی می‌شوند.
* Custom field PHP code is clearly organized.
* کد PHP فیلد سفارشی به‌وضوح سازمان‌دهی شده است.
* Extra options (`listclass`, `escape`, `display`, `validate`) enhance flexibility.
* گزینه‌های بیشتر (`listclass`، `escape`، `display`، `validate`) انعطاف‌پذیری را افزایش می‌دهند.
* Field properties can be safely reverted anytime.
* ویژگی‌های فیلد را می‌توان در هر زمان با خیال راحت بازگرداند.

Overall, this improvement makes field creation in JCB faster, safer, and much easier for both beginners and advanced developers.
در مجموع، این بهبود ایجاد فیلد در JCB را سریع‌تر، ایمن‌تر، و برای توسعه‌دهندگان مبتدی و پیشرفته بسیار آسان‌تر می‌کند.

---
