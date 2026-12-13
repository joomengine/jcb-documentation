# How to Set Up a Store Message Method Alongside the Email Helper Class
# نحوه راه‌اندازی یک متد ذخیره پیام در کنار کلاس هلپر ایمیل

[00:00:00](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
(*Click on timestamps to view the corresponding sections in the video.*)
(*برای مشاهده بخش‌های مربوطه در ویدیو روی مهرهای زمانی کلیک کنید.*)

---

## 1. Overview
## ۱. مرور

In Joomla Component Builder (JCB), the **Email Helper Class** allows developers to send customized emails from their components. However, there are scenarios where you may want to **store the sent message** for record-keeping or advanced workflows.
در جوملا کامپوننت بیلدر (JCB)  ،**کلاس هلپر ایمیل** به توسعه‌دهندگان اجازه می‌دهد ایمیل‌های سفارشی‌شده را از کامپوننت‌های خود ارسال کنند. بااین‌حال، در شرایطی ممکن است بخواهید **پیام ارسال‌شده را ذخیره کنید** برای ثبت- و نگهداری سوابق یا گردش‌کارهای پیشرفته.

This tutorial shows how to:
این آموزش نشان می‌دهد چگونه:

* Extend the Email Helper Class to include a **store message method**.
* کلاس هلپر Email را گسترش دهید تا یک متد **ذخیره پیام**. را شامل شود
* Configure your component to record and manage outgoing messages.
* کامپوننت خود را برای ثبت و مدیریت پیام‌های خروجی پیکربندی کنید.

---

## 2. Understanding the Email Helper Class
## ۲. آشنایی با کلاس هلپر ایمیل

[00:00:24](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m24s)

The **Email Helper Class** is automatically placed inside your component's backend helper folder.
Its path follows this pattern:
کلاس کمکی ایمیل**** به‌طور خودکار در پوشه هلپر بک‌اند کامپوننت'های شما. قرار می‌گیرد
مسیر آن از این الگو پیروی می‌کند:

```
administrator/components/com_[component_name]/helpers/email.php
```

For example, if your component is named **Jobtracking**, the helper class is:
برای مثال، اگر نام کامپوننت شما **Jobtracking**، باشد کلاس هلپر:

```
administrator/components/com_jobtracking/helpers/email.php
```

To call the email helper in your **custom script**, use the three-bracket syntax:
برای فراخوانی هلپر ایمیل در **اسکریپت سفارشی**، خود از دستور زبان سه-براکتی: استفاده کنید

```php
[[[component]]]email.send($data);
```

[00:00:59](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m59s)
This syntax instructs JCB to locate and execute the email helper class dynamically when compiling your component.
این نحو به JCB دستور می‌دهد که هنگام کامپایل کامپوننت شما کلاس هلپر ایمیل را به‌صورت پویا پیدا و اجرا کند.

---

## 3. The "Send" Method and Its Role
## ۳. متد "Send" و نقش آن

[00:01:17](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m17s)

Inside the **Email Helper Class**, there is a `send()` method that manages the process of sending an email.
When the email is successfully sent, the result is stored in a variable such as `$sendEmail`.
درون **کلاس هلپر ایمیل**، یک متد `send()` وجود دارد که فرایند ارسال ایمیل را مدیریت می‌کند.
وقتی ایمیل با موفقیت ارسال می‌شود، نتیجه در متغیری مانند `$sendEmail`. ذخیره می‌شود

[00:01:47](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m47s)
At the end of this method, JCB allows you to call another helper method-**if it exists**-to perform additional actions after the email is sent (like logging or storing).
در پایان این متد، JCB به شما امکان می‌دهد متد هلپر دیگری را فراخوانی کنید-**اگر وجود داشته باشد**-تا پس از ارسال ایمیل اقدامات بیشتری انجام دهد( مانند ثبت گزارش یا ذخیره‌سازی).

This check is performed using:
این بررسی با استفاده از: انجام می‌شود

```php
if (method_exists('JobtrackingHelper', 'storeMessage'))
```

This ensures the `storeMessage()` method is only called if it has been explicitly defined in your component's **Admin Helper**.
این تضمین می‌کند که متد `storeMessage()` فقط در صورتی فراخوانی شود که به‌طور صریح در کامپوننت شما تعریف شده باشد'های **هلپر ادمین**.

---

## 4. Adding the `storeMessage()` Method
## ۴. افزودن متد `storeMessage()`

[00:02:19](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m19s)

### Step 1: Access the Admin Helper in JCB
### ۱. دسترسی به هلپر ادمین در JCB

1. Open **Joomla Component Builder**.
1. باز کردن **جوملا کامپوننت بیلدر**.
2. Go to your component.
2. به کامپوننت خود بروید.
3. Navigate to **"Libs & Helpers"** in the left-hand menu.
3. در منوی سمت**"Libs & Helpers"** چپ- به مسیر بروید.
4. Scroll down to **Add PHP (admin_helper)**.
4. به پایین بروید و **افزودن هلپر (ادمین_ PHP) را بیابید**.

[00:02:47](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m47s)

### Step 2: Create the `storeMessage()` Function
### ۲. ایجاد تابع `storeMessage()`

Add the following function inside the **Admin Helper** area:
تابع زیر را در بخش **هلپر ادمین** اضافه کنید:

```php
public static function storeMessage($subject = null, $body = null, $recipient = null, $headers = null, $attachments = null)
{
    // Example: Save email data to a custom database table or log file
}
```

### Step 3: Understand Parameter Defaults
### ۳. درک مقادیر پیش‌فرض پارامترها

[00:03:19](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m19s)

Each parameter in the function signature has a **default value of `= null`**, ensuring the method runs even if some arguments are not passed.
هر پارامتر در امضای تابع دارای **مقدار پیش‌فرض `= null`**، است تا متد حتی اگر برخی آرگومان‌ها ارسال نشوند نیز اجرا شود.

Typical parameters include:
پارامترهای معمول عبارت‌اند از:

* `$subject` - The subject line of the sent email.
* `$subject` - موضوع ایمیل ارسال‌شده.
* `$body` - The body content of the message.
* `$body` - محتوای بدنه پیام.
* `$recipient` - The recipient's email address.
* `$recipient` - نشانی ایمیل گیرنده'ها.
* `$headers` - Optional headers used in the email.
* `$headers` - سرآیندهای اختیاری استفاده‌شده در ایمیل.
* `$attachments` - Any attached files.
* `$attachments` - هر فایل پیوست.

You only need to handle the first **four values** in most cases.
در بیشتر موارد فقط باید چهار مقدار نخست **چهار مقدار** را مدیریت کنید.

---

## 5. Integrating the Method into Email Helper
## ۵. یکپارچه‌سازی متد با هلپر ایمیل

[00:04:17](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m17s)

The Email Helper's `send()` method checks for the existence of `storeMessage()` and, if found, passes the relevant variables:
متد هلپر ایمیل's `send()` وجود `storeMessage()` را بررسی می‌کند و، در صورت یافتن، متغیرهای مرتبط را ارسال می‌کند:

```php
if (method_exists('JobtrackingHelper', 'storeMessage')) {
    JobtrackingHelper::storeMessage($subject, $body, $recipient, $headers, $attachments);
}
```

[00:04:52](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m52s)
If the method **does not exist**, it simply skips this part and returns the `$sendEmail` result.
If it **does exist**, it executes the `storeMessage()` method-allowing you to handle or log email data dynamically.
اگر متد **وجود نداشته باشد**، این بخش را نادیده می‌گیرد و `$sendEmail` نتیجه را برمی‌گرداند.
اگر **وجود داشته باشد**، متد `storeMessage()` را اجرا می‌کند-و به شما امکان می‌دهد داده‌های ایمیل را به‌صورت پویا مدیریت یا ثبت کنید.

---

## 6. Using User Information with `getVar()`
## ۶. استفاده از اطلاعات کاربر با `getVar()`

[00:05:09](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m09s)

To associate stored messages with specific Joomla users:
برای مرتبط کردن پیام‌های ذخیره‌شده با کاربران مشخص جوملا:

* Use the `getVar()` method from the **User Class**.
* از متد `getVar()` از **کلاس User**. استفاده کنید
* Match the email recipient to the user's record and retrieve the user ID.
* گیرنده ایمیل را با رکورد کاربر' مطابقت دهید و شناسه کاربر را دریافت کنید.

Example:
مثال:

```php
$userId = JFactory::getUser()->getVar('id', 'email', $recipient);
```

Once you have the `$userId`, you can link the stored message to that user record in your database.
پس از دریافت `$userId`، می‌توانید پیام ذخیره‌شده را در دیتابیس خود به آن رکورد کاربر پیوند دهید.

---

## 7. Storing the Message
## ۷. ذخیره پیام

[00:05:38](https://www.youtube.com/watch?v=peVNLsAncGY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m38s)

You can now:
اکنون می‌توانید:

* Store messages in a **custom database table** (e.g., `#__jobtracking_messages`).
* پیام‌ها را در یک **جدول دیتابیس سفارشی** (e.g.، `#__jobtracking_messages`). ذخیره کنید
* Include fields such as:
* فیلدهایی مانند موارد زیر را وارد کنید:

  * Message ID
  * شناسه پیام
  * User ID
  * شناسه کاربر
  * Subject
  * موضوع
  * Body
  * متن
  * Date sent
  * تاریخ ارسال
  * Status (e.g., success/failure)
  * وضعیت (e.g.، موفقیت/شکست)

The `storeMessage()` method gives you complete control to:
متد `storeMessage()` کنترل کاملی در اختیار شما قرار می‌دهد تا:

* Record email logs.
* گزارش‌های ایمیل را ثبت کنید.
* Manage delivery results.
* نتایج تحویل را مدیریت کنید.
* Extend component functionality beyond simple sending.
* قابلیت‌های کامپوننت را فراتر از ارسال ساده گسترش دهید.

---

## 8. Summary and Best Practices
## ۸. خلاصه و بهترین روش‌ها

* Always **define `storeMessage()`** in your Admin Helper if you plan to track or store emails.
* اگر قصد دارید ایمیل‌ها را پیگیری یا ذخیره کنید همیشه **`storeMessage()`** را در هلپر ادمین خود تعریف کنید.
* Use **default parameter values (`= null`)** to prevent runtime errors.
* برای جلوگیری از خطاهای زمان اجرا از **مقادیر پارامتر پیش‌فرض (`= null`)** استفاده کنید.
* Employ the `method_exists()` check to ensure safe execution.
* برای اطمینان از اجرای ایمن بررسی `method_exists()` را به‌کار ببرید.
* Combine this approach with Joomla's native **logging or database storage** methods for reliability.
* برای اطمینان بیشتر این رویکرد را با روش‌های ثبت گزارش یا ذخیره‌سازی در دیتابیس بومی 's** جوملا** ترکیب کنید.
* Keep your code modular-avoid placing logic directly in the Email Helper.
* کدتان را ماژولار نگه دارید- منطق را مستقیماً در هلپر Email قرار ندهید.

---

## 9. Practical Use Case
## ۹. مورد کاربردی عملی

A typical use case might be an automated **notification system**:
یک مورد کاربردی معمول می‌تواند یک سامانه اعلان خودکار ** باشد**:

* When a user action triggers an email (e.g., job update or form submission),
* وقتی اقدام کاربر باعث ارسال ایمیلی می‌شود (e.g.، مانند به‌روزرسانی کار یا ارسال فرم)،
* The message is sent using the Email Helper,
* پیام با استفاده از هلپر Email ارسال می‌شود،
* Then stored via `storeMessage()` for audit tracking or later review.
* سپس برای پیگیری حسابرسی یا بررسی بعدی از طریق `storeMessage()` ذخیره می‌شود.

---
