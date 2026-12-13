# **Drag and Drop Upload Functionality in Joomla Component Builder (JCB)**
# **قابلیت بارگذاری با کشیدن و رها کردن در جوملا کامپوننت بیلدر (JCB)**

## **Overview**
## **مرور**

**Video Source:** [VDM Tutorials - Drag and Drop Upload Functionality in JCB](https://www.youtube.com/watch?v=UvzDyVQyHDI)
This guide explains how to build a dynamic drag-and-drop file uploader within JCB's component structure, including server-side Ajax handling, automated image cropping, and secure file storage.
**منبع ویدیو:** [آموزش‌های VDM - قابلیت بارگذاری با کشیدن و رها کردن در JCB](https://www.youtube.com/watch?v=UvzDyVQyHDI)
این راهنما توضیح می‌دهد چگونه یک بارگذار فایل پویا با کشیدن-و-رها کردن را در ساختار کامپوننت JCB' بسازید، شامل مدیریت Ajax سمت سرور-، برش خودکار تصویر، و ذخیره‌سازی امن فایل.

---

## **1. Introduction to the Drag-and-Drop Functionality**
## **1. معرفی قابلیت کشیدن-و-رها کردن**

**[00:00:00](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h00m00s)**
This tutorial demonstrates the **Drag and Drop Automated Crop Functionality**, which complements the standard JCB **File Field Type**.
**[00:00:00](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h00m00s)**
این آموزش قابلیت برش خودکار با کشیدن و رها کردن **Drag and Drop Automated Crop Functionality**، را نشان می‌دهد که مکمل نوع فیلد استاندارد JCB **File Field Type**. است

While the File Field is simpler, this method adds:
در حالی که فیلد فایل ساده‌تر است، این روش موارد زیر را اضافه می‌کند:

* Dynamic upload with Ajax
* بارگذاری پویا با Ajax
* Image cropping
* برش تصویر
* Better UX through UIkit components
* تجربهٔ کاربری بهتر با استفاده از کامپوننت‌های UIkit

---

## **2. Setting Up the Front-End Upload with UIkit**
## **2. راه‌اندازی بارگذاری بخش فرانت‌اند-End با UIkit**

**[00:01:13](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h01m13s)**

### **Step 1: Choose a UI Library**
### **مرحله ۱: انتخاب یک کتابخانه رابط کاربری**

JCB supports multiple front-end libraries.
For this tutorial, **UIkit v2** is used (though you can replace it with Bootstrap or UIkit v3).
JCB از چندین کتابخانه فرانت‌اند-پشتیبانی می‌کند.
برای این آموزش، **UIkit v2** استفاده می‌شود (هرچند می‌توانید آن را با Bootstrap یا UIkit v3 جایگزین کنید).

> **Tip:**
> Navigate to **UIkit v2 → Components → Upload** to review official upload documentation.
> **نکته:**
> برای مرور مستندات رسمی بارگذاری به **UIkit v2 → Components → Upload** بروید.

---

## **3. Adding HTML and JavaScript for Drag and Drop**
## **3. افزودن HTML و JavaScript برای کشیدن و رها کردن**

**[00:03:20](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h03m20s)**

The HTML defines the drop zone and status messages; the JavaScript handles upload progress and Ajax calls.
HTML ناحیه رهاسازی و پیام‌های وضعیت را تعریف می‌کند; JavaScript روند بارگذاری و فراخوانی‌های Ajax را مدیریت می‌کند.

You can add this markup and script inside a **Custom Code Note** within your JCB Admin View.
می‌توانید این نشانه‌گذاری و اسکریپت را در یک **یادداشت کد سفارشی** در ویوی ادمین JCB خود اضافه کنید.

Example structure:
ساختار نمونه:

```html
<div id="upload-drop-main-documents" class="uk-placeholder">
  <p>Drop files here or <a class="uk-form-file">select one</a></p>
  <div id="progressbar-main-documents" class="uk-progress uk-hidden">
    <div class="uk-progress-bar" style="width: 0%;"></div>
  </div>
</div>
```

> **Dynamic Options:**
>
> * The **upload URL** changes dynamically based on single/multiple file mode.
> * Accepted file types are passed from component parameters.
> * Ajax enables file uploads before saving the main record.
> **گزینه‌های پویا:**
>
> * **URL بارگذاری** بر اساس حالت تک‌فایلی/چندفایلی به‌صورت پویا تغییر می‌کند.
> * انواع فایل‌های پذیرفته‌شده از پارامترهای کامپوننت دریافت می‌شوند.
> * Ajax امکان بارگذاری فایل‌ها را پیش از ذخیره رکورد اصلی فراهم می‌کند.

---

## **4. Handling Unsaved Items**
## **4. مدیریت آیتم‌های ذخیره‌نشده**

**[00:05:40](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h05m40s)**

When a file is uploaded but the item has **no ID yet**, JCB stores the uploaded filename in a **hidden form field**.
Once the item is saved, the file data is automatically bound to that record.
وقتی فایلی بارگذاری می‌شود اما آیتم هنوز **شناسه‌ای ندارد**، JCB نام فایل بارگذاری‌شده را در یک **فیلد فرم مخفی** ذخیره می‌کند.
پس از ذخیره آیتم، داده‌های فایل به‌طور خودکار به آن رکورد متصل می‌شوند.

---

## **5. Importing the Required JCB Packages**
## **5. وارد کردن بسته‌های JCB موردنیاز**

**[00:06:21](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h06m21s)**

Before building the uploader, import the **VDM Packages** that include the **Document Manager** component:
پیش از ساخت بارگذار، **بسته‌های VDM** را که شامل مؤلفه **Document Manager** هستند وارد کنید:

1. Go to **Joomla Components → Import Components**.
1. به **کامپوننت‌های جوملا → وارد کردن کامپوننت‌ها** بروید.
2. Select **VDM Packages** tab.
2. زبانه **بسته‌های VDM** را انتخاب کنید.
3. Fetch from GitHub → Verify Checksum → Import.
3. از GitHub دریافت کنید → چک‌سام را تأیید کنید → وارد کنید.

> The system confirms "**Package PASSED checksum validation!**"
> سیستم تأیید می‌کند "**بسته اعتبارسنجی چک‌سام را گذراند!**"

---

## **6. Setting Allowed File Formats**
## **6. تنظیم قالب‌های مجاز فایل**

**[00:12:03](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h12m03s)**

Navigate to your **Component → Options → Media Tab**, then define:
به **کامپوننت → گزینه‌ها → زبانه رسانه** بروید، سپس موارد زیر را تعریف کنید:

* **Allowed Document Formats** (e.g., PDF)
* **قالب‌های سند مجاز** (e.g.، PDF)
* **Allowed Media Formats** (e.g., MP3)
* **قالب‌های رسانه‌ای مجاز** (e.g.، MP3)
* **Allowed Image Formats** (e.g., JPEG)
* **قالب‌های تصویر مجاز** (e.g.، JPEG)

Set desired **crop dimensions** (e.g., width=200, height=350) for image resizing.
ابعاد برش دلخواه را تعیین کنید **crop dimensions** (e.g.، width=200, height=350) برای تغییر اندازه تصویر.

---

## **7. Demonstrating the Upload in Action**
## **7. نمایش بارگذاری در عمل**

**[00:13:11](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h13m11s)**

The interface now shows dynamic upload areas:
اکنون رابط کاربری ناحیه‌های بارگذاری پویا را نشان می‌دهد:

* "Upload your Image"
* "بارگذاری تصویر شما"
* "Upload your Documents"
* "بارگذاری اسناد شما"
* "Upload your Media"
* "بارگذاری رسانه شما"

Allowed formats and dimensions are displayed automatically, drawn from global configuration.
قالب‌ها و ابعاد مجاز به‌صورت خودکار نمایش داده می‌شوند، و از پیکربندی سراسری گرفته می‌شوند.

> All uploaders (images, documents, media) are handled through reusable JavaScript snippets.
> همه بارگذارها (تصاویر، اسناد، رسانه) با استفاده از قطعه‌کدهای جاوااسکریپت قابل استفاده مجدد مدیریت می‌شوند.

---

## **8. Understanding the JavaScript Snippets**
## **8. آشنایی با قطعه‌کدهای جاوااسکریپت**

**[00:22:01](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h22m01s)**

The main snippet is `uikitFileUploader`, which:
قطعه‌کد اصلی `uikitFileUploader`، که:

* Gets allowed formats dynamically.
* قالب‌های مجاز را به‌صورت پویا دریافت می‌کند.
* Uses `JRouter` to route Ajax calls correctly for both Admin and Site views.
* از `JRouter` برای هدایت درست فراخوانی‌های Ajax به ویوهای ادمین و سایت استفاده می‌کند.
* Updates the DOM with progress bars and allowed file types.
* DOM را با نوارهای پیشرفت و انواع فایل مجاز به‌روزرسانی می‌کند.

Each uploader (document, image, media) uses the same script, changing only the passed arguments.
هر بارگذار (سند، تصویر، رسانه) از همان اسکریپت استفاده می‌کند، و فقط آرگومان‌های ارسالی تغییر می‌کنند.

---

## **9. Security and Encryption Layers**
## **9. لایه‌های امنیت و رمزنگاری**

**[00:30:21](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h30m21s)**

To protect uploads:
برای محافظت از بارگذاری‌ها:

* Use **Medium Encryption (local-file-key)** for safer storage.
* برای ذخیره‌سازی ایمن‌تر از **رمزنگاری متوسط (local-file-key)** استفاده کنید.
* Files behind the `/public_html` folder cannot be accessed directly.
* فایل‌های داخل پوشه `/public_html` مستقیماً قابل دسترسی نیستند.
* Only authorized users can download or remove uploads.
* فقط کاربران مجاز می‌توانند بارگذاری‌ها را دانلود یا حذف کنند.

---

## **10. Server-Side Ajax Implementation**
## **10. پیاده‌سازی Ajax سمت سرور-Side Ajax Implementation**

**[00:51:28](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h51m28s)**

In the component's **Admin View (Documents)**, add a **Custom Code Area** named `phpAjaxUploader`.
در ویوی ادمین 'های کامپوننت **ویوی مدیریتی (Documents)**، یک ناحیه کد سفارشی **Custom Code Area** با نام `phpAjaxUploader`. اضافه کنید

The PHP logic:
منطق PHP:

1. Validates allowed views and formats.
1. ویوها و قالب‌های مجاز را اعتبارسنجی می‌کند.
2. Moves uploaded files to the correct folders.
2. فایل‌های بارگذاری‌شده را به پوشه‌های درست منتقل می‌کند.
3. Generates secure, randomized filenames.
3. نام‌فایل‌های تصادفی و امن ایجاد می‌کند،.
4. Optionally resizes images using a helper class (`resizeImage`).
4. در صورت تمایل اندازه تصاویر را با استفاده از یک کلاس هلپر (`resizeImage`) تغییر می‌دهد.
5. Encrypts file metadata before saving.
5. فراداده فایل را پیش از ذخیره رمزنگاری می‌کند.

---

## **11. Creating Component Configuration Fields**
## **11. ایجاد فیلدهای پیکربندی کامپوننت**

**[00:54:48](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h54m48s)**

To add configurable upload formats:
برای افزودن قالب‌های بارگذاری قابل پیکربندی:

1. Go to **Settings → Create Component Config**.
1. به **تنظیمات → ایجاد پیکربندی کامپوننت** بروید.
2. Add **List Fields** for document, image, and media formats.
2. افزودن **فیلدهای لیست** برای سند، تصویر، و قالب‌های رسانه‌ای.
3. Enable "Allow Multiple Selection".
3. فعال‌سازی "انتخاب چندگانه".

These configuration values are later fetched dynamically by the uploader scripts.
این مقادیر پیکربندی بعداً به‌صورت پویا توسط اسکریپت‌های بارگذار دریافت می‌شوند.

---

## **12. Functions Breakdown**
## **12. شرح توابع**

### **uploadFile**

**[00:57:45](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h57m45s)**

* Validates the uploading view and file type.
* ویوی بارگذاری و نوع فایل را اعتبارسنجی می‌کند.
* Uses `getPackageFromUpload()` to process uploaded files.
* از `getPackageFromUpload()` برای پردازش فایل‌های بارگذاری‌شده استفاده می‌کند.
* Returns Ajax response with filename and success state.
* پاسخ Ajax را همراه با نام فایل و وضعیت موفقیت برمی‌گرداند.

### **uploadNow**
### **بارگذاری اکنون**

Handles moving files and triggers:
انتقال فایل‌ها را مدیریت می‌کند و موارد زیر را اجرا می‌کند:

* Image resizing (if applicable).
* تغییر اندازه تصویر (در صورت کاربرد).
* Encryption for document/media files.
* رمزنگاری فایل‌های سند/رسانه.
* Database updates via Ajax.
* به‌روزرسانی‌های دیتابیس از طریق Ajax.

### **setFileNameArray**

**[01:10:47](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=01h10m47s)**
Used for handling multiple uploads when the item already exists (has an ID).
**[01:10:47](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=01h10m47s)**
برای مدیریت چندین بارگذاری زمانی استفاده می‌شود که آیتم از قبل وجود دارد (شناسه دارد).

### **removeFile**

**[01:12:53](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=01h12m53s)**
Validates user permissions and deletes files from both server and database.
**[01:12:53](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=01h12m53s)**
مجوزهای کاربر را اعتبارسنجی می‌کند و فایل‌ها را هم از سرور و هم از دیتابیس حذف می‌کند.

---

## **13. Demonstrations**
## **13. نمایش‌ها**

### **Uploading an Image**
### **بارگذاری یک تصویر**

**[00:43:18](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h43m18s)**
Drag an image into the drop zone - it uploads, crops, and displays instantly.
**[00:43:18](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h43m18s)**
یک تصویر را به ناحیهٔ رهاسازی بکشید - بارگذاری می‌شود، برش می‌خورد، و فوراً نمایش داده می‌شود.

### **Uploading a Document**
### **بارگذاری یک سند**

**[00:44:51](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h44m51s)**
Drag and drop PDFs; links are generated for download.
**[00:44:51](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h44m51s)**
فایل‌های PDF را بکشید و رها کنید; پیوندهایی برای دانلود ایجاد می‌شوند.

### **Uploading Media Files**
### **بارگذاری فایل‌های رسانه‌ای**

**[00:48:17](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h48m17s)**
Upload multiple MP3 files simultaneously; Ajax saves them directly to the database.
**[00:48:17](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h48m17s)**
چند فایل MP3 را هم‌زمان بارگذاری کنید; Ajax آن‌ها را مستقیماً در دیتابیس ذخیره می‌کند.

---

## **14. Download and Controller Integration**
## **14. دانلود و یکپارچه‌سازی کنترلر**

**[00:46:57](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h46m57s)**
A custom **Controller task** (`download`) manages secure file downloads using encrypted URLs.
**[00:46:57](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=00h46m57s)**
یک **وظیفهٔ کنترلر** سفارشی (`download`) دانلود امن فایل‌ها را با استفاده از URLهای رمزگذاری‌شده مدیریت می‌کند.

---

## **15. Summary**
## **15. خلاصه**

**[01:16:52](https://www.youtube.com/watch?v=UvzDyVQyHDI&t=01h16m52s)**

This advanced drag-and-drop upload system provides:
این سیستم پیشرفتهٔ بارگذاری با کشیدن-و-رهاکردن این امکانات را فراهم می‌کند:

* Real-time Ajax uploads
* بارگذاری‌های Ajax در زمان-واقعی
* Automated cropping and resizing
* برش و تغییر اندازهٔ خودکار
* Secure, encrypted file handling
* مدیریت امن، و رمزگذاری‌شدهٔ فایل‌ها
* User-friendly interaction
* تعامل- کاربرپسند
* Modular reuse through custom snippets
* استفادهٔ مجدد ماژولار از طریق قطعه‌کدهای سفارشی

> **Note:** This is an advanced implementation requiring solid knowledge of **JavaScript, PHP, and JCB architecture**. Debugging and adaptation for your component are necessary.
> **نکته:** این یک پیاده‌سازی پیشرفته است که به دانش کافی از **جاوااسکریپت، PHP، و معماری JCB نیاز دارد**. اشکال‌زدایی و سازگار‌سازی برای کامپوننت شما ضروری است.

---

## **16. Key Advantages**
## **16. مزایای کلیدی**

* Users never interfere with each other's uploads.
* کاربران هرگز با بارگذاری‌های دیگران تداخل نمی‌کنند's .
* Enhanced UX compared to Joomla's native Media Manager.
* تجربهٔ کاربری بهبودیافته در مقایسه با مدیر رسانهٔ بومی جوملا's .
* Full control over formats, cropping, and storage paths.
* کنترل کامل بر قالب‌ها، برش، و مسیرهای ذخیره‌سازی.

---

## **17. Helpful Links**
## **17. پیوندهای مفید**

* **UIkit Upload Documentation:** [https://getuikit.com/v2/docs/upload.html](https://getuikit.com/v2/docs/upload.html)
* **مستندات بارگذاری UIkit:** [https://getuikit.com/v2/docs/upload.html](https://getuikit.com/v2/docs/upload.html)
* **VDM GitHub Snippets:** [https://github.com/vdm-io](https://github.com/vdm-io)
* **قطعه‌کدهای گیت‌هاب VDM:** [https://github.com/vdm-io](https://github.com/vdm-io)
* **Joomla Component Builder:** [https://joomlacomponentbuilder.com](https://joomlacomponentbuilder.com)
* **جوملا کامپوننت بیلدر:** [https://joomlacomponentbuilder.com](https://joomlacomponentbuilder.com)

---
