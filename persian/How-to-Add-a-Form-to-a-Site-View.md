# How to Add a Form to a Site View
# نحوه افزودن فرم به ویوی سایت

## Introduction
## مقدمه

> [00:00:10](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h00m10s)

In this tutorial, we demonstrate how to **add a form to a Site View** in Joomla Component Builder (JCB).
The process follows Joomla's **MVC structure** and JCB's automated generation workflow, where Site Views are assembled from Dynamic Gets, templates, layouts, optional custom code placeholders, and any frontend libraries you attach for interactivity.
در این آموزش، نشان می‌دهیم چگونه **یک فرم به ویوی سایت اضافه کنید** در جوملا کامپوننت بیلدر (JCB).
این فرایند از ساختار 'MVC** بومی جوملا پیروی می‌کند** و گردش‌کار تولید خودکار JCB' را به‌کار می‌گیرد،، که در آن ویوهای سایت از Dynamic Get،، قالب‌ها، لایه‌ها پلیس هولدرهای کد سفارشی اختیاری و هر کتابخانهٔ فرانت‌اندی که برای تعامل‌پذیری اضافه می‌کنید. ساخته می‌شوند

While it's possible to manually add a form to a Site View, **the Joomla best practice** is to use an **Admin View as a Site View**, since Joomla's core architecture expects form submissions to originate from such views.
هرچند' افزودن دستی فرم به ویوی سایت امکان‌پذیر است، **روش پیشنهادی جوملا** استفاده از یک **ویوی ادمین به‌عنوان ویوی سایت**، است زیرا معماری اصلی جوملا انتظار دارد ارسال فرم‌ها از چنین ویوهایی انجام شود'.

---

## 1. Best Practice: Use an Admin View as a Site View
## ۱. بهترین روش: استفاده از ویوی ادمین به‌عنوان ویوی سایت

> [00:00:37](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h00m37s)

When you want to store form data into the database, the recommended way is to:
وقتی می‌خواهید داده‌های فرم را در دیتابیس ذخیره کنید، روش پیشنهادی این است که:

1. **Create an Admin View** that contains the form and table structure.
1. **یک ویوی ادمین ایجاد کنید** که فرم و ساختار جدول را دربر داشته باشد.
2. **Enable the "Create Site Edit View"** option in JCB.
   This automatically makes the Admin View accessible from the **frontend** as a Site View.
2. گزینه **"ایجاد ویوی ویرایش سایت"** را در JCB فعال کنید.
   با این کار ویوی ادمین به‌طور خودکار از **فرانت‌اند** به‌عنوان ویوی سایت در دسترس قرار می‌گیرد.

**Why this is best practice:**
**چرا این بهترین روش است:**

* Follows Joomla's native MVC structure.
* از ساختار بومی MVC جوملا پیروی می‌کند'.
* Ensures generated code handles validation, saving, and permissions correctly.
* تضمین می‌کند که کد تولیدشده اعتبارسنجی،، ذخیره‌سازی و مجوزها را به‌درستی مدیریت کند.
* Reduces risk of insecure or unsupported form handling.
* خطر رسیدگی ناامن یا پشتیبانی‌نشده به فرم را کاهش می‌دهد.

---

## 2. Building the Edit Link in Your Site View
## ۲. ساخت پیوند ویرایش در ویوی سایت

> [00:01:11](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h01m11s)

To access the edit area of your Site View, you need an **Edit Link**.
This link is not auto-generated-you must add it manually.
برای دسترسی به بخش ویرایش ویوی سایت خود، به یک **پیوند ویرایش**.
این پیوند به‌طور خودکار-ایجاد نمی‌شود- باید آن را به‌صورت دستی اضافه کنید.

**Steps:**
**مراحل:**

1. Go to **Dynamic GETs** in JCB.
1. در JCB به **دریافت‌های پویا** بروید.
2. Open the GET related to your Site View (e.g., `looks`).
2. GET مرتبط با ویوی سایت خود را باز کنید (مثلاً..، `looks`).
3. Inside the dynamic GET script, retrieve the **actions** and **permissions**.
3. در اسکریپت Dynamic GET، **actions** و **permissions** را بازیابی کنید.
4. Build a conditional edit link using `JRoute` if the user has `core.edit` permission.
4. با استفاده از `JRoute` اگر کاربر مجوز `core.edit` را دارد یک پیوند ویرایش شرطی بسازید.

Example snippet (from video):
نمونه قطعه‌کد (از ویدیو):

```php
if ($canEdit) {
    $item->edit_link = JRoute::_('index.php?option=com_example&task=item.edit&id=' . $item->id);
} else {
    $item->edit_link = '';
}
```

*Tip:* Keeping this logic inside the model (via the Dynamic GET) helps maintain MVC separation.
*نکته:* نگه‌داشتن این منطق درون مدل (از طریق Dynamic GET) به حفظ جداسازی MVC کمک می‌کند.

---

## 3. Using Existing Pagination Form
## ۳. استفاده از فرم صفحه‌بندی موجود

> [00:02:54](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h02m54s)

If your Site View already uses **pagination**, Joomla automatically includes a `<form>` tag around your list layout.
This means you already have a form-no need to add another.
اگر ویوی سایت شما از قبل از **صفحه‌بندی** استفاده می‌کند، جوملا به‌طور خودکار یک تگ `<form>` پیرامون لایه فهرست شما قرار می‌دهد.
این یعنی از قبل یک فرم دارید-نیازی به افزودن فرم دیگری نیست.

**Steps to confirm:**
**مراحل تأیید:**

1. In JCB, open your **Site View** (e.g., `Looks`).
1. در JCB، **ویوی سایت** خود را باز کنید (e.g.، `Looks`).
2. Ensure **Pagination** is set to **Yes**.
2. مطمئن شوید **صفحه‌بندی** روی **بله** تنظیم شده است.
3. Compile and inspect the generated HTML:
3. کامپایل کنید و HTML تولیدشده را بررسی کنید:

   ```html
   <form action="index.php?option=com_example&view=looks" method="post" name="adminForm" id="adminForm">
       ...
       <input type="hidden" name="task" value="" />
       <input type="hidden" name="form_token" value="1" />
   </form>
   ```
4. You can now simply **add buttons** or **hidden inputs** within this form to capture and process submissions.
4. اکنون می‌توانید به‌سادگی **دکمه‌ها** یا **ورودی‌های مخفی** را درون این فرم اضافه کنید تا ارسال‌ها را دریافت و پردازش کنید.

*You already have CSRF protection via Joomla's form token.*
*شما از قبل از طریق توکن فرم جوملا's فرم محافظت CSRF دارید.*

---

## 4. Adding a Custom Submit Button
## ۴. افزودن دکمه ارسال سفارشی

> [00:05:14](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h05m14s)

To trigger custom form actions, add a button through JCB's **button configuration**.
برای فعال‌کردن اقدامات سفارشی فرم، از طریق پیکربندی دکمه's **دکمه**. یک دکمه اضافه کنید

**Steps:**
**مراحل:**

1. Go to your **Site View** in JCB.
1. در JCB به **ویوی سایت** خود بروید.
2. Add a new **Button**:
2. یک **دکمه** جدید اضافه کنید:

   * **Name:** `Submit`
   * **نام:** `Submit`
   * **Icon:** e.g., `save`
   * **آیکون:** e.g.، `save`
   * **Task / Controller Method:** `saveMyStuff`
   * **تسک / متد کنترلر:** `saveMyStuff`
   * **Target Controller:** your view's controller (e.g., `looks`)
   * **کنترلر هدف:** کنترلر ویوی شما's (e.g.، `looks`)
3. Add the **Custom Option** (code placeholder) to position your button inside the form layout.
3. برای قرار دادن دکمه در لایه فرم **گزینه سفارشی** (پلیس هولدر کد) را اضافه کنید.

When compiled, JCB will:
پس از کامپایل، JCB:

* Insert the button inside the existing form.
* دکمه را درون فرم موجود قرار می‌دهد.
* Generate or update the related controller and model files.
* فایل‌های کنترلر و مدل مربوطه را ایجاد یا به‌روزرسانی می‌کند.

---

## 5. Creating the Controller Method
## ۵. ایجاد متد کنترلر

> [00:06:55](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h06m55s)

After adding the button, JCB generates a **controller** with your custom method.
پس از افزودن دکمه، JCB یک **کنترلر** با متد سفارشی شما تولید می‌کند.

Typical structure:
ساختار معمول:

```php
public function saveMyStuff() {
    JSession::checkToken() or jexit('Invalid Token');

    $app = JFactory::getApplication();
    $model = $this->getModel('Looks');
    $data  = $this->input->get('jform', array(), 'array');

    if (!$model->validate($data)) {
        $app->enqueueMessage('Validation failed', 'error');
        $app->setUserState('com_example.edit.looks.data', $data);
        $this->setRedirect(JRoute::_('index.php?option=com_example&view=looks', false));
        return false;
    }

    if (!$model->save($data)) {
        $app->enqueueMessage('Save failed', 'error');
        return false;
    }

    $app->enqueueMessage('Data saved successfully');
    $this->setRedirect(JRoute::_('index.php?option=com_example&view=looks', false));
}
```

**Important:** Always perform token validation and input sanitization to prevent vulnerabilities.
**مهم:** برای جلوگیری از آسیب‌پذیری‌ها همیشه اعتبارسنجی توکن و پاک‌سازی ورودی را انجام دهید.

---

## 6. Extending the Model
## ۶. گسترش مدل

> [00:09:43](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h09m43s)

Your controller calls model methods such as:
کنترلر شما متدهای مدل مانند موارد زیر را فراخوانی می‌کند:

* `getForm()`
* `validate()`
* `save()`

You must implement or extend these in your **Model** file (`models/looks.php`).
باید این موارد را در فایل **مدل** خود پیاده‌سازی یا گسترش دهید (`models/looks.php`).

If you're using dynamic or custom fields, you can build your form dynamically via code or XML.
اگر شما' از فیلدهای پویا یا سفارشی استفاده می‌کنید، می‌توانید فرم خود را به‌صورت پویا از طریق کد یا XML بسازید.

---

## 7. Alternative Method: Add a Separate Form
## ۷. روش جایگزین: افزودن یک فرم جداگانه

> [00:16:29](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h16m29s)

For search boxes or small submission forms, you can insert a **second form** manually above the main content.
برای کادرهای جستجو یا فرم‌های ارسال کوچک، می‌توانید به‌صورت دستی یک **فرم دوم** بالای محتوای اصلی درج کنید.

**Steps:**
**مراحل:**

1. Go to your Site View's **Custom PHP** tab in JCB.
1. در JCB به زبانه 's **PHP سفارشی** ویوی سایت خود بروید.
2. Add PHP and HTML to create a standalone form:
2. برای ایجاد یک فرم مستقل PHP و HTML اضافه کنید:

   ```php
   <?php echo '<form id="searchForm" method="post" action="index.php?option=com_example&task=search">'; ?>
       <input type="text" name="query" placeholder="Search..." />
       <button type="submit">Search</button>
   <?php echo '</form>'; ?>
   ```
3. Compile and test.
   This form appears above the existing one without conflicts.
3. کامپایل و آزمایش کنید.
   این فرم بدون تداخل بالای فرم موجود نمایش داده می‌شود.

---

## 8. How JCB Compiles Controller & Model Code
## ۸. نحوه کامپایل کد کنترلر & مدل توسط JCB

> [00:14:32](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h14m32s)

When you compile, JCB:
هنگام کامپایل، JCB:

* Creates or updates the controller (`controllers/looks.php`).
* کنترلر را ایجاد یا به‌روزرسانی می‌کند (`controllers/looks.php`).
* Adds your new task (e.g., `saveMyStuff`) automatically.
* وظیفه جدید شما را (e.g.، `saveMyStuff`) به‌طور خودکار اضافه می‌کند.
* Updates the model with `getForm()` and related methods.
* مدل را با `getForm()` و متدهای مربوطه به‌روزرسانی می‌کند.

You can verify this inside the generated component files after compilation.
پس از کامپایل می‌توانید این موارد را در فایل‌های کامپوننت تولیدشده بررسی کنید.

---

## 9. Understanding Field Building the JCB Way
## ۹. آشنایی با ساخت فیلد به روش JCB

> [00:21:38](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h21m38s)

JCB's compiler uses Joomla's **Form Field Objects** for building forms dynamically.
کامپایلر JCB's از 's **اشیای فیلد فرم** جوملا برای ساخت پویای فرم‌ها استفاده می‌کند.

### Helper: `getFieldObject()`
### هلپر: `getFieldObject()`

This helper method automates field creation by taking:
این متد هلپر با دریافت موارد زیر ایجاد فیلد را خودکار می‌کند:

* **Attributes** (type, name, label, description, etc.)
* **ویژگی‌ها** (نوع، نام، برچسب، توضیحات، و غیره.)
* **Default value**
* **مقدار پیش‌فرض**
* **Options**
* **گزینه‌ها**

It builds a valid Joomla field XML and loads it via:
یک XML معتبر برای فیلد جوملا می‌سازد و آن را از طریق این مورد بارگذاری می‌کند:

```php
$field = JFormHelper::loadFieldType($attributes['type']);
$field->setup($xmlField, $value);
return $field;
```

This ensures full compatibility with Joomla's native field handling system.
این امر سازگاری کامل با سیستم بومی مدیریت فیلد جوملا's را تضمین می‌کند.

---

## 10. Accessing the Compiler's Custom Admin View Example
## ۱۰. دسترسی به نمونه ویوی ادمین سفارشی کامپایلر'

> [00:26:20](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h26m20s)

You can study JCB's own **Compiler** component for a live example of dynamic form rendering.
می‌توانید کامپوننت 's خود JCB یعنی **کامپایلر** را برای مشاهده نمونه زنده‌ای از رندر پویای فرم بررسی کنید.

**Steps:**
**مراحل:**

1. In JCB, import the **JCB component itself** via *Import JCB Package*.
1. در JCB، خود **کامپوننت JCB** را از طریق *واردکردن بسته JCB* وارد کنید.
2. Open the **Compiler (Custom Admin View)**.
2. **کامپایلر (ویوی ادمین سفارشی)** را باز کنید.
3. Review the PHP tab to see how JCB:
3. زبانه PHP را بررسی کنید تا ببینید JCB چگونه:

   * Loads fields dynamically.
   * فیلدها را به‌صورت پویا بارگذاری می‌کند.
   * Uses `JText::_()` for language strings.
   * برای رشته‌های زبانی از `JText::_()` استفاده می‌کند.
   * Outputs fields and controls inside a standard Joomla form.
   * فیلدها و کنترل‌ها را درون یک فرم استاندارد جوملا نمایش می‌دهد.

This is an ideal reference for building your own dynamic site forms.
این یک مرجع ایدئال برای ساخت فرم‌های پویای سایت خودتان است.

---

## Summary
## خلاصه

> [00:29:37](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h29m37s)

**Adding a form to a Site View** in JCB can be done in two main ways:
**افزودن فرم به ویوی سایت** در JCB را می‌توان به دو روش اصلی انجام داد:

| Method                              | Description                                                              | Best for                   |
| ----------------------------------- | ------------------------------------------------------------------------ | -------------------------- |
| **1. Use Existing Pagination Form** | Add buttons or fields inside Joomla's existing form structure.           | Full-page data submissions |
| **2. Custom Form Above View**       | Add separate form via PHP tab for lightweight tasks (search, filtering). | Quick interactions         |
| متد                              | توضیحات                                                              | مناسب برای                   |
| ----------------------------------- | ------------------------------------------------------------------------ | -------------------------- |
| **1. استفاده از فرم صفحه‌بندی موجود** | افزودن دکمه‌ها یا فیلدها در ساختار فرم موجود جوملا's.           | کامل-ارسال داده‌های صفحه |
| **2. فرم سفارشی بالای ویو**       | افزودن فرم جداگانه از طریق زبانه PHP برای کارهای سبک (جستجو، فیلتر). | تعامل‌های سریع         |

---

## Pro Tips
## نکته‌های حرفه‌ای

* Always **validate and sanitize** input using Joomla's model validation.
* همیشه **ورودی را اعتبارسنجی و پاک‌سازی** کنید و از اعتبارسنجی مدل جوملا's استفاده کنید.
* Use `JSession::checkToken()` to prevent CSRF attacks.
* برای جلوگیری از حملات CSRF از `JSession::checkToken()` استفاده کنید.
* Keep logic in controllers and models, not in views.
* منطق را در کنترلرها و مدل‌ها نگه دارید، نه در ویوها.
* Study JCB's Compiler View for best-practice examples.
* برای دیدن نمونه‌های بهترین روش‌ها ویوی کامپایلر JCB's را بررسی کنید-.
* Avoid creating multiple forms unless absolutely needed.
* از ایجاد چندین فرم خودداری کنید مگر اینکه کاملاً ضروری باشد.

---

## Conclusion
## نتیجه‌گیری

> [00:30:00](https://www.youtube.com/watch?v=UVICsD82oWk&t=00h30m00s)

By following these steps, you can safely and efficiently add forms to your JCB Site Views-leveraging Joomla's MVC structure and JCB's automation while maintaining security and clean architecture.
با دنبال‌کردن این مراحل، می‌توانید با حفظ امنیت و معماری تمیز فرم‌ها را به‌طور ایمن و کارآمد به ویوهای سایت JCB خود اضافه کنید- و از ساختار MVC جوملا's و خودکارسازی JCB's بهره ببرید.

---
