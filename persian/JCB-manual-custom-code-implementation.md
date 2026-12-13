# JCB Manual Custom Code
# کد سفارشی در راهنمای JCB

[00:00:01](https://www.youtube.com/watch?v=KiAtJawZ3oo&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m01s)
(_Click on these time links to see Youtube video_)
(_برای دیدن ویدیوی یوتیوب روی این پیوندهای زمانی کلیک کنید_)

## 1. Introduction
## ۱. معرفی

**[00:00:01](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h00m01s)**

The *Automatic Import of Custom Code* is one of JCB's most innovative features, designed to make managing and reusing custom code across your component easy and efficient.
*واردسازی خودکار کد سفارشی* یکی از نوآورانه‌ترین قابلیت‌های JCB' است، که برای آسان و کارآمد کردن مدیریت و استفادهٔ مجدد از کد سفارشی در کامپوننت شما طراحی شده است.

When enabled, this feature allows JCB to automatically detect and extract custom scripts that you've added directly into your compiled component (inside your Joomla installation), and import those scripts back into the JCB database on the next compilation.
هنگامی که فعال باشد، این قابلیت به JCB امکان می‌دهد اسکریپت‌های سفارشی‌ای را که' مستقیماً به کامپوننت کامپایل‌شدهٔ خود اضافه کرده‌اید (درون نصب جوملای شما)، به‌طور خودکار شناسایی و استخراج کند و در کامپایل بعدی آن اسکریپت‌ها را دوباره به دیتابیس JCB وارد کند.

This ensures that any manual edits you've made to your installed component's codebase are preserved and synchronized with your JCB component data.
این اطمینان می‌دهد که هرگونه ویرایش دستی‌ای که' در کدبیس کامپوننت نصب‌شدهٔ خود انجام داده‌اید' حفظ و با داده‌های کامپوننت JCB شما همگام‌سازی می‌شود.

---

## 2. How the Automatic Code Import Works
## ۲. نحوهٔ کار واردکردن خودکار کد

**[00:00:52](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h00m52s)**

Originally, this feature aimed to let you modify generated component code directly inside Joomla, then recompile in JCB without losing those edits.
در ابتدا، هدف این قابلیت این بود که بتوانید کد کامپوننت تولیدشده را مستقیماً در جوملا تغییر دهید و سپس بدون از دست دادن این ویرایش‌ها، آن را در JCB دوباره کامپایل کنید.

However, it evolved into two complementary systems:
بااین‌حال، این قابلیت به دو سیستم مکمل تبدیل شد:

1. **Automatic code synchronization using hash references**.
1. **همگام‌سازی خودکار کد با استفاده از ارجاع‌های هش**.
2. **Manual code management through JCB placeholders**.
2. **مدیریت دستی کد از طریق پلیس هولدرهای JCB**.

---

### 2.1 Why Line Numbers Aren't Used
### ۲.۱ چرا از شمارهٔ خطوط استفاده نمی‌شود'

**[00:01:43](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h01m43s)**

JCB does **not** rely on line numbers to locate where your custom code should be inserted. Since line numbers shift as code changes, this would cause insertions or overwrites in incorrect positions.
JCB برای یافتن محل درج کد سفارشی شما از شمارهٔ خط استفاده **نمی‌کند**. از آنجا که شماره‌های خط با تغییر کد جابه‌جا می‌شوند، این کار باعث درج یا بازنویسی در موقعیت‌های نادرست می‌شود.

Instead, JCB uses **hash-based fingerprints**:
در عوض، JCB از اثرانگشت‌های مبتنی بر **hash-**: استفاده می‌کند

* A hash is calculated from several lines **above and below** your custom code block.
* هشی از چند خط **پیش و پس از** بلوک کد سفارشی شما محاسبه می‌شود.
* This provides a stable, context-aware reference even if the file structure changes.
* این کار ارجاعی پایدار و، آگاه از- بافت فراهم می‌کند حتی اگر ساختار فایل تغییر کند.

**[00:02:50](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h02m50s)**
The number of surrounding lines used for this fingerprint may vary but typically ranges from **6 to 10 lines** for stability.
**[00:02:50](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h02m50s)**
تعداد خطوط پیرامونی مورداستفاده برای این اثر انگشت ممکن است متفاوت باشد اما معمولاً برای پایداری بین **6 تا 10 خط** است.

---

## 3. Updating Code from JCB in the Editor
## ۳. به‌روزرسانی کد از JCB در ویرایشگر

**[00:03:01](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h03m01s)**

Inside JCB's compiler system, the function responsible for scanning and syncing custom code is:
در سیستم کامپایلر JCB'، تابعی که مسئول اسکن و همگام‌سازی کد سفارشی است عبارت است از:

```php
searchfilecontent()
```

This function is part of the **Aget** compiler file. It:
این تابع بخشی از فایل کامپایلر **Aget** است. این تابع:

* Reads your component's PHP or JavaScript source files.
* فایل‌های منبع PHP یا جاوااسکریپت کامپوننت شما را می‌خواند'.
* Detects placeholder tags.
* برچسب‌های پلیس هولدر را شناسایی می‌کند.
* Collects the lines between those placeholders.
* خطوط بین آن پلیس هولدرها را جمع‌آوری می‌کند.
* Stores that code in JCB's database for reuse during recompilation.
* آن کد را در دیتابیس JCB' ذخیره می‌کند تا هنگام کامپایل مجدد استفاده شود.

**[00:04:27](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h04m27s)**
To prevent excessive memory usage, JCB ensures that the fingerprint array never exceeds 10 lines.
**[00:04:27](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h04m27s)**
برای جلوگیری از مصرف بیش‌ازحد حافظه، JCB تضمین می‌کند که آرایهٔ اثر انگشت هرگز از 10 خط بیشتر نشود.

---

## 4. Insert and Replace Placeholders
## ۴. پلیس هولدرهای درج و جایگزینی

**[00:05:43](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h05m43s)**

JCB uses **placeholders** in code to determine where custom code is inserted or replaced.
JCB از **پلیس هولدرها** در کد استفاده می‌کند تا تعیین کند کد سفارشی در کجا درج یا جایگزین شود.

Two placeholder types are available:
دو نوع پلیس هولدر در دسترس است:

### Insert Placeholder
### پلیس هولدر درج

```php
///***[INSERT<>$$$$]***///
Your custom code here
///***[INSERT<>$$$$]***///
```

### Replace Placeholder
### پلیس هولدر جایگزینی

```php
///***[REPLACE<>$$$$]***///
Code to replace
///***[REPLACE<>$$$$]***///
```

**[00:07:25](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h07m25s)**
After compilation:
**[00:07:25](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h07m25s)**
پس از کامپایل:

* `INSERT<>` becomes `INSERTED$$$`
* `INSERT<>` به `INSERTED$$$` تبدیل می‌شود
* `REPLACE<>` becomes `REPLACED$$$`
* `REPLACE<>` به `REPLACED$$$` تبدیل می‌شود

This indicates the code has been imported successfully.
این نشان می‌دهد که کد با موفقیت وارد شده است.

---

### Important Note
### نکتهٔ مهم

**[00:08:49](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h08m49s)**
Do **not** modify the numerical ID following a placeholder. This number identifies the database entry of your stored code. Changing it will cause JCB to lose track of that custom script.
**[00:08:49](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h08m49s)**
شناسهٔ عددی پس از یک پلیس هولدر را **تغییر ندهید**. این عدد ورودی دیتابیسِ کد ذخیره‌شدهٔ شما را مشخص می‌کند. تغییر آن باعث می‌شود JCB رد آن اسکریپت سفارشی را گم کند.

To re-trigger updates manually, **add the diamond symbol (<>)** back into your placeholder - this signals to JCB that the code block has been modified and must be reimported on the next compilation.
برای فعال‌کردن دوبارهٔ به‌روزرسانی‌ها به‌صورت دستی، **نماد لوزی (<>) را اضافه کنید** و دوباره آن را در پلیس هولدر خود قرار دهید - این به JCB نشان می‌دهد که بلوک کد تغییر کرده است و باید در کامپایل بعدی دوباره وارد شود.

---

## 5. JCB Manual Custom Code Option
## ۵. گزینهٔ کد سفارشی دستی JCB

**[00:11:52](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h11m52s)**

Alongside hash automation, JCB provides a **Manual Mode** for custom code management.
This option allows developers to define reusable custom code snippets within JCB itself, assign placeholders, and dynamically inject values during compilation.
در کنار خودکارسازی مبتنی بر هش، JCB یک **حالت دستی** برای مدیریت کد سفارشی فراهم می‌کند.
این گزینه به توسعه‌دهندگان اجازه می‌دهد قطعه‌کدهای سفارشیِ قابل‌استفادهٔ مجدد را در خود JCB تعریف کنند، پلیس هولدرها را اختصاص دهند و هنگام کامپایل، مقادیر را به‌صورت پویا درج کنند.

---

### 5.1 Creating a Manual Custom Code
### ۵.۱ ایجاد کد سفارشی دستی

**[00:12:47](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h12m47s)**

1. Open the **Custom Code** section in JCB.
1. بخش **کد سفارشی Custom Code** را در JCB باز کنید.
2. Create a new custom script and select **"JCB Manual"** as the method.
2. یک اسکریپت سفارشی جدید ایجاد کنید و **"JCB Manual"** را به‌عنوان روش انتخاب کنید.
3. Copy the provided **placeholder**, for example:
3. **پلیس هولدر** ارائه‌شده را کپی کنید، برای مثال:

   ```
   [CUSTOMCODE=myReusableBlock]
   ```

   > 📌 **Legacy note:** older videos and exports may still show the rounded placeholder syntax `(((customcode)))`. JCB now standardises on the square-bracket `[CUSTOMCODE=...]` format so that argument passing is explicit.
   > 📌 **یادداشت قدیمی:** ویدیوها و خروجی‌های قدیمی‌تر ممکن است همچنان نحو پلیس هولدر گرد را نشان دهند `(((customcode)))`. JCB اکنون از قالب کروشه-مربع `[CUSTOMCODE=...]` استفاده می‌کند تا ارسال آرگومان‌ها صریح باشد.

4. Paste this placeholder into your **field**, **view**, or **layout** where the code should appear. You can embed manual custom codes in any PHP, XML, HTML, or JavaScript block that JCB renders.
4. این پلیس هولدر را در ویوی **فیلد**، **ویو**، یا **لایه** که کد باید در آن ظاهر شود جای‌گذاری کنید. می‌توانید کدهای سفارشی دستی را در هر بلوک PHP، XML، HTML، یا جاوااسکریپتی که JCB رندر می‌کند جاسازی کنید.

---

### 5.2 Example: Reusable JavaScript Code
### ۵.۲ مثال: کد جاوااسکریپت قابل استفاده مجدد

**[00:13:52](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h13m52s)**

Let's say you have a drag-and-drop field for uploading images, containing JavaScript for UI behavior. Instead of duplicating the script across multiple fields, you can:
فرض کنید فیلدی برای بارگذاری تصاویر با قابلیت کشیدن'و-رهاکردن- دارید، که حاوی جاوااسکریپت برای رفتار رابط کاربری است. به‌جای تکرار اسکریپت در چندین فیلد، می‌توانید:

* Move the script to JCB's Custom Code area.
* اسکریپت را به بخش کد سفارشی Custom Code' جوملا کامپوننت بیلدر. منتقل کنید
* Replace dynamic text like `image`, `teaser`, etc., with **arg placeholders**.
* متن‌های پویا مانند `image`، `teaser`، و غیره.، را با **جای‌نگهدارهای arg**. جایگزین کنید
* Insert the placeholder wherever needed, for example `[CUSTOMCODE=myReusableBlock]` or `[CUSTOMCODE=myReusableBlock+image,image,teaser]` when passing arguments.
* پلیس هولدر را هرجا لازم است درج کنید، برای مثال `[CUSTOMCODE=myReusableBlock]` یا `[CUSTOMCODE=myReusableBlock+image,image,teaser]` هنگام ارسال آرگومان‌ها.

---

### 5.3 Using ARG Placeholders
### ۵.۳ استفاده از پلیس هولدرهای ARG

**[00:15:19](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h15m19s)**

Custom code can include **arg values**, acting as variables passed during compilation.
کد سفارشی می‌تواند شامل مقادیر آرگومان**arg values**، باشد که هنگام کامپایل به‌عنوان متغیر ارسال می‌شوند.

Example placeholder usage:
نمونه استفاده از پلیس هولدر:

```text
[CUSTOMCODE=myReusableBlock+image,image,teaser]
```

Inside your script, reference the values with zero-based placeholders:
درون اسکریپت‌تان، به مقادیر با استفاده از پلیس‌هولدرهای مبتنی بر صفر- ارجاع دهید:

```php
[[[arg0]]] // image
[[[arg1]]] // image
[[[arg2]]] // teaser
```

If you need to include reserved characters such as commas or plus signs in the arguments, encode them as HTML entities (`&#44;`, `&#43;`, `&#61;`, etc.) before compiling.
اگر لازم است نویسه‌های رزروشده‌ای مانند ویرگول یا علامت‌های به‌علاوه را در آرگومان‌ها بگنجانید، پیش از کامپایل آن‌ها را به‌صورت موجودیت‌های HTML (`&#44;`، `&#43;`، `&#61;`، etc.) رمزگذاری کنید.

**Rules for ARG placeholders:**
**قواعد پلیس هولدرهای ARG:**

* Encode reserved characters (`[`, `]`, `,`, `+`, `=`) using HTML entities before passing them as arguments.
* پیش از ارسال نویسه‌های رزروشده (`[`، `]`، `,`، `+`، `=`) به‌عنوان آرگومان آن‌ها را با استفاده از موجودیت‌های HTML کدگذاری کنید.
* You can include `$` if needed.
* در صورت نیاز می‌توانید `$` را بگنجانید.
* The number of arguments must **match** the number of placeholders in the code.
* تعداد آرگومان‌ها باید با تعداد پلیس هولدرهای موجود در کد **مطابقت داشته باشد**.

---

## 6. Editor Changes vs Custom Code Updates
## ۶. تغییرات ویرایشگر در برابر به‌روزرسانی‌های کد سفارشی

**[00:18:39](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h18m39s)**

* **Static custom code** (no arguments): can be edited directly in the Joomla editor, and JCB will reimport those changes.
* **کد سفارشی ثابت** (بدون آرگومان): را می‌توان مستقیماً در ویرایشگر جوملا ویرایش کرد، و JCB این تغییرات را دوباره وارد می‌کند.
* **Dynamic code** (with ARG placeholders): cannot yet sync external edits back into JCB automatically.
* **کد پویا** (با پلیس هولدرهای ARG): هنوز نمی‌تواند ویرایش‌های خارجی را به‌طور خودکار با JCB همگام‌سازی کند.

To ensure stability, JCB currently avoids reimporting changes from external edits when ARGs are used, as the values may vary across multiple usage points.
برای اطمینان از پایداری، JCB در حال حاضر هنگام استفاده از ARGها از وارد کردن دوباره تغییرات ناشی از ویرایش‌های خارجی جلوگیری می‌کند، زیرا مقادیر ممکن است در نقاط استفاده مختلف متفاوت باشند.

**[00:22:22](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h22m22s)**
Future updates aim to unify both systems - allowing JCB to reimport dynamic code changes from the editor safely.
**[00:22:22](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h22m22s)**
به‌روزرسانی‌های آینده با هدف یکپارچه‌سازی هر دو سیستم انجام می‌شوند - تا JCB بتواند تغییرات کد پویا را با اطمینان از ویرایشگر دوباره وارد کند.

---

## 7. Component and View Placeholders
## ۷. پلیس هولدرهای کامپوننت و ویو

**[00:23:43](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h23m43s)**

Additional placeholders for dynamic naming include:
پلیس هولدرهای اضافی برای نام‌گذاری پویا عبارت‌اند از:

* `(((view)))` → replaced with the current view name (lowercase).
* `(((view)))` → با نام ویوی فعلی (با حروف کوچک) جایگزین می‌شود.
* `[[[Component]]]` → replaced with your component's name (uppercase).
* `[[[Component]]]` → با نام کامپوننت شما's name (uppercase).

Example use case:
مورد استفاده نمونه:

```js
console.log('Loaded view: (((view))) for [[[Component]]]');
```

On compilation, JCB replaces these automatically based on the context.
هنگام کامپایل، JCB این موارد را به‌طور خودکار بر اساس زمینه جایگزین می‌کند.

---

## 8. Compilation and Testing
## ۸. کامپایل و آزمایش

**[00:25:11](https://www.youtube.com/watch?v=KiAtJawZ3oo&t=00h25m11s)**

After setting up custom code and placeholders:
پس از راه‌اندازی کد سفارشی و پلیس هولدرها:

1. Compile your component.
1. کامپوننت خود را کامپایل کنید.
2. Install the generated package.
2. بسته تولیدشده را نصب کنید.
3. Inspect the code area where your custom code should appear.
3. بخش کدی را که کد سفارشی شما باید در آن ظاهر شود بررسی کنید.

   * Confirm that ARGs have been replaced.
   * تأیید کنید که ARGها جایگزین شده‌اند.
   * Check that the script appears in the intended position.
   * بررسی کنید که اسکریپت در جایگاه موردنظر ظاهر می‌شود.

The example component used in the tutorial was **"Registry"**, demonstrating field-level script injection during compilation.
کامپوننت نمونه‌ای که در آموزش استفاده شد **"Registry"**، تزریق اسکریپت در سطح فیلد را هنگام کامپایل نشان می‌داد-.

---

## 9. Summary and Best Practices
## ۹. خلاصه و بهترین روش‌ها

* Use **Manual Custom Code** for reusable snippets that require dynamic placeholders.
* برای قطعه‌کدهای قابل استفاده مجدد که به پلیس هولدرهای پویا نیاز دارند از **کد سفارشی دستی** استفاده کنید.
* Use **Automatic Hash Import** for direct edits inside compiled components.
* برای ویرایش مستقیم در کامپوننت‌های کامپایل‌شده از **وارد کردن خودکار هش** استفاده کنید.
* Always maintain consistent placeholder syntax (`///***[INSERT<>$$$$]***///`).
* همواره نحو پلیس هولدر را یکدست نگه دارید (`///***[INSERT<>$$$$]***///`).
* Avoid editing database ID markers.
* از ویرایش نشانگرهای شناسه دیتابیس خودداری کنید.
* To update stored code manually, **add the diamond symbol (<>)** to trigger re-import.
* برای به‌روزرسانی دستی کد ذخیره‌شده، **نماد الماس را اضافه کنید (<>)** تا باز-درون‌ریزی. انجام شود
* Keep ARG values simple and aligned with your placeholders.
* مقادیر ARG را ساده و هماهنگ با پلیس هولدرهای خود نگه دارید.

---

### Tip
### نکته

If you often reuse complex JavaScript or PHP snippets across views, fields, or layouts - store them in JCB's **Custom Code Manager**. It dramatically reduces redundancy and keeps your component consistent during updates.
اگر اغلب قطعه‌کدهای پیچیده جاوااسکریپت یا PHP را در ویوها، فیلدها یا لایه‌ها دوباره استفاده می‌کنید، آن‌ها را در  یا لایه‌ها - آن‌ها را در JCB's **Custom Code Manager**. ذخیره کنید. این کار افزونگی را به‌شکل چشمگیری کاهش می‌دهد و کامپوننت شما را هنگام به‌روزرسانی‌ها یکپارچه نگه می‌دارد

---

Would you like me to format this as a **publish-ready JCB documentation page** (with front matter, intro, and consistent style used in previous manuals from your project)?
That would make it ready for inclusion in your JCB Docs series.
آیا مایلید این را به‌صورت یک صفحه مستندات JCB آماده برای انتشار قالب‌بندی کنم**publish-ready JCB documentation page** (with front matter، intro، و سبک یکپارچه‌ای که در راهنماهای قبلی پروژه‌تان استفاده شده است)?
این کار آن را برای گنجاندن در مجموعه مستندات JCB شما آماده می‌کند.

---
