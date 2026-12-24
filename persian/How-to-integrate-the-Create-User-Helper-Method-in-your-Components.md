# How to Integrate the Create User Helper Method in Your Components
# نحوهٔ یکپارچه‌سازی متد هلپر ایجاد کاربر در کامپوننت‌های شما

**Tutorial Source:** [Joomla Component Builder Tutorial Series](https://www.youtube.com/watch?v=ckFakaQ90JY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
**منبع آموزش:** [مجموعه آموزش‌های جوملا کامپوننت بیلدر](https://www.youtube.com/watch?v=ckFakaQ90JY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
---

## 1. Overview
## ۱. مرور

[00:00:00](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h00m00s)

The **Create User Helper Method** allows your Joomla Component to create Joomla Users dynamically from within your component views or actions. This is done using a built-in JCB Helper Class extension which adds reusable methods accessible across both front-end and back-end of your component.
**متد هلپر ایجاد کاربر** به کامپوننت جوملای شما امکان می‌دهد کاربران جوملا را به‌صورت پویا از داخل ویوها یا اکشن‌های کامپوننتتان ایجاد کند. این کار با استفاده از یک افزونهٔ داخلی کلاس هلپر JCB انجام می‌شود که متدهای قابل‌استفادهٔ مجددی را اضافه می‌کند که در بخش‌های فرانت‌اند و بک‌اند کامپوننتتان در دسترس هستند---.

This integration is helpful for components like job managers, membership systems, or expert directories-any place where a custom user creation process is needed.
این یکپارچه‌سازی برای کامپوننت‌هایی مانند سامانه‌های مدیریت مشاغل، سامانه‌های عضویت، یا فهرست‌های متخصصان-در هر مکانی که به فرایند سفارشی ایجاد کاربر نیاز باشد.

---

## 2. Understanding the Helper Class
## ۲. آشنایی با کلاس هلپر

[00:00:32](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h00m32s)

Each JCB-generated component contains a **Helper Class**-one for the administrator side and one for the site side.
هر کامپوننت تولیدشده با JCB- شامل یک **کلاس هلپر**-یکی برای بخش ادمین و دیگری برای بخش سایت.

You can locate it in:
می‌توانید آن را در این مسیر پیدا کنید:

```
/administrator/components/com_expertdatabase/helpers/expertdatabase.php
```

This file defines the main `expertdatabaseHelper` class.
It is **automatically loaded** by Joomla every time your component runs, ensuring all helper functions are globally available.
این فایل کلاس اصلی `expertdatabaseHelper` را تعریف می‌کند.
این کلاس **به‌طور خودکار بارگذاری می‌شود** توسط جوملا، هر بار که کامپوننت شما اجرا می‌شود تا همه توابع هلپر به‌صورت سراسری در دسترس باشند.

[00:01:28](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h01m28s)

In the JCB admin interface:
در رابط ادمین JCB:

1. Open **Component Builder Dashboard** → **Components** → select your component.
1. **داشبورد کامپوننت بیلدر** → **کامپوننت‌ها** → را باز کنید و کامپوننت خود را انتخاب کنید.
2. Scroll to **Library & Helpers**.
2. به **کتابخانه & هلپرها**. بروید
3. Locate the switch **Add Create User Helper Method** and toggle it **ON**.
3. کلید **افزودن متد هلپر ایجاد کاربر** را پیدا کنید و آن را **روشن** کنید.

[00:02:11](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h02m11s)

This command tells JCB to automatically include the "Create User" function in your helper class during compilation for both site and admin areas.
این دستور به JCB می‌گوید که تابع "Create User" را هنگام کامپایل به‌صورت خودکار در کلاس هلپر شما برای هر دو بخش سایت و ادمین قرار دهد.

---

## 3. The Create User Function
## ۳. تابع ایجاد کاربر

[00:03:00](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h03m00s)

Once enabled, JCB adds a method like this to your helper class:
پس از فعال‌سازی، JCB متدی مانند این را به کلاس هلپر شما اضافه می‌کند:

```php
public static function createUser($new)
```

You can call it using:
می‌توانید آن را به این شکل فراخوانی کنید:

```php
expertdatabaseHelper::createUser($new);
```

Where `$new` is an **array** containing user registration data:
که در آن `$new` یک **آرایه** حاوی داده‌های ثبت‌نام کاربر است:

```php
$new = array(
    'username'  => 'testing123',
    'name'      => 'Testing 123',
    'email'     => 'testing123@vdm.io',
    'password'  => 'mySecretPass',
    'password2' => 'mySecretPass'
);
```

[00:03:26](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h03m26s)

The helper method leverages Joomla's built-in **User Registration Model**, creating the user via the standard Joomla API.
این متد هلپر از مدل ثبت‌نام کاربرِ تعبیه‌شده در جوملا بهره می‌گیرد تا کاربر را از طریق API استاندارد جوملا ایجاد کند'-****،.

It simplifies the process but **does not automatically assign users to groups**-that must be handled manually after creation.
این فرایند را ساده می‌کند اما **کاربران را به‌طور خودکار به گروه‌ها اختصاص نمی‌دهد**-این کار باید پس از ایجاد به‌صورت دستی انجام شود.

---

## 4. Using the Create User Function in a View
## ۴. استفاده از تابع ایجاد کاربر در یک ویو

[00:04:30](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h04m30s)

Let's use the **Experts** admin view as an example.
بیایید از ویوی مدیریتی 's با **Experts** به‌عنوان مثال استفاده کنیم.

When creating a new Expert:
هنگام ایجاد یک متخصص جدید:

1. Navigate to **Expert Database → Experts → New**.
1. به **پایگاه دادهٔ متخصصان → متخصصان → جدید** بروید.
2. You'll find a field labeled **Expert**, which allows you to select users within a specific group.
2. فیلدی با برچسب '**Expert**، پیدا می‌کنید که به شما امکان می‌دهد کاربران را در یک گروه مشخص انتخاب کنید.
3. Below it, a **Create User** button appears.
3. در زیر آن، دکمهٔ **ایجاد کاربر** ظاهر می‌شود.

[00:05:26](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h05m26s)

This opens a modal window where you can enter:
با این کار پنجرهٔ مودالی باز می‌شود که می‌توانید در آن موارد زیر را وارد کنید:

* Username
* نام کاربری
* Name
* نام
* Email
* ایمیل
* Password
* گذرواژه

After submission, Joomla sends a success message confirming that the new user was created and login details were emailed.
پس از ارسال، جوملا پیام موفقیتی می‌فرستد که تأیید می‌کند کاربر جدید ایجاد شده و اطلاعات ورود از طریق ایمیل ارسال شده‌اند.

[00:06:05](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h06m05s)

Once created, the new user becomes selectable from the user list field in the Expert form.
پس از ایجاد، کاربر جدید از فیلد فهرست کاربران در فرم متخصص قابل انتخاب می‌شود.

> **Tip:** Joomla usernames typically cannot contain numbers unless specifically allowed in your configuration or overridden via plugin.
> **نکته:** نام‌های کاربری جوملا معمولاً نمی‌توانند شامل عدد باشند مگر اینکه این مورد صراحتاً در پیکربندی شما مجاز شده باشد یا از طریق پلاگین بازنویسی شود.

---

## 5. Integrating Create User via AJAX
## ۵. یکپارچه‌سازی ایجاد کاربر از طریق AJAX

[00:09:30](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h09m30s)

To create users dynamically without reloading the page, JCB supports **AJAX integration**.
برای ایجاد پویای کاربران بدون بارگذاری مجدد صفحه، JCB از **یکپارچه‌سازی AJAX** پشتیبانی می‌کند.

In JCB, an AJAX handler consists of:
در JCB، یک مدیریت‌کنندهٔ AJAX شامل موارد زیر است:

* **Controller:** `/controllers/ajax.json.php`
* **کنترلر:** `/controllers/ajax.json.php`
* **Model:** `/models/ajax.php`
* **مدل:** `/models/ajax.php`

[00:10:04](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h10m04s)

The controller registers and executes AJAX tasks.
The model defines the corresponding methods such as:
کنترلر وظایف AJAX را ثبت و اجرا می‌کند.
مدل متدهای متناظر مانند موارد زیر را تعریف می‌کند:

```php
public function createUser()
{
    // custom logic using expertdatabaseHelper::createUser()
}
```

[00:11:31](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h11m31s)

These methods:
این متدها:

* Retrieve form data using Joomla's input filter.
* بازیابی داده‌های فرم با استفاده از فیلتر ورودی جوملا's.
* Validate and sanitize values.
* مقادیر را اعتبارسنجی و پاک‌سازی می‌کنند.
* Call the Helper method to create the user.
* برای ایجاد کاربر متد هلپر را فراخوانی کنید.

JCB allows you to define these tasks directly in the component builder interface under **Ajax Methods**, mapping them to your PHP functions.
JCB به شما امکان می‌دهد این وظایف را مستقیماً در رابط کامپوننت بیلدر در بخش **متدهای Ajax**، تعریف کنید و آن‌ها را به توابع PHP خود نگاشت کنید.

---

## 6. Global Helper Integration
## ۶. یکپارچه‌سازی هلپر سراسری

[00:13:17](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h13m17s)

The Global Helper Class in JCB provides reusable functions like `createUser()`, `addToGroup()`, or `getUserField()`.
If you improve any of these functions, you can **fork the JCB project on GitHub** and submit a pull request.
کلاس هلپر سراسری در JCB توابع قابل‌استفادهٔ مجددی مانند `createUser()`، `addToGroup()`، یا `getUserField()`.
اگر هر یک از این توابع را بهبود دهید، می‌توانید **پروژهٔ JCB را در GitHub فورک کنید** و یک درخواست ادغام ارسال کنید.

[00:14:17](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h14m17s)

> **Note:** The `createUser()` method **does not** automatically add users to a Joomla User Group.
> You'll need to handle that logic in your component or through post-creation hooks.
> **توجه:** این `createUser()` متد **انجام نمی‌دهد** که کاربران را به‌طور خودکار به یک گروه کاربری جوملا اضافه کند.
> شما' باید این منطق را در کامپوننت خود یا از طریق هوک‌های پس از-ایجاد. مدیریت کنید

---

## 7. Retrieving and Displaying User Data
## ۷. بازیابی و نمایش داده‌های کاربر

[00:14:53](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h14m53s)

When the page loads, a `getUser` method may retrieve user data using AJAX.
The PHP backend fetches the user record and returns it as a JSON-encoded response.
وقتی صفحه بارگذاری می‌شود، یک `getUser` متد ممکن است با استفاده از AJAX داده‌های کاربر را بازیابی کند.
بک‌اند PHP رکورد کاربر را دریافت می‌کند و آن را به‌صورت پاسخی رمزگذاری‌شده با JSON بازمی‌گرداند-.

[00:15:51](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h15m51s)

In JavaScript:
در جاوااسکریپت:

```javascript
$.ajax({
    url: 'index.php?option=com_expertdatabase&task=ajax.getUser&format=json',
    data: { user_id: selectedUserId },
    success: function(response) {
        // Populate the user data into the view
    }
});
```

This allows you to dynamically load, update, and display user info without refreshing the page.
این کار به شما امکان می‌دهد اطلاعات کاربر را به‌صورت پویا بارگذاری، به‌روزرسانی و نمایش دهید، بدون آنکه صفحه را تازه‌سازی کنید.

---

## 8. Using Tokens for Security
## ۸. استفاده از توکن‌ها برای امنیت

[00:18:01](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h18m01s)

Always include a **CSRF Token** in every AJAX or form request to prevent cross-site scripting (XSS) attacks.
همیشه یک **CSRF Token** را در هر درخواست AJAX یا فرم بگنجانید تا از حملات -اسکریپت‌نویسی بین(سایتی )XSS. جلوگیری شود

### In PHP:
### در PHP:

```php
echo JHtml::_('form.token');
```

### In JavaScript (front-end calls):
### در جاوااسکریپت (front-end فراخوانی‌ها):

```javascript
data[ '<?php echo JSession::getFormToken(); ?>' ] = 1;
```

[00:18:28](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h18m28s)

Tokens are automatically handled in the admin area but must be manually added on the front-end.
توکن‌ها به‌طور خودکار در بخش ادمین مدیریت می‌شوند اما باید به‌صورت دستی در بخش کاربری اضافه شوند-.

---

## 9. Extending or Modifying the Create User Helper
## ۹. گسترش یا تغییر هلپر ایجاد کاربر

[00:20:20](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h20m20s)

If you need to modify the implementation:
اگر لازم است پیاده‌سازی را تغییر دهید:

1. **Fork JCB** on GitHub.
1. **JCB را** در GitHub فورک کنید.
2. Locate the **Compiler files** under:
2. فایل‌های **Compiler** را در مسیر زیر پیدا کنید:

   ```
   administrator/components/com_componentbuilder/helpers/compiler/
   ```
3. Search for the function `createUser`.
3. تابع `createUser` را جست‌وجو کنید.
4. Modify its logic to fit your needs.
4. منطق آن را متناسب با نیازهای خود تغییر دهید.

[00:21:38](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h21m38s)

Because these helper methods are dynamically generated during compilation, you must edit the compiler logic rather than modifying compiled component code directly.
ازآنجاکه این متدهای هلپر هنگام کامپایل به‌صورت پویا تولید می‌شوند، باید منطق کامپایلر را ویرایش کنید نه اینکه کد کامپوننت کامپایل‌شده را مستقیماً تغییر دهید.

---

## 10. Summary
## ۱۰. خلاصه

Integrating the **Create User Helper Method** in JCB:
یکپارچه‌سازی **متد هلپر ایجاد کاربر** در جوملا کامپوننت بیلدر:

1. Enable the helper in the **Component > Library & Helpers** area.
1. هلپر را در بخش **کامپوننت > کتابخانه & هلپرها** فعال کنید.
2. Use `yourComponentHelper::createUser($new)` to programmatically create Joomla users.
2. برای ایجاد برنامه‌نویسی‌شدهٔ کاربران جوملا از `yourComponentHelper::createUser($new)` استفاده کنید.
3. For dynamic interaction, use **AJAX models** and **controllers**.
3. برای تعامل پویا، از **مدل‌های AJAX** و **کنترلرها** استفاده کنید.
4. Always include **CSRF tokens** for security.
4. برای امنیت همیشه **توکن‌های CSRF** را بگنجانید.
5. Extend or customize via **Compiler files** for permanent modifications.
5. برای تغییرات دائمی از طریق فایل‌های **Compiler** آن را گسترش دهید یا سفارشی‌سازی کنید.

---

### Final Note
### یادداشت پایانی

[00:19:41](https://www.youtube.com/watch?v=ckFakaQ90JY&t=00h19m41s)

This feature demonstrates the power of Joomla Component Builder as a **developer tool**, not just a UI generator.
It empowers you to integrate dynamic, secure user creation logic directly into your components.
این قابلیت قدرت جوملا کامپوننت بیلدر را به‌عنوان یک **ابزار توسعه‌دهنده**، نشان می‌دهد نه صرفاً یک مولد رابط کاربری.
این قابلیت به شما امکان می‌دهد منطق ایجاد کاربر پویا، و امن را مستقیماً در کامپوننت‌های خود ادغام کنید.

---
