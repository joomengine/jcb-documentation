# Adding Helper Structures to Any JCB Component
# افزودن ساختارهای هلپر به هر کامپوننت JCB

This guide walks you through the process of integrating **Helper Structures**-such as help documentation-into any Joomla Component Builder (JCB) component.
It is based on the official tutorial video *"Adding Helper Structures to Any JCB Component"* and expanded for clarity, accuracy, and completeness.
این راهنما شما را با فرایند یکپارچه‌سازی **ساختارهای هلپر**-مانند مستندات راهنما-در هر کامپوننت جوملا کامپوننت بیلدر (JCB) آشنا می‌کند.
این راهنما بر اساس ویدیوی آموزشی رسمی *"افزودن ساختارهای هلپر به هر کامپوننت JCB"* است و برای شفافیت، دقت، و کامل بودن گسترش یافته است.

---

## 1. Introduction to Helper Structures
## ۱. معرفی ساختارهای هلپر

**[00:00:00](https://www.youtube.com/watch?v=nw9YPu9emws&t=0s)**

A question arose about how to integrate a **Help Menu** into JCB components. JCB includes a **Help Document** area that allows developers to provide documentation and contextual assistance within their components.
پرسشی دربارهٔ نحوهٔ ادغام **منوی راهنما** در کامپوننت‌های JCB مطرح شد. JCB شامل بخشی برای **سند راهنما** است که به توسعه‌دهندگان امکان می‌دهد مستندات و راهنمایی متنی را در کامپوننت‌های خود ارائه کنند.

Although time did not allow for an in-depth expansion of this feature in the video, the **Help Document system** can be easily added to any JCB component through a helper structure.
اگرچه زمان برای شرح-مفصل این قابلیت در ویدیو کافی نبود، سیستم **سند راهنما** را می‌توان به‌راحتی از طریق یک ساختار هلپر به هر کامپوننت JCB اضافه کرد.

---

## 2. Obtaining the Sermon Distributor Package
## ۲. دریافت بستهٔ Sermon Distributor

**[00:00:39](https://www.youtube.com/watch?v=nw9YPu9emws&t=39s)**

To follow along with this demonstration, the **Sermon Distributor Package** is required.
This package includes preconfigured structures, such as the **Help Document Admin View**, which can be imported into any component.
برای همراهی با این نمایش، بستهٔ **توزیع موعظه** لازم است.
این بسته شامل ساختارهای ازپیش‌پیکربندی‌شده است، مانند **ویوی ادمین سند راهنما**، که می‌توان آن را به هر کامپوننتی وارد کرد.

1. Visit the VDM.io GitHub repository:
   `https://github.com/vdm-io/JCB-Packages`
1. از مخزن GitHub وب‌سایت VDM.io دیدن کنید:
   `https://github.com/vdm-io/JCB-Packages`
2. Locate the **Sermon Distributor** package.
2. بستهٔ **Sermon Distributor** را پیدا کنید.
3. Purchase the activation key from [http://vdm.bz/jcb-packages](http://vdm.bz/jcb-packages).
3. کلید فعال‌سازی را از [http://vdm.bz/jcb-packages](http://vdm.bz/jcb-packages) خریداری کنید.

Once installed, all necessary data and instructions are included in the package documentation.
پس از نصب، همهٔ داده‌ها و دستورالعمل‌های لازم در مستندات بسته گنجانده شده‌اند.

---

## 3. Adding the Help Document Admin View
## ۳. افزودن ویوی ادمین سند راهنما

**[00:02:48](https://www.youtube.com/watch?v=nw9YPu9emws&t=168s)**

1. Open your demo component in JCB.
   For example: `com_demo`.
1. کامپوننت نمایشی خود را در JCB باز کنید.
   برای مثال: `com_demo`.
2. Go to **Admin Views** and click **+** to create a new view.
2. به **ویوهای ادمین** بروید و برای ایجاد یک ویوی جدید روی **+** کلیک کنید.
3. Name the view **Help Document**.
3. نام ویو را **سند راهنما** بگذارید.
4. Assign the **Support** icon.
4. آیکون **پشتیبانی** را اختصاص دهید.
5. Configure the following options:
5. گزینه‌های زیر را پیکربندی کنید:

   * **Metadata:** *Not required*
   * **فراداده:** *لازم نیست*
   * **Access:** *Not used*
   * **دسترسی:** *استفاده نمی‌شود*
   * **Import:** *Optional*
   * **واردکردن:** *اختیاری*
   * **Frontend Editing:** *Disabled*
   * **ویرایش فرانت‌اند:** *غیرفعال*
   * **Menu Position:** *Second position (optional)*
   * **موقعیت منو:** *موقعیت دوم (اختیاری)*

> **Tip:** If tick-box issues appear (fields not showing correctly), simply close and reopen the form.
> JCB is phasing out repeatable fields in favor of **subforms**, which provide better flexibility and database consistency.
> **نکته:** اگر مشکلات -چک‌باکس( ظاهر شد )فیلدها درست نمایش داده نمی‌شوند،. فقط فرم را ببندید و دوباره باز کنید
> JCB در حال کنار گذاشتن فیلدهای تکرارپذیر و جایگزینی آن‌ها با **زیر‌فرم‌ها**، است که انعطاف‌پذیری و سازگاری دیتابیس بهتری فراهم می‌کنند.

Save and close the new Admin View.
ویوی ادمین جدید را ذخیره و ببندید.

---

## 4. Compiling and Installing the Updated Component
## ۴. کامپایل و نصب کامپوننت به‌روزشده

**[00:04:52](https://www.youtube.com/watch?v=nw9YPu9emws&t=292s)**

1. Navigate to **Compiler**.
1. به **کامپایلر** بروید.
2. Compile your demo component (`com_demo`).
2. کامپوننت نمایشی خود را کامپایل کنید (`com_demo`).
3. Install the newly compiled ZIP file through Joomla's **Extension Manager**.
3. فایل ZIP تازه کامپایل‌شده را از طریق 's **Extension Manager**. جوملا نصب کنید

> Ensure that the component is **not already installed** before compiling; otherwise, database conflicts may occur.
> پیش از کامپایل مطمئن شوید که کامپوننت **از قبل نصب نشده باشد**; در غیر این صورت، ممکن است تداخل دیتابیس رخ دهد.

After installation, open the Demo Component and verify that a new **Help Documents** area has been added.
پس از نصب، کامپوننت نمایشی را باز کنید و بررسی کنید که بخش جدیدی با عنوان **اسناد راهنما** اضافه شده باشد.

---

## 5. Creating a New Help Document
## ۵. ایجاد یک سند راهنمای جدید

**[00:05:43](https://www.youtube.com/watch?v=nw9YPu9emws&t=343s)**

1. Go to **Help Documents** and click **New**.
1. به **اسناد راهنما** بروید و روی **جدید** کلیک کنید.
2. Set the **Target Group** to *All*.
2. **گروه هدف** را روی *همه* تنظیم کنید.
3. Under **Location**, select an Admin Area view (e.g., Dashboard or Looks).
3. در بخش **مکان**، یک ویوی ناحیه ادمین انتخاب کنید (مثلاً..، داشبورد یا ظاهر).
4. Provide a **Title** and select the **Type of Help**.
4. یک **عنوان** وارد کنید و **نوع راهنما** را انتخاب کنید.

### Help Types
### انواع راهنما

#### a. External URL
#### a. نشانی اینترنتی خارجی

**[00:06:41](https://www.youtube.com/watch?v=nw9YPu9emws&t=401s)**
Use this when distributing a component publicly.
This links the help content to an **external page** (such as documentation or video tutorials) that can be updated without shipping a new component version.
**[00:06:41](https://www.youtube.com/watch?v=nw9YPu9emws&t=401s)**
هنگام انتشار عمومی یک کامپوننت از این گزینه استفاده کنید.
این گزینه محتوای راهنما را به یک **صفحهٔ خارجی** (مانند مستندات یا آموزش‌های ویدیویی) پیوند می‌دهد که بدون انتشار نسخهٔ جدیدی از کامپوننت قابل به‌روزرسانی است.

#### b. Text
#### b. متن

**[00:07:20](https://www.youtube.com/watch?v=nw9YPu9emws&t=440s)**
For simple, internal help content, choose **Text** and enter the instructions directly.
Example:
**[00:07:20](https://www.youtube.com/watch?v=nw9YPu9emws&t=440s)**
برای محتوای راهنمای داخلی ساده، گزینهٔ ، را انتخاب کنید **Text** و دستورالعمل‌ها را مستقیماً وارد کنید.
مثال:

> "This is the help you need."
> "این راهنمای موردنیاز شماست."

Save and close the record.
رکورد را ذخیره و ببندید.

Once saved, the targeted view (e.g., **Looks**) will display a new **Help** button, which opens the content or link in a modal.
پس از ذخیره، ویوی هدف (e.g.، **Looks**) یک دکمهٔ جدید **Help** را نمایش می‌دهد، که محتوا یا پیوند را در یک پنجرهٔ مودال باز می‌کند.

---

## 6. Targeting Additional Views
## ۶. هدف‌گیری ویوهای بیشتر

**[00:08:32](https://www.youtube.com/watch?v=nw9YPu9emws&t=512s)**

You can target either:
می‌توانید موارد زیر را هدف بگیرید:

* **List views** (plural, e.g., Looks)
* **ویوهای لیست** (جمع، e.g.، Looks)
* **Edit views** (singular, e.g., Look)
* **ویوهای ویرایش** (مفرد، e.g.، Look)
* **Frontend views** (site area)
* **ویوهای فرانت‌اند** (ناحیهٔ سایت)

Each can have unique help content linked to different URLs or text.
هرکدام می‌توانند محتوای راهنمای منحصربه‌فردی داشته باشند که به نشانی‌های اینترنتی یا متن‌های متفاوت پیوند دارد.

---

## 7. Linking Help Documents to Database Tables
## ۷. پیوند دادن اسناد راهنما به جدول‌های دیتابیس

**[00:09:36](https://www.youtube.com/watch?v=nw9YPu9emws&t=576s)**

To ship your component with built-in help content:
برای انتشار کامپوننت خود همراه با محتوای راهنمای داخلی-:

1. Go to **Admin Views → Help Document**.
1. به **ویوهای ادمین → سند راهنما** بروید.
2. Assign a **System Name**, e.g., `demo_help_document`.
2. یک **نام سیستمی**، e.g.، `demo_help_document`. تعیین کنید
3. Add a **MySQL Table Link**:
3. یک **پیوند به جدول MySQL** اضافه کنید:

   * Enable *Linked to MySQL Table*: Yes
   * *پیوند به جدول MySQL*: بله را فعال کنید
   * Choose Source: *Table*
   * منبع را انتخاب کنید: *جدول*
   * Select `demo_help_document`
   * `demo_help_document` را انتخاب کنید
   * Remove unnecessary fields (as demonstrated in the video).
   * فیلدهای غیرضروری را حذف کنید (همان‌طور که در ویدئو نشان داده شده است).

Save and close.
ذخیره کنید و ببندید.

> **Important:** Always compile the component **before uninstalling** the local version.
> **مهم:** همیشه کامپوننت را **پیش از حذف نصب** نسخه محلی کامپایل کنید.

---

## 8. Understanding the SQL Insert Process
## ۸. درک فرایند درج SQL

**[00:11:57](https://www.youtube.com/watch?v=nw9YPu9emws&t=717s)**

When you compile the component:
هنگامی که کامپوننت را کامپایل می‌کنید:

* The file `install.mysql.utf8.sql` will automatically include:
* فایل `install.mysql.utf8.sql` به‌طور خودکار شامل موارد زیر خواهد بود:

  * Table creation code
  * کد ایجاد جدول
  * `INSERT` statements for the default Help Document records
  * دستورهای `INSERT` برای رکوردهای پیش‌فرض سند راهنما

This means that help data (like links and text) will be added to the database upon component installation.
این یعنی داده‌های راهنما (مانند پیوندها و متن) هنگام نصب کامپوننت به دیتابیس افزوده می‌شوند.

> Note: These inserts are **not included in update files**.
> For updates, use **custom scripting** in the JCB PHP tab under *Install / Update / Uninstall Events* to reinsert data.
> توجه: این داده‌های درج‌شده **در فایل‌های به‌روزرسانی گنجانده نمی‌شوند**.
> برای به‌روزرسانی‌ها، از **اسکریپت‌نویسی سفارشی** در زبانه PHP جوملا کامپوننت بیلدر JCB در بخش *Install / Update / Uninstall Events* استفاده کنید تا داده‌ها دوباره درج شوند.

---

## 9. Handling Missing Linked Tables
## ۹. رسیدگی به جدول‌های پیوندیِ مفقود

**[00:13:48](https://www.youtube.com/watch?v=nw9YPu9emws&t=828s)**

If you uninstall the component and then attempt to recompile it, you may encounter the error:
اگر کامپوننت را حذف نصب کنید و سپس تلاش کنید آن را دوباره کامپایل کنید، ممکن است با این خطا مواجه شوید:

> `An error has occurred: Table 'demo.#_demo_help_document' doesn't exist`

This happens because the linked table no longer exists.
To resolve this:
این اتفاق به این دلیل رخ می‌دهد که جدول پیوندشده دیگر وجود ندارد.
برای رفع این مشکل:

1. Return to the **Admin View**.
1. به **ویوی مدیریتی** برگردید.
2. Change the MySQL Source from **Table** to **Dump**.
2. منبع MySQL را از **Table** به **Dump** تغییر دهید.
3. Copy the SQL from your dump file and paste it into the MySQL field.
3. SQL را از فایل Dump خود کپی کنید و در فیلد MySQL جای‌گذاری کنید.

Now you can compile the component successfully even if it is uninstalled.
اکنون می‌توانید کامپوننت را با موفقیت کامپایل کنید حتی اگر نصب نشده باشد.

---

## 10. Verifying the Dump File
## ۱۰. بررسی فایل Dump

**[00:16:04](https://www.youtube.com/watch?v=nw9YPu9emws&t=964s)**

After recompiling, open the new ZIP file and check the `install.mysql.utf8.sql` file.
You'll see that your **Dump Data** has been properly inserted, confirming that the Help Document data is now hardcoded into the install script.
پس از کامپایل مجدد، فایل ZIP جدید را باز کنید و فایل `install.mysql.utf8.sql` را بررسی کنید.
خواهید' دید که **Dump Data** شما به‌درستی درج شده است، و تأیید می‌کند که داده‌های سند راهنما اکنون در اسکریپت نصب به‌صورت ثابت کدنویسی شده‌اند.

---

## 11. About the Sermon Distributor Helper Script
## ۱۱. درباره اسکریپت هلپر Sermon Distributor

**[00:16:45](https://www.youtube.com/watch?v=nw9YPu9emws&t=1005s)**

You can create your own Help Document structure from scratch without purchasing the Sermon Distributor package.
However, that package includes **custom PHP scripting** that automates adaptation of the help structure for any component - a good reference for advanced users.
می‌توانید ساختار سند راهنمای خود را از ابتدا و بدون خرید بسته Sermon Distributor ایجاد کنید.
بااین‌حال، آن بسته شامل **اسکریپت‌نویسی PHP سفارشی** است که تطبیق ساختار راهنما را برای هر کامپوننت خودکار می‌کند - مرجعی مناسب برای کاربران پیشرفته.

---

## 12. How JCB Detects Help Documents
## ۱۲. نحوه شناسایی اسناد راهنما توسط JCB

**[00:17:51](https://www.youtube.com/watch?v=nw9YPu9emws&t=1071s)**

When JCB detects that a view is a **Help Document** and the appropriate fields are set, it automatically:
وقتی JCB تشخیص می‌دهد که یک ویو **سند راهنما** است و فیلدهای مناسب تنظیم شده‌اند، به‌طور خودکار:

* Builds the front-end and back-end behaviors
* رفتارهای سمت-کاربر و سمت-سرور را می‌سازد
* Integrates the contextual help buttons
* دکمه‌های راهنمای زمینه‌ای را ادغام می‌کند
* Supports dynamic linking between admin and site views
* از پیونددهی پویا بین ویوهای ادمین و سایت پشتیبانی می‌کند

This allows users of your component to modify or extend help content according to their needs.
این امکان را به کاربران کامپوننت شما می‌دهد تا محتوای راهنما را مطابق نیازهای خود تغییر دهند یا گسترش دهند.

---

## 13. Summary
## ۱۳. خلاصه

**[00:18:59](https://www.youtube.com/watch?v=nw9YPu9emws&t=1139s)**

You have now learned how to:
اکنون یاد گرفته‌اید که چگونه:

1. Add a **Help Document Admin View** to any component.
1. یک **ویوی ادمین سند راهنما** به هر کامپوننت اضافه کنید.
2. Configure and target help entries to specific views.
2. مدخل‌های راهنما را پیکربندی کنید و به ویوهای مشخص اختصاص دهید.
3. Link help data to your component's database.
3. داده‌های راهنما را به پایگاه داده' کامپوننت خود پیوند دهید.
4. Use **Dump** mode to preserve data for compilation.
4. برای حفظ داده‌ها جهت کامپایل از حالت **Dump** استفاده کنید.
5. Understand how JCB auto-detects and integrates help structures.
5. نحوه شناسایی و ادغام خودکار ساختارهای راهنما توسط JCB را درک کنید-.

This process makes your components more **user-friendly** and **self-documented**, reducing support requests and improving the user experience.
این فرایند کامپوننت‌های شما را کاربر**پسندتر- می‌کند** و **مستندات-خودکار**، می‌شود درخواست‌های پشتیبانی را کاهش می‌دهد و تجربه کاربری را بهبود می‌بخشد.

---
