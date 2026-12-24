# **Component Scripts**
# **اسکریپت‌های کامپوننت**

[Watch the video on YouTube](https://www.youtube.com/watch?v=xY9TWQrF8AQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
(*Click on any timestamp below to jump to that moment in the video.*)
[تماشای ویدیو در YouTube](https://www.youtube.com/watch?v=xY9TWQrF8AQ&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
(*برای رفتن به آن لحظه از ویدیو روی هر یک از مهرهای زمانی زیر کلیک کنید.*)

---

## **Overview**
## **مرور**

In this tutorial, we explore the **Scripts tab** in **Joomla Component Builder (JCB)**.
This section enables developers to add **custom global scripting** to their components - including helper methods, CSS, JavaScript libraries, MySQL dumps, and dashboard data integration.
در این آموزش، ما زبانهٔ **Scripts tab** را در **جوملا کامپوننت بیلدر (JCB)**.
این بخش به توسعه‌دهندگان امکان می‌دهد **اسکریپت‌نویسی سراسری سفارشی** را به کامپوننت‌های خود اضافه کنند- از جمله متدهای هلپر، CSS، کتابخانه‌های جاوااسکریپت، دامپ‌های MySQL، و یکپارچه‌سازی داده‌های داشبورد.

These options empower you to extend your component's functionality **without modifying the core JCB logic**, allowing better control and maintainability.
این گزینه‌ها به شما امکان می‌دهند قابلیت‌های کامپوننت خود را گسترش دهید'**بدون تغییر منطق اصلی JCB**، و کنترل و نگهداشت‌پذیری بهتری داشته باشید.

---

## **1. The Scripts Tab Overview**
## **1. مرور زبانه Scripts**

[00:00:00](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h00m00s)

The **Scripts Tab** in JCB allows you to integrate custom scripting into your component in a **global or per-view** scope.
Here you can:
تب **اسکریپت‌ها** در JCB به شما امکان می‌دهد اسکریپت‌نویسی سفارشی را در کامپوننت خود در محدوده‌ای **سراسری یا برای هر-ویو** ادغام کنید.
در اینجا می‌توانید:

* Add PHP helper methods.
* متدهای هلپر PHP اضافه کنید.
* Load CSS and JavaScript libraries (like UIKit or FooTable).
* کتابخانه‌های CSS و جاوااسکریپت (مانند UIKit یا FooTable) را بارگذاری کنید.
* Include global CSS or admin events.
* CSS سراسری یا رویدادهای ادمین را اضافه کنید.
* Add MySQL dumps.
* تخلیه‌های MySQL را اضافه کنید.
* Create dashboard methods to dynamically populate backend data.
* متدهای داشبوردی ایجاد کنید تا داده‌های بک‌اند به‌صورت پویا پر شوند.

This tab is designed primarily for developers who wish to inject logic directly into the component.
این زبانه عمدتاً برای توسعه‌دهندگانی طراحی شده است که می‌خواهند منطق را مستقیماً به کامپوننت تزریق کنند.

---

## **2. Create User Helper Method**
## **2. ایجاد متد هلپر کاربر**

[00:00:47](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h00m47s)

The **User Helper Method** allows you to write **custom PHP functions** that extend your component's functionality.
**متد هلپر کاربر** به شما امکان می‌دهد **توابع PHP سفارشی** بنویسید که قابلیت‌های کامپوننت' شما را گسترش می‌دهند.

> **Note:**
> This feature is for developers comfortable with PHP.
> JCB will not generate logic automatically - you'll need to script it.
> **توجه:**
> این قابلیت برای توسعه‌دهندگانی است که با PHP راحت هستند.
> JCB منطق را به‌صورت خودکار تولید نمی‌کند - شما' باید آن را اسکریپت‌نویسی کنید.

### **Example: Creating a User Automatically**
### **مثال: ایجاد خودکار کاربر**

[00:01:29](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h01m29s)

Using the **Cost-Benefit Projection Tool** as an example:
با استفاده از **ابزار پیش‌بینی هزینه-فایده** به‌عنوان نمونه:

* In the "Company" admin view, when adding a new company, if a user isn't selected but an email is entered, the component can **automatically create a Joomla user**.
* در ویوی ادمین "شرکت"، هنگام افزودن یک شرکت جدید، اگر کاربری' انتخاب نشده باشد اما ایمیلی وارد شده باشد، کامپوننت می‌تواند **به‌طور خودکار یک کاربر جوملا ایجاد کند**.
* The helper method defines how this user is created and linked.
* متد هلپر نحوه ایجاد و پیوند دادن این کاربر را تعریف می‌کند.

This behavior is triggered inside the controller's `postSaveHook()` method.
این رفتار درون متد کنترلر's `postSaveHook()` فعال می‌شود.

---

### **Locating the PostSaveHook**
### **یافتن PostSaveHook**

[00:02:38](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h02m38s)

In the component's admin view:
در ویوی ادمین کامپوننت's:

1. Go to **Admin View → PHP tab**.
1. به **تب PHP ویوی ادمین →** بروید.
2. Locate the `postSaveHook` method.
2. متد `postSaveHook` را پیدا کنید.
3. This is where you can execute custom logic after a record is saved.
3. اینجا می‌توانید پس از ذخیره یک رکورد منطق سفارشی را اجرا کنید.

Within the method:
درون متد:

```php
if (!$userExists) {
    $userId = [[[Component]]]Helper::create_user($validData);
}
```

* The `[[[Component]]]` placeholder will be replaced by your component's codename.
* پلیس هولدر `[[[Component]]]` با نام رمز کامپوننت شما' جایگزین می‌شود.
* The helper method `create_user` is defined in your component's helper class.
* متد هلپر `create_user` در کلاس هلپر کامپوننت'تان تعریف شده.

---

### **Helper Class Implementation**
### **پیاده‌سازی کلاس هلپر**

[00:04:13](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h04m13s)

Inside the helper class (e.g., `costbenefitprojectionHelper`), create your helper function:
در کلاس هلپر (e.g.، `costbenefitprojectionHelper`)، تابع هلپر خود را ایجاد کنید:

```php
public static function create_user($validData)
{
    // Generate password if none provided
    if (empty($validData['password'])) {
        $validData['password'] = self::randomString();
    }

    // Create Joomla user
    $user = new JUser;
    if (!$user->bind($validData)) {
        return false;
    }

    $user->save();
    return $user->id;
}
```

This method:
این متد:

* Generates a password if none exists.
* اگر گذرواژه‌ای وجود نداشته باشد آن را ایجاد می‌کند.
* Creates and saves the Joomla user.
* کاربر جوملا را ایجاد و ذخیره می‌کند.
* Returns the new user's ID.
* شناسه کاربر جدید را برمی‌گرداند's ID.

[00:06:41](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h06m41s)

After saving, the ID is stored in the company record, linking the user and company automatically.
پس از ذخیره‌سازی، شناسه در رکورد شرکت ذخیره می‌شود، و کاربر و شرکت را به‌طور خودکار به هم پیوند می‌دهد.

---

## **3. Add UIKit and FooTable Libraries**
## **3. افزودن کتابخانه‌های UIKit و FooTable**

[00:07:01](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h07m01s)

You can enable popular CSS/JS frameworks with a toggle:
می‌توانید چارچوب‌های محبوب CSS/JS را با یک کلید تغییر وضعیت فعال کنید:

* **UIKit**: Adds responsive UI components automatically.
* **UIKit**: مؤلفه‌های رابط کاربری واکنش‌گرا را به‌طور خودکار اضافه می‌کند.
* **FooTable**: Enables dynamic tables.
* **FooTable**: جدول‌های پویا را فعال می‌کند.

These libraries are automatically included in your media folder and linked in your component.
این کتابخانه‌ها به‌طور خودکار در پوشه رسانه شما گنجانده شده و در کامپوننت شما پیوند داده می‌شوند.

> **Tip:**
> You don't need to manually enqueue them - JCB handles that dynamically.
> **نکته:**
> You don't need to manually enqueue them - JCB handles that dynamically.

---

## **4. Add Global CSS for the Admin Backend**
## **4. افزودن CSS سراسری برای بخش مدیریت**

[00:07:32](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h07m32s)

If you want to style your admin interface globally:
اگر می‌خواهید رابط ادمین خود را به‌صورت سراسری استایل‌دهی کنید:

* Add your CSS inside this section.
* CSS خود را در این بخش اضافه کنید.
* It will apply to **all admin views** of your component.
* این کار روی **همه ویوهای ادمین** کامپوننت شما اعمال می‌شود.

Example:
مثال:

```css
.icon-48-dashboard {
    color: #4CAF50;
}
```

---

## **5. Add Custom PHP Helper Admin Class**
## **5. افزودن کلاس هلپر PHP سفارشی ادمین**

[00:07:46](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h07m46s)

This field lets you inject custom PHP code into your **Helper_Admin class**, such as:
این فیلد به شما امکان می‌دهد کد PHP سفارشی را در کلاس **Helper_Admin** قرار دهید، مانند:

* Custom admin utilities
* ابزارهای کاربردی سفارشی ادمین
* Event triggers
* محرک‌های رویداد
* Helper functions for backend scripts
* توابع هلپر برای اسکریپت‌های بخش مدیریت

---

## **6. Add Global Admin Event**
## **6. افزودن رویداد سراسری ادمین**

[00:08:03](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h08m03s)

The **Global Admin Event** switch lets you add functions that execute **on every backend page load**.
کلید **رویداد سراسری ادمین** به شما امکان می‌دهد توابعی اضافه کنید که **با هر بار بارگذاری صفحه بخش مدیریت** اجرا می‌شوند.

When enabled:
هنگامی که فعال باشد:

* JCB triggers a predefined global event function.
* JCB یک تابع رویداد سراسری از پیش تعریف‌شده را اجرا می‌کند.
* You can place any repetitive admin task inside it.
* می‌توانید هر کار تکراری ادمین را درون آن قرار دهید.

Example:
مثال:

```php
public static function loadDropboxAjax($doc)
{
    $script = "console.log('Dropbox Ajax Loaded');";
    $doc->addScriptDeclaration($script);
}
```

This will inject the script globally across backend views.
این کار اسکریپت را به‌صورت سراسری در ویوهای بخش مدیریت قرار می‌دهد.

[00:10:59](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h10m59s)

This is ideal for automation tasks such as syncing data, checking Dropbox updates, or loading assets dynamically.
این قابلیت برای کارهای خودکارسازی مانند همگام‌سازی داده‌ها، بررسی به‌روزرسانی‌های Dropbox، یا بارگذاری پویا‌ی دارایی‌ها ایده‌آل است.

---

## **7. Add Custom PHP Helper Site View**
## **7. افزودن ویوی سایت هلپر PHP سفارشی**

[00:11:44](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h11m44s)

Front-end helpers differ from admin ones for **security and access control**.
You can add front-end specific helper methods, ensuring only safe logic runs publicly.
هلپرهای فرانت‌اند با هلپرهای ادمین برای - امنیت و کنترل دسترسی ** متفاوت هستند **.
می‌توانید متدهای هلپر مخصوص فرانت‌اند اضافه کنید - تا مطمئن شوید که فقط منطق امن به‌صورت عمومی اجرا می‌شود ،.

Example use:
نمونه کاربرد:

* Syncing user data.
* همگام‌سازی داده‌های کاربر.
* Running Ajax updates securely on the front end.
* اجرای امن به‌روزرسانی‌های Ajax در فرانت‌اند.

---

## **8. Add MySQL Dump**
## **8. افزودن تخلیه MySQL**

[00:13:49](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h13m49s)

You can import **SQL dump files** here rather than per view.
This is useful for:
می‌توانید در اینجا **فایل‌های دامپ SQL** را به‌جای هر ویو وارد کنید.
این برای موارد زیر مفید است:

* Preloading tables.
* پیش‌بارگذاری جدول‌ها.
* Adding default data on installation.
* افزودن داده‌های پیش‌فرض هنگام نصب.

> **Note:**
> Avoid adding the same SQL twice; JCB merges all dumps into a single installation file.
> **نکته:**
> از افزودن دوباره همان SQL خودداری کنید; JCB همه تخلیه‌ها را در یک فایل نصب ادغام می‌کند.

---

## **9. Dashboard Methods**
## **9. متدهای داشبورد**

[00:14:23](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h14m23s)

**Dashboard Methods** let you show dynamic data directly on the component's backend dashboard - no extra view needed.
**متدهای داشبورد** به شما امکان می‌دهند داده‌های پویا را مستقیماً در داشبورد بخش مدیریت کامپوننت نمایش دهید's backend dashboard - بدون نیاز به ویوی اضافی.

Example: Display usage statistics.
مثال: نمایش آمار استفاده.

```php
public function getUsageData()
{
    // Custom data logic
    return $this->calculateUsage();
}
```

Convention:
قاعده نام‌گذاری:

* Methods starting with `get` automatically become available as `$this->usagedata`.
* متدهایی که با `get` شروع می‌شوند به‌طور خودکار به‌عنوان `$this->usagedata` در دسترس قرار می‌گیرند.
* The "get" prefix is dropped, and the remaining part is made lowercase.
* پیشوند "get" حذف می‌شود، و بخش باقی‌مانده به حروف کوچک تبدیل می‌شود.

So `getUsageData()` → `$this->usagedata`.
بنابراین `getUsageData()` → `$this->usagedata`.

You can reference it in HTML like:
می‌توانید در HTML به این شکل به آن ارجاع دهید:

```php
<?php if ($this->usagedata): ?>
  <table>
    <!-- display data -->
  </table>
<?php endif; ?>
```

---

## **10. Adding Data to a Page**
## **10. افزودن داده به یک صفحه**

[00:18:06](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h18m06s)

You can use dashboard methods to prepare and pass data to the view:
می‌توانید از متدهای داشبورد برای آماده‌سازی و ارسال داده به ویو استفاده کنید:

* Return arrays or objects.
* آرایه‌ها یا آبجکت‌ها را برگردانید.
* Loop through them in HTML templates.
* در قالب‌های HTML روی آن‌ها حلقه بزنید.

Alternatively, you can use simple PHP or even just HTML for static dashboard elements, such as:
همچنین می‌توانید برای عناصر ایستای داشبورد، از PHP ساده یا حتی فقط HTML استفاده کنید، مانند:

* Developer notes.
* یادداشت‌های توسعه‌دهنده.
* RSS feeds.
* خوراک‌های RSS.
* Component info.
* اطلاعات کامپوننت.

[00:20:34](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h20m34s)

Example:
مثال:

```php
<?php echo $this->rssfeed; ?>
```

---

## **Conclusion**
## **نتیجه‌گیری**

[00:21:27](https://www.youtube.com/watch?v=xY9TWQrF8AQ&t=00h21m27s)

The **Scripts Tab** provides advanced developers with a flexible framework to:
**تب Scripts** چارچوبی انعطاف‌پذیر در اختیار توسعه‌دهندگان پیشرفته قرار می‌دهد تا:

* Add logic beyond the auto-generated code.
* منطقی فراتر از کد تولیدشده به‌صورت خودکار- اضافه کنید.
* Extend helpers and controllers.
* هلپرها و کنترلرها را گسترش دهید.
* Load dynamic data and styling.
* داده‌های پویا و استایل‌دهی را بارگذاری کنید.
* Automate tasks through global events.
* کارها را از طریق رویدادهای سراسری خودکار کنید.

If used wisely, it turns JCB into a **powerful rapid application framework** capable of handling sophisticated custom logic seamlessly within Joomla.
اگر عاقلانه استفاده شود، JCB را به یک **چارچوب قدرتمند توسعه سریع اپلیکیشن** تبدیل می‌کند که می‌تواند منطق سفارشی پیچیده را به‌طور یکپارچه در جوملا مدیریت کند.

---

### **Summary of Key Script Areas**
### **خلاصه بخش‌های کلیدی اسکریپت**

| Feature            | Purpose                              |
| ------------------ | ------------------------------------ |
| User Helper        | Automate user-related actions        |
| UIKit/FooTable     | Add front-end UI libraries           |
| Global CSS         | Style all admin pages                |
| Helper Admin/Site  | Extend logic for backend or frontend |
| Global Admin Event | Run scripts across backend pages     |
| MySQL Dump         | Load default data                    |
| Dashboard Methods  | Display dynamic data in admin panel  |
| قابلیت            | کاربرد                              |
| ------------------ | ------------------------------------ |
| هلپر کاربر        | خودکارسازی کنش‌های مرتبط با کاربر-        |
| UIKit/FooTable     | افزودن کتابخانه‌های رابط کاربری بخش سایت-           |
| CSS سراسری         | استایل‌دهی به همه صفحات ادمین                |
| هلپر ادمین/سایت  | گسترش منطق برای بخش مدیریت یا بخش سایت |
| رویداد سراسری ادمین | اجرای اسکریپت‌ها در صفحات بخش مدیریت     |
| خروجی MySQL         | بارگذاری داده‌های پیش‌فرض                    |
| متدهای داشبورد  | نمایش داده‌های پویا در پنل ادمین  |

---
