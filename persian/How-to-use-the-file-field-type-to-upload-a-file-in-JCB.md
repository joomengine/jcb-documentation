# How to Use the File Field Type to Upload a File in JCB
# نحوهٔ استفاده از نوع فیلد فایل برای بارگذاری فایل در JCB

### Overview
### مرور

This guide explains how to correctly use the **File Field Type** in Joomla Component Builder (JCB) to enable file uploads in your component. You'll learn how to add and configure the file field, implement server-side validation and movement, and display the uploaded file dynamically in the admin view.
این راهنما توضیح می‌دهد چگونه از **نوع فیلد فایل** در جوملا کامپوننت بیلدر (JCB) به‌درستی استفاده کنید تا بارگذاری فایل در کامپوننت شما فعال شود. شما' یاد می‌گیرید چگونه فیلد فایل را اضافه و پیکربندی کنید، اعتبارسنجی و انتقال سمت- سرور را پیاده‌سازی کنید، و فایل بارگذاری‌شده را به‌صورت پویا در ویوی ادمین نمایش دهید.

---

## 1. Adding a File Field to a Component
## ۱. افزودن یک فیلد فایل به کامپوننت

**Timestamp:** [00:00:00](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h00m00s)
**مهر زمانی:** [00:00:00](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h00m00s)

We begin by adding a file upload field to a component. In this example, the **Demo Component** is used, which includes several Admin Views such as `Look`, and Site Views like `Looks` and `Looking`.
ابتدا یک فیلد بارگذاری فایل به یک کامپوننت اضافه می‌کنیم. در این مثال، از **Demo Component** استفاده می‌شود، که شامل چندین ویوی ادمین مانند `Look`، و ویوهای سایت مانند `Looks` و `Looking`. است

We'll add our **file field** to the `Look` Admin View.
ما' فیلد **file field** خود را به `Look` ویوی مدیریتی. اضافه می‌کنیم

> **Note:** JCB doesn't automatically handle file uploads due to security concerns. You'll implement this logic manually to maintain full control.
> **توجه:** JCB به‌دلیل نگرانی‌های امنیتی بارگذاری فایل را به‌صورت خودکار مدیریت نمی‌کند' شما این منطق را به‌صورت دستی پیاده‌سازی خواهید کرد تا کنترل کامل را حفظ کنید.'.

---

## 2. Using the Existing File Fieldtype
## ۲. استفاده از نوع فیلد فایل موجود

**Timestamp:** [00:01:06](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h01m06s)
**مهر زمانی:** [00:01:06](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h01m06s)

JCB already provides a **File** fieldtype. Navigate to:
JCB از قبل یک نوع فیلد **File** ارائه می‌دهد. به این بخش بروید:

> `Component Builder → Fieldtypes → File`

Here, you'll see the field attributes as defined in Joomla's documentation. Review the available options like:
در اینجا، خواهید' دید ویژگی‌های فیلد همان‌طور که در مستندات جوملا' تعریف شده‌اند. گزینه‌های موجود را مانند:

* **Accept**
* **پذیرفتن**
* **Size**
* **اندازه**
* **Multiple**
* **چندگانه**
* **Directory**
* **پوشه**

> The **Accept** parameter (e.g., `image/*`) specifies the file types allowed for upload.
> پارامتر **پذیرفتن** (e.g.، `image/*`) انواع فایل‌های مجاز برای بارگذاری را مشخص می‌کند.

If this parameter is missing in your version, add it manually.
اگر این پارامتر در نسخهٔ شما وجود ندارد، آن را به‌صورت دستی اضافه کنید.

---

## 3. Adding the "Accept" Attribute (Optional Update)
## ۳. افزودن ویژگی "پذیرفتن" (به‌روزرسانی اختیاری)

**Timestamp:** [00:02:30](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h02m30s)
**مهر زمانی:** [00:02:30](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h02m30s)

If your JCB version lacks the `accept` attribute:
اگر نسخهٔ JCB شما فاقد ویژگی `accept` است:

1. Add it manually under "Size".
1. آن را به‌صورت دستی زیر "اندازه" اضافه کنید.
2. Set its default value to `image/*`.
2. مقدار پیش‌فرض آن را روی `image/*` تنظیم کنید.
3. Provide a description (e.g., "Allowed file types").
3. توضیحی ارائه دهید (e.g.، "انواع فایل مجاز").

Save and close the fieldtype.
نوع فیلد را ذخیره کرده و ببندید.

---

## 4. Creating and Configuring the File Field
## ۴. ایجاد و پیکربندی فیلد فایل

**Timestamp:** [00:03:19](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h03m19s)
**مهر زمانی:** [00:03:19](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h03m19s)

Go to:
به این بخش بروید:

> `Component Builder → Fields → New`

Set the following:
موارد زیر را تنظیم کنید:

* **Name:** `banner`
* **نام:** `banner`
* **Label:** `Banner`
* **برچسب:** `Banner`
* **Type:** `File`
* **نوع:** `File`
* **Description:** "Upload an image from your computer (max 100KB)."
* **توضیحات:** "یک تصویر از رایانه‌تان بارگذاری کنید (حداکثر 100KB)."

Save and close.
ذخیره و بستن.

---

## 5. Assigning the File Field to an Admin View
## ۵. اختصاص فیلد فایل به ویوی مدیریتی

**Timestamp:** [00:04:54](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h04m54s)
**مهر زمانی:** [00:04:54](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h04m54s)

1. Open your component's Admin View (`Look`).
1. ویوی مدیریتی کامپوننت'تان را باز کنید (`Look`).
2. Click on **Fields**.
2. روی **فیلدها**. کلیک کنید
3. Add the new field `Banner (file)` under the desired **tab** (e.g., "More").
3. فیلد جدید `Banner (file)` را زیر **زبانه** (م.ث.، "بیشتر"). دلخواه اضافه کنید
4. Set **Alignment** to *Full Width*.
4. **تراز** را روی *تمام‌عرض*. تنظیم کنید
5. Save and close.
5. ذخیره و بستن.

> **Tip:** Avoid duplicate field names. Each field should have a unique `Name` to prevent history tracking issues.
> **نکته:** از نام‌های فیلد تکراری خودداری کنید. هر فیلد باید `Name` یکتایی داشته باشد تا از بروز مشکلات رهگیری تاریخچه جلوگیری شود.

Compile and install your component, then verify that the field appears correctly.
کامپوننت خود را کامپایل و نصب کنید، سپس بررسی کنید که فیلد به‌درستی نمایش داده شود.

---

## 6. Understanding Why the File Isn't Uploaded Yet
## ۶. درک دلیل این‌که فایل هنوز بارگذاری نشده است'

**Timestamp:** [00:09:56](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h09m56s)
**مهر زمانی:** [00:09:56](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h09m56s)

When saving an item, you'll notice the file isn't uploaded to your server yet.
That's because JCB doesn't include **server-side upload logic** by default. You'll need to:
هنگام ذخیرهٔ یک آیتم، متوجه خواهید شد که فایل هنوز در سرور شما بارگذاری نشده است''.
این' به این دلیل است که JCB به‌طور پیش‌فرض منطق بارگذاری سمت'**سرور- را دربرنمی‌گیرد**. باید':

* Validate the file
* اعتبارسنجی فایل
* Move it to the desired folder
* انتقال آن به پوشه دلخواه
* Check and sanitize it
* بررسی و پاک‌سازی آن
* Save its path to the database
* ذخیره مسیر آن در دیتابیس

---

## 7. Adding Server-Side File Handling Code
## ۷. افزودن کد مدیریت فایل در سمت- سرور

**Timestamp:** [00:11:27](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h11m27s)
**مهر زمانی:** [00:11:27](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h11m27s)

Open your component's **Model** file in your IDE:
فایل 's **Model** کامپوننت خود را در IDE: باز کنید

```
administrator/components/com_demo/models/look.php
```

Locate the `save()` function. This is where form data is processed.
You'll insert your file handling logic here.
تابع `save()` را پیدا کنید. اینجا داده‌های فرم پردازش می‌شوند.
شما' منطق مدیریت فایل را اینجا درج خواهید کرد.

---

### 7.1 Inspecting Input Data
### ۷.۱ بررسی داده‌های ورودی

Use a quick debug:
یک اشکال‌زدایی سریع انجام دهید:

```php
var_dump($data);
var_dump($input->files->get('jform'));
```

This reveals what file data Joomla receives during the form submission.
این نشان می‌دهد جوملا هنگام ارسال فرم چه داده‌های فایلی دریافت می‌کند.

---

### 7.2 Copy Joomla's Upload Handling Function
### ۷.۲ تابع مدیریت بارگذاری جوملا را کپی کنید'

**Timestamp:** [00:16:58](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h16m58s)
**مهر زمانی:** [00:16:58](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h16m58s)

Find and copy the `getPackageFromUpload` function from:
تابع `getPackageFromUpload` را از : پیدا و کپی کنید

```
/administrator/components/com_installer/models/install.php
```

Rename it to something like:
نام آن را به چیزی مانند : تغییر دهید

```php
public function myUploadFunction($input)
```

Modify it to:
آن را به این شکل تغییر دهید:

* Handle image uploads (`jpg`, `jpeg`, `png`, `gif`)
* بارگذاری تصاویر را مدیریت کنید (`jpg`، `jpeg`، `png`، `gif`)
* Skip zlib/unzip logic
* منطق zlib/unzip را نادیده بگیرید
* Include checks for upload size and type
* بررسی‌هایی برای اندازه و نوع بارگذاری اضافه کنید
* Use `JFile::upload($tmp_src, $tmp_dest, false, true)` to move the file
* برای انتقال فایل از `JFile::upload($tmp_src, $tmp_dest, false, true)` استفاده کنید

---

### 7.3 Add Validation and Cleanup
### ۷.۳ اعتبارسنجی و پاک‌سازی را اضافه کنید

* Create a helper function `checkUpload()` to validate the file type.
* یک تابع هلپر `checkUpload()` برای اعتبارسنجی نوع فایل ایجاد کنید.
* Add a `removeFile()` function to delete files that fail validation.
* یک تابع `removeFile()` برای حذف فایل‌هایی که اعتبارسنجی را رد می‌شوند اضافه کنید.

Example (simplified):
مثال (ساده‌شده):

```php
public function removeFile($path)
{
    jimport('joomla.filesystem.file');
    if (JFile::exists($path)) {
        JFile::delete($path);
    }
}
```

---

## 8. Moving the File to Its Final Location
## ۸. انتقال فایل به مکان نهایی آن

**Timestamp:** [00:37:14](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h37m14s)
**مهر زمانی:** [00:37:14](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h37m14s)

Once validation passes, move the file from the Joomla temporary folder to a permanent directory:
پس از موفقیت‌آمیز بودن اعتبارسنجی، فایل را از پوشه موقت جوملا به یک دایرکتوری دائمی منتقل کنید:

```php
JFile::move($tmp_dest, JPATH_ROOT . '/images/' . $filename);
```

Save the relative file path (`/images/filename.jpg`) into the database field.
مسیر نسبی فایل را (`/images/filename.jpg`) در فیلد دیتابیس ذخیره کنید.

---

## 9. Adding Custom PHP to JCB
## ۹. افزودن PHP سفارشی به JCB

**Timestamp:** [00:46:09](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h46m09s)
**مهر زمانی:** [00:46:09](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h46m09s)

Back in JCB:
دوباره در JCB:

1. Open your Admin View (`Look`).
1. ویوی مدیریتی خود را باز کنید (`Look`).
2. Go to **Custom Buttons** → **PHP (Model Method)**.
2. به **دکمه‌های سفارشی** → **PHP (متد مدل)**. بروید
3. Paste your helper functions (`myUploadFunction`, `checkUpload`, `removeFile`) here.
3. توابع هلپر خود را (`myUploadFunction`، `checkUpload`، `removeFile`) اینجا جای‌گذاری کنید.
4. In **Add PHP (save method - before data modelling)**, insert:
4. در **افزودن PHP (متد ذخیره - پیش از مدل‌سازی داده)**، درج کنید:

   ```php
   $package = $this->myUploadFunction($input);
   $data['banner'] = $package['dir'] . '/' . $package['name'];
   ```

Save your changes.
تغییرات خود را ذخیره کنید.

---

## 10. Displaying the Uploaded File in the Admin View
## ۱۰. نمایش فایل بارگذاری‌شده در ویوی مدیریتی

**Timestamp:** [00:50:13](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h50m13s)
**مُهر زمانی:** [00:50:13](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h50m13s)

To preview the uploaded image in the edit form:
برای پیش‌نمایش تصویر بارگذاری‌شده در فرم ویرایش:

1. In the same Admin View, add the following in **Add JavaScript (view-footer)**:
1. در همان ویوی مدیریتی، موارد زیر را در **افزودن جاوااسکریپت (ویو-پاورقی)**: اضافه کنید

   ```php
   <?php if (isset($this->item->banner) && is_string($this->item->banner)) : ?>
   <script>
       jQuery(document).ready(function() {
           jQuery('#jform_banner').after('<img src="<?php echo $this->item->banner; ?>" class="preview-banner" alt="Banner Preview" />');
       });
   </script>
   <?php endif; ?>
   ```

2. Add styling via **Add CSS (view)** to format the image preview neatly.
2. برای قالب‌بندی مرتب پیش‌نمایش تصویر از طریق **افزودن CSS (ویو)** استایل‌دهی کنید.

Recompile and reinstall your component.
کامپوننت خود را دوباره کامپایل و نصب کنید.

---

## 11. Testing the Result
## ۱۱. آزمایش نتیجه

**Timestamp:** [00:58:59](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h58m59s)
**مُهر زمانی:** [00:58:59](https://www.youtube.com/watch?v=o482sK4DxkM&t=00h58m59s)

1. Open the Admin View (`Look`).
1. ویوی مدیریتی را باز کنید (`Look`).
2. Upload a file and click **Save**.
2. فایلی بارگذاری کنید و روی **ذخیره**. کلیک کنید
3. The file should now:
3. اکنون فایل باید:

   * Upload successfully
   * با موفقیت بارگذاری شود
   * Move to `/images/`
   * به `/images/` منتقل شود
   * Store its path in the database
   * مسیر آن در دیتابیس ذخیره شود
   * Display in the form after saving
   * پس از ذخیره در فرم نمایش داده شود

> If you change the image, the new one replaces the preview, but you may still need to manually remove the old file (custom logic can automate this).
> اگر تصویر را تغییر دهید، تصویر جدید جایگزین پیش‌نمایش می‌شود، اما ممکن است همچنان لازم باشد فایل قدیمی را به‌صورت دستی حذف کنید (منطق سفارشی می‌تواند این کار را خودکار کند).

---

## 12. Conclusion
## ۱۲. نتیجه‌گیری

**Timestamp:** [01:00:11](https://www.youtube.com/watch?v=o482sK4DxkM&t=01h00m11s)
**مُهر زمانی:** [01:00:11](https://www.youtube.com/watch?v=o482sK4DxkM&t=01h00m11s)

You've now implemented a working **File Field Upload System** within JCB using Joomla's native capabilities.
For reference, you can find the final PHP upload logic as a GitHub Gist provided by the tutorial author.
اکنون یک 'سیستم بارگذاری فیلد فایل**File Field Upload System** کاربردی را در JCB با استفاده از قابلیت‌های بومی جوملا' پیاده‌سازی کرده‌اید.
برای مراجعه، می‌توانید منطق نهایی بارگذاری PHP را به‌صورت یک GitHub Gist ارائه‌شده توسط نویسنده آموزش پیدا کنید.

> **Tip:** For enhanced security, validate the MIME type using Joomla or PHP image functions.
> For broader upload support (e.g., PDFs), adjust the allowed extensions in your `checkUpload()` logic.
> **نکته:** برای امنیت بیشتر، نوع MIME را با استفاده از توابع تصویر جوملا یا PHP اعتبارسنجی کنید.
> برای پشتیبانی گسترده‌تر از آپلود (e.g.، PDFها)، پسوندهای مجاز را در منطق `checkUpload()` خود تنظیم کنید.

---

### Key Takeaways
### نکات کلیدی

* Always implement server-side validation for uploads.
* همیشه اعتبارسنجی سمت-سرور را برای آپلودها پیاده‌سازی کنید.
* Use `JFile` and `JFolder` classes to move and clean files securely.
* از کلاس‌های `JFile` و `JFolder` برای انتقال و پاک‌سازی امن فایل‌ها استفاده کنید.
* Add helper methods to keep your model clean and reusable.
* متدهای هلپر اضافه کنید تا مدل شما تمیز و قابل استفادهٔ مجدد بماند.
* Use JCB's **Custom PHP sections** to safely include custom logic during compilation.
* از بخش‌های Custom PHP در JCB's **Custom PHP sections** برای گنجاندن ایمن منطق سفارشی هنگام کامپایل استفاده کنید.

---
