# Joomla Component Builder - Dynamic File and Folder Inclusion
# جوملا کامپوننت بیلدر - گنجاندن پویاي فایل و پوشه

### Tutorial Reference
### مرجع آموزش

**Video:** "Dynamic File and Folder Inclusion Concept"
**ویدیو:** "مفهوم گنجاندن پویاي فایل و پوشه"
---

## 1. Introduction to Dynamic Inclusion
## ۱. معرفی گنجاندن پویا

**[00:00:00 → 00:01:17]**

Joomla Component Builder introduces a **dynamic file and folder inclusion system** that allows developers to include external files or folders-either local or remote-directly into their component package.
جوملا کامپوننت بیلدر یک **سیستم پویای افزودن فایل و پوشه** معرفی می‌کند که به توسعه‌دهندگان امکان می‌دهد فایل‌ها یا پوشه‌های خارجی-چه محلی و چه راه‌دور-را مستقیماً به بستهٔ کامپوننت خود اضافه کنند.

This feature enhances automation and flexibility when developing complex Joomla components that rely on shared or external resources.
این قابلیت هنگام توسعهٔ کامپوننت‌های پیچیدهٔ جوملا که به منابع مشترک یا خارجی متکی هستند خودکارسازی و انعطاف‌پذیری را افزایش می‌دهد.

### Key Concept
### مفهوم کلیدی

You can now:
اکنون می‌توانید:

* Include **external files or folders** (even from outside the Joomla root directory).
* **فایل‌ها یا پوشه‌های خارجی** را بگنجانید (حتی از خارج از دایرکتوری ریشه جوملا).
* Fetch and embed **remote files** (such as from GitHub or another website) directly into your component.
* **فایل‌های راه‌دور** را دریافت و مستقیماً در کامپوننت خود جاسازی کنید (مانند فایل‌هایی از گیت‌هاب یا وب‌سایتی دیگر).
* Manage code snippets dynamically with **EXTERNALCODE**.
* قطعه‌کدهای کد را با **EXTERNALCODE** به‌صورت پویا مدیریت کنید.

---

## 2. Accessing the Advanced Tab for Dynamic Files
## ۲. دسترسی به زبانه پیشرفته برای فایل‌های پویا

**[00:02:03 → 00:02:35]**

Navigate to the **"Files & Folders"** area within JCB.
A new **"Advanced" tab** has been added to complement the existing **Basic tab**.
به بخش **"Files & Folders"** در JCB بروید.
یک **زبانه "Advanced"** جدید برای تکمیل زبانه **Basic** موجود اضافه شده است.

### What It Does
### کارکرد آن

* Allows JCB to **grab files from anywhere in your system** and add them to your component package.
* به JCB اجازه می‌دهد **فایل‌ها را از هر نقطه‌ای در سیستم شما بردارد** و به بسته کامپوننت شما اضافه کند.
* Supports **files outside the Joomla root directory**, provided PHP has the necessary read permissions.
* از **فایل‌های خارج از دایرکتوری ریشه جوملا** پشتیبانی می‌کند، مشروط بر اینکه PHP مجوزهای خواندن لازم را داشته باشد.

> **Tip:** Normally, you'll only need files inside your Joomla component directory.
> Use external inclusion only when your workflow specifically requires external dependencies.
> **نکته:** معمولاً، شما'll فقط به فایل‌های داخل پوشهٔ کامپوننت جوملای خود نیاز دارید.
> فقط زمانی از گنجاندن خارجی استفاده کنید که گردش‌کار شما به‌طور مشخص به وابستگی‌های خارجی نیاز داشته باشد.

---

## 3. Adding Files and Folders
## ۳. افزودن فایل‌ها و پوشه‌ها

**[00:02:53 → 00:04:21]**

You can configure JCB to package non-generated custom files or folders along with your component. This means you can keep such files where they belong during development and have JCB include them automatically during compilation.
می‌توانید JCB را طوری پیکربندی کنید که فایل‌ها یا پوشه‌های سفارشیِ تولیدنشده- JCB را همراه با کامپوننت شما بسته‌بندی کند. این یعنی می‌توانید در طول توسعه این فایل‌ها را در جای مناسبشان نگه دارید و JCB را طوری تنظیم کنید که هنگام کامپایل آن‌ها را به‌طور خودکار بگنجاند.

### Path Settings
### تنظیمات مسیر

* **Use constants** in file paths (e.g., `_VDM_PATH_`).
* **از ثابت‌ها** در مسیر فایل استفاده کنید (برای مثال..، `_VDM_PATH_`).
* Do **not** wrap constants in quotes.
* ثابت‌ها را داخل گیومه قرار **ندهید**.
* JCB's compiler automatically interprets these constants correctly.
* کامپایلر JCB's این ثابت‌ها را به‌طور خودکار به‌درستی تفسیر می‌کند.

Example (inside JCB):
مثال (داخل JCB):

```
VDM_PATH.'/libraries/vdm_io'
```

Becomes dynamically resolved by the compiler without additional syntax.
کامپایلر آن را بدون نحو اضافی به‌صورت پویا resolve می‌کند.

---

## 4. Defining the Target Path and ZIP Relation
## ۴. تعریف مسیر مقصد و ارتباط ZIP

**[00:04:29 → 00:05:39]**

When setting up file or folder inclusion:
هنگام تنظیم گنجاندن فایل یا پوشه:

1. **Define the target path** within your component's ZIP structure.
   Example: `libraries/vdm_io`
1. **مسیر مقصد را در ساختار ZIP کامپوننت خود** تعریف کنید's .
   مثال: `libraries/vdm_io`
2. This allows JCB to include non-standard folders (like libraries) into the component package.
2. این به JCB امکان می‌دهد پوشه‌های غیراستاندارد- مانند کتابخانه‌ها( را در بستهٔ کامپوننت بگنجاند).
3. On installation, these folders are automatically copied into their proper places.
3. هنگام نصب، این پوشه‌ها به‌طور خودکار در محل مناسب خود کپی می‌شوند.

> **Example Use Case:**
> Include Composer-managed library files directly into your JCB component without separate packaging.
> **مورد استفادهٔ نمونه:**
> فایل‌های کتابخانهٔ مدیریت‌شدهٔ Composer را مستقیماً در کامپوننت JCB خود بگنجانید بدون بسته‌بندی جداگانه-.

---

## 5. Automatic Installation Scripts for Non-Standard Folders
## ۵. اسکریپت‌های نصب خودکار برای پوشه‌های غیر-استاندارد

**[00:05:53 → 00:07:59]**

If JCB detects that your target path is **outside** the usual Admin, Media, or Site directories, it adds a special installer script function (`setDynamicF0ld3rs`) to handle those folders correctly.
اگر JCB تشخیص دهد که مسیر مقصد شما **خارج از** پوشه‌های معمول ادمین، مدیا، یا سایت، است یک تابع اسکریپت نصب‌کننده ویژه (`setDynamicF0ld3rs`) اضافه می‌کند تا این پوشه‌ها را به‌درستی مدیریت کند.

### Script Behavior
### رفتار اسکریپت

* Moves specified folders to the right destination during installation or updates.
* پوشه‌های مشخص‌شده را هنگام نصب یا به‌روزرسانی به مقصد درست منتقل می‌کند.
* Ignores Admin, Media, and Site folders (these are handled natively by Joomla).
* پوشه‌های ادمین، مدیا، و سایت را نادیده می‌گیرد (این‌ها به‌صورت بومی توسط جوملا مدیریت می‌شوند).
* Handles all other locations dynamically.
* همهٔ مکان‌های دیگر را به‌صورت پویا مدیریت می‌کند.

> **Warning:**
> This feature is powerful but potentially dangerous.
> You could unintentionally overwrite files anywhere in the Joomla installation.
> **Use with caution** and only when you control the deployment environment.
> **هشدار:**
> این قابلیت قدرتمند است اما بالقوه خطرناک است.
> ممکن است ناخواسته فایل‌هایی را در هر نقطه از نصب جوملا بازنویسی کنید.
> **بااحتیاط استفاده کنید** و فقط زمانی از آن استفاده کنید که محیط استقرار را کنترل می‌کنید.

---

## 6. Security Reminder
## ۶. یادآوری امنیتی

**[00:09:13]**

Be mindful when importing blueprints from repositories you do not control.
هنگام واردکردن بلوپرینت‌ها از مخزن‌هایی که کنترلشان در اختیار شما نیست محتاط باشید.

> **Note:**
> Dynamic inclusion can theoretically move files anywhere on your system.
> Review the repository README, source history, and maintainers before running **Init** or **Reset**.
> Only link published repositories that you trust.
> **توجه:**
> گنجاندن پویا از نظر نظری می‌تواند فایل‌ها را به هر مکانی در سیستم شما منتقل کند.
> پیش از اجرای ، README مخزن، سابقهٔ منبع**Init** یا **Reset**.
> فقط به مخازن منتشرشده‌ای پیوند دهید که به آن‌ها اعتماد دارید.

---

## 7. Using `EXTERNALCODE` Snippets
## ۷. استفاده از `EXTERNALCODE` قطعه‌کدها

**[00:09:49 → 00:12:38]**

The `EXTERNALCODE` keyword allows JCB to dynamically fetch and embed **external code snippets** into your component at compile time.
کلیدواژهٔ `EXTERNALCODE` به JCB اجازه می‌دهد تا **قطعه‌کدهای خارجی** را هنگام کامپایل به‌صورت پویا دریافت کرده و در کامپوننت شما جای دهد.

### How It Works
### نحوهٔ کار

* Can reference **local file paths** or **remote URLs** (e.g., GitHub raw file links).
* می‌تواند به **مسیرهای فایل محلی** یا **نشانی‌های اینترنتی راه دور** ارجاع دهد (برای مثال..، پیوندهای فایل خام GitHub).
* Useful for including code shared in Git repositories or team snippets.
* برای گنجاندن کدی مفید است که در مخزن‌های Git یا قطعه‌کدهای تیمی به‌اشتراک گذاشته شده است.
* JCB automatically creates and tracks a **hash signature** of the code for change detection.
* JCB به‌طور خودکار یک **امضای هش** از کد ایجاد می‌کند و برای تشخیص تغییرات آن را پیگیری می‌کند.

#### Example:
#### مثال:

```
EXTERNALCODE:https://gist.githubusercontent.com/username/raw/fancydate.txt
```

This snippet fetches the raw file contents and embeds it into your component helper or class area.
این قطعه‌کد محتوای خام فایل را دریافت می‌کند و آن را در هلپر کامپوننت یا بخش کلاس شما جای می‌دهد.

> **Note:**
> Currently, EXTERNALCODE does **not support constants** in paths-use absolute paths or full URLs.
> **نکته:**
> در حال حاضر، EXTERNALCODE از **ثابت‌ها** در مسیرها پشتیبانی نمی‌کند-از مسیرهای مطلق یا نشانی‌های اینترنتی کامل استفاده کنید.

---

## 8. Compilation and Hash Validation
## ۸. کامپایل و اعتبارسنجی هش

**[00:13:19 → 00:15:11]**

When compiling a component with EXTERNALCODE:
هنگام کامپایل یک کامپوننت با EXTERNALCODE:

* JCB fetches the external resource.
* JCB منبع خارجی را دریافت می‌کند.
* It displays a **message confirming** that external code has been added.
* پیامی **برای تأیید** افزوده‌شدن کد خارجی نمایش می‌دهد.
* A **hash** is generated to monitor for changes in future compilations.
* یک **هش** برای پایش تغییرات در کامپایل‌های بعدی ایجاد می‌شود.

If the snippet changes:
اگر قطعه‌کد تغییر کند:

* JCB shows a **warning** under "Warnings" after recompilation.
* JCB پس از کامپایل مجدد یک **هشدار** را در بخش "هشدارها" نمایش می‌دهد.
* You are prompted to verify that the code change is legitimate.
* از شما خواسته می‌شود تأیید کنید که تغییر کد معتبر است.

---

## 9. Post-Compilation Validation
## ۹. پس از-اعتبارسنجی کامپایل

**[00:16:16 → 00:18:49]**

After compilation:
پس از کامپایل:

1. Check that the included external code appears correctly in your component files (e.g., within the `helpers` directory).
1. بررسی کنید که کد خارجی گنجانده‌شده به‌درستی در فایل‌های کامپوننت شما ظاهر شود (برای مثال..، در پوشهٔ `helpers`).
2. If a change is detected in a later compilation, review the updated code for security and correctness.
2. اگر در کامپایل بعدی تغییری شناسایی شد، کد به‌روزشده را از نظر امنیت و صحت بررسی کنید.
3. Confirm that any modifications are expected (e.g., from your GitHub source).
3. تأیید کنید که هرگونه تغییر مورد انتظار است (برای مثال..، از منبع GitHub شما).

---

## 10. Handling External Code Updates Safely
## ۱۰. مدیریت ایمن به‌روزرسانی‌های کد خارجی

**[00:17:20 → 00:19:16]**

If an external snippet changes:
اگر یک قطعه‌کد خارجی تغییر کند:

* JCB will automatically notify you during compilation.
* JCB هنگام کامپایل به‌طور خودکار به شما اطلاع می‌دهد.
* Check the affected file to confirm that only expected updates were made.
* فایل متأثر را بررسی کنید تا تأیید شود فقط به‌روزرسانی‌های مورد انتظار انجام شده‌اند.
* JCB also ensures any injected malicious code is escaped as a string, preventing direct execution.
* JCB همچنین تضمین می‌کند که هر کد مخرب تزریق‌شده به‌صورت رشته گریز داده شود، و از اجرای مستقیم جلوگیری کند.

> **Best Practice:**
> Always verify the **hash change message** after every compilation involving external snippets.
> **بهترین روش:**
> پس از هر کامپایلی که شامل قطعه‌کدهای خارجی است همیشه **پیام تغییر هش** را تأیید کنید.

---

## 11. Final Thoughts
## ۱۱. سخن پایانی

**[00:20:15 → 00:20:54]**

The **Dynamic File and Folder Inclusion** and **EXTERNALCODE** features are advanced tools designed for professional Joomla developers who want:
قابلیت‌های **گنجاندن پویای فایل و پوشه** و **EXTERNALCODE** ابزارهای پیشرفته‌ای هستند که برای توسعه‌دهندگان حرفه‌ای جوملا طراحی شده‌اند که خواهان موارد زیر هستند:

* Modular, reusable codebases.
* پایگاه‌های کد ماژولار، و قابل استفادهٔ مجدد.
* Automated inclusion of shared libraries or scripts.
* گنجاندن خودکار کتابخانه‌ها یا اسکریپت‌های به‌اشتراک‌گذاشته‌شده.
* A robust way to collaborate via GitHub while maintaining component integrity.
* روشی قدرتمند برای همکاری از طریق GitHub و حفظ یکپارچگی کامپوننت.

However, with great flexibility comes great responsibility:
بااین‌حال، انعطاف‌پذیری زیاد مسئولیت زیادی نیز به‌همراه دارد:

* Always validate source integrity.
* همیشه یکپارچگی منبع را اعتبارسنجی کنید.
* Only publish repositories for collaborators you trust and document the behaviour clearly.
* فقط مخزن‌هایی را برای همکارانی منتشر کنید که به آن‌ها اعتماد دارید و رفتار را به‌روشنی مستند کنید.
* Keep inclusion paths and permissions tightly controlled.
* مسیرهای گنجاندن و مجوزها را به‌شدت کنترل کنید.

---

## Summary of Key Features
## خلاصهٔ قابلیت‌های کلیدی

| Feature                      | Purpose                                                       | Risk Level | Recommended Use                                  |
| ---------------------------- | ------------------------------------------------------------- | ---------- | ------------------------------------------------ |
| **Dynamic File Inclusion**   | Add external or internal files into your component.           | Medium     | When including static libraries or helper files. |
| **Dynamic Folder Inclusion** | Move external folders into Joomla directories during install. | High       | Use only if fully aware of file paths.           |
| **EXTERNALCODE**             | Fetch external code snippets from GitHub or URLs.             | Medium     | Ideal for version-controlled helper functions.   |
| **Compiler Hash Checking**   | Detects unauthorized or unexpected changes.                   | Low        | Always review warning messages.                  |
| قابلیت                      | هدف                                                       | سطح ریسک | کاربرد پیشنهادی                                  |
| ---------------------------- | ------------------------------------------------------------- | ---------- | ------------------------------------------------ |
| **گنجاندن پویای فایل**   | افزودن فایل‌های خارجی یا داخلی به کامپوننت شما.           | متوسط     | هنگام گنجاندن کتابخانه‌های ایستا یا فایل‌های هلپر. |
| **گنجاندن پویای پوشه** | انتقال پوشه‌های خارجی به پوشه‌های جوملا هنگام نصب. | بالا       | فقط در صورتی استفاده کنید که مسیرهای فایل را کاملاً می‌شناسید.           |
| **EXTERNALCODE**             | دریافت قطعه‌کدهای خارجی از GitHub یا نشانی‌های اینترنتی.             | متوسط     | ایده‌آل برای توابع هلپر با نسخهٔ کنترل‌شده-.   |
| **بررسی هش کامپایلر**   | تغییرات غیرمجاز یا غیرمنتظره را شناسایی می‌کند.                   | کم        | همیشه پیام‌های هشدار را بررسی کنید.                  |

---

## Helpful Tips
## نکته‌های مفید

* Use **JCB constants** for dynamic paths to ensure portability across environments.
* برای مسیرهای پویا از **ثابت‌های JCB** استفاده کنید تا قابلیت انتقال بین محیط‌ها تضمین شود.
* Keep external inclusions **version-controlled** via GitHub.
* گنجاندن‌های خارجی را با نسخه **کنترل‌شده- نگه دارید** از طریق GitHub.
* Periodically **recompile and verify hashes** to maintain component integrity.
* به‌صورت دوره‌ای **هش‌ها را دوباره کامپایل و تأیید کنید** تا یکپارچگی کامپوننت حفظ شود.
* Never use EXTERNALCODE from unverified or public sources.
* هرگز از EXTERNALCODE در منابع تأییدنشده یا عمومی استفاده نکنید.

---
