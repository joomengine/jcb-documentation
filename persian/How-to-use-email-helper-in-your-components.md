# How to Use the Email Helper in Your Components
# نحوهٔ استفاده از هلپر ایمیل در کامپوننت‌های خود

**Tutorial Reference:** [Video - How to Use Email Helper in Your Components](https://www.youtube.com/watch?v=tp6mMUTOF2Y)
**مرجع آموزش:** [ویدیو - نحوهٔ استفاده از هلپر ایمیل در کامپوننت‌های خود](https://www.youtube.com/watch?v=tp6mMUTOF2Y)

## 1. Introduction to the Email Helper Class
## ۱. معرفی کلاس هلپر ایمیل

[00:00:00](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h00m00s)

The **Email Helper Class** in Joomla Component Builder (JCB) is a reusable class located in the **Helpers** section of a component. It enables developers to easily send emails from within any part of their component.
**کلاس هلپر ایمیل** در جوملا کامپوننت بیلدر (JCB) کلاسی قابل استفادهٔ مجدد است که در بخش **هلپرها** یک کامپوننت قرار دارد. این کلاس به توسعه‌دهندگان امکان می‌دهد به‌آسانی از هر بخشی از کامپوننت خود ایمیل ارسال کنند.

* The helper file is usually named `email.php`.
* نام فایل هلپر معمولاً `email.php` است.
* It extends JCB's abstract helper class.
* این کلاس کلاس انتزاعی هلپر JCB را گسترش می‌دهد'.
* It uses Joomla's built-in mailer (`JMail`) to prepare and send messages.
* این کلاس از ارسال‌کنندهٔ ایمیل داخلی جوملا' استفاده می‌کند- (`JMail`) تا پیام‌ها را آماده و ارسال کند.

**How It Works:**
When an email is sent, the helper creates an instance of Joomla's mailer, loads the necessary variables, and sends the message with the proper configuration.
**نحوهٔ کار:**
هنگام ارسال ایمیل، هلپر نمونه‌ای از ارسال‌کنندهٔ ایمیل جوملا ایجاد می‌کند'،، متغیرهای لازم را بارگذاری می‌کند و پیام را با پیکربندی مناسب ارسال می‌کند.

---

## 2. Setting Up the Email Helper Class
## ۲. راه‌اندازی کلاس هلپر ایمیل

[00:01:02](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h01m02s)

1. From your **Component Builder Dashboard**, open your component (e.g., Learning Manager).
1. از **داشبورد جوملا کامپوننت بیلدر**، کامپوننت خود را باز کنید (برای مثال..، مدیر یادگیری).
2. Go to **Libs & Helpers** under the editing section.
2. به **کتابخانه‌ها & هلپرها** در بخش ویرایش بروید.
3. Turn **Add Email Helper** to **Yes**.
3. **افزودن هلپر ایمیل** را روی **بله**. تنظیم کنید

> **Note:**
> Enabling this adds the Email Helper class to your component, but it doesn't automatically implement email functionality. You'll still need to configure the related settings and fields.

---

## 3. Adding Mail Configuration Fields in Component Settings
## ۳. افزودن فیلدهای پیکربندی ایمیل در تنظیمات کامپوننت

[00:01:47](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h01m47s)

To customize your component's email settings, you must add **custom configuration fields**.
برای سفارشی‌سازی تنظیمات ایمیل کامپوننت‌تان باید فیلدهای پیکربندی سفارشی اضافه کنید'،****.

1. Go to your component's **Settings** > **Config Area**.
1. به 'های کامپوننت خود **تنظیمات** > **بخش پیکربندی**. بروید
2. Click **Add Config Field**.
2. روی **افزودن فیلد پیکربندی**. کلیک کنید
3. Scroll down to find the **Mail Configuration** section.
3. برای یافتن بخش **پیکربندی ایمیل** به پایین بروید.
4. Recreate the mail-related fields similar to those in Joomla's Global Configuration (found in `configuration.xml`).
4. فیلدهای مرتبط با ایمیل را مشابه فیلدهای موجود در پیکربندی سراسری جوملا بازسازی کنید -'( در `configuration.xml`).

These include:
این موارد شامل می‌شوند:

* Mailer Type (`mailer`)
* نوع ارسال‌کننده ایمیل (`mailer`)
* From Name
* نام فرستنده
* From Email
* ایمیل فرستنده
* Reply-To Address
* نشانی پاسخ-
* SMTP Host, Port, Username, Password, etc.
* میزبان SMTP، درگاه، نام کاربری، گذرواژه، و غیره.
* DKIM fields (optional but recommended)
* فیلدهای DKIM (اختیاری اما توصیه‌شده)

> **Tip:**
> You can review Joomla's default configuration file to match field names correctly. The "name" attribute is the key identifier used in code.
> **نکته:**
> می‌توانید فایل پیکربندی پیش‌فرض جوملا' را بررسی کنید تا نام فیلدها را به‌درستی تطبیق دهید. ویژگی "نام" شناسهٔ کلیدی است که در کد استفاده می‌شود.

---

## 4. Understanding Field Names in Code
## ۴. درک نام فیلدها در کد

[00:02:45](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h02m45s)

Each config field includes:
هر فیلد پیکربندی شامل این موارد است:

* **Name** - used in the code (e.g., `mailer`, `smtp_host`)
* **نام** - که در کد استفاده می‌شود (برای مثال..، `mailer`، `smtp_host`)
* **Label** - visible in the UI
* **برچسب** - در رابط کاربری نمایش داده می‌شود
* **Description** - explains the field's purpose
* **توضیحات** - هدف فیلد را توضیح می‌دهد'

When writing code, ensure the **field name** matches exactly with what's declared in your component's XML.
هنگام نوشتن کد، مطمئن شوید که **نام فیلد** دقیقاً با آنچه' در XML کامپوننت شما تعریف شده است'. مطابقت دارد

---

## 5. Configuring the Component Mailer Options
## ۵. پیکربندی گزینه‌های ارسال ایمیل کامپوننت

[00:03:35](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h03m35s)

In your component's **Options** tab, you'll find a **Mail Configuration** section.
Here, you can:
در کامپوننت'های **Options** تب، شما' خواهید دید یک بخش **Mail Configuration** .
در اینجا، می‌توانید:

* Enable/disable mailing via the **Mailer Switch** (`On` or `Off`)
* فعال/ یا غیرفعال کردن ارسال ایمیل از طریق **Mailer Switch** (`On` یا `Off`)
* Override Joomla's global mail settings (if desired)
* در صورت تمایل تنظیمات سراسری ایمیل جوملا' را لغو کنید ()
* Set DKIM configuration for email authentication
* پیکربندی DKIM را برای احراز هویت ایمیل تنظیم کنید

If you choose **Global**, the component will use Joomla's default mail settings.
اگر **Global**، را انتخاب کنید کامپوننت از تنظیمات پیش‌فرض ایمیل جوملا' استفاده خواهد کرد.

---

## 6. Joomla Global Mail Settings
## ۶. تنظیمات سراسری ایمیل جوملا

[00:04:10](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h04m10s)

If you haven't configured your component's mail fields, JCB will use the **Joomla Global Configuration → Server → Mail Settings**.
اگر فیلدهای ایمیل کامپوننت' خود را پیکربندی نکرده‌اید'، JCB از تنظیمات **پیکربندی سراسری جوملا → سرور → تنظیمات ایمیل**. استفاده می‌کند

These include:
این تنظیمات شامل:

* Global mailer type
* نوع ایمیل‌رسان سراسری
* From address and name
* نشانی و نام فرستنده
* SMTP settings
* تنظیمات SMTP
* DKIM configuration
* پیکربندی DKIM

Any component without its own mail setup will fall back to these Joomla-wide settings.
هر کامپوننتی که تنظیمات ایمیل اختصاصی نداشته باشد از تنظیمات سراسری جوملا- استفاده می‌کند.

---

## 7. Component-Level Email Overrides
## ۷. لغو تنظیمات ایمیل در سطح کامپوننت-

[00:05:08](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h05m08s)

When the **Global** option is turned **off**, your component can define its own mailer settings (SMTP credentials, mail type, etc.).
This is especially useful if your component should send emails through a different mail server.
وقتی گزینه **Global** **خاموش**، باشد کامپوننت شما می‌تواند تنظیمات ایمیل‌رسان اختصاصی خود را تعریف کند (اعتبارنامه‌های SMTP، نوع ایمیل، و غیره.).
این قابلیت به‌ویژه زمانی مفید است که کامپوننت شما باید ایمیل‌ها را از طریق سرور ایمیل دیگری ارسال کند.

---

## 8. DKIM Configuration and Encryption
## ۸. پیکربندی و رمزگذاری DKIM

[00:05:40](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h05m40s)

DKIM (DomainKeys Identified Mail) adds authentication to your emails, reducing spam risk.
DKIM (DomainKeys Identified Mail) به ایمیل‌های شما احراز هویت می‌افزاید، و خطر هرزنامه را کاهش می‌دهد.

To use DKIM:
برای استفاده از DKIM:

1. Enable **Use DKIM** in your Mail Configuration.
1. گزینه **Use DKIM** را در پیکربندی ایمیل. فعال کنید
2. Provide:
2. ارائه کنید:

   * Private Key
   * کلید خصوصی
   * Public Key
   * کلید عمومی
   * Selector
   * انتخاب‌گر
   * Domain
   * دامنه

If DKIM is set to "Yes" but values are missing, it won't be applied.
اگر DKIM روی "Yes" تنظیم شده باشد، اما مقادیر وجود نداشته باشند اعمال نخواهد شد'.

> **Recommendation:**
> Review Joomla's `JMail` DKIM documentation for advanced implementation details.
> **توصیه:**
> برای جزئیات پیاده‌سازی پیشرفته مستندات DKIM جوملا' را بررسی کنید `JMail`.

---

## 9. How the Helper Works in Code
## ۹. نحوه کار هلپر در کد

[00:07:15](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h07m15s)

Within your helper code, the mailer is obtained from the component's configuration.
If `mailer` is set to **global**, Joomla's configuration is used. Otherwise, the component's custom settings apply.
در کد هلپر شما، mailer از پیکربندی کامپوننت' دریافت می‌شود.
اگر `mailer` روی **global**، تنظیم شده باشد پیکربندی جوملا' استفاده می‌شود. در غیر این صورت، تنظیمات سفارشی کامپوننت' اعمال می‌شوند.

The **`send()`** method handles:
متد **`send()`** این موارد را مدیریت می‌کند:

* Recipient setup
* تنظیم گیرندگان
* Subject & body content
* موضوع & محتوای بدنه
* Mailer configuration
* پیکربندی mailer
* Error handling and logging
* مدیریت خطا و ثبت گزارش

> **Performance Tip:**
> Although capable of sending multiple emails at once, always consider your server's limitations to avoid spam issues.
> **نکته عملکردی:**
> با وجود امکان ارسال چندین ایمیل به‌طور هم‌زمان، برای جلوگیری از مشکلات هرزنامه محدودیت‌های سرور' خود را همیشه در نظر بگیرید.

---

## 10. Handling DKIM and Mailer in Code
## ۱۰. مدیریت DKIM و mailer در کد

[00:08:40](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h08m40s)

The DKIM values are injected into the `$mailer` instance before sending.
JCB uses Joomla's extended `JMailer` class, allowing you to configure advanced mail options securely.
مقادیر DKIM پیش از ارسال به نمونهٔ `$mailer` تزریق می‌شوند.
JCB از کلاس توسعه‌یافتهٔ Joomla's `JMailer` استفاده می‌کند، که امکان پیکربندی ایمن گزینه‌های پیشرفتهٔ ایمیل را برای شما فراهم می‌کند.

---

## 11. Error Checking and Message Storage
## ۱۱. بررسی خطا و ذخیره‌سازی پیام

[00:09:12](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h09m12s)

The helper includes built-in error handling.
If sending fails, it checks whether your component's helper (`componentnamehelper.php`) has a **`storeMessage()`** method.
هلپر دارای مدیریت خطای داخلی- است.
اگر ارسال ناموفق باشد، بررسی می‌کند که آیا هلپر کامپوننت' شما (`componentnamehelper.php`) دارای متد **`storeMessage()`** است.

This custom method:
این متد سفارشی:

* Logs or stores messages sent through your component.
* پیام‌های ارسال‌شده از طریق کامپوننت شما را ثبت یا ذخیره می‌کند.
* Can also record successful messages for user access.
* همچنین می‌تواند پیام‌های موفق را برای دسترسی کاربران ثبت کند.

**Example Signature:**
**امضای نمونه:**

```php
storeMessage($recipient, $subject, $body, $type = 'email')
```

This enables users to later view messages sent to them, creating a full audit trail within your component.
این امکان را به کاربران می‌دهد تا بعداً پیام‌های ارسال‌شده برای خود را مشاهده کنند، و در کامپوننت شما یک ردپای حسابرسی کامل ایجاد می‌کند.

---

## 12. Implementing the Email Helper in a Component
## ۱۲. پیاده‌سازی هلپر ایمیل در یک کامپوننت

[00:11:39](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h11m39s)

**Example:**
In the **Job Tracking System**, emails are sent when a **Job Order** is created.
**مثال:**
در **سیستم پیگیری کار**، هنگام ایجاد یک **سفارش کار** ایمیل ارسال می‌شود.

1. Enable **Add Email Helper** in your component settings.
1. **افزودن هلپر ایمیل** را در تنظیمات کامپوننت خود فعال کنید.
2. In your **Admin View**, add a **Send Email** button (e.g., in the Job Order form).
2. در **ویوی مدیریتی**، خود یک دکمهٔ **ارسال ایمیل** اضافه کنید (مثلاً..، در فرم سفارش کار).
3. The button triggers the `sendEmail` task.
3. دکمه وظیفهٔ `sendEmail` را اجرا می‌کند.

When the user clicks the button:
وقتی کاربر روی دکمه کلیک می‌کند:

* The component sends the email to the client (e.g., `testing@vdm.io`).
* کامپوننت ایمیل را برای مشتری ارسال می‌کند (مثلاً..، `testing@vdm.io`).
* A confirmation message appears in the top-right corner.
* پیام تأیید در گوشهٔ بالا-راست ظاهر می‌شود.

---

## 13. Code-Level Implementation Example
## ۱۳. پیاده‌سازی در سطح کد-

[00:13:40](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h13m40s)

The **Job Order** admin view includes a JavaScript function that calls a PHP controller task:
ویوی ادمین **سفارش کار** شامل تابع جاوااسکریپتی است که یک وظیفهٔ کنترل‌گر PHP را فراخوانی می‌کند:

### Frontend JavaScript
### جاوااسکریپت فرانت‌اند

```javascript
function sendEmail() {
    Joomla.request({
        url: 'index.php?option=com_joborder&task=sendEmail',
        method: 'POST',
        data: { email: recipientEmail },
        onSuccess: function(response) {
            Joomla.renderMessages({ success: [response.message] });
        }
    });
}
```

### Controller (PHP)
### کنترل‌گر (PHP)

```php
public function sendEmail()
{
    $model = $this->getModel('Ajax');
    $result = $model->sendEmail($this->input);
    echo json_encode($result);
    JFactory::getApplication()->close();
}
```

### Model Method
### متد مدل

```php
public function sendEmail($input)
{
    $mail = Helper::get('email');
    $result = $mail->send($to, $subject, $body, true);
    return $result ? ['success' => true] : ['error' => 'Failed to send email'];
}
```

This flow:
این جریان:

1. JS triggers the Ajax request.
1. JS درخواست Ajax را راه‌اندازی می‌کند.
2. Controller handles the `sendEmail` task.
2. کنترل‌گر وظیفهٔ `sendEmail` را مدیریت می‌کند.
3. Model uses the **Email Helper** to send mail.
3. مدل از **هلپر ایمیل** برای ارسال ایمیل استفاده می‌کند.

---

## 14. Final Notes
## ۱۴. یادداشت‌های پایانی

[00:17:43](https://www.youtube.com/watch?v=tp6mMUTOF2Y&t=00h17m43s)

The **Email Helper Class** simplifies sending mail within your component while maintaining flexibility and consistency with Joomla standards.
کلاس **هلپر ایمیل** ارسال ایمیل را در کامپوننت شما ساده می‌کند و در عین حال انعطاف‌پذیری و سازگاری با استانداردهای جوملا را حفظ می‌کند.

**Benefits:**
**مزایا:**

* Centralized mail logic
* منطق متمرکز ایمیل
* Configurable DKIM and SMTP support
* پشتیبانی قابل پیکربندی از DKIM و SMTP
* Seamless integration with Joomla Global Config
* یکپارچگی یکپارچه با پیکربندی سراسری جوملا
* Extendable logging and message storage
* ثبت گزارش و ذخیره‌سازی پیام توسعه‌پذیر

---
