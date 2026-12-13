# How to Add Custom Buttons in JCB to Your Component Admin Area
# نحوه افزودن دکمه‌های سفارشی در JCB به بخش ادمین کامپوننت خود

This guide explains how to **add custom buttons** to your Joomla Component Builder (JCB) components - both in **List Views** and **Edit Views** - using JCB's interface without custom PHP overrides.
You'll also learn how these buttons integrate with **controllers, models**, and Joomla's **permission system**, following MVC principles.
این راهنما توضیح می‌دهد چگونه **دکمه‌های سفارشی اضافه کنید** به کامپوننت‌های جوملا کامپوننت بیلدر (JCB) JCB خود - هم در **ویوهای لیست** و هم در **ویوهای ویرایش** - با استفاده از رابط کاربری JCB' بدون بازنویسی‌های سفارشی PHP.
شما' همچنین یاد می‌گیرید که این دکمه‌ها چگونه با **کنترلرها، مدل‌ها**، و سیستم مجوزهای 'جوملا** یکپارچه می‌شوند**، و از اصول MVC پیروی می‌کنند.

> *Based on the video tutorial: [How to Add Custom Buttons in JCB to Your Component Admin Area](https://www.youtube.com/watch?v=VyBxWpJWb40)*
> (*Click on timestamps to jump to that moment in the video.*)
> *بر اساس آموزش ویدیویی: [نحوه افزودن دکمه‌های سفارشی در JCB به بخش ادمین کامپوننت خود](https://www.youtube.com/watch?v=VyBxWpJWb40)*
> (*برای رفتن به آن لحظه در ویدیو روی زمان‌نماها کلیک کنید.*)

---

## Overview
## مرور

[00:00:00](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h00m00s)

This tutorial demonstrates how to add buttons to either:
این آموزش نشان می‌دهد چگونه به یکی از موارد زیر دکمه اضافه کنید:

* The **Admin List View** toolbar, or
* نوارابزار **ویوی لیست ادمین**، یا
* The **Edit View** toolbar.
* نوارابزار **ویوی ویرایش**.

These buttons allow you to trigger custom controller methods - e.g., redirect users, run custom logic, or modify data - directly from the Joomla admin interface, without manual code edits.
این دکمه‌ها به شما امکان می‌دهند متدهای کنترلر سفارشی را اجرا کنید- e.g.، کاربران را هدایت کنید، منطق سفارشی را اجرا کنید، یا داده‌ها را تغییر دهید -، مستقیماً از رابط ادمین جوملا بدون ویرایش دستی کد.

---

## 1. Preparing the Environment
## ۱. آماده‌سازی محیط

[00:00:38](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h00m38s)

1. Open a **clean Joomla site** with JCB installed.
1. یک **سایت جوملای تمیز** با JCB نصب‌شده باز کنید.
2. Ensure your **demo component** is already mapped and installed.
2. مطمئن شوید که **کامپوننت نمایشی** شما از قبل نگاشت و نصب شده است.
3. Open your component from the **Joomla Administrator** panel.
3. کامپوننت خود را از پنل **مدیریت جوملا** باز کنید.
4. Navigate to any view (e.g., `Looks`) to confirm it displays the standard Joomla buttons (`New`, `Edit`, `Publish`, `Unpublish`, etc.).
4. به هر ویویی بروید (مثلاً..، `Looks`) تا تأیید کنید که دکمه‌های استاندارد جوملا را نمایش می‌دهد (`New`، `Edit`، `Publish`، `Unpublish`، و غیره.).

Your goal will be to add **new custom buttons** here using JCB.
هدف شما این است که با استفاده از JCB **دکمه‌های سفارشی جدید** را در اینجا اضافه کنید.

---

## 2. Navigating to Custom Buttons in JCB
## ۲. رفتن به دکمه‌های سفارشی در JCB

[00:01:19](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h01m19s)

1. In JCB, go to **Admin Views**.
1. در JCB، به **ویوهای ادمین** بروید.
2. Open the desired view (e.g., `Look`).
2. ویوی موردنظر را باز کنید (e.g.، `Look`).
3. Locate the **Custom Buttons** section.
3. بخش **دکمه‌های سفارشی** را پیدا کنید.
4. Click **"Yes"** when asked to add a custom button.
4. وقتی از شما خواسته شد دکمه سفارشی اضافه کنید روی **"بله"** کلیک کنید.

---

## 3. Understanding the MVC Relationship
## ۳. درک رابطه MVC

[00:02:05](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h02m05s)

Each Admin View in JCB is backed by:
هر ویوی ادمین در JCB پشتوانه‌ای دارد که شامل موارد زیر است:

* A **List view** controller and model, and
* یک کنترلر و مدل **ویوی لیست**، و
* An **Edit view** controller and model.
* یک کنترلر و مدل **ویوی ویرایش**.

Depending on where your button appears, JCB will automatically place the PHP method in the correct controller and model files:
JCB بسته به محل نمایش دکمه، متد PHP را به‌طور خودکار در فایل‌های کنترلر و مدل مناسب قرار می‌دهد:

* Buttons in the **list view** affect multiple records.
* دکمه‌های **ویوی لیست** بر چندین رکورد تأثیر می‌گذارند.
* Buttons in the **edit view** act on a single item.
* دکمه‌های **ویوی ویرایش** روی یک آیتم عمل می‌کنند.

> **Tip:** Familiarity with Joomla's MVC API helps you understand how the generated PHP logic fits together.
> **نکته:** آشنایی با API مربوط به MVC جوملا به شما کمک می‌کند بفهمید منطق PHP تولیدشده چگونه در کنار هم قرار می‌گیرد'.

---

## 4. Creating a Custom Button
## ۴. ایجاد یک دکمه سفارشی

[00:03:07](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h03m07s)

Follow these steps to add your first custom button:
برای افزودن نخستین دکمه سفارشی خود این مراحل را دنبال کنید:

1. In **Custom Buttons**, click **"Add"**.
1. در **دکمه‌های سفارشی**، روی **"افزودن"** کلیک کنید.
2. Set:
2. تنظیم کنید:

   * **Icon:** Choose from Joomla's default *Icomoon* icons.
   * **آیکون:** از آیکون‌های پیش‌فرض 'جوملا*Icomoon* را انتخاب کنید.
   * **Name:** For example, `Test`.
   * **نام:** برای مثال، `Test`.
   * **Controller Method Name:** For example, `getTested`.
   * **نام متد کنترلر:** برای مثال، `getTested`.
3. **Target View Type:** Choose where the button appears:
3. **نوع ویوی مقصد:** محلی را که دکمه نمایش داده می‌شود انتخاب کنید:

   * `list`
   * `single`
   * `both`
4. **Type:**
4. **نوع:**

   * `Function` - runs directly when clicked.
   * `Function` - با کلیک مستقیماً اجرا می‌شود.
   * `Selection` - requires selected rows to pass IDs.
   * `Selection` - برای ارسال شناسه‌ها به ردیف‌های انتخاب‌شده نیاز دارد.
   * `Default` - similar to selection but with flexible behavior.
   * `Default` - مشابه انتخاب است اما رفتاری انعطاف‌پذیر دارد.

Save your button.
دکمه خود را ذخیره کنید.

---

## 5. Writing the Controller Method
## ۵. نوشتن متد کنترلر

[00:05:05](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h05m05s)

When compiled, JCB automatically creates the PHP method in the correct controller file.
هنگام کامپایل، JCB متد PHP را به‌طور خودکار در فایل کنترلر مناسب ایجاد می‌کند.

Example:
مثال:

```php
public function getTested()
{
    // Verify request origin
    if (!JSession::checkToken()) {
        jexit('Invalid Token');
    }

    // Redirect to dashboard
    $this->setRedirect(JRoute::_('index.php?option=com_demo', false));
}
```

> **How JCB handles empty blocks:**
> If no code is added, JCB inserts placeholder slashes `//` to maintain structure.
> **نحوه مدیریت بلوک‌های خالی توسط JCB:**
> اگر کدی اضافه نشود، JCB برای حفظ ساختار اسلش‌های جای‌نگهدار `//` را درج می‌کند.

Compile and install your component.
Go to **Components → Demo → Looks** - your new **Test** button appears.
Clicking it will redirect to the dashboard.
کامپوننت خود را کامپایل و نصب کنید.
به **کامپوننت‌ها → Demo → Looks** بروید - دکمه جدید **Test** شما ظاهر می‌شود.
با کلیک روی آن به داشبورد هدایت می‌شوید.

---

## 6. Adding a Button to the Edit View
## ۶. افزودن دکمه به ویوی ویرایش

[00:07:05](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h07m05s)

To create a button inside the **Edit View**:
برای ایجاد دکمه‌ای درون **ویوی ویرایش**:

1. Add another custom button.
1. یک دکمه سفارشی دیگر اضافه کنید.

   * **Target:** `single`
   * **مقصد:** `single`
   * **Name:** `Work`
   * **نام:** `Work`
   * **Controller Method:** `getDone`
   * **متد کنترلر:** `getDone`
   * **Type:** `Default`
   * **نوع:** `Default`
2. In your controller method, JCB inserts:
2. در متد کنترلر شما، JCB درج می‌کند:

```php
public function getDone()
{
    // Access the model
    $model = $this->getModel();
    $data  = $model->getData();

    // Perform your logic, then redirect or return status
}
```

You can:
می‌توانید:

* Validate item data,
* داده‌های آیتم را اعتبارسنجی کنید،
* Perform operations on it,
* عملیاتی روی آن انجام دهید،
* Use `$model->save($data)` to store updated values.
* از `$model->save($data)` برای ذخیره مقادیر به‌روزشده استفاده کنید.

---

## 7. Validating and Triggering the Model
## ۷. اعتبارسنجی و فراخوانی مدل

[00:09:33](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h09m33s)

Within your controller:
در کنترلر خود:

1. Check that the item is **saved** (`$data->id > 0`).
1. بررسی کنید که آیتم **ذخیره شده باشد** (`$data->id > 0`).
2. Verify necessary fields are set (e.g., `$data->name`).
2. تأیید کنید فیلدهای ضروری تنظیم شده‌اند (e.g.، `$data->name`).
3. Only then call a custom model method.
3. فقط پس از آن متد مدل سفارشی را فراخوانی کنید.

Example:
مثال:

```php
if ($data->id > 0 && !empty($data->name)) {
    $model->performWork($data);
} else {
    $this->setMessage('Missing required data', 'error');
}
```

---

## 8. Handling Logic in the Model
## ۸. مدیریت منطق در مدل

[00:10:39](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h10m39s)

Inside the model:
درون مدل:

```php
public function performWork($data)
{
    // Perform logic and return success or failure
    if ($this->save($data)) {
        return true;
    }
    return false;
}
```

Return `true` or `false` to trigger Joomla messages in the controller.
برای نمایش پیام‌های جوملا در کنترلر `true` یا `false` را برگردانید.

> **Best practice:** Use Joomla's `enqueueMessage()` to show feedback to users.
> **بهترین روش:** از جوملا'ها `enqueueMessage()` برای نمایش بازخورد به کاربران استفاده کنید.

---

## 9. Compiling and Testing
## ۹. کامپایل و آزمایش

[00:13:08](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h13m08s)

1. Save your Admin View in JCB.
1. ویوی ادمین خود را در JCB ذخیره کنید.
2. Compile and install the component.
2. کامپوننت را کامپایل و نصب کنید.
3. Test:
3. آزمایش کنید:

   * **List View:** "Test" button redirects correctly.
   * **ویوی لیست:** دکمهٔ "Test" به‌درستی تغییر مسیر می‌دهد.
   * **Edit View:** "Work" button triggers your model method.
   * **ویوی ویرایش:** دکمهٔ "Work" متد مدل شما را اجرا می‌کند.
4. Inspect the generated files:
4. فایل‌های تولیدشده را بررسی کنید:

   * `controllers/looks.php` → list view controller
   * `controllers/looks.php` → کنترلر ویوی لیست
   * `controllers/look.php` → edit view controller
   * `controllers/look.php` → کنترلر ویوی ویرایش
   * `models/look.php` → corresponding model
   * `models/look.php` → مدل متناظر

---

## 10. Adding the Same Button to Both List and Edit Views
## ۱۰. افزودن همان دکمه به هر دو ویوی لیست و ویرایش

[00:17:29](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h17m29s)

You can assign a button to appear in **both** areas:
می‌توانید یک دکمه را طوری تنظیم کنید که در **هر دو** بخش نمایش داده شود:

1. Edit your button in JCB.
1. دکمه خود را در JCB ویرایش کنید.
2. Change **Target View Type** to `Both`.
2. **نوع ویوی مقصد** را به `Both` تغییر دهید.
3. Save and compile again.
3. ذخیره کنید و دوباره کامپایل کنید.

After installation:
پس از نصب:

* The button appears in both views.
* دکمه در هر دو ویو ظاهر می‌شود.
* JCB automatically adds the necessary code to `view.html.php` in the toolbar generation method.
* JCB به‌طور خودکار کد لازم را به `view.html.php` در متد تولید نوار ابزار اضافه می‌کند.

---

## 11. Permissions Integration
## ۱۱. یکپارچه‌سازی مجوزها

[00:19:43](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h19m43s)

JCB integrates permission checks automatically.
Each custom button has an **ACL switch** that respects Joomla's permission settings.
JCB بررسی مجوزها را به‌طور خودکار ادغام می‌کند.
هر دکمه سفارشی یک کلید ACL دارد** که تنظیمات مجوز جوملا را رعایت می‌کند**'.

If a user lacks permission:
اگر کاربری مجوز نداشته باشد:

* The button is hidden from the toolbar.
* دکمه از نوار ابزار پنهان می‌شود.
* Even direct URL execution is blocked at the controller level.
* حتی اجرای مستقیم URL نیز در سطح کنترلر مسدود می‌شود.

> Always use Joomla's ACL check:
> همیشه بررسی ACL جوملا'ها را به‌کار ببرید:

```php
if (!JFactory::getUser()->authorise('core.edit', 'com_demo'))
{
    throw new Exception('Not permitted', 403);
}
```

---

## 12. Summary and Best Practices
## ۱۲. خلاصه و بهترین روش‌ها

[00:20:53](https://www.youtube.com/watch?v=VyBxWpJWb40&t=00h20m53s)

You have now learned how to:
اکنون یاد گرفته‌اید که چگونه:

* Add **custom buttons** to list and edit views in JCB.
* **دکمه‌های سفارشی** را به ویوهای لیست و ویرایش در JCB اضافه کنید.
* Define **controller and model logic** for them.
* **منطق کنترلر و مدل** را برای آن‌ها تعریف کنید.
* Manage **permissions** securely.
* **مجوزها** را به‌صورت امن مدیریت کنید.
* Reuse this feature for automations, validations, and shortcuts.
* استفادهٔ مجدد از این قابلیت برای خودکارسازی، اعتبارسنجی‌ها، و میان‌برها.

> **Tip:**
> Experiment with different button types and methods - JCB handles the Joomla MVC integration, letting you focus purely on your custom logic.
> **نکته:**
> با انواع دکمه‌ها و روش‌های مختلف آزمایش کنید - JCB یکپارچه‌سازی MVC جوملا را مدیریت می‌کند، و به شما امکان می‌دهد صرفاً روی منطق سفارشی خود تمرکز کنید.

---

### Key Takeaways
### نکات کلیدی

| Step | Description                                 |
| ---- | ------------------------------------------- |
| 1    | Choose your target view and button behavior |
| 2    | Define the controller method in JCB         |
| 3    | Add logic inside the controller and model   |
| 4    | Compile and test in Joomla                  |
| 5    | Implement permission checks                 |
| مرحله | توضیحات                                 |
| ---- | ------------------------------------------- |
| 1    | ویوی هدف و رفتار دکمه را انتخاب کنید |
| 2    | متد کنترلر را در JCB تعریف کنید         |
| 3    | منطق را داخل کنترلر و مدل اضافه کنید   |
| 4    | در جوملا کامپایل و آزمایش کنید                  |
| 5    | بررسی‌های مجوز را پیاده‌سازی کنید                 |

---
