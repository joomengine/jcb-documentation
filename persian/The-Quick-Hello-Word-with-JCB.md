# The Quick Hello World with Joomla Component Builder (JCB)
# سلام دنیای سریع با جوملا کامپوننت بیلدر (JCB)

## Overview
## مرور

This quick tutorial demonstrates how to **install**, **import**, **compile**, and **publish** a simple *Hello World* component using Joomla Component Builder (JCB).
It's a streamlined version of the full tutorial, guiding you through setup and execution in just a few minutes.
این آموزش سریع نشان می‌دهد چگونه ****، ****، ****، و **** یک کامپوننت سادهٔ *Hello World* را با استفاده از جوملا کامپوننت بیلدر (JCB) JCB.
این نسخه‌ای خلاصه‌شده از آموزش کامل است' که شما را در چند دقیقه از راه‌اندازی تا اجرا راهنمایی می‌کند،.

---

## 1. Installing JCB
## ۱. نصب JCB

**[00:00:00](https://www.youtube.com/watch?v=MEKs1c7LfO8&t=00h00m00s)**

Before creating any Joomla component, ensure JCB is installed.
پیش از ایجاد هر کامپوننت جوملا، مطمئن شوید JCB نصب شده است.

1. In your Joomla Administrator, go to:
   **Extensions → Install**
1. در بخش مدیریت جوملا، به این مسیر بروید:
   **افزونه‌ها → نصب**
2. Search for **JCB (Joomla Component Builder)**.
2. **JCB (جوملا کامپوننت بیلدر)** را جست‌وجو کنید.
3. Select **Install** to start the installation.
   When prompted, confirm any dependency installations.
3. برای شروع نصب **نصب** را انتخاب کنید.
   در صورت درخواست، نصب هرگونه وابستگی را تأیید کنید.

**Tip:**
If JCB is already installed, you can update it from the same menu to ensure you have the latest version.
**نکته:**
اگر JCB از قبل نصب شده است، می‌توانید از همین منو آن را به‌روزرسانی کنید تا مطمئن شوید آخرین نسخه را دارید.

---

## 2. Importing the Hello World Package
## ۲. واردکردن بستهٔ Hello World

**[00:00:37](https://www.youtube.com/watch?v=MEKs1c7LfO8&t=00h00m37s)**

Once JCB is installed, import the prebuilt "Hello World" blueprint through the packaging engine.
پس از نصب JCB، طرح اولیهٔ ازپیش‌ساختهٔ "Hello World" را از طریق موتور بسته‌بندی وارد کنید.

1. Open **Components → Component Builder → Repositories** and register the
   `joomengine/repoindex` entry (Organization `joomengine`, Repository `repoindex`, Target Content
   `repositories`).
1. **کامپوننت‌ها → کامپوننت بیلدر → مخازن** را باز کنید و ورودی
   `joomengine/repoindex` را ثبت کنید (سازمان `joomengine`، مخزن `repoindex`، محتوای هدف
   `repositories`).
2. Click **Init** in the Repositories list and initialise the catalogue. This adds the demo
   repositories to your installation.
2. در فهرست مخازن روی **Init** کلیک کنید و فهرست را مقداردهی اولیه کنید. این کار مخازن نمایشی را
   به نصب شما اضافه می‌کند.
3. Go to **Components → Component Builder → Components**.
3. به **کامپوننت‌ها → کامپوننت بیلدر → کامپوننت‌ها** بروید.
4. Press **Init** in the toolbar and select the **Hello World for Joomla 5** blueprint.
4. در نوار ابزار **Init** را بزنید و طرح اولیهٔ **Hello World for Joomla 5** را انتخاب کنید.
5. Review the repository README and confirm the import. JCB resolves any dependencies
   automatically.
5. README مخزن را بررسی و واردکردن را تأیید کنید. JCB وابستگی‌ها را
   به‌طور خودکار شناسایی می‌کند.

When the process completes, the component appears in your Components list ready for compilation.
پس از پایان فرایند، کامپوننت در فهرست کامپوننت‌های شما آمادهٔ کامپایل نمایش داده می‌شود.

---

## 3. Compiling the Hello World Component
## ۳. کامپایل کامپوننت Hello World

**[00:01:35](https://www.youtube.com/watch?v=MEKs1c7LfO8&t=00h01m35s)**

Now that the package is imported, it's ready to be compiled into a Joomla component.
حالا که بسته وارد شده، آماده است تا در قالب یک کامپوننت جوملا کامپایل شود'.

1. Navigate to:
   **Components → Component Builder → Compiler**
1. به این مسیر بروید:
   **کامپوننت‌ها → کامپوننت بیلدر → کامپایلر**

2. Select **Hello World** from the list.
2. **Hello World** را از فهرست انتخاب کنید.

3. Click **Compile**.
   Once the process completes, you should see a success message.
3. روی **Compile** کلیک کنید.
   پس از پایان فرایند، باید پیام موفقیت را ببینید.

4. After compiling, click **Install** to install it directly into Joomla.
4. پس از کامپایل، برای نصب مستقیم آن در جوملا روی **نصب** کلیک کنید.

---

## 4. Testing the Component in the Backend
## ۴. آزمایش کامپوننت در بخش مدیریت

**[00:02:02](https://www.youtube.com/watch?v=MEKs1c7LfO8&t=00h02m02s)**

After installation:
پس از نصب:

1. Go to:
   **Components → Hello World**
1. به این مسیر بروید:
   **کامپوننت‌ها → Hello World**
2. Create a new greeting record by clicking **New**.
2. با کلیک روی **جدید** یک رکورد تبریک جدید ایجاد کنید.
3. In the greeting field, type:
3. در فیلد تبریک، این را وارد کنید:

   ```
   Hi James
   ```
4. Click **Save & Close**.
4. روی **Save & Close**. کلیک کنید

This creates your first "Hello World" entry in the Joomla backend.
این کار نخستین ورودی "Hello World" شما را در بخش مدیریت جوملا ایجاد می‌کند.

---

## 5. Displaying the Greeting on the Frontend
## ۵. نمایش تبریک در فرانت‌اند

**[00:02:37](https://www.youtube.com/watch?v=MEKs1c7LfO8&t=00h02m37s)**

To display your greeting:
برای نمایش تبریک خود:

1. Go to:
   **Menus → Main Menu → Add New Menu Item**
1. به این مسیر بروید:
   **منوها → منوی اصلی → افزودن آیتم منوی جدید**
2. For **Menu Item Type**, select:
   **Hello World → Greetings**
2. برای **نوع آیتم منو**، این گزینه را انتخاب کنید:
   **Hello World → تبریک‌ها**
3. Save and close the menu item.
3. آیتم منو را ذخیره و ببندید.

Visit your website frontend.
If you encounter a "Page not redirecting properly" error, it's likely due to **permission settings**.
از بخش کاربری وب‌سایت‌تان بازدید کنید.
اگر با خطای "Page not redirecting properly" مواجه شدید، احتمالاً این خطا' به‌دلیل **تنظیمات مجوزها**. است

---

## 6. Adjusting Frontend Permissions
## ۶. تنظیم مجوزهای فرانت‌اند

**[00:03:02](https://www.youtube.com/watch?v=MEKs1c7LfO8&t=00h03m02s)**

To make the greeting publicly accessible:
برای اینکه تبریک به‌صورت عمومی در دسترس باشد:

1. Go back to the Joomla Administrator panel.
1. به پنل مدیریت جوملا بازگردید.
2. Navigate to:
   **Components → Hello World → Options → Permissions**
2. به این مسیر بروید:
   **کامپوننت‌ها → Hello World → گزینه‌ها → مجوزها**
3. Under the **Site** section, find:
3. در بخش **سایت**، این موارد را پیدا کنید:

   * **Greetings**
   * **تبریک‌ها**
   * **Allowed**
   * **مجاز**

Set them to **Public → Allowed**.
Click **Save & Close**.
آن‌ها را روی **عمومی → مجاز**.
کلیک کنید روی **ذخیره & بستن**.

Now refresh your frontend page - your greeting ("Hi James") will appear.
Click on it to open and view the greeting message.
حالا صفحه فرانت‌اند خود را تازه‌سازی کنید - سلام شما ("Hi James") نمایش داده خواهد شد.
برای باز کردن و دیدن پیام سلام روی آن کلیک کنید.

---

## 7. Configuring Edit Permissions (Optional)
## ۷. پیکربندی مجوزهای ویرایش (اختیاری)

**[00:03:29](https://www.youtube.com/watch?v=MEKs1c7LfO8&t=00h03m29s)**

If you try to edit a greeting from the frontend and see *"Not allowed to edit"*, update permissions:
اگر بخواهید یک پیام خوشامدگویی را از فرانت‌اند ویرایش کنید و *"Not allowed to edit"* را ببینید، مجوزها را به‌روزرسانی کنید:

1. Return to **Options → Permissions** in the Hello World component.
1. در کامپوننت Hello World به **گزینه‌ها → مجوزها** بازگردید.
2. Under **Edit**, set **Public → Allowed** if desired (for testing only).
   In production, it's recommended to restrict this to logged-in users.
2. در **ویرایش**، در صورت تمایل **عمومی → مجاز** را تنظیم کنید (فقط برای آزمایش).
   در محیط عملیاتی، توصیه می'شود دسترسی به این مورد به کاربران واردشده محدود شود-.

---

## 8. Verifying Functionality
## ۸. بررسی عملکرد

At this point, your Hello World component is fully operational:
در این مرحله، کامپوننت Hello World شما کاملاً عملیاتی است:

* Backend CRUD (Create, Read, Update, Delete) functions work.
* عملیات CRUD بخش مدیریت (ایجاد، خواندن، به‌روزرسانی، حذف) کار می‌کنند.
* Frontend display is active.
* نمایش بخش کاربری فعال است.
* Permissions are properly configured.
* مجوزها به‌درستی پیکربندی شده‌اند.

You've successfully installed, compiled, and tested a Joomla component using JCB - all within minutes.
شما' با موفقیت یک کامپوننت جوملا را با JCB نصب، کامپایل، و آزمایش کرده-اید همه در عرض چند دقیقه.

---

## Key Takeaways
## نکات کلیدی

* **JCB Packages** simplify the import of preconfigured components.
* **بسته‌های JCB** واردکردن کامپوننت‌های ازپیش‌پیکربندی‌شده را ساده می‌کنند.
* **Checksum validation** ensures package authenticity.
* **اعتبارسنجی چک‌سام** اصالت بسته را تضمین می‌کند.
* **Compiler** automates generation and installation of Joomla components.
* **کامپایلر** تولید و نصب کامپوننت‌های جوملا را خودکار می‌کند.
* **Permissions** must be configured for frontend access.
* **مجوزها** باید برای دسترسی بخش کاربری پیکربندی شوند.

---

## Next Steps
## مراحل بعدی

From here, you can begin customizing your Hello World component:
از اینجا، می‌توانید سفارشی‌سازی کامپوننت Hello World خود را آغاز کنید:

* Add more fields to the Greeting view (e.g., *author*, *date*, *message type*).
* فیلدهای بیشتری به ویوی Greeting اضافه کنید (e.g.، *نویسنده*، *تاریخ*، *نوع پیام*).
* Use **Dynamic GET Builder** to connect other components or filter greetings dynamically.
* از **Dynamic GET Builder** برای اتصال کامپوننت‌های دیگر یا فیلترکردن پویای پیام‌های خوشامدگویی استفاده کنید.
* Experiment with **admin and site views** to control layout and data flow.
* با **ویوهای ادمین و سایت** آزمایش کنید تا لایه و جریان داده را کنترل کنید.

---

**Conclusion:**
The "Quick Hello World" is an essential first step to understanding JCB's workflow - from importing a package to deploying it live.
With these steps mastered, you're ready to build and customize your own Joomla components confidently.
**نتیجه‌گیری:**
"Quick Hello World" گامی ضروری برای درک گردش‌کار JCB' است از واردکردن بسته تا استقرار زنده آن-.
با تسلط بر این مراحل، شما' آماده‌اید تا با اطمینان کامپوننت‌های جوملای خود را بسازید و سفارشی‌سازی کنید.

---
