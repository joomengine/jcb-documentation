# How to Add More Helper Methods to Your Component's Helper Class
# چگونه متدهای هلپر بیشتری به کلاس هلپر کامپوننت' خود اضافه کنیم

Learn how to add and manage helper methods in your Joomla Component Builder (JCB) component helper class - both for the **admin** and **site** areas. This guide also covers how to include custom helper classes and trigger them globally using JCB's event system.
یاد بگیرید چگونه متدهای هلپر را در کلاس هلپر کامپوننت (جوملا کامپوننت بیلدر ) اضافه و مدیریت کنید - هم برای بخش **ادمین** و هم برای بخش **سایت** این راهنما همچنین نحوهٔ افزودن کلاس‌های هلپر سفارشی و فراخوانی آن‌ها به‌صورت سراسری با استفاده از سیستم رویدادهای .JCB' را پوشش می‌دهد.

---

## Overview
## مرور

Helper classes in Joomla Component Builder allow you to store reusable PHP methods that can be accessed throughout your component - in both **admin** and **frontend (site)** contexts.
This tutorial demonstrates how to:
کلاس‌های هلپر در جوملا کامپوننت بیلدر به شما امکان می‌دهند متدهای PHP قابل استفاده مجدد را ذخیره کنید که در سراسر کامپوننت شما قابل دسترسی هستند - هم در بافت‌های **ادمین** و هم **فرانت‌اند (سایت)**.
این آموزش نشان می‌دهد چگونه:

* Add helper methods directly within JCB.
* متدهای هلپر را مستقیماً در JCB اضافه کنید.
* Differentiate between admin, site, and shared ("both") helper functions.
* بین تابع‌های هلپر ادمین، سایت، و مشترک ("هر دو") تمایز قائل شوید.
* Call helper methods in your component's code.
* متدهای هلپر را در کد کامپوننت' خود فراخوانی کنید.
* Include and register custom helper files.
* فایل‌های هلپر سفارشی را بگنجانید و ثبت کنید.
* Use **global events** to trigger helper logic automatically.
* از **رویدادهای سراسری** برای فراخوانی خودکار منطق هلپر استفاده کنید.

---

## 1. Accessing the Helper Class Interface
## ۱. دسترسی به رابط کلاس هلپر

**Timestamp:** [00:00:14](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h00m14s)
**مهر زمانی:** [00:00:14](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h00m14s)

1. Open your **component** in Joomla Component Builder.
1. **کامپوننت** خود را در جوملا کامپوننت بیلدر باز کنید.
2. Navigate to the **"Libs & Helpers"** tab.
2. به زبانهٔ **"Libs & Helpers"** بروید.

   * Here you'll find multiple target areas for helper methods:
   * اینجا چندین ناحیهٔ هدف برای متدهای هلپر پیدا می‌کنید':

     * **Site Helper** - frontend-only logic.
     * **هلپر سایت** - منطق فقط- فرانت‌اند.
     * **Admin Helper** - backend-only logic.
     * **هلپر ادمین** - منطق فقط- بک‌اند.
     * **Both** - shared methods available to both frontend and backend.
     * **هر دو** - متدهای مشترک در دسترس فرانت‌اند و بک‌اند.

> **Tip:** Use "Both" when you want the same helper available everywhere. This is ideal for general-purpose utilities (e.g., formatting dates, validation).
> **نکته:** وقتی می‌خواهید همان هلپر همه‌جا در دسترس باشد از "هر دو" استفاده کنید. این برای ابزارهای عمومی-کاربردی (م.ث.، قالب‌بندی تاریخ‌ها، اعتبارسنجی).

---

## 2. Adding Helper Methods
## ۲. افزودن متدهای هلپر

**Timestamp:** [00:00:44 - 00:01:43](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h00m44s)
**مهر زمانی:** [00:00:44 - 00:01:43](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h00m44s)

To add a new helper method:
برای افزودن یک متد هلپر جدید:

1. In the **Site Helper** section, click **Add Method**.
   Example:
1. در بخش **هلپر سایت**، روی **افزودن متد** کلیک کنید.
   مثال:

   ```php
   public static function fancyDate($date)
   {
       // Example site-only method
       return date('F j, Y', strtotime($date));
   }
   ```

   This creates a method called `fancyDate` available to the **frontend** only.
   این کار متدی با نام `fancyDate` ایجاد می‌کند که فقط برای **فرانت‌اند** در دسترس است.

2. In the **Admin Helper**, you could add something like:
2. در **هلپر ادمین**، می‌توانید چیزی مانند این اضافه کنید:

   ```php
   public static function showAdminMessage()
   {
       return 'This is admin only';
   }
   ```

3. In the **Both** section:
3. در بخش **هر دو**:

   ```php
   public static function sharedMethod()
   {
       return 'This method is available in both admin and site areas.';
   }
   ```

> **Compile your component** after adding the helper methods to ensure they are written into the generated helper class files.
> پس از افزودن متدهای هلپر **کامپوننت خود را کامپایل کنید** تا مطمئن شوید این متدها در فایل‌های کلاس هلپر تولیدشده قرار می‌گیرند.

---

## 3. Verifying Generated Helper Methods
## ۳. بررسی متدهای هلپر تولیدشده

**Timestamp:** [00:02:10 - 00:03:01](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h02m10s)
**مهر زمانی:** [00:02:10 - 00:03:01](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h02m10s)

Once you compile and install the component:
پس از کامپایل و نصب کامپوننت:

* In the **admin area**:
  Navigate to
  `administrator/components/com_demo/helpers/demo.php`
  You'll see your `showAdminMessage()` and `sharedMethod()` functions inside.
* در **بخش ادمین**:
  به مسیر زیر بروید
  شما' هلپرهای `showAdminMessage()` و تابع‌های `sharedMethod()` را درون. خواهید دید

* In the **frontend (site) area**:
  Go to
  `components/com_demo/helpers/demo.php`
  You'll find `fancyDate()` and `sharedMethod()` functions.
* در **ناحیهٔ فرانت‌اند (سایت)**:
  به
  شما' توابع `fancyDate()` و `sharedMethod()` را خواهید یافت.

> Methods under **"Both"** appear in **both helper files**, ensuring shared logic across admin and site environments.
> متدهای زیر **"هر دو"** در **هر دو فایل هلپر**، قرار دارند و منطق مشترک را در محیط‌های ادمین و سایت تضمین می‌کنند.

---

## 4. Calling Helper Methods in Your Code
## ۴. فراخوانی متدهای هلپر در کد شما

**Timestamp:** [00:03:40 - 00:04:28](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h03m40s)
**مهر زمانی:** [00:03:40 - 00:04:28](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h03m40s)

Helper methods can be called using Joomla's registered helper class.
متدهای هلپر را می‌توان با استفاده از کلاس هلپر ثبت‌شدهٔ Joomla's. فراخوانی کرد

Example - calling the `fancyDate()` method in your site view:
مثال - فراخوانی متد `fancyDate()` در ویوی سایت شما:

```php
use Joomla\CMS\Factory;

// Call helper method
$dateFormatted = DemoHelper::fancyDate($item->created);
```

This example formats a date value using the `fancyDate()` method defined earlier.
این مثال با استفاده از متد `fancyDate()` که پیش‌تر تعریف شده است یک مقدار تاریخ را قالب‌بندی می‌کند.

> Helper classes are automatically registered by JCB during component generation - no manual inclusion is needed for these built-in helpers.
> کلاس‌های هلپر به‌طور خودکار هنگام تولید کامپوننت توسط JCB ثبت می‌شوند - برای این هلپرهای داخلی نیازی به افزودن دستی نیست-.

---

## 5. Adding a Custom Helper Class File
## ۵. افزودن فایل کلاس هلپر سفارشی

**Timestamp:** [00:05:06 - 00:06:01](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h05m06s)
**مُهر زمانی:** [00:05:06 - 00:06:01](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h05m06s)

If you prefer to add an **entirely new helper file** (not managed by JCB):
اگر ترجیح می‌دهید **یک فایل هلپر کاملاً جدید** اضافه کنید (که توسط JCB مدیریت نمی‌شود):

1. Use JCB's **File and Folder Inclusion** system.
1. از سیستم '**افزودن فایل و پوشه** JCB استفاده کنید.

   * You can choose **basic** or **advanced** inclusion depending on the file location.
   * بسته به محل فایل می‌توانید افزودن **پایه** یا **پیشرفته** را انتخاب کنید.
   * Define the correct path relative to the ZIP output.
   * مسیر درست را نسبت به خروجی ZIP تعریف کنید.

2. Add your PHP helper file manually.
   Example:
   `administrator/components/com_demo/helpers/own.php`
2. فایل هلپر PHP خود را به‌صورت دستی اضافه کنید.
   مثال:

3. Inside, define your helper class:
3. درون آن، کلاس هلپر خود را تعریف کنید:

   ```php
   class OwnHelper
   {
       public static function doSomething()
       {
           return 'Custom helper logic here.';
       }
   }
   ```

---

## 6. Using Global Events to Load Helpers Automatically
## ۶. استفاده از رویدادهای سراسری برای بارگذاری خودکار هلپرها

**Timestamp:** [00:06:01 - 00:09:26](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h06m01s)
**مُهر زمانی:** [00:06:01 - 00:09:26](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h06m01s)

You can automatically trigger events every time a helper class is loaded using **Global Events** in JCB.
می‌توانید با استفاده از **رویدادهای سراسری** در JCB هر بار که یک کلاس هلپر بارگذاری می‌شود رویدادها را به‌طور خودکار اجرا کنید.

### Steps:
### مراحل:

1. In your JCB component settings, open **Component → Helper → Global Event (Admin)**.
   Add a snippet like:
1. در تنظیمات کامپوننت JCB خود، **کامپوننت → هلپر → رویداد سراسری (ادمین)** را باز کنید.
   قطعه‌کدی مانند این اضافه کنید:

   ```php
   $this->triggerEvent('onDemoAdminHelperLoad', array('document' => $document));
   ```

   This runs every time the **admin helper** is loaded.
   این کد هر بار که **هلپر ادمین** بارگذاری می‌شود اجرا خواهد شد.

2. After compiling, check your generated helper file:
2. پس از کامپایل، فایل هلپر تولیدشده را بررسی کنید:

   * The global event will appear as a snippet in the admin helper class.
   * رویداد سراسری به‌صورت یک قطعه‌کد در کلاس هلپر ادمین ظاهر می‌شود.
   * The document object (`$document`) is passed, allowing you to manipulate page output or scripts globally.
   * شیء سند (`$document`) ارسال می‌شود، و امکان دست‌کاری خروجی صفحه یا اسکریپت‌ها را به‌صورت سراسری فراهم می‌کند.

3. To register your **custom helper class**, extend the event:
3. برای ثبت **کلاس هلپر سفارشی** خود، رویداد را گسترش دهید:

   ```php
   require_once JPATH_COMPONENT_ADMINISTRATOR . '/helpers/own.php';
   $this->triggerEvent('onDemoAdminHelperLoad', array(new OwnHelper));
   ```

Now your custom helper methods are available automatically whenever the helper class loads.
اکنون متدهای هلپر سفارشی شما هر بار که کلاس هلپر بارگذاری می‌شود به‌طور خودکار در دسترس هستند.

---

## 7. Extending to the Site (Frontend)
## ۷. گسترش به سایت (فرانت‌اند)

**Timestamp:** [00:09:57 - 00:10:32](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h09m57s)
**مُهر زمانی:** [00:09:57 - 00:10:32](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h09m57s)

You can replicate the same process for the **site helper**:
می‌توانید همین فرایند را برای **هلپر سایت** نیز تکرار کنید:

1. Use the **Global Event (Site)** in JCB.
1. از **رویداد سراسری (سایت)** در JCB استفاده کنید.
2. Move your custom helper file to the frontend helper folder:
   `components/com_demo/helpers/own.php`
2. فایل هلپر سفارشی خود را به پوشه هلپر فرانت‌اند منتقل کنید:
3. Include it with:
3. آن را با این دستور اضافه کنید:

   ```php
   require_once JPATH_COMPONENT_SITE . '/helpers/own.php';
   ```

Now your frontend helper file will also load automatically whenever the component executes.
اکنون فایل هلپر فرانت‌اند شما نیز هر بار که کامپوننت اجرا می‌شود به‌طور خودکار بارگذاری خواهد شد.

---

## 8. When to Use Global Events
## ۸. زمان استفاده از رویدادهای سراسری

**Timestamp:** [00:11:02 - 00:11:33](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h11m02s)
**مُهر زمانی:** [00:11:02 - 00:11:33](https://www.youtube.com/watch?v=VpSXsxZuhmM&t=00h11m02s)

Global events are best suited for:
رویدادهای سراسری برای موارد زیر مناسب‌تر هستند:

* Modifying the Joomla **Document Object** before a page loads.
* تغییر شیء **سند** جوملا پیش از بارگذاری صفحه.
* Including additional scripts or CSS dynamically.
* افزودن پویای اسکریپت‌ها یا CSS اضافی.
* Running setup code across all views.
* اجرای کد راه‌اندازی در همه ویوها.

However, for simple helper methods, it's usually better to add them directly to the main helper class (admin/site/both) instead of using an external file and global event.
بااین‌حال، برای متدهای هلپر ساده، معمولاً بهتر است آن‌ها' را مستقیماً به کلاس هلپر اصلی (ادمین/سایت/هر دو) اضافه کنید به‌جای استفاده از یک فایل خارجی و رویداد سراسری.

> **Best Practice:**
> Keep helper logic centralized in the component's own helper file unless there's a strong reason to modularize with global events.
> **بهترین روش:**
> منطق هلپر را در فایل هلپر خود کامپوننت متمرکز نگه دارید' مگر اینکه دلیل محکمی برای ماژولارکردن با رویدادهای سراسری وجود داشته باشد'.

---

## Summary
## خلاصه

| Task                   | Location in JCB                  | Purpose                            |
| ---------------------- | -------------------------------- | ---------------------------------- |
| Add helper methods     | Libs & Helpers → Admin/Site/Both | Define reusable PHP functions      |
| Call helper methods    | In views/models                  | Execute logic from helper class    |
| Add custom helper file | File & Folder Inclusion          | Include standalone helper classes  |
| Use global events      | Component → Helper               | Trigger helper logic automatically |
| وظیفه                   | محل در JCB                  | هدف                            |
| ---------------------- | -------------------------------- | ---------------------------------- |
| افزودن متدهای هلپر     | Libs & Helpers → ادمین/سایت/هر دو | تعریف توابع PHP قابل‌استفادهٔ مجدد      |
| فراخوانی متدهای هلپر    | در ویوها/مدل‌ها                  | اجرای منطق از کلاس هلپر    |
| افزودن فایل هلپر سفارشی | File & Folder Inclusion          | گنجاندن کلاس‌های هلپر مستقل  |
| استفاده از رویدادهای سراسری      | Component → Helper               | اجرای خودکار منطق هلپر |

---

## Final Notes
## نکات پایانی

Adding helper methods is a fundamental technique in Joomla Component Builder development. It enables you to centralize functionality, reuse logic efficiently, and maintain cleaner component code.
افزودن متدهای هلپر روشی بنیادین در توسعهٔ جوملا کامپوننت بیلدر است. این کار به شما امکان می‌دهد قابلیت‌ها را متمرکز کنید،، منطق را به‌طور کارآمد دوباره به‌کار ببرید و کد کامپوننت تمیزتری نگه دارید.

Experiment with both built-in helper areas and global events to determine the structure that best fits your project.
با هر دو بخش هلپر داخلی- و رویدادهای سراسری آزمایش کنید تا ساختاری را بیابید که با پروژهٔ شما بیشترین تناسب را دارد.

---
