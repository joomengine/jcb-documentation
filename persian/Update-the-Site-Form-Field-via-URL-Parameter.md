# Update the Site Form Field via URL Parameter
# به‌روزرسانی فیلد فرم سایت از طریق پارامتر URL

## Overview
## مرور

In this tutorial, we'll learn how to **add a form to a site view** in Joomla Component Builder (JCB), manage its submission through a **controller**, and dynamically link it with the **model** for validation and saving.
We'll also see how JCB helps generate much of the needed code automatically - including **buttons**, **controllers**, and **model methods** - while keeping the MVC structure intact.
در این آموزش، ما' یاد می‌گیریم چگونه **یک فرم به ویوی سایت اضافه کنیم** در جوملا کامپوننت بیلدر (JCB)، ارسال آن را از طریق یک **کنترلر**، مدیریت کنیم و آن را به‌صورت پویا با **مدل** برای اعتبارسنجی و ذخیره‌سازی پیوند دهیم.
همچنین' خواهیم دید که JCB چگونه به‌صورت خودکار بخش زیادی از کدهای موردنیاز را تولید می‌کند - ازجمله **دکمه‌ها**، **کنترلرها**، و **متدهای مدل** - درحالی‌که ساختار MVC حفظ می‌شود.

> **[00:00:10](https://www.youtube.com/watch?v=UVICsD82oWk&t=10s)**

---

## 1. Using an Admin View as a Site View
## ۱. استفاده از ویوی ادمین به‌عنوان ویوی سایت

> **[00:00:37](https://www.youtube.com/watch?v=UVICsD82oWk&t=37s)**

Best practice in Joomla is to use an **Admin View as a Site View** for forms that store data in the database.
بهترین روش در جوملا برای فرم‌هایی که داده‌ها را در دیتابیس ذخیره می‌کنند استفاده از یک **ویوی ادمین به‌عنوان ویوی سایت** است.

### Why This Is Recommended
### چرا این روش توصیه می‌شود

* **Joomla's MVC structure** is optimized for this approach.
* **ساختار MVC جوملا' برای این رویکرد بهینه‌سازی شده است**.
* The same Admin view logic can be extended for the frontend.
* می‌توان منطق همان ویوی ادمین را برای بخش کاربری گسترش داد.
* Data submission (saving to the database) is already built into the Admin architecture.
* ارسال داده (ذخیره‌سازی در دیتابیس) از قبل در معماری ادمین پیاده‌سازی شده است.

To create a Site View from an Admin View:
برای ایجاد یک ویوی سایت از ویوی ادمین:

1. Open your component in **JCB**.
1. کامپوننت خود را در **JCB** باز کنید.
2. Locate your **Admin View**.
2. **ویوی ادمین** خود را پیدا کنید.
3. Tick the option **"Create Site View for this Admin View"**.
3. گزینهٔ **"ایجاد ویوی سایت برای این ویوی مدیریتی"** را علامت بزنید.
4. JCB automatically generates the corresponding **Site View**.
4. JCB به‌طور خودکار **ویوی سایت** متناظر را ایجاد می‌کند.

---

## 2. Creating an Edit Link for Site View
## ۲. ایجاد پیوند ویرایش برای ویوی سایت

> **[00:01:11](https://www.youtube.com/watch?v=UVICsD82oWk&t=71s)**

The site edit area isn't auto-generated; you need to create a **dynamic edit link** manually.
ناحیه ویرایش سایت به‌طور خودکار'تولید- نمی‌شود; باید یک **پیوند ویرایش پویا** را به‌صورت دستی ایجاد کنید.

### Steps:
### مراحل:

1. Go to **Dynamic GETs** in JCB.
1. در JCB به **Dynamic GETs** بروید.
2. Open the GET query for your site view (e.g., `Looks`).
2. کوئری GET را برای ویوی سایت خود باز کنید (برای مثال..، `Looks`).
3. Add code to:
3. کدی اضافه کنید تا:

   * Fetch **user permissions** (e.g., canEdit).
   * واکشی **مجوزهای کاربر** (e.g.، canEdit).
   * If true, build a link with `JRoute`.
   * اگر درست بود، پیوندی با `JRoute` بسازد.
   * Include the task and target route.
   * وظیفه و مسیر مقصد را بگنجانید.

Example snippet (from tutorial):
نمونه قطعه‌کد (از آموزش):

```php
if ($canEdit) {
  $link = JRoute::_('index.php?option=com_yourcomponent&task=look.edit&id=' . $item->id);
} else {
  $link = '';
}
```

> *Tip:* Keep data modeling separate from display logic - build links in the model layer, not in the view.
> *نکته:* مدل‌سازی داده‌ها را از منطق نمایش جدا نگه دارید - پیوندها را در لایه مدل بسازید، نه در ویو.

---

## 3. Using the Existing Form with Pagination
## ۳. استفاده از فرم موجود همراه با صفحه‌بندی

> **[00:03:22](https://www.youtube.com/watch?v=UVICsD82oWk&t=202s)**

If your site view already has **pagination**, JCB automatically generates a `<form>` tag around the list.
اگر ویوی سایت شما از قبل **صفحه‌بندی** دارد، JCB به‌طور خودکار یک تگ `<form>` پیرامون فهرست ایجاد می‌کند.

You **don't need to add another form** - simply add inputs or buttons inside it.
شما**نیازی به افزودن فرم دیگری' ندارید** - کافی است ورودی‌ها یا دکمه‌هایی را درون آن اضافه کنید.

### How It Works
### نحوه کار

* Pagination = automatic `<form>` creation.
* صفحه‌بندی = ایجاد خودکار `<form>`.
* The form includes:
* فرم شامل موارد زیر است:

  * `name` and `id` attributes.
  * ویژگی‌های `name` و `id`.
  * A `form token` for security.
  * یک `form token` برای امنیت.
  * `action` pointing to your component.
  * `action` که به کامپوننت شما اشاره می‌کند.

Example generated structure:
ساختار تولیدشده نمونه:

```html
<form action="index.php?option=com_yourcomponent" method="post" id="adminForm" name="adminForm">
  <!-- Your fields and buttons here -->
  <?php echo JHtml::_('form.token'); ?>
</form>
```

You can insert your own submit button:
می‌توانید دکمه ارسال خودتان را درج کنید:

```html
<button type="submit" class="btn btn-success">Submit</button>
```

Then use JavaScript or controller logic to process the form task.
سپس از جاوااسکریپت یا منطق کنترلر برای پردازش وظیفه فرم استفاده کنید.

---

## 4. Adding a Custom Button in JCB
## ۴. افزودن یک دکمه سفارشی در JCB

> **[00:05:38](https://www.youtube.com/watch?v=UVICsD82oWk&t=338s)**

You can add a **custom button** directly within JCB.
می‌توانید یک **دکمهٔ سفارشی** را مستقیماً در JCB اضافه کنید.

### Steps:
### مراحل:

1. Open your **Site View**.
1. **ویوی سایت**. خود را باز کنید
2. In **Buttons**, click **Add Button**.
2. در **دکمه‌ها**، روی **افزودن دکمه**. کلیک کنید
3. Set:
3. تنظیم کنید:

   * **Button Name:** e.g., `Submit`
   * **نام دکمه:** مثلاً..، `Submit`
   * **Icon:** choose from list
   * **آیکون:** از فهرست انتخاب کنید
   * **Target Controller Method:** e.g., `saveMyStuff`
   * **متد کنترلر هدف:** مثلاً..، `saveMyStuff`
   * **Button Type:** Default (leave unchanged)
   * **نوع دکمه:** پیش‌فرض (بدون تغییر بگذارید)
4. Use **Custom Option → Copy → Paste** to control button placement.
4. از **گزینه سفارشی → کپی → جای‌گذاری** برای کنترل محل قرارگیری دکمه استفاده کنید.

This automatically sets up:
این کار به‌طور خودکار تنظیم می‌کند:

* The **controller** and **method name**.
* **کنترلر** و **نام متد**.
* The **toolbar** button.
* **نوار ابزار** دکمه.
* The corresponding **model link**.
* پیوند مدل متناظر ****.

After compiling, check the generated:
پس از کامپایل، مورد تولیدشده را بررسی کنید:

* `/controllers/look.php` - new controller with your method.
* `/controllers/look.php` - کنترلر جدید همراه با متد شما.
* `/models/look.php` - includes the model methods (e.g., `getForm`, `validate`, `save`).
* `/models/look.php` - شامل متدهای مدل (e.g.، `getForm`، `validate`، `save`).

---

## 5. Understanding the Controller Logic
## ۵. درک منطق کنترلر

> **[00:07:18](https://www.youtube.com/watch?v=UVICsD82oWk&t=438s)**

Each form submission triggers a **controller method**.
هر بار ارسال فرم یک متد کنترلر **controller method**. را فعال می‌کند

Controller handles:
کنترلر مدیریت می‌کند:

1. **Token validation** for security.
1. **اعتبارسنجی توکن** برای امنیت.
2. **Input retrieval** from `JInput`.
2. **دریافت ورودی** از `JInput`.
3. **Model access** via `getModel()`.
3. **دسترسی به مدل** از طریق `getModel()`.
4. **Form validation and saving**.
4. **اعتبارسنجی و ذخیره‌سازی فرم**.
5. **Redirects** after completion.
5. **تغییرمسیر** پس از تکمیل.

### Example Flow:
### جریان نمونه:

```php
public function saveMyStuff() {
  JSession::checkToken() or jexit('Invalid Token');
  $app = JFactory::getApplication();
  $model = $this->getModel('Look');
  $data = $app->input->get('jform', [], 'array');

  $form = $model->getForm($data, false);
  $validated = $model->validate($form, $data);

  if ($validated === false) {
    $errors = $model->getErrors();
    foreach ($errors as $error) {
      $app->enqueueMessage($error, 'warning');
    }
    $app->setUserState('com_yourcomponent.edit.look.data', $data);
    $this->setRedirect(JRoute::_('index.php?option=com_yourcomponent&view=look&layout=edit', false));
    return false;
  }

  $model->save($validated);
  $app->enqueueMessage('Saved successfully', 'message');
  $this->setRedirect(JRoute::_('index.php?option=com_yourcomponent&view=looks', false));
}
```

> *Always include validation and CSRF checks.*
> *همیشه بررسی‌های اعتبارسنجی و CSRF را انجام دهید.*

---

## 6. Model Integration
## ۶. یکپارچه‌سازی مدل

> **[00:10:17](https://www.youtube.com/watch?v=UVICsD82oWk&t=617s)**

You'll need to manually add the supporting methods to your **model**:
شما'باید متدهای پشتیبان را به‌صورت دستی به **مدل**: خود اضافه کنید

* `getForm()`
* `validate()`
* `save()`

For dynamic forms (not static XML), JCB supports **runtime-generated XML** forms.
برای فرم‌های پویا (نه XML ایستا)، JCB از فرم‌های **زمان اجرا-تولیدشده با XML** پشتیبانی می‌کند.

---

## 7. Example of Dynamic Form XML Builder
## ۷. نمونه‌ای از سازنده XML فرم پویا

> **[00:11:31](https://www.youtube.com/watch?v=UVICsD82oWk&t=691s)**

JCB's compiler component demonstrates how to **dynamically build XML form fields**.
کامپایلر کامپوننت JCB' نشان می‌دهد چگونه می‌توان **فیلدهای فرم XML را به‌صورت پویا ساخت**.

```php
$field = $helper->getFieldObject($attributes, $defaultValue, $options);
```

### Helper Workflow
### گردش کار هلپر

* Creates XML structure.
* ساختار XML را ایجاد می‌کند.
* Adds attributes and options.
* ویژگی‌ها و گزینه‌ها را اضافه می‌کند.
* Loads the Joomla field type dynamically.
* نوع فیلد جوملا را به‌صورت پویا بارگذاری می‌کند.

Use this approach to build dynamic field structures within your models.
از این رویکرد برای ساخت ساختارهای فیلد پویا در مدل‌های خود استفاده کنید.

---

## 8. Custom PHP in Site View
## ۸. PHP سفارشی در ویوی سایت

> 🕒 **[00:16:54](https://www.youtube.com/watch?v=UVICsD82oWk&t=1014s)**

For more control, use **Custom PHP view script**.
برای کنترل بیشتر، از **اسکریپت ویوی PHP سفارشی**. استفاده کنید

### Steps:
### مراحل:

1. Open your **Site View**.
1. **ویوی سایت**. خود را باز کنید
2. In the **PHP Tab**, add your custom script.
2. در **تب PHP**، اسکریپت سفارشی خود را اضافه کنید.
3. Insert your form above the default form using PHP break-out syntax:
3. با استفاده از دستور break-out در PHP فرم خود را بالای فرم پیش‌فرض درج کنید:

   ```php
   ?> 
   <form id="myCustomForm">
     ...
   </form>
   <?php
   ```
4. Make sure form `name` and `id` are unique.
4. مطمئن شوید فرم `name` و `id` یکتا هستند.

---

## 9. Best Practices for Form Building in JCB
## ۹. بهترین روش‌ها برای ساخت فرم در JCB

> 🕒 **[00:21:38](https://www.youtube.com/watch?v=UVICsD82oWk&t=1298s)**

* Always use **JCB's helper classes** (`getFieldObject`, etc.).
* همیشه از **کلاس‌های هلپر JCB's** (`getFieldObject`، و غیره استفاده کنید.).
* Let **Joomla handle rendering and token management**.
* اجازه دهید **جوملا رندر و مدیریت توکن را انجام دهد**.
* Keep form logic within **MVC structure**.
* منطق فرم را درون **ساختار MVC**. نگه دارید
* Validate every input in the **controller and model**.
* هر ورودی را در **کنترلر و مدل**. اعتبارسنجی کنید
* Sanitize user input properly.
* ورودی کاربر را به‌درستی پاک‌سازی کنید.

---

## 10. Using JCB's Own Compiler as a Reference
## ۱۰. استفاده از کامپایلر خود JCB' به‌عنوان مرجع

> **[00:25:48](https://www.youtube.com/watch?v=UVICsD82oWk&t=1548s)**

You can **import the JCB component into JCB** itself to study how its compiler handles forms.
می‌توانید **کامپوننت JCB را به خود JCB وارد کنید** تا بررسی کنید کامپایلر آن چگونه فرم‌ها را مدیریت می‌کند.

1. Go to **Components → Joomla Components**.
1. به **کامپوننت‌ها → کامپوننت‌های جوملا**. بروید
2. Click **Import JCB Package**.
2. روی **واردکردن بسته JCB**. کلیک کنید
3. Select the `Component Builder` package.
3. بسته `Component Builder` را انتخاب کنید.
4. Add your **license key**.
4. **کلید مجوز**. خود را اضافه کنید
5. Continue import.
5. واردسازی را ادامه دهید.

Open the **compiler view** and study:
**ویوی کامپایلر** را باز کنید و بررسی کنید:

* PHP methods that generate fields.
* متدهای PHP که فیلدها را ایجاد می‌کنند.
* How labels and language strings are managed.
* نحوه مدیریت برچسب‌ها و رشته‌های زبان.
* How the `JText::_()` function maps labels to language constants.
* نحوه نگاشت برچسب‌ها به ثابت‌های زبان توسط تابع `JText::_()`.

---

## Summary
## خلاصه

| Task               | Area           | Description                                 |
| ------------------ | -------------- | ------------------------------------------- |
| Create Site Form   | Site View      | Enable form by reusing pagination form      |
| Add Button         | JCB Buttons UI | Create "Submit" button tied to controller   |
| Build Controller   | Auto / Manual  | Handles submission, validation, redirect    |
| Add Model Logic    | Model          | Include `getForm()`, `validate()`, `save()` |
| Use Dynamic Fields | Helper         | Use `getFieldObject()` for XML generation   |
| Add Custom PHP     | PHP Tab        | Insert form markup above/below list         |
| Test & Compile     | Compiler       | Build and install to test functionality     |
| وظیفه               | بخش           | توضیحات                                 |
| ------------------ | -------------- | ------------------------------------------- |
| ایجاد فرم سایت   | ویوی سایت      | فعال‌سازی فرم با استفاده مجدد از فرم صفحه‌بندی      |
| افزودن دکمه         | رابط کاربری دکمه‌های JCB | ایجاد دکمه "ارسال" متصل به کنترلر   |
| ساخت کنترلر   | خودکار / دستی  | مدیریت ارسال، اعتبارسنجی، تغییرمسیر    |
| افزودن منطق مدل    | مدل          | گنجاندن `getForm()`، `validate()`، `save()` |
| استفاده از فیلدهای پویا | هلپر         | استفاده از `getFieldObject()` برای تولید XML   |
| افزودن PHP سفارشی     | زبانه PHP        | درج نشانه‌گذاری فرم بالای/پایین فهرست         |
| آزمایش & کامپایل     | کامپایلر       | ساخت و نصب برای آزمایش عملکرد     |

---

## Pro Tips
## نکته‌های حرفه‌ای

* Use **JCB Buttons** to generate scaffolding quickly.
* از **دکمه‌های JCB** برای تولید سریع ساختار اولیه استفاده کنید.
* Always compile after making structure changes.
* همیشه پس از ایجاد تغییرات ساختاری کامپایل کنید.
* Avoid duplicating `<form>` tags inside paginated lists.
* از تکرار برچسب‌های `<form>` درون فهرست‌های صفحه‌بندی‌شده خودداری کنید.
* Review JCB's own **Compiler admin view** for advanced form rendering patterns.
* ویوی ادمین 'های خود JCB**کامپایلر** را برای آشنایی با الگوهای پیشرفته رندر فرم بررسی کنید.
* Use **language constants** for field labels (`COM_COMPONENT_FIELD_LABEL`).
* برای برچسب‌های فیلد از **ثابت‌های زبان** استفاده کنید (`COM_COMPONENT_FIELD_LABEL`).

---

## Closing Notes
## یادداشت‌های پایانی

> **[00:29:37](https://www.youtube.com/watch?v=UVICsD82oWk&t=1777s)**

This method ensures:
این روش تضمین می‌کند:

* Fully MVC-compliant forms.
* فرم‌های کاملاً سازگار با MVC-.
* Cleaner integration with Joomla.
* یکپارچگی روان‌تر با جوملا.
* Automated controller/model code generation.
* تولید خودکار کد کنترلر/و مدل.
* Maintainable, secure frontend form handling.
* مدیریت فرم فرانت‌اندِ قابل نگهداری، و امن.

---
