# **Setting Site View Permission in Joomla Component Builder**
# **تنظیم مجوز ویوی سایت در جوملا کامپوننت بیلدر**

> Video: *Setting Site View Permission* [00:00:00](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h00m00s)
> *(Click timestamps to view specific parts of the video)*
> ویدیو: *تنظیم مجوز ویوی سایت* [00:00:00](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h00m00s)
> *(برای مشاهدهٔ بخش‌های مشخصی از ویدیو روی زمان‌ها کلیک کنید)*

---

## **1. Overview**
## **1. مرور**

[00:00:00](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h00m00s)

In Joomla Component Builder (JCB), **Site View Permissions** control front-end access for each view in your component. Use them to determine who can view, create, edit, or delete data from the public-facing side of your extension.
By default, these permissions are set to **"Not Allowed"**, because JCB relies on Joomla's **Global Component Permissions**. Unless these are explicitly written to the database (either manually or via script), no site view will be accessible on the front end.
در جوملا کامپوننت بیلدر (JCB)، **مجوزهای ویوی سایت** دسترسی بخش کاربری- را برای هر ویو در کامپوننت شما کنترل می‌کنند. از آن‌ها برای تعیین افرادی که می‌توانند داده‌ها را از بخش عمومی افزونه شما مشاهده، ایجاد، ویرایش، یا حذف کنند استفاده کنید-.
به‌طور پیش‌فرض، این مجوزها روی **"مجاز نیست"**، تنظیم شده‌اند زیرا JCB به 's **مجوزهای سراسری کامپوننت**. جوملا متکی است مگر اینکه این موارد صریحاً در دیتابیس ثبت شوند (به‌صورت دستی یا از طریق اسکریپت)، هیچ ویوی سایتی در بخش کاربری قابل دسترسی نخواهد بود.

---

## **2. Example: Using the Sermon Distributor Demo**
## **2. مثال: استفاده از دمو توزیع موعظه**

[00:00:49](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h00m49s)

This tutorial uses the **Sermon Distributor** demo component (available as a JCB example).
In this component:
این آموزش از کامپوننت دمو **توزیع موعظه** (که به‌عنوان یک مثال JCB در دسترس است) استفاده می‌کند.
در این کامپوننت:

* Navigate to **Options → Permissions**.
* به **گزینه‌ها → مجوزها** بروید.
* Search for terms like **"Site"** to locate related permissions.
* برای یافتن مجوزهای مرتبط عباراتی مانند **"سایت"** را جستجو کنید.

You'll find entries such as:
مواردی مانند ': را خواهید دید

* `categories site access` (plural)
* `categories site access` (جمع)
* `category site access` (singular)
* `category site access` (مفرد)
* `preachers`, `series`, `sermons`, etc.
* `preachers`، `series`، `sermons`، و غیره.

Each of these determines whether a specific view is publicly accessible.
By default, their values are **"Inherit"**, which shows as **"Not Allowed"** unless set globally.
هر یک از این موارد تعیین می‌کند که آیا ویوی مشخصی برای عموم قابل دسترسی است یا نه.
به‌طور پیش‌فرض، مقادیر آن‌ها **"به ارث برده"** هستند که به‌صورت ،**مجاز نیست"" نمایش داده می‌شود** مگر اینکه به‌صورت سراسری تنظیم شده باشد.

> **Tip:** This default behavior prevents unauthorized front-end access until explicit permission is granted.
> **نکته:** این رفتار پیش‌فرض تا زمان اعطای مجوز صریح از دسترسی غیرمجاز به بخش کاربری- جلوگیری می‌کند.

---

## **3. Defining a Default Site View**
## **3. تعریف ویوی پیش‌فرض سایت**

[00:02:02](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h02m02s)

To improve user experience when permission issues arise, JCB provides a **Default View** mechanism.
برای بهبود تجربهٔ کاربری هنگام بروز مشکلات مجوز، JCB سازوکار **ویوی پیش‌فرض** را ارائه می‌دهد.

### **Steps to Configure a Default View**
### **مراحل پیکربندی ویوی پیش‌فرض**

1. Open **Component Builder → Components → [Your Component] → Settings → Site Views.**
1. **کامپوننت بیلدر → کامپوننت‌ها → [کامپوننت شما] → تنظیمات → ویوهای سایت.**
2. Add or edit a view.
2. یک ویو اضافه یا ویرایش کنید.
3. Enable the **Default View** checkbox.
3. کادر انتخاب **ویوی پیش‌فرض** را فعال کنید.

[00:02:40](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h02m40s)

The **Default View** acts as a fallback page when users try to access a restricted page.
It should typically be an **unrestricted page** that explains how users can gain access (e.g., by logging in or upgrading permissions).
**ویوی پیش‌فرض** به‌عنوان صفحه جایگزین عمل می‌کند زمانی که کاربران تلاش می‌کنند به صفحه‌ای محدودشده دسترسی پیدا کنند.
این صفحه معمولاً باید صفحه‌ای **بدون محدودیت** باشد که توضیح می‌دهد کاربران چگونه می‌توانند دسترسی بگیرند (برای مثال..، با ورود به سیستم یا ارتقای مجوزها).

[00:03:12](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h03m12s)

* Only **one** default view can exist.
* فقط **یک** ویوی پیش‌فرض می‌تواند وجود داشته باشد.
* If multiple are marked, JCB will use the **first** one encountered during compilation.
* اگر چند ویو به‌عنوان پیش‌فرض علامت‌گذاری شده باشند، JCB هنگام کامپایل از **اولین** موردی که با آن روبه‌رو شود استفاده می‌کند.

[00:03:52](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h03m52s)

When a restricted page is accessed, JCB automatically **redirects** the user to this default view-avoiding endless loops or 403 errors.
هنگامی که به صفحه‌ای محدودشده دسترسی پیدا می‌شود، JCB به‌طور خودکار کاربر را به این ویوی پیش‌فرض **تغییرمسیر می‌دهد**-تا از حلقه‌های بی‌پایان یا خطاهای 403 جلوگیری شود.

> **Note:**
> This feature prevents access errors but doesn't replace Joomla's permission logic-it's a graceful fallback mechanism.
> **توجه:**
> این قابلیت از خطاهای دسترسی جلوگیری می‌کند اما جایگزین منطق مجوزهای جوملا نمی‌شود't 's -این یک سازوکار جایگزین مناسب است'.

---

## **4. Adding Custom Post-Installation Scripts**
## **4. افزودن اسکریپت‌های پس از نصب سفارشی-**

[00:04:48](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h04m48s)

You can automatically guide administrators to set permissions properly using **custom PHP post-installation scripts**.
می‌توانید با استفاده از **اسکریپت‌های سفارشی PHP پس- از نصب**. مدیران را به‌طور خودکار برای تنظیم درست مجوزها راهنمایی کنید

### **Example: Add a Post-Flight Message**
### **مثال: افزودن یک پیام پس از نصب-**

In the **PHP (Post-Flight)** section of your component's *Install Script*:
در بخش **PHP (پس-از)نصب** کامپوننت's *اسکریپت نصب*: شما

```php
$app = \Joomla\CMS\Factory::getApplication();
$app->enqueueMessage(
    'First set the component global settings and permissions in the Options area. 
    The front end will not work as expected until each Site View has the correct access permissions.'
);
```

[00:05:54](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h05m54s)

You may also:
همچنین می‌توانید:

* Turn the message into a **link** directing to the Options page.
* پیام را به **پیوندی** تبدیل کنید که به صفحهٔ گزینه‌ها هدایت می‌کند.
* Add logic to **update permissions automatically** after installation.
* منطقی برای **به‌روزرسانی خودکار مجوزها** پس از نصب اضافه کنید.

> **Advanced Option:**
> Use scripting here to pre-set public access for site views if your component requires immediate front-end availability.
> **گزینه پیشرفته:**
> اگر کامپوننت شما به دسترس‌پذیری فوری در بخش کاربری نیاز دارد از اسکریپت‌نویسی در اینجا برای پیش‌-تنظیم دسترسی عمومی ویوهای سایت استفاده کنید-.

---

## **5. Understanding Site Root Behavior in Code**
## **5. درک رفتار ریشهٔ سایت در کد**

[00:06:38](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h06m38s)

Within the generated component code, JCB checks site view permissions using the **access file** (e.g., `access.xml`).
در کد کامپوننت تولیدشده، JCB مجوزهای ویوی سایت را با استفاده از **فایل دسترسی** (برای مثال..، `access.xml`). بررسی می‌کند

When a restricted view is accessed:
هنگامی که به یک ویوی محدودشده دسترسی پیدا می‌شود:

1. JCB checks if the user has permission.
1. JCB بررسی می‌کند که آیا کاربر مجوز دارد یا خیر.
2. If not, it **redirects** the user to the **default view**.
2. اگر کاربر مجوز نداشته باشد، او را به **ویوی پیش‌فرض** **تغییرمسیر می‌دهد**.
3. If the default view is not accessible (not the site root), JCB redirects to the **site's homepage**.
3. اگر ویوی پیش‌فرض قابل دسترسی نباشد (و منظور ریشه سایت نباشد)، JCB کاربر را به صفحه اصلی **سایت' هدایت می‌کند**.

[00:07:32](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h07m32s)

This ensures that front-end permission conflicts never crash or loop the site.
این کار تضمین می‌کند که تداخل مجوزهای بخش کاربری- هرگز باعث ازکارافتادن یا ایجاد حلقه در سایت نشود.

> **Example:**
> Access denied on `/category` view → Redirects to `/preachers` (default) → If `/preachers` not accessible → Redirects to homepage.
> **مثال:**
> دسترسی در ویوی `/category` رد شد → تغییرمسیر به `/preachers` (پیش‌فرض) → اگر `/preachers` قابل‌دسترسی نباشد → تغییرمسیر به صفحهٔ اصلی.

---

## **6. Example of Permission Error Handling**
## **6. نمونه‌ای از مدیریت خطای مجوز**

[00:08:57](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h08m57s)

If a user lacks permission, JCB will show a localized error, such as:
اگر کاربری مجوز نداشته باشد، JCB خطایی بومی‌سازی‌شده نمایش می‌دهد، مانند:

```
COM_SERMONDISTRIBUTOR_NOT_AUTHORISED_TO_VIEW_CATEGORIES
```

You can customize this message or even add logic to display a prompt (e.g., *"Please log in or purchase access to view this section."*).
می‌توانید این پیام را سفارشی‌سازی کنید یا حتی منطقی برای نمایش یک پیام اضافه کنید (e.g.، *"برای مشاهده این بخش وارد شوید یا دسترسی را خریداری کنید."*).

> **Improvement Idea:**
> Add a field in your component that allows admin users to set a **custom message** for unauthorized access.
> **ایدهٔ بهبود:**
> فیلدی در کامپوننت خود اضافه کنید که به کاربران ادمین امکان دهد **پیامی سفارشی** برای دسترسی غیرمجاز تنظیم کنند.

---

## **7. Using Custom Code Implementations**
## **7. استفاده از پیاده‌سازی‌های کد سفارشی**

[00:09:35](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h09m35s)

JCB supports **Custom Code Implementations**, allowing you to override generated code at compile time.
JCB از **پیاده‌سازی‌های کد سفارشی**، پشتیبانی می‌کند و به شما امکان می‌دهد کد تولیدشده را هنگام کامپایل لغو کنید.

Use this to:
از این قابلیت برای موارد زیر استفاده کنید:

* Insert custom access logic.
* منطق سفارشی دسترسی را درج کنید.
* Change redirection behavior.
* رفتار تغییرمسیر را تغییر دهید.
* Modify permission-related messages.
* پیام‌های مرتبط با مجوز تغییر-.

[00:10:10](https://www.youtube.com/watch?v=gWjQjdhYqXI&t=00h10m10s)

For more detailed customization examples, see JCB's dedicated tutorial on **Custom Code Implementation**.
برای نمونه‌های سفارشی‌سازی دقیق‌تر، آموزش اختصاصی JCB' درباره **پیاده‌سازی کد سفارشی**. را ببینید

---

## **8. Summary**
## **8. خلاصه**

| Feature                 | Description                                  |
| ----------------------- | -------------------------------------------- |
| **Default Permission**  | "Not Allowed" unless explicitly granted      |
| **Default View**        | Redirect fallback for unauthorized access    |
| **Post-Install Script** | Displays setup reminders or auto-sets access |
| **Code-Level Control**  | Redirects to safe views or homepage          |
| **Custom Code**         | Modify or extend access control logic        |
| قابلیت                 | توضیحات                                  |
| ----------------------- | -------------------------------------------- |
| **مجوز پیش‌فرض**  | "مجاز نیست" مگر اینکه صراحتاً اعطا شود      |
| **ویوی پیش‌فرض**        | مسیر جایگزین برای دسترسی غیرمجاز    |
| **اسکریپت پس از نصب-** | یادآوری‌های راه‌اندازی را نمایش می‌دهد یا دسترسی را به‌طور خودکار-تنظیم می‌کند |
| **کنترل سطح کد-**  | به ویوهای امن یا صفحهٔ اصلی هدایت می‌کند          |
| **کد سفارشی**         | منطق کنترل دسترسی را تغییر می‌دهد یا گسترش می‌دهد        |

---

## **Best Practices**
## **بهترین روش‌ها**

* Always define a **Default View** to prevent redirect loops.
* همیشه یک **ویوی پیش‌فرض** تعریف کنید تا از حلقه‌های تغییر مسیر جلوگیری شود.
* Use **Custom Post-Flight scripts** to remind or enforce permission settings.
* از **اسکریپت‌های پس از فلایت سفارشی-** برای یادآوری یا اعمال تنظیمات مجوز استفاده کنید.
* Customize error messages for better UX.
* برای بهبود تجربه کاربری پیام‌های خطا را سفارشی‌سازی کنید.
* Use **Custom Code Implementations** for complex access logic.
* برای منطق پیچیده دسترسی از **پیاده‌سازی‌های کد سفارشی** استفاده کنید.
* Test your compiled component's front-end behavior after installation.
* رفتار بخش front'end کامپوننت- کامپایل‌شدهٔ خود را پس از نصب آزمایش کنید.

---
