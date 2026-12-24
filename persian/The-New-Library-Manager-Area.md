# Managing Libraries Dynamically in JCB
# مدیریت پویای کتابخانه‌ها در JCB

[00:00:00](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

This tutorial explains the new **Library Manager** area in Joomla Component Builder (JCB), which introduces a dynamic, flexible, and centralized way to manage JavaScript and CSS libraries such as Bootstrap, UiKit, and FooTable. The improved implementation simplifies how libraries are added and linked to components and views.
این آموزش بخش جدید **مدیر کتابخانه** را در جوملا کامپوننت بیلدر (JCB)، توضیح می‌دهد که روشی پویا، انعطاف‌پذیر، و متمرکز برای مدیریت کتابخانه‌های جاوااسکریپت و CSS مانند Bootstrap، UiKit، و FooTable. ارائه می‌کند. پیاده‌سازی بهبودیافته نحوه افزودن کتابخانه‌ها و پیوند دادن آن‌ها به کامپوننت‌ها و ویوها را ساده‌تر می‌کند

---

## 1. Understanding Libraries in JCB
## ۱. آشنایی با کتابخانه‌ها در JCB

Libraries are external frameworks or tools that enhance your Joomla components.
Previously, JCB supported three prebuilt libraries-**UiKit**, **FooTable**, and **No Library**-that could be toggled via the "Add UiKit" and "Add FooTable" options in the component settings.
کتابخانه‌ها چارچوب‌ها یا ابزارهای خارجی هستند که کامپوننت‌های جوملای شما را بهبود می‌بخشند.
پیش‌تر، JCB از سه کتابخانه ازپیش‌ساخته پشتیبانی می‌کرد-**UiKit**، **FooTable**، و **بدون کتابخانه**- که می‌شد آن‌ها را از طریق گزینه‌های "افزودن UiKit" و "افزودن FooTable" در تنظیمات کامپوننت تغییر وضعیت داد.

Now, with the **Library Manager**, libraries are handled dynamically and linked directly to specific **views**, allowing for greater flexibility and reuse across components.
اکنون، با **مدیر کتابخانه**، کتابخانه‌ها به‌صورت پویا مدیریت می‌شوند و مستقیماً به **ویوهای**، مشخص پیوند داده می‌شوند که انعطاف‌پذیری بیشتر و استفادهٔ مجدد در کامپوننت‌های مختلف را ممکن می‌سازد.

---

## 2. How It Used to Work
## ۲. روش کار در گذشته

[00:00:53](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m53s)

In earlier versions, libraries were added globally within the component settings.
For example, developers could choose to include UiKit or FooTable globally and specify preferred versions.
در نسخه‌های قبلی، کتابخانه‌ها به‌صورت سراسری در تنظیمات کامپوننت افزوده می‌شدند.
برای مثال، توسعه‌دهندگان می‌توانستند انتخاب کنند که UiKit یا FooTable را به‌صورت سراسری اضافه کنند و نسخه‌های موردنظر را مشخص کنند.

However, this method was limited. Adding a new library required creating a folder in:
بااین‌حال، این روش محدود بود. افزودن یک کتابخانهٔ جدید مستلزم ایجاد یک پوشه در:

```
administrator/components/com_componentbuilder/custom/
```

You would then manually place the library files (for example, Bootstrap) inside a custom folder and refresh the component's configuration. These files were then copied to the media directory when compiling.
سپس فایل‌های کتابخانه را به‌صورت دستی (برای مثال، Bootstrap) درون یک پوشه سفارشی قرار می‌دادید و پیکربندی کامپوننت را تازه‌سازی می‌کردید'. این فایل‌ها هنگام کامپایل در دایرکتوری رسانه کپی می‌شدند.

This approach worked but required manual configuration and duplicated effort for each component.
این رویکرد کار می‌کرد اما به پیکربندی دستی نیاز داشت و برای هر کامپوننت تلاش را تکرار می‌کرد.

---

## 3. Introducing the Dynamic Library Feature
## ۳. معرفی قابلیت کتابخانه پویا

[00:01:34](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m34s)

The new **Dynamic** option changes how libraries are managed.
Instead of globally assigning libraries to all components, you can now link libraries directly to **specific views**.
گزینه جدید **پویا** شیوه مدیریت کتابخانه‌ها را تغییر می‌دهد.
به‌جای اختصاص کتابخانه‌ها به‌صورت سراسری به همه کامپوننت‌ها، اکنون می‌توانید کتابخانه‌ها را مستقیماً به **ویوهای مشخص**. پیوند دهید

By setting a library to *Dynamic*, the global inclusion is turned off, and JCB automatically determines which libraries are required based on the views linked to the component.
با تنظیم کتابخانه روی *پویا*، گنجاندن سراسری غیرفعال می‌شود، و JCB به‌طور خودکار بر اساس ویوهای پیوندشده به کامپوننت کتابخانه‌های موردنیاز را تعیین می‌کند.

---

## 4. The Library Manager Interface
## ۴. رابط مدیریت کتابخانه

[00:05:43](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m43s)

Open the **Libraries** section in JCB.
You'll find several predefined libraries:
بخش **کتابخانه‌ها** را در JCB باز کنید.
چند کتابخانه از پیش تعریف‌شده خواهید دید':

* **Bootstrap 4**
* **بوت‌استرپ 4**
* **UiKit 2**
* **UiKit 3**
* **FooTable 2**
* **FooTable 3**
* **No Library**
* **بدون کتابخانه**

These base libraries should not have their *names* or *types* changed, but their **behavior** and file sources can be configured.
این کتابخانه‌های پایه نباید *نام* یا *نوع* آن‌ها تغییر کند، اما **رفتار** و منابع فایل آن‌ها را می‌توان پیکربندی کرد.

---

## 5. Configuring Library Behavior
## ۵. پیکربندی رفتار کتابخانه

[00:06:44](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m44s)

Each library has configurable **File Behaviors** that control how its assets are added:
هر کتابخانه دارای **رفتارهای فایل** قابل پیکربندی است که نحوه افزودن دارایی‌های آن را کنترل می‌کنند:

* **Always Add** - always include these files.
* **همیشه اضافه شود** - این فایل‌ها را همیشه وارد کنید.
* **Local (Get)** - download and include files locally during compilation.
* **محلی (دریافت)** - هنگام کامپایل فایل‌ها را دانلود و به‌صورت محلی وارد کنید.
* **Conditions** - include files only when specific conditions are met (under development).
* **شرایط** - فایل‌ها را فقط زمانی وارد کنید که شرایط مشخصی برقرار باشند (در دست توسعه).
* **Custom Script** - write your own PHP logic to include files dynamically.
* **اسکریپت سفارشی** - منطق PHP خود را برای واردکردن پویا فایل‌ها بنویسید.
* **Do Not Add** - exclude files completely.
* **اضافه نشود** - فایل‌ها را کاملاً حذف کنید.

You can switch between CDN links and local files by changing the **Type** field from "Link" to "Local."
When compiling, JCB downloads and embeds the necessary files automatically.
با تغییر فیلد **Type** از "Link" به "Local." می‌توانید بین پیوندهای CDN و فایل‌های محلی جابه‌جا شوید
هنگام کامپایل، JCB فایل‌های لازم را به‌طور خودکار دانلود و جاسازی می‌کند.

---

## 6. Adding Files and Folders to Libraries
## ۶. افزودن فایل‌ها و پوشه‌ها به کتابخانه‌ها

[00:07:32](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h07m32s)

Files can be added from the same **Custom Files and Folders** area used in older JCB versions, but now this is managed **per Library** instead of per Component.
Once configured, these files are automatically included in all views linked to that library, ensuring consistency and saving time.
فایل‌ها را می‌توان از همان بخش **فایل‌ها و پوشه‌های سفارشی** که در نسخه‌های قدیمی‌تر JCB استفاده می‌شد، اضافه کرد اما اکنون این مورد **برای هر کتابخانه** مدیریت می‌شود نه برای هر کامپوننت.
پس از پیکربندی، این فایل‌ها به‌طور خودکار در همه ویوهای پیوندشده به آن کتابخانه گنجانده می‌شوند، و سازگاری را تضمین می‌کنند و در زمان صرفه‌جویی می‌کنند.

---

## 7. Using Configuration Fields and Conditions
## ۷. استفاده از فیلدهای پیکربندی و شرایط

[00:09:17](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m17s)

Conditions are currently being developed, but their purpose is to allow selective inclusion of files based on **component configuration fields**.
شرایط در حال حاضر در دست توسعه هستند، اما هدف آن‌ها فراهم‌کردن امکان گنجاندن گزینشی فایل‌ها بر اساس **فیلدهای پیکربندی کامپوننت** است.

You can:
می‌توانید:

1. Create custom configuration fields in JCB.
1. فیلدهای پیکربندی سفارشی در JCB ایجاد کنید.
2. Link them to a library using "Library Config."
2. آن‌ها را با استفاده از "Library Config." به یک کتابخانه پیوند دهید
3. Use those fields to toggle specific files dynamically during runtime.
3. از آن فیلدها برای فعال یا غیرفعال‌کردن پویای فایل‌های مشخص در زمان اجرا استفاده کنید.

For example, a "Use Bootstrap" radio field could determine whether Bootstrap scripts are added to the page.
برای مثال، یک فیلد رادیویی "Use Bootstrap" می‌تواند تعیین کند که اسکریپت‌های Bootstrap به صفحه افزوده شوند یا نه.

---

## 8. Writing Custom Scripts
## ۸. نوشتن اسکریپت‌های سفارشی

[00:12:10](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h12m10s)

The **Custom Script** behavior allows you to define how and when library files load using PHP.
For example, you can replace component names dynamically or adjust file paths during compilation.
رفتار **اسکریپت سفارشی** به شما امکان می‌دهد با استفاده از PHP نحوه و زمان بارگذاری فایل‌های کتابخانه را تعیین کنید.
برای مثال، می‌توانید نام کامپوننت‌ها را به‌صورت پویا جایگزین کنید یا مسیر فایل‌ها را هنگام کامپایل تغییر دهید.

When JCB compiles the component, it automatically detects `.css` and `.js` file types and places them in the correct directories.
هنگامی که JCB کامپوننت را کامپایل می‌کند، نوع فایل‌های `.css` و `.js` را به‌طور خودکار تشخیص می‌دهد و آن‌ها را در پوشه‌های درست قرار می‌دهد.

This gives developers full control to write logic-driven inclusions and extend library functionality beyond static linking.
این قابلیت به توسعه‌دهندگان کنترل کامل می‌دهد تا گنجاندن‌های مبتنی بر منطق بنویسند- و عملکرد کتابخانه را فراتر از پیونددهی ایستا گسترش دهند.

---

## 9. Linking Libraries to Views
## ۹. پیوند دادن کتابخانه‌ها به ویوها

[00:14:50](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h14m50s)

To use a library in your component:
برای استفاده از یک کتابخانه در کامپوننت خود:

1. Go to **Site Views**.
1. به **ویوهای سایت** بروید.
2. Open a specific view (e.g., "Looks").
2. یک ویوی مشخص را باز کنید (مثلاً..، "Looks").
3. Select a library such as **Bootstrap v4** from the Library dropdown.
3. کتابخانه‌ای مانند **Bootstrap v4** را از فهرست کشویی Library انتخاب کنید.

Once selected, JCB filters the available **Snippets** to match that library.
This ensures that only relevant snippets (like Bootstrap alerts) are available for insertion.
پس از انتخاب، JCB **قطعه‌کدها Snippet**ی موجود را بر اساس آن کتابخانه فیلتر می‌کند.
بدین‌ترتیب فقط قطعه‌کدهای مرتبط (مانند هشدارهای Bootstrap) برای درج در دسترس خواهند بود.

---

## 10. Installing Library Snippets
## ۱۰. نصب قطعه‌کدهای کتابخانه

[00:15:19](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h15m19s)

You can import snippets for each library directly from the community repositories:
می‌توانید قطعه‌کدهای هر کتابخانه را مستقیماً از مخازن جامعه وارد کنید:

1. Click **Init** in the Snippets toolbar.
1. در نوار ابزار Snippets روی **Init** کلیک کنید.
2. Choose the repository and library you want to pull from (e.g., Bootstrap v4 in the community catalogue).
2. مخزن و کتابخانه‌ای را که می‌خواهید از آن دریافت کنید انتخاب کنید (مثلاً..، Bootstrap v4 در کاتالوگ جامعه).
3. Select individual snippets or use the bulk selection tools to bring in everything that is new or updated.
3. قطعه‌کدهای تکی را انتخاب کنید یا از ابزارهای انتخاب گروهی برای واردکردن همه موارد جدید یا به‌روزشده استفاده کنید.

Installed snippets will then appear under that library's Snippets list, ready for use in your views.
قطعه‌کدهای نصب‌شده سپس در فهرست قطعه‌کدهای آن کتابخانه' ظاهر می‌شوند، و برای استفاده در ویوهای شما آماده‌اند.

---

## 11. Creating Library Bundles
## ۱۱. ایجاد بسته‌های کتابخانه

[00:18:04](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h18m04s)

When you need to use multiple libraries together (for example, UiKit 2 and UiKit 3), create a **Bundle**:
وقتی لازم است چندین کتابخانه را با هم استفاده کنید (برای مثال، UiKit 2 و UiKit 3)، یک **Bundle** ایجاد کنید:

1. Click **New** in the Library Manager.
1. در Library Manager روی **New** کلیک کنید.
2. Choose **Bundle** as the type.
2. **Bundle** را به‌عنوان نوع انتخاب کنید.
3. Select the libraries to include (e.g., UiKit 2 and UiKit 3).
3. کتابخانه‌هایی را که می‌خواهید بگنجانید انتخاب کنید (مثلاً..، UiKit 2 و UiKit 3).
4. Add any custom configuration or scripting as needed.
4. در صورت نیاز پیکربندی یا اسکریپت‌نویسی سفارشی را اضافه کنید.
5. Save the bundle.
5. بسته را ذخیره کنید.

This allows a single bundle to load multiple libraries conditionally or simultaneously, depending on your script logic.
این قابلیت به یک بسته امکان می‌دهد، بسته به منطق اسکریپت شما چندین کتابخانه را به‌صورت مشروط یا هم‌زمان بارگذاری کند.

---

## 12. Using Custom Script Behavior with Bundles
## ۱۲. استفاده از رفتار اسکریپت سفارشی با بسته‌ها

[00:21:19](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h21m19s)

In a bundle, you can write PHP-based logic using component parameters to determine which library files load.
These parameters are accessed via `$this->params` in the PHP code.
You can check parameter values and conditionally include files based on configuration fields.
در یک باندل، می‌توانید منطق مبتنی بر PHP- را با استفاده از پارامترهای کامپوننت بنویسید تا تعیین کنید کدام فایل‌های کتابخانه بارگذاری شوند.
این پارامترها از طریق `$this->params` در کد PHP قابل‌دسترسی هستند.
می‌توانید مقادیر پارامترها را بررسی کنید و فایل‌ها را بر اساس فیلدهای پیکربندی به‌صورت شرطی اضافه کنید.

This allows complex scenarios-such as switching between UiKit versions or loading Bootstrap only under certain component options.
این قابلیت سناریوهای پیچیده‌ای را ممکن می‌کند-مانند جابه‌جایی بین نسخه‌های UiKit یا بارگذاری Bootstrap فقط بر اساس گزینه‌های مشخص کامپوننت.

---

## 13. Compiling Components with Linked Libraries
## ۱۳. کامپایل کامپوننت‌ها با کتابخانه‌های پیوندشده

[00:27:02](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h27m02s)

When you compile your component, JCB automatically:
هنگام کامپایل کامپوننت، JCB به‌طور خودکار:

* Downloads any files marked as **Local (Get)**.
* هر فایلی را که علامت **محلی (دریافت)** دارد دانلود می‌کند.
* Inserts file paths correctly in your component code.
* مسیرهای فایل را به‌درستی در کد کامپوننت درج می‌کند.
* Adds library references to views and layouts that have been linked.
* ارجاع‌های کتابخانه را به ویوها و لایه‌هایی که پیوند داده شده‌اند اضافه می‌کند.

You can verify the output by checking the compiled `/media/com_yourcomponent/` directory.
می‌توانید خروجی را با بررسی پوشه `/media/com_yourcomponent/` کامپایل‌شده تأیید کنید.

---

## 14. Linking Libraries to Views, Templates, and Layouts
## ۱۴. پیوند دادن کتابخانه‌ها به ویوها، قالب‌ها، و لایه‌ها

[00:28:15](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h28m15s)

To ensure a library is available in a specific context, you must explicitly link it to that:
برای اطمینان از در دسترس بودن یک کتابخانه در زمینه‌ای مشخص، باید آن را صریحاً به این مورد پیوند دهید:

* **Site View**
* **ویوی سایت**
* **Custom Admin View**
* **ویوی ادمین سفارشی**
* **Template**
* **قالب**
* **Layout**
* **لایه Layout**

Each view or layout can have multiple libraries attached, or even a bundle, depending on your design requirements.
هر ویو یا لایه می‌تواند چندین کتابخانه متصل داشته باشد، یا حتی یک باندل، بسته به نیازهای طراحی شما.

---

## 15. Compatibility with Older Implementations
## ۱۵. سازگاری با پیاده‌سازی‌های قدیمی

[00:29:01](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h29m01s)

The older library implementation in **Libs & Helpers** still works for backward compatibility.
If you set a component to "Add UiKit 2 and 3" or "Add FooTable 2," JCB continues to handle them globally.
However, the **Dynamic** method is recommended for new components as it gives you finer control and better scalability.
پیاده‌سازی قدیمی‌تر کتابخانه در **Libs & Helpers** همچنان برای سازگاری با نسخه‌های قبلی کار می‌کند.
اگر کامپوننتی را روی "Add UiKit 2 و 3" یا "Add FooTable 2," تنظیم کنید JCB همچنان آن‌ها را به‌صورت سراسری مدیریت می‌کند.
بااین‌حال، متد **Dynamic** برای کامپوننت‌های جدید توصیه می‌شود زیرا کنترل دقیق‌تر و مقیاس‌پذیری بهتری در اختیارتان می‌گذارد.

---

## 16. Conclusion
## ۱۶. نتیجه‌گیری

[00:30:19](https://www.youtube.com/watch?v=rDjvgLYOt1o&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h30m19s)

The **Library Manager** in JCB provides a robust, modular way to manage external libraries.
You can now:
**مدیر کتابخانه** در JCB، روشی ماژولار و قدرتمند برای مدیریت کتابخانه‌های خارجی فراهم می‌کند.
اکنون می‌توانید:

* Link libraries directly to views.
* کتابخانه‌ها را مستقیماً به ویوها پیوند دهید.
* Define custom behaviors or conditions.
* رفتارها یا شرایط سفارشی را تعریف کنید.
* Create reusable bundles.
* بسته‌های قابل‌استفادهٔ مجدد ایجاد کنید.
* Import and share snippets through the community.
* قطعه‌کدها را از طریق جامعهٔ کاربران وارد و به‌اشتراک بگذارید.

This dynamic system reduces duplication, simplifies maintenance, and enhances flexibility in Joomla component development.
این سیستم پویا، تکرار را کاهش می‌دهد، نگه‌داری را ساده‌تر می‌کند و انعطاف‌پذیری را در توسعه کامپوننت جوملا افزایش می‌دهد.

---
