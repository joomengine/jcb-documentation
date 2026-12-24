# Adding dynamicGet to a Site View
# افزودن DynamicGet به ویوی سایت

### Checking The Target Dataset
### بررسی مجموعه‌دادهٔ هدف

[00:00:00](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m57s)

Now that the DynamicGet is in place, the next step is to **add it to a Site View** and observe how it functions within the component. In the refreshed Site View workflow, the main Dynamic Get anchors the data that flows into your templates and layouts, while additional Custom Gets fuel reusable code placeholders, AJAX loaders, or library-powered UI widgets.
اکنون که DynamicGet آماده است، گام بعدی **افزودن آن به یک ویوی سایت** و مشاهدهٔ عملکرد آن در کامپوننت است. در روند کار به‌روزشدهٔ ویوی سایت، Dynamic Get اصلی داده‌هایی را که به قالب‌ها و لایه‌های شما جریان می‌یابند تثبیت می‌کند، و Custom Getهای اضافی پلیس هولدرهای کد قابل‌استفادهٔ مجدد، بارگذارهای AJAX، یا ابزارک‌های رابط کاربری مبتنی بر کتابخانه را تغذیه می‌کنند-.

1. Navigate to **Site Views** in Joomla Component Builder.
1. به **ویوهای سایت** در جوملا کامپوننت بیلدر بروید.
2. Click **New** to create a new Site View.
2. برای ایجاد یک ویوی سایت جدید روی **New** کلیک کنید.
3. For this example, since a Site View already exists, open the **Preacher** view.
3. برای این مثال، چون یک ویوی سایت از قبل وجود دارد، ویوی **Preacher** را باز کنید.

This setup will allow you to connect the previously created DynamicGet methods to your Site View.
این پیکربندی به شما امکان می‌دهد متدهای DynamicGet ایجادشدهٔ قبلی را به ویوی سایت خود متصل کنید.

---

### Populate Fields From Get's
### پر کردن فیلدها از Get'ها

[00:00:32](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m32s)

On the right-hand side of the Site View editor, you'll find **three key fields** for populating DynamicGet methods:
در سمت راست- ویرایشگر ویوی سایت، سه فیلد کلیدی برای پر کردن متدهای DynamicGet خواهید یافت'****:

1. **Custom DynamicGets** -
1. **Dynamic Getهای سفارشی** -

   * Add one or more custom DynamicGet methods here.
   * یک یا چند متد DynamicGet سفارشی را در اینجا اضافه کنید.
   * These are additional queries or data sets you might want to use in the same view.
   * این‌ها کوئری‌ها یا مجموعه‌داده‌های اضافی هستند که ممکن است بخواهید در همان ویو استفاده کنید.

2. **Main DynamicGet** -
2. **DynamicGet اصلی** -

   * This is the **primary** DynamicGet method.
   * این متد DynamicGet **اصلی** است.
   * Only one main DynamicGet can be added per Site View.
   * در هر ویوی سایت فقط یک DynamicGet اصلی می‌توان اضافه کرد.
   * It determines how the model retrieves data (via either `getItem` or `getItems`).
   * این متد تعیین می‌کند که مدل چگونه داده‌ها را بازیابی کند (از طریق `getItem` یا `getItems`).

3. **Custom DynamicGets (optional)** -
3. **Custom DynamicGets (اختیاری)** -

   * You can include as many custom DynamicGets as needed.
   * می‌توانید هر تعداد DynamicGet سفارشی که لازم است اضافه کنید.
   * These will provide additional data objects to the view.
   * این‌ها اشیای دادهٔ اضافی را در اختیار ویو قرار می‌دهند.

> **Tip:** The main DynamicGet determines whether the data retrieved is a list (`getItems`) or a single item (`getItem`).
> **نکته:** DynamicGet اصلی تعیین می‌کند که دادهٔ بازیابی‌شده یک فهرست (`getItems`) باشد یا یک آیتم منفرد (`getItem`).

---

### Dynamic Values
### مقادیر پویا

[00:01:36](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m36s)

The **third field** in the Site View editor is for **Dynamic Values**.
These are snippets of code automatically generated to help you implement DynamicGet data in your view.
**فیلد سوم** در ویرایشگر ویوی سایت برای **مقادیر پویا** است.
این‌ها قطعه‌کدهایی هستند که به‌طور خودکار تولید می‌شوند تا به شما در پیاده‌سازی داده‌های DynamicGet در ویوی خود کمک کنند.

You can select:
می‌توانید موارد زیر را انتخاب کنید:

* **Main Gets** - display data from the main DynamicGet.
* **Main Gets** - نمایش داده‌ها از DynamicGet اصلی.
* **Custom Gets** - display data from your custom DynamicGets.
* **دریافت‌های سفارشی** - نمایش داده‌ها از DynamicGetهای سفارشی شما.
* **Both** - show all DynamicGet options together.
* **هر دو** - نمایش همه گزینه‌های DynamicGet در کنار هم.

[00:02:04](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m04s)

When you select a main get, it shows a **printout of code examples** demonstrating how to access the result set in your views.
وقتی یک دریافت اصلی را انتخاب می‌کنید، **چاپی از نمونه‌های کد** نمایش داده می‌شود که نحوه دسترسی به مجموعه نتایج در ویوهایتان را نشان می‌دهد.

[00:02:32](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m32s)

Each code block can be copied easily:
هر بلوک کد را می‌توان به‌راحتی کپی کرد:

* **Right-click and copy** or use **Ctrl+C / Cmd+C**.
* **راست‌کلیک کنید و کپی کنید-** یا از **Ctrl+C / Cmd+C**. استفاده کنید
* You can also select only a portion of the code (e.g., without the `echo` statement).
* همچنین می‌توانید فقط بخشی از کد را انتخاب کنید (e.g.، بدون `echo` statement).

[00:03:05](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m05s)

> **Note for macOS users:** Once you release the mouse, macOS may auto-select the full block. To copy a part, press **Cmd+C** before releasing.
> **نکته‌ای برای کاربران macOS:** پس از رها کردن ماوس، macOS ممکن است به‌طور خودکار کل بلوک را -انتخاب کند. برای کپی بخشی از آن، پیش از رها کردن **Cmd+C** را فشار دهید.

---

### Inserting Values Into View
### درج مقادیر در ویو

[00:03:36](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m36s)

Use the **Dynamic Values** code within your view's PHP template to display the retrieved data.
For instance, in the Preacher view:
از کد **Dynamic Values** در قالب PHP ویوی خود' برای نمایش داده‌های بازیابی‌شده استفاده کنید.
برای نمونه، در ویوی Preacher:

* Ensure you have a valid Preacher object.
* مطمئن شوید که یک شیء معتبر Preacher دارید.
* Use the provided code snippet to **check whether the main data items are loaded** on the page.
* از قطعه‌کد ارائه‌شده برای **بررسی بارگذاری‌شدن موارد اصلی داده** در صفحه استفاده کنید.
* Typical main items include `sermons`, `preacher.id`, or the `getList` dataset.
* موارد اصلی معمول شامل `sermons`، `preacher.id`، یا مجموعه‌دادهٔ `getList` هستند.

[00:04:08](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m08s)

These items are stored in arrays (`items`) that can be looped through to display data dynamically.
این موارد در آرایه‌ها (`items`) ذخیره می‌شوند که می‌توان برای نمایش پویا‌ی داده‌ها روی آن‌ها حلقه اجرا کرد.

[00:04:38](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m38s)

Templates are then used to handle different **display layouts** for this data.
سپس از قالب‌ها برای مدیریت **لایه‌های نمایش** مختلف این داده‌ها استفاده می‌شود.

---

### Making Use of Data Being Passed Through to the View
### استفاده از داده‌های ارسال‌شده به ویو

[00:05:19](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m19s)

Each Custom Get provides a data structure that defines how its results are packed and passed into the view.
هر دریافت سفارشی یک ساختار داده فراهم می‌کند که نحوه بسته‌بندی نتایج و ارسال آن‌ها به ویو را تعریف می‌کند.

[00:05:36](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m36s)

For example:
برای مثال:

* A method named `numbersermons` would make its data available as `$this->numbersermons`.
* متدی با نام `numbersermons` داده‌هایش را در دسترس `$this->numbersermons` قرار می‌دهد.
* This structure may vary depending on how you modify your component's custom code.
* این ساختار ممکن است بسته به نحوه‌ای که کد سفارشی کامپوننت خود را تغییر می‌دهید' متفاوت باشد.

> **Tip:** Use Dynamic Values to preview how the data would look before making custom modifications.
> **نکته:** از Dynamic Values برای پیش‌نمایش ظاهر داده‌ها پیش از اعمال تغییرات سفارشی استفاده کنید.

---

### Var Dump
### خروجی متغیر

[00:06:13](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m13s)

To understand the structure of your dataset:
برای درک ساختار مجموعه‌داده خود:

1. Insert a `var_dump()` at the desired data point in your template.
1. یک `var_dump()` در نقطه داده موردنظر در قالب خود درج کنید.
2. Rebuild the component.
2. کامپوننت را دوباره بسازید.
3. View the output on the frontend to inspect the data structure.
3. خروجی را در فرانت‌اند مشاهده کنید تا ساختار داده را بررسی کنید.

[00:06:45](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m45s)

This helps identify whether the data is an array, object, or nested structure, allowing you to adjust your access logic accordingly.
این کار کمک می‌کند تشخیص دهید که داده‌ها آرایه هستند، شیء، یا ساختاری تو در تو، تا بتوانید منطق دسترسی خود را بر همین اساس تنظیم کنید.

[00:07:20](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m20s)

Repeat this step for other Custom Gets if needed to verify their data structures.
در صورت نیاز این مرحله را برای سایر Custom Getها تکرار کنید تا ساختارهای داده آن‌ها را بررسی کنید.

---

### Gets In The Code (e.g., Preacher.php)
### در کد دریافت می‌شود (e.g.، Preacher.php)

[00:07:33](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m33s)

To see how Custom Gets become available in your Site View, open the **model file** - for example, `preacher.php`.
برای دیدن اینکه Custom Getها چگونه در ویوی سایت شما در دسترس قرار می‌گیرند، فایل **مدل** را باز کنید - برای مثال، `preacher.php`.

[00:07:55](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m55s)

Inside the model, locate the `getListQuery()` method.
Here you'll see how the main and joined tables are defined:
در مدل، `getListQuery()` method. را پیدا کنید
اینجا' می‌بینید که جدول‌های اصلی و پیوست‌شده چگونه تعریف شده‌اند:

* `sermon` as `a`
* `sermon` به‌عنوان `a`
* `series` as `c`
* `series` به‌عنوان `c`
* `preacher` as `d`
* `preacher` به‌عنوان `d`
* `categories` as `b`
* `categories` به‌عنوان `b`

[00:08:18](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m18s)

These joins determine how data is retrieved, filtered, and returned to the view.
این پیوندها تعیین می‌کنند داده‌ها چگونه بازیابی، فیلتر، و به ویو بازگردانده می‌شوند.

[00:08:41](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m41s)

Back in the JCB interface, you'll notice that the main DynamicGet (e.g., `sermon (preacher.id) getlist`) matches the structure used in this model.
در رابط جوملا کامپوننت بیلدر JCB، شما' متوجه خواهید شد که Dynamic Get اصلی (e.g.، `sermon (preacher.id) getlist`) با ساختار استفاده‌شده در این مدل. مطابقت دارد

---

### Looking At The Dynamic Get
### نگاهی به Dynamic Get

[00:09:06](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m06s)

When viewing the DynamicGet definition inside JCB:
هنگام مشاهده تعریف DynamicGet در JCB:

* `Sermon` is set as the main table (`a`).
* `Sermon` به‌عنوان جدول اصلی (`a`) تنظیم شده است.
* `Series` (`c`) and `Preacher` (`d`) are joined for selection values.
* `Series` (`c`) و `Preacher` (`d`) برای مقادیر انتخاب به هم پیوند داده شده‌اند.
* `Statistics` (`e`) is a **list** join, meaning multiple entries.
* `Statistics` (`e`) یک پیوند **لیستی** است، یعنی چندین ورودی دارد.
* `Category` (`b`) is added as a **single** join.
* `Category` (`b`) به‌صورت یک پیوند **تکی** اضافه شده است.

[00:10:01](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h10m01s)

In the code, this configuration appears in `getItem()` and its supporting methods, ensuring that statistics and related data are available for each item.
در کد، این پیکربندی در `getItem()` و متدهای پشتیبان آن ظاهر می‌شود، تا اطمینان حاصل شود که آمار و داده‌های مرتبط برای هر آیتم در دسترس هستند.

[00:10:30](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h10m30s)

Custom methods defined in DynamicGet can also be added to return additional values for use in the Site View.
متدهای سفارشی تعریف‌شده در DynamicGet را نیز می‌توان برای بازگرداندن مقادیر اضافی جهت استفاده در ویوی سایت اضافه کرد.

---

### Preacher view.html.php Generated Code
### کد تولیدشده Preacher view.html.php

[00:10:55](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h10m55s)

In the generated **view.html.php** file for the Preacher view:
در فایل **view.html.php** تولیدشده برای ویوی Preacher:

* The method `getItems()` retrieves the dataset from the model.
* متد `getItems()` مجموعه‌داده را از مدل بازیابی می‌کند.
* These items are then stored as `$this->items` within the view class, making them available for use in your templates.
* سپس این موارد به‌عنوان `$this->items` درون کلاس ویو ذخیره می‌شوند، و برای استفاده در قالب‌های شما در دسترس قرار می‌گیرند.

[00:11:26](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h11m26s)

Selecting the corresponding DynamicGet in JCB shows that the variables match the generated code fields (like `id`, `asset_id`, etc.).
انتخاب DynamicGet متناظر در JCB نشان می‌دهد که متغیرها با فیلدهای کد تولیدشده مطابقت دارند (مانند `id`، `asset_id`، و غیره.).

---

### Checking The Target Datasets
### بررسی مجموعه‌داده‌های هدف

[00:11:48](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h11m48s)

Inspecting deeper in the code, you'll notice keys such as `idsermonstatisticsE`, which represent array values containing further subarrays.
با بررسی عمیق‌تر در کد، متوجه' خواهید شد که کلیدهایی مانند `idsermonstatisticsE`، وجود دارند که نشان‌دهندهٔ مقادیر آرایه‌ای حاوی زیرآرایه‌های بیشتری هستند.

[00:12:03](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m03s)

You can target these datasets by referencing their corresponding keys.
می‌توانید با ارجاع به کلیدهای متناظرشان این مجموعه‌داده‌ها را هدف قرار دهید.

[00:12:28](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m28s)

Each **Custom Get** (such as `preacher` or `numberdownloads`) contributes its own data structure that is accessible from the view.
هر **Custom Get** (مانند `preacher` یا `numberdownloads`) ساختار داده مخصوص به خود را فراهم می‌کند که از ویو قابل دسترسی است.

[00:12:53](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m53s)

In the `view.html.php` file, these values are linked to variables like `$this->preachernumberdownloads` or `$this->numbersermons`.
در فایل `view.html.php`، این مقادیر به متغیرهایی مانند `$this->preachernumberdownloads` یا `$this->numbersermons` پیوند دارند.

---

### Site Preacher Tmpl Folder
### پوشه Tmpl ویوی سایت Preacher

[00:13:33](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h13m33s)

All Site View templates are stored under:
همه قالب‌های ویوی سایت در مسیر زیر ذخیره می‌شوند:
`/components/com_yourcomponent/views/preacher/tmpl/`

[00:13:50](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h13m50s)

The **default.php** file represents the main output layout, while other layout templates (in the `layouts` folder) can extend or override this default layout.
فایل **default.php** لایه خروجی اصلی را نشان می‌دهد، درحالی‌که سایر قالب‌های لایه (در پوشه `layouts`) می‌توانند این لایه پیش‌فرض را گسترش دهند یا جایگزین کنند.

[00:14:24](https://www.youtube.com/watch?v=vEJZe6XqHJE&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h14m24s)

---

### Keep data-powered views maintainable
### ویوهای داده‌محور را قابل نگه‌داری نگه دارید-

Dynamic Gets, templates, and libraries are version-controlled in JCB repositories. When a maintained Site View updates, select it in JCB and click **Reset** to pull in the latest Dynamic Get bindings and layout structure, then recompile. If your project needs a bespoke variation, fork the repository, point JCB to your copy, and continue evolving your custom code placeholders in sync with your data model.
قالب‌ها، و کتابخانه‌های Dynamic Get، در مخازن JCB- تحت کنترل نسخه هستند. وقتی یک ویوی سایت نگه‌داری‌شده به‌روزرسانی می‌شود، آن را در JCB انتخاب کنید و روی **Reset** کلیک کنید تا اتصال‌های Dynamic Get و ساختار لایهٔ به‌روز دریافت شوند، سپس دوباره کامپایل کنید. اگر پروژهٔ شما به یک گونهٔ سفارشی نیاز دارد، مخزن را فورک کنید، JCB را به نسخهٔ خود هدایت کنید، و به تکامل پلیس هولدرهای کد سفارشی خود هماهنگ با مدل داده‌تان ادامه دهید.

---

## Summary
## خلاصه

By linking a **DynamicGet** to a **Site View**:
با پیوند دادن یک **DynamicGet** به یک **ویوی سایت**:

* You enable JCB to automatically load complex joined data structures into your frontend view.
* به JCB امکان می‌دهید ساختارهای پیچیده داده‌های پیوسته را به‌طور خودکار در ویوی فرانت‌اند شما بارگذاری کند.
* Use **Dynamic Values** to preview and insert code snippets for accessing this data.
* از **مقادیر پویا** برای پیش‌نمایش و درج قطعه‌کدهایی جهت دسترسی به این داده‌ها استفاده کنید.
* Inspect datasets using `var_dump()` to understand their structure.
* مجموعه‌داده‌ها را با استفاده از `var_dump()` بررسی کنید تا ساختارشان را درک کنید.
* Display results dynamically through your view templates and layouts.
* نتایج را به‌صورت پویا از طریق قالب‌ها و لایه‌های ویوی خود نمایش دهید.

> **Next Step:** Experiment by creating your own Custom Gets, attach them to different Site Views, and review the generated model code to understand how JCB automates this data flow.
> **مرحله بعدی:** با ایجاد Dynamic Getهای خودتان آزمایش کنید، آن‌ها را به ویوهای مختلف سایت متصل کنید، و کد مدل تولیدشده را بررسی کنید تا متوجه شوید JCB چگونه این جریان داده را خودکار می‌کند.

---
