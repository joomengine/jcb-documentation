# Automated Backup System in Joomla Component Builder
# سامانه پشتیبان‌گیری خودکار در جوملا کامپوننت بیلدر

**Tutorial Video:** [Watch on YouTube](https://www.youtube.com/watch?v=GUWZaODo_IM&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
(*Click on the timestamps to jump to the video segments*)
**ویدیوی آموزش:** [تماشا در YouTube](https://www.youtube.com/watch?v=GUWZaODo_IM&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
(*برای رفتن به بخش‌های ویدیو روی زمان‌ها کلیک کنید*)

---

## 1. Overview of the Automated Backup Feature
## ۱. مرور قابلیت پشتیبان‌گیری خودکار

[00:00:00](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h00m00s)

The automated backup system is part of JCB's **Extension API**, enabling operations via a URL request - including creating a full backup of your JCB components.
سامانهٔ پشتیبان‌گیری خودکار بخشی از API افزونهٔ JCB's **Extension API**، است که امکان انجام عملیات از طریق درخواست URL را فراهم می‌کند - از جمله ایجاد یک پشتیبان کامل از کامپوننت‌های JCB.

The API extension introduces new automation possibilities. The first implemented feature is the **automated backup**, which allows exporting and securely storing your components either manually or via a CronJob.
افزونهٔ API امکانات جدیدی برای خودکارسازی فراهم می‌کند. نخستین قابلیت پیاده‌سازی‌شده **پشتیبان‌گیری خودکار**، است که امکان خروجی‌گرفتن و ذخیره‌سازی امن کامپوننت‌های شما را به‌صورت دستی یا از طریق CronJob فراهم می‌کند.

> **Note:** JCB's development community is discussing additional API features on GitHub.
> **یادداشت:** JCB'جامعهٔ توسعه‌دهندگان در GitHub در حال گفت‌وگو دربارهٔ قابلیت‌های API بیشتر است.

---

## 2. The Backup Button and Core Function
## ۲. دکمه پشتیبان‌گیری و تابع اصلی

[00:01:07](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h01m07s)

JCB already includes a **component export** function. The backup system extends this by adding automation.
JCB از قبل دارای تابع **صادرات کامپوننت** است. سامانهٔ پشتیبان‌گیری با افزودن خودکارسازی این قابلیت را گسترش می‌دهد.

* A **Backup** button has been added for manual triggers.
* دکمهٔ **پشتیبان‌گیری** برای اجرای دستی اضافه شده است.
* The same process can also run automatically through a **CronJob**.
* همین فرایند می‌تواند به‌صورت خودکار نیز از طریق یک **CronJob** اجرا شود.

When triggered, JCB:
هنگام اجرا، JCB:

1. Exports all your components (except those in the trash).
1. تمام کامپوننت‌های شما را صادر می‌کند (به‌جز آن‌هایی که در زباله‌دان هستند).
2. Encrypts them.
2. آن‌ها را رمزگذاری می‌کند.
3. Stores them locally in a backup folder.
3. آن‌ها را به‌صورت محلی در یک پوشهٔ پشتیبان‌گیری ذخیره می‌کند.
4. Emails the encryption key to your configured secure email address.
4. کلید رمزگذاری را به نشانی ایمیل امن پیکربندی‌شدهٔ شما ایمیل می‌کند.

> Only *published*, *unpublished*, or *archived* components are included. Trashed items are ignored.
> فقط کامپوننت‌های *منتشرشده*، *منتشرنشده*، یا *بایگانی‌شده* گنجانده می‌شوند. موارد حذف‌شده نادیده گرفته می‌شوند.

---

## 3. New Configuration Tabs and Features
## ۳. زبانه‌ها و قابلیت‌های پیکربندی جدید

[00:02:40](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h02m40s)

To support the backup system, several new configuration tabs have been added in **JCB > Options**:
برای پشتیبانی از سامانهٔ پشتیبان‌گیری، چند زبانهٔ پیکربندی جدید در **گزینه‌های JCB >** اضافه شده‌اند:

* **Mail Configuration**
* **پیکربندی ایمیل**
* **DKIM Settings**
* **تنظیمات DKIM**
* **CronJob**
* **کران‌جاب**
* **API User**
* **کاربر API**

These settings control how backups are created, secured, and delivered.
این تنظیمات نحوه ایجاد، امن‌سازی، و تحویل نسخه‌های پشتیبان را کنترل می‌کنند.

---

## 4. API User Setup
## ۴. راه‌اندازی کاربر API

[00:03:09](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h03m09s)

The **API User** is the account identity used to authorize the automated backup process.
**کاربر API** هویت حسابی است که برای مجاز کردن فرایند پشتیبان‌گیری خودکار استفاده می‌شود.

* When you manually trigger a backup, JCB checks permissions based on the logged-in user.
* وقتی به‌صورت دستی پشتیبان‌گیری را آغاز می‌کنید، JCB مجوزها را بر اساس کاربر-واردشده. بررسی می‌کند
* When automated via CronJob, it uses the configured API User.
* هنگامی که از طریق CronJob خودکار اجرا می‌شود، از کاربر API پیکربندی‌شده استفاده می‌کند.

> **Best Practice:**
> The API User should have **full permissions** to all components, fields, and views within JCB.
> This prevents partial or restricted backups caused by permission limits.
> **بهترین روش:**
> کاربر API باید **مجوزهای کامل** برای همه کامپوننت‌ها، فیلدها، و ویوهای درون JCB داشته باشد.
> این کار از پشتیبان‌گیری ناقص یا محدودشده به‌دلیل محدودیت‌های مجوز جلوگیری می‌کند.

Future JCB updates may expand this user-based permission model, ensuring secure access control even for automated tasks.
به‌روزرسانی‌های آینده JCB ممکن است این مدل مجوزدهی مبتنی-بر، کاربر را گسترش دهند و دسترسی امن را حتی برای وظایف خودکار تضمین کنند.

---

## 5. CronJob Configuration
## ۵. پیکربندی CronJob

[00:06:17](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h06m17s)

In the **CronJob tab**, you can find guidance for setting up automatic execution.
در **زبانهٔ CronJob**، می‌توانید راهنمای راه‌اندازی اجرای خودکار را پیدا کنید.

The system supports both `curl` and `wget` requests.
این سامانه از درخواست‌های `curl` و `wget` پشتیبانی می‌کند.

* If your server supports `curl`, JCB uses it automatically.
* اگر سرور شما از `curl` پشتیبانی کند، JCB به‌طور خودکار از آن استفاده می‌کند.
* If not, it falls back to `wget`.
* در غیر این صورت، به `wget` بازمی‌گردد.

If neither command works, you can manually call the provided **CronJob URL** on your server.
اگر هیچ‌یک از فرمان‌ها کار نکرد، می‌توانید به‌صورت دستی **CronJob URL** ارائه‌شده را در سرور خود فراخوانی کنید.

When triggered successfully:
هنگامی که با موفقیت فعال شود:

* A green confirmation message appears - "Backup completed and email sent."
* یک پیام تأیید سبز نمایش داده می‌شود - "پشتیبان‌گیری تکمیل شد و ایمیل ارسال شد."
* This output may optionally be logged in future versions.
* این خروجی ممکن است در نسخه‌های آینده به‌صورت اختیاری ثبت شود.

> **Tip:** If your site uses a firewall (e.g., RSFirewall), you may need to configure the request to behave like a normal browser request. Refer to related StackOverflow discussions for `curl` adjustments.
> **نکته:** اگر سایت شما از فایروال استفاده می‌کند (برای.مثال.، RSFirewall)، ممکن است لازم باشد درخواست را طوری پیکربندی کنید که مانند یک درخواست معمولی مرورگر عمل کند. برای `curl` تنظیمات به بحث‌های مرتبط در StackOverflow مراجعه کنید.

---

## 6. Backup Folder and Encryption Details
## ۶. پوشه پشتیبان‌گیری و جزئیات رمزنگاری

[00:08:36](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h08m36s)

By default, backups are saved to a **local folder**.
Future versions will allow remote storage (e.g., FTP servers) for enhanced redundancy.
به‌طور پیش‌فرض، نسخه‌های پشتیبان در یک **پوشه محلی**.
نسخه‌های آینده امکان ذخیره‌سازی راه‌دور (برای.مثال.، در سرورهای FTP) را برای افزونگی بیشتر فراهم می‌کنند.

> **Important:** Joomla does not encrypt configuration fields by default. Store sensitive details (e.g., backup keys) securely.
> **مهم:** جوملا به‌طور پیش‌فرض فیلدهای پیکربندی را رمزگذاری نمی‌کند. جزئیات حساس (برای.مثال.، کلیدهای پشتیبان‌گیری) را به‌صورت امن ذخیره کنید.

---

## 7. Email Delivery of Backup Key
## ۷. ارسال کلید پشتیبان‌گیری از طریق ایمیل

[00:09:13](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h09m13s)

The encryption key used for the backup is automatically emailed to the configured address.
Ensure this email is **secure** and **accessible only to trusted administrators**.
کلید رمزنگاری مورداستفاده برای پشتیبان‌گیری به‌طور خودکار به نشانی پیکربندی‌شده ایمیل می‌شود.
مطمئن شوید که این ایمیل **امن** است و **فقط برای ادمین‌های مورداعتماد قابل‌دسترسی است**.

---

## 8. Package Naming and Retention Strategy
## ۸. نام‌گذاری بسته و راهبرد نگهداری

[00:09:33](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h09m33s)

Backups are named dynamically using timestamps:
نام نسخه‌های پشتیبان به‌صورت پویا و با استفاده از مُهرهای زمانی تعیین می‌شود:

* Default: overwrites daily backups.
* پیش‌فرض: نسخه‌های پشتیبان روزانه را بازنویسی می‌کند.
* Add hour placeholders: retains hourly versions.
* افزودن پلیس هولدرهای ساعت: نسخه‌های ساعتی را نگه می‌دارد.
* Add minute placeholders: retains every backup instance.
* افزودن پلیس هولدرهای دقیقه: هر نمونه از نسخه پشتیبان را نگه می‌دارد.

This naming convention lets you manage how frequently older backups are replaced.
این قرارداد نام‌گذاری به شما امکان می‌دهد تعیین کنید نسخه‌های پشتیبان قدیمی‌تر هر چند وقت یک‌بار جایگزین شوند.

---

## 9. Mail Configuration and DKIM
## ۹. پیکربندی ایمیل و DKIM

[00:10:13](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h10m13s)

In the **Mail Configuration tab**, you can choose between:
در **زبانه پیکربندی ایمیل**، می‌توانید یکی از این گزینه‌ها را انتخاب کنید:

* Joomla's **Global Mail Configuration**, or
* 'تنظیمات**پیکربندی سراسری ایمیل**، جوملا یا
* A custom **SMTP setup** for backup emails.
* یک **راه‌اندازی SMTP** سفارشی برای ایمیل‌های پشتیبان‌گیری.

> Always use **SMTP with SSL/TLS** for secure transmission of backup keys.
> برای انتقال امن کلیدهای پشتیبان‌گیری همیشه از **SMTP با SSL/TLS** استفاده کنید.

### DKIM Support
### پشتیبانی از DKIM

[00:10:54](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h10m54s)
Enabling **DKIM (DomainKeys Identified Mail)** adds an extra layer of authenticity and trust to your outgoing backup emails.
فعال‌کردن **DKIM (DomainKeys Identified Mail)** لایهٔ دیگری از اصالت و اعتماد به ایمیل‌های پشتیبان‌گیری ارسالی شما می‌افزاید.

---

## 10. Company Details
## ۱۰. اطلاعات شرکت

[00:11:10](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h11m10s)

Fill out **Company Details** under JCB's Global Configuration.
These details become part of the backup metadata and appear when restoring the package.
جزئیات **شرکت** را در پیکربندی سراسری JCB' پر کنید.
این جزئیات بخشی از فراداده نسخه پشتیبان می‌شوند و هنگام بازیابی بسته نمایش داده می‌شوند.

Ensure the following are set before saving:
پیش از ذخیره مطمئن شوید موارد زیر تنظیم شده‌اند:

* Company Information
* اطلاعات شرکت
* CronJob Settings
* تنظیمات CronJob
* Backup Folder Path
* مسیر پوشه پشتیبان‌گیری
* Email Settings
* تنظیمات ایمیل
* API User
* کاربر API

---

## 11. Setting the Export Key
## ۱۱. تنظیم کلید خروجی‌گیری

[00:12:10](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h12m10s)

Before running a backup:
پیش از اجرای پشتیبان‌گیری:

* Ensure at least one component has an **Export Key** set.
* مطمئن شوید که دست‌کم یک کامپوننت دارای **کلید خروجی‌گیری** تنظیم‌شده است.
* If multiple components include keys, JCB combines them into a single encryption key (hashed for security).
* اگر چند کامپوننت شامل کلیدهایی باشند، JCB آن‌ها را در یک کلید رمزگذاری واحد ترکیب می‌کند (برای امنیت هش می‌شود).

The actual encryption key (emailed to you) is derived from these component keys.
کلید رمزنگاری واقعی (که برای شما ایمیل می‌شود) از این کلیدهای کامپوننت‌ها مشتق می‌شود.

---

## 12. Running a Manual Backup
## ۱۲. اجرای پشتیبان‌گیری دستی

[00:13:07](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h13m07s)

You can initiate a manual backup using the **Backup** button.
When complete, a confirmation message appears.
می‌توانید با استفاده از دکمهٔ **Backup** یک نسخهٔ پشتیبان دستی تهیه کنید.
پس از تکمیل، پیام تأیید نمایش داده می‌شود.

To verify:
برای بررسی:

1. Check the backup folder for the new ZIP file.
1. پوشه پشتیبان‌گیری را برای یافتن فایل ZIP جدید بررسی کنید.
2. Confirm receipt of the encryption key email.
2. دریافت ایمیل حاوی کلید رمزنگاری را تأیید کنید.
3. Open the ZIP file to verify all expected files are present - including custom folders if applicable.
3. فایل ZIP را باز کنید تا مطمئن شوید همه فایل‌های مورد انتظار - از جمله پوشه‌های سفارشی در صورت وجود در آن هستند.

> **Tip:** Always use a secure email account with SSL/TLS-enabled SMTP for receiving the encryption key.
> **نکته:** برای دریافت کلید رمزگذاری همیشه از یک حساب ایمیل امن با SMTP فعال/TLS- و SSL استفاده کنید.

---

## 13. Testing the Backup and Restore Process
## ۱۳. آزمایش فرایند پشتیبان‌گیری و بازیابی

[00:15:35](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h15m35s)

To validate your backup:
برای اعتبارسنجی پشتیبان‌گیری:

1. Delete an existing component (move it to Trash and empty it).
1. یک کامپوننت موجود را حذف کنید (آن را به زباله‌دان منتقل کنید و زباله‌دان را خالی کنید).
2. Go to **Import Components**.
2. به **واردکردن کامپوننت‌ها** بروید.
3. Select the backup directory.
3. پوشهٔ پشتیبان را انتخاب کنید.
4. Click **Get File**, then **Continue**.
4. روی **دریافت فایل** کلیک کنید، سپس **ادامه** را بزنید.
5. Enter the **encryption key** from your email.
5. کلید **رمزگذاری** را از ایمیل خود وارد کنید.
6. Proceed to import.
6. واردکردن را ادامه دهید.

During the import, JCB displays:
در طول واردکردن، JCB موارد زیر را نمایش می‌دهد:

* **Package Owner Details**
* **جزئیات مالک بسته**
* **Components Being Imported**
* **کامپوننت‌های در حال واردکردن**

Once complete, the component is restored.
پس از تکمیل، کامپوننت بازیابی می‌شود.

---

## 14. Verifying Restoration
## ۱۴. تأیید بازیابی

[00:17:40](https://www.youtube.com/watch?v=GUWZaODo_IM&t=00h17m40s)

To confirm success:
برای تأیید موفقیت:

1. Open the **Compiler**.
1. **کامپایلر** را باز کنید.
2. Select the restored component.
2. کامپوننت بازیابی‌شده را انتخاب کنید.
3. Compile and install it.
3. آن را کامپایل و نصب کنید.
4. Check that all fields, views, and settings are intact.
4. بررسی کنید که همه فیلدها، ویوها، و تنظیمات دست‌نخورده باشند.

> You have now successfully configured, automated, and tested JCB's backup and restore process.
> اکنون فرایند پشتیبان‌گیری و بازیابی JCB را با موفقیت پیکربندی کرده‌اید،، به‌صورت خودکار آزمایش کرده‌اید و JCB's.

---
