# Setup Site Edit View in Joomla Component Builder
# راه‌اندازی ویوی ویرایش سایت در جوملا کامپوننت بیلدر

Learn how to configure and enable editing for an **Admin View** on the **front-end site** using Joomla Component Builder (JCB). This allows users to **create** and **edit** component items directly from the public interface - with permissions controlling who can do what. Frontend Site Views now share the same modular building blocks highlighted across the documentation: a main Dynamic Get feeds your templates, optional Custom Gets power additional layouts or libraries, and reusable custom code placeholders keep your logic tidy.
نحوه پیکربندی و فعال‌سازی ویرایش یک **ویوی مدیریتی** در سایت **front-end** با استفاده از جوملا کامپوننت بیلدر (JCB). را بیاموزید این کار به کاربران امکان می‌دهد **ایجاد** و **ویرایش** آیتم‌های کامپوننت را مستقیماً از رابط عمومی - ایجاد کنند درحالی‌که مجوزها تعیین می‌کنند چه کسی چه کاری می‌تواند انجام دهد. ویوهای سایت فرانت‌اند اکنون از همان بلوک‌های سازنده ماژولاری استفاده می‌کنند که در سراسر مستندات برجسته شده‌اند: یک Dynamic Get اصلی، داده‌های قالب‌های شما را فراهم می‌کند، Custom Getهای اختیاری لایه‌ها یا کتابخانه‌های اضافی را پشتیبانی می‌کنند و پلیس هولدرهای کد سفارشیِ قابل‌استفادهٔ مجدد منطق شما را مرتب نگه می‌دارند.

---

## 1. Add Admin View to the Front-End Site
## ۱. افزودن ویوی ادمین به -صفحه سایت

[00:00:00](https://www.youtube.com/watch?v=tmB22d9dQ4M&t=00h00m00s)

JCB enables linking an **Admin View** (the backend editing interface) to the **front-end** of your Joomla website so that users can edit or submit data from the site.
JCB امکان پیوند دادن یک ویوی مدیریتی **Admin View** (the backend editing interface) به **front-end** وب‌سایت جوملای شما را فراهم می‌کند تا کاربران بتوانند داده‌ها را از سایت ویرایش یا ارسال کنند.

1. **Compile and install** your component using JCB's compiler.
1. **کامپوننت خود را با استفاده از کامپایلر JCB کامپایل و نصب کنید** '.
2. Open your installed component in Joomla.
2. کامپوننت نصب‌شدهٔ خود را در جوملا باز کنید.
3. In this example, the **Demo Component** contains an Admin View called **"Looks"**.
3. در این مثال، **کامپوننت نمایشی** شامل یک ویوی مدیریتی به نام **"Looks"** است.
4. If you open the *List View* for "Looks", you'll find fields such as:
4. اگر *ویوی لیست* مربوط به "Looks"، you'll find fields such as: را باز کنید فیلدهایی مانند این‌ها را خواهید دید

   * Email
   * ایمیل
   * Mobile phone
   * تلفن همراه
   * Date of birth
   * تاریخ تولد
   * Image
   * تصویر
   * Website
   * وب‌سایت
   * Publishing, Permissions, and Structure settings
   * انتشار، مجوزها، و تنظیمات ساختار

These fields collectively form what JCB calls an **Admin View** - a structure defining how records are created and edited in your component.
این فیلدها در کنار هم چیزی را تشکیل می‌دهند که JCB آن را **ویوی مدیریتی** می‌نامد - ساختاری که نحوه ایجاد و ویرایش رکوردها در کامپوننت شما را تعریف می‌کند.

---

## 2. Add Editing Area to the Front-End
## ۲. افزودن ناحیهٔ ویرایش به -پایان

[00:01:50](https://www.youtube.com/watch?v=tmB22d9dQ4M&t=00h01m50s)

To make the Admin View editable from the site front-end:
برای ویرایش‌پذیر کردن ویوی مدیریتی از سایت front-end:

1. Go to the **Permissions tab** in your component's view configuration.
1. به زبانهٔ **مجوزها** در پیکربندی ویوی' کامپوننت. خود بروید
2. You'll see controls for:
2. کنترل‌های مربوط به را مشاهده خواهید کرد'll:

   * **Global permissions** (set in *Options*)
   * **مجوزهای سراسری** (تنظیم‌شده در *گزینه‌ها*)
   * **Local permissions** (per view)
   * **مجوزهای محلی** (برای هر ویو)

For example:
برای مثال:

* If the public users should be able to **submit new items**, set **"Create"** to *Allow*.
* اگر کاربران عمومی باید بتوانند **موارد جدید ارسال کنند**، گزینهٔ **"Create"** را روی *Allow* تنظیم کنید.
* To let them **edit their own submissions**, also set **"Edit Own"** and **"Edit State"** to *Allow*.
* برای اینکه بتوانند **ارسالی‌های خود را ویرایش کنند**، گزینه‌های **"Edit Own"** و **"Edit State"** را نیز روی *Allow* تنظیم کنید.

> **Tip:** These permissions apply both globally and locally per view. Make sure both are configured correctly if edits are not visible on the site.
> **نکته:** این مجوزها هم به‌صورت سراسری و هم به‌صورت محلی برای هر ویو اعمال می‌شوند. اگر ویرایش‌ها در سایت نمایش داده نمی‌شوند مطمئن شوید که هر دو به‌درستی پیکربندی شده‌اند.

---

## 3. Understand the Two Permission Switches
## ۳. شناخت دو کلید مجوز

[00:03:30](https://www.youtube.com/watch?v=tmB22d9dQ4M&t=00h03m30s)

There are **two main permission switches** that determine front-end access:
**دو کلید اصلی مجوز** وجود دارد که دسترسی front-end: را تعیین می‌کنند

1. **Global Switch:** Located under *Options* - controls access across the entire component.
1. **کلید سراسری:** در *گزینه‌ها* قرار دارد - دسترسی را در سراسر کامپوننت کنترل می‌کند.
2. **Local Switch:** Found in each Admin View - controls access for that specific view.
2. **سوئیچ محلی:** در هر ویوی مدیریتی یافت می‌شود - دسترسی به همان ویو را کنترل می‌کند.

If a front-end edit form does not appear or fails to open, revisit these settings to ensure the appropriate user group (e.g., *Registered* or *Author*) has editing permissions.
اگر فرم ویرایش front-end نمایش داده نمی‌شود یا باز نمی‌شود، این تنظیمات را دوباره بررسی کنید تا مطمئن شوید گروه کاربری مناسب (مثلاً..، *Registered* یا *Author*) مجوزهای ویرایش را دارد.

---

## 4. Enable Site Edit View in Component Settings
## ۴. فعال‌سازی ویوی ویرایش سایت در تنظیمات کامپوننت

[00:04:21](https://www.youtube.com/watch?v=tmB22d9dQ4M&t=00h04m21s)

Now enable JCB to generate the code for the Site Edit View.
اکنون JCB را فعال کنید تا کد ویوی ویرایش سایت را تولید کند.

1. Open **JCB → Components** and select your component.
1. **JCB → کامپوننت‌ها** را باز کنید و کامپوننت خود را انتخاب کنید.

2. In the **Settings** tab, open the configuration that lists all linked Admin Views.
2. در زبانه **تنظیمات**، پیکربندی‌ای را باز کنید که همه ویوهای ادمین پیوندشده را فهرست می‌کند.

3. Ensure **"Edit/Create Site View"** is set to **Yes**.
3. مطمئن شوید که **"ویوی ویرایش/ایجاد سایت"** روی **بله** تنظیم شده است.

   * This tells JCB to automatically generate a **Site View**, **Model**, and **Controller** for this Admin View.
   * این به JCB می‌گوید که به‌طور خودکار یک **ویوی سایت**، **Model**، و **Controller** برای این ویوی مدیریتی تولید کند.
   * The front-end form will then be available for editing or creating items.
   * سپس فرم سمت-کاربر برای ویرایش یا ایجاد موارد در دسترس خواهد بود.

4. Click **Save**, then **Save & Close**.
4. روی **ذخیره**، کلیک کنید سپس **ذخیره & بستن**.

5. Re-compile your component and re-install it.
5. کامپوننت خود را دوباره -کامپایل- و دوباره نصب کنید.

---

## 5. Inspect Generated Code: MVC Structure
## ۵. بررسی کد تولیدشده: ساختار MVC

[00:06:05](https://www.youtube.com/watch?v=tmB22d9dQ4M&t=00h06m05s)

After compilation, check your Joomla installation:
پس از کامپایل، نصب جوملای خود را بررسی کنید:

* Navigate to `/components/com_yourcomponent/`
* به `/components/com_yourcomponent/` بروید
* You will find:
* موارد زیر را خواهید یافت:

  * `/controllers/look.php`
  * `/models/look.php`
  * `/views/look/`

Each corresponds to the **Model-View-Controller** (MVC) files that JCB created.
هرکدام با فایل‌های **مدل-ویو-کنترلر** (MVC) مطابقت دارد که JCB ایجاد کرده است.

The generated code is similar to the backend but adapted for the front-end. It includes necessary scripts, form handling, and layout adjustments suitable for site users.
کد تولیدشده مشابه بخش بک‌اند است اما برای front-end. سازگار شده است این کد شامل اسکریپت‌های لازم،، مدیریت فرم و تنظیمات لایهٔ مناسب برای کاربران سایت است.

> **Note:** Although the code is created, JCB does not automatically generate menu links or buttons to access these front-end forms. These need to be added manually.
> **یادداشت:** اگرچه کد ایجاد شده است، JCB به‌طور خودکار لینک‌های منو یا دکمه‌هایی برای دسترسی به این فرم‌های فرانت-اند تولید نمی‌کند. این موارد باید به‌صورت دستی اضافه شوند.

---

## 6. Add Manual Links to the Front-End
## ۶. افزودن لینک‌های دستی به فرانت-اند

[00:07:51](https://www.youtube.com/watch?v=tmB22d9dQ4M&t=00h07m51s)

To enable users to access and edit specific items from the site:
برای فراهم‌کردن دسترسی کاربران به آیتم‌های مشخص و امکان ویرایش آن‌ها از سایت:

1. Go to **JCB → Site Views**.
1. به **JCB → ویوهای سایت** بروید.
2. You'll see:
2. شما'خواهید دید:

   * `Looks` (list view)
   * `Looks` (ویوی لیست)
   * `Looking` (possibly a related view)
   * `Looking` (احتمالاً یک ویوی مرتبط)

Since the "Look" site edit view was auto-generated, you do not need to create it again. However, you must manually create **links** to it.
ازآنجاکه ویوی ویرایش سایت "Look" به‌صورت خودکار-تولید، شده است نیازی نیست دوباره آن را ایجاد کنید. بااین‌حال، باید به‌صورت دستی **لینک‌هایی** به آن اضافه کنید.

3. Open **Dynamic GETs** in JCB.
3. **Dynamic GETs** را در JCB باز کنید.
4. Locate the dynamic get entries for "Looks" and "Looking".
4. ورودی‌های Dynamic Get مربوط به "Looks" و "Looking". را پیدا کنید
5. Edit the "Looks" Dynamic Get - in its **Custom Script** area, check for code that looks like this:
5. Dynamic Get مربوط به "Looks" را - در بخش **Custom Script** آن ویرایش کنید، و کدی شبیه به این را بررسی کنید:

   ```php
   if ($cando->get('core.edit')) {
       $item->edit_link = '<a href="' . JRoute::_('index.php?option=com_demo&view=look&id=' . (int) $item->id) . '">Edit</a>';
   }
   ```

This snippet dynamically adds an **Edit button** for users who have permission.
The helper method `getAction()` determines whether the logged-in user can edit the specific item.
این قطعه‌کد به‌صورت پویا یک دکمهٔ **ویرایش** برای کاربرانی که مجوز دارند اضافه می‌کند.
متد هلپر `getAction()` تعیین می‌کند که آیا کاربر واردشده- می‌تواند مورد مشخصی را ویرایش کند یا خیر.

---

## 7. Add Button to Create New Items
## ۷. افزودن دکمه برای ایجاد آیتم‌های جدید

[00:11:19](https://www.youtube.com/watch?v=tmB22d9dQ4M&t=00h11m19s)

To let users create new items from the front end:
برای اینکه کاربران بتوانند از سمت کاربر آیتم‌های جدید ایجاد کنند:

1. Copy the edit button script used in the Dynamic Get.
1. اسکریپت دکمه ویرایش استفاده‌شده در Dynamic Get را کپی کنید.

2. Modify the link to point to **ID = 0** (new item):
2. پیوند را طوری تغییر دهید که به **شناسه = 0** (آیتم جدید) اشاره کند:

   ```php
   <a href="index.php?option=com_demo&view=look&id=0">Create New Look</a>
   ```

3. Place this button before your list or table of items in the Site View.
3. این دکمه را پیش از فهرست یا جدول آیتم‌ها در ویوی سایت قرار دهید.

This adds a "New Look" button that loads the front-end creation form.
این کار دکمهٔ "افزودن Look" را اضافه می‌کند که فرم ایجاد فرانت-اند را بارگذاری می‌کند.

---

## 8. Understand the Helper Class and Permissions Logic
## ۸. آشنایی با کلاس هلپر و منطق مجوزها

[00:12:23](https://www.youtube.com/watch?v=tmB22d9dQ4M&t=00h12m23s)

JCB automatically adds a helper file to your component, e.g.:
JCB به‌طور خودکار یک فایل هلپر به کامپوننت شما اضافه می‌کند، برای.مثال.:

`/components/com_demo/helpers/demo.php`

In this file, locate the method:
در این فایل، متد زیر را پیدا کنید:

```php
public static function getAction($itemId)
```

This method:
این متد:

* Checks user permissions (`core.edit`, `core.edit.own`, `core.create`)
* مجوزهای کاربر را بررسی می‌کند (`core.edit`، `core.edit.own`، `core.create`)
* Returns an object containing boolean values indicating what the user can do
* یک شیء حاوی مقادیر بولی برمی‌گرداند که نشان می‌دهد کاربر چه کارهایی می‌تواند انجام دهد
* Is used by the dynamic get script to show or hide edit/create links
* اسکریپت Dynamic Get از آن برای نمایش یا پنهان‌کردن پیوندهای ویرایش/ایجاد استفاده می‌کند

> **Tip:** You can use `var_dump($cando); exit;` to debug and inspect what actions are available to the logged-in user.
> **نکته:** می‌توانید از `var_dump($cando); exit;` برای اشکال‌زدایی و بررسی اقداماتی که برای کاربر واردشده- در دسترس هستند استفاده کنید.

---

## 9. Verify and Adjust Permission Behavior
## ۹. تأیید و تنظیم رفتار مجوزها

[00:14:33](https://www.youtube.com/watch?v=tmB22d9dQ4M&t=00h14m33s)

If front-end editing or creation does not work:
اگر ویرایش یا ایجاد در فرانت- کار نمی‌کند:

* Check the **Authorise** setting for your Site View ("Looks").
* تنظیم **مجوزدهی** را برای ویوی سایت خود بررسی کنید ("Looks").
* Ensure the **Permissions structure** is correctly aligned with your component's logic.
* مطمئن شوید ساختار **مجوزها** به‌درستی با منطق کامپوننت' شما. هماهنگ است

Remember:
به‌خاطر داشته باشید:

> JCB automatically injects a comprehensive permission structure into every Admin and Site View it generates. Always verify both **Global** and **Local** permissions before troubleshooting.
> JCB به‌طور خودکار ساختار جامع مجوزها را در هر ویوی ادمین و ویوی سایتی که تولید می‌کند درج می‌کند. پیش از عیب‌یابی همیشه مجوزهای **سراسری** و **محلی** را بررسی کنید.

---

### Summary
### خلاصه

By following these steps, you have:
با دنبال‌کردن این مراحل، شما:

* Enabled a Site Edit View for an Admin View ("Look")
* یک ویوی ویرایش سایت را برای یک ویوی ادمین ("Look") فعال کردید
* Allowed users to edit and create records on the front end
* به کاربران اجازه دادید رکوردها را در سمت کاربر ویرایش و ایجاد کنند
* Controlled access via JCB's built-in permission system
* دسترسی را از طریق سامانهٔ مجوز داخلی JCB' کنترل کردید-
* Added manual links to handle "Edit" and "New" functionality
* لینک‌های دستی برای پشتیبانی از قابلیت "ویرایش" و "جدید" اضافه کردید
* Understood how `getAction()` manages permissions dynamically
* درک کردید که `getAction()` چگونه مجوزها را به‌صورت پویا مدیریت می‌کند

---
