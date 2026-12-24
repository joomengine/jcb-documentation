# How to Add Joomla Custom Fields in Joomla Component Builder (JCB)
# نحوه افزودن فیلدهای سفارشی جوملا در جوملا کامپوننت بیلدر (JCB)

**Video Tutorial Reference:** [YouTube - How to Add Joomla Custom Fields](https://www.youtube.com/watch?v=n5RBmP0uNCM)
*(Timestamps throughout this guide correspond to the video above.)*
**مرجع آموزش ویدیویی:** [YouTube - How to Add Joomla Custom Fields](https://www.youtube.com/watch?v=n5RBmP0uNCM)
*(مهرهای زمانی در سراسر این راهنما با ویدیوی بالا مطابقت دارند.)*

---

## Overview
## مرور

[00:00:00](https://www.youtube.com/watch?v=n5RBmP0uNCM&t=00h00m00s)

Joomla Custom Fields allow you to add additional data input options to Joomla entities such as **articles**, **users**, or **custom components**. Each custom field can be grouped into **Field Groups**, giving structured organization to data entry forms in Joomla.
فیلدهای سفارشی جوملا به شما امکان می‌دهند گزینه‌های بیشتری برای ورود داده به موجودیت‌های جوملا مانند **مقاله‌ها**، **کاربران**، یا **کامپوننت‌های سفارشی**. اضافه کنید هر فیلد سفارشی را می‌توان در **گروه‌های فیلد**، دسته‌بندی کرد تا فرم‌های ورود داده در جوملا ساختاریافته باشند.

With recent updates, **Joomla Component Builder (JCB)** now natively supports **Joomla Custom Field Integration**, enabling developers to include these fields directly in their generated components.
با به‌روزرسانی‌های اخیر، **جوملا کامپوننت بیلدر (JCB)** اکنون به‌طور بومی از **یکپارچه‌سازی فیلد سفارشی جوملا**، پشتیبانی می‌کند و توسعه‌دهندگان را قادر می‌سازد این فیلدها را مستقیماً در کامپوننت‌های تولیدشده خود بگنجانند.

---

## 1. Understanding Joomla Custom Fields and Groups
## ۱. آشنایی با فیلدهای سفارشی و گروه‌های جوملا

Before diving into JCB integration, it's important to understand the Joomla custom field system:
پیش از پرداختن به یکپارچه‌سازی JCB، مهم است که سیستم فیلد سفارشی جوملا را درک کنید':

* **Fields** are custom input options (e.g., text, list, image) attached to content.
* **فیلدها** گزینه‌های ورودی سفارشی هستند (برای مثال..، متن، فهرست، تصویر) که به محتوا پیوست می‌شوند.
* **Field Groups** organize fields into logical sets.
* **گروه‌های فیلد** فیلدها را در مجموعه‌های منطقی سازمان‌دهی می‌کنند.
* In Joomla core, these are found under:
* در هسته جوملا، این موارد در بخش‌های زیر قرار دارند:

  * **Content → Fields**
  * **محتوا → فیلدها**
  * **Content → Field Groups**
  * **محتوا → گروه‌های فیلد**

You can now create similar fields directly within your **JCB-generated component**, with full back-end and front-end functionality.
اکنون می‌توانید فیلدهای مشابهی را مستقیماً در کامپوننت تولیدشده توسط **JCB- ایجاد کنید**، با قابلیت کامل سمت-سرور و سمت-کاربر.

---

## 2. Linking Joomla Fields to an Admin View
## ۲. پیوند دادن فیلدهای جوملا به ویوی ادمین

[00:00:52](https://www.youtube.com/watch?v=n5RBmP0uNCM&t=00h00m52s)

To make Joomla Custom Fields available within a JCB component:
برای در دسترس قرار دادن فیلدهای سفارشی جوملا در یک کامپوننت JCB:

1. **Open your component** in JCB.
1. **کامپوننت خود را** در JCB باز کنید.
2. Go to **Admin Views**.
2. به **ویوهای ادمین** بروید.
3. Select or create an Admin View (e.g., `Look`).
3. یک ویوی ادمین را انتخاب یا ایجاد کنید (برای مثال..، `Look`).
4. Click **Edit** to open its settings.
4. برای باز کردن تنظیمات آن روی **ویرایش** کلیک کنید.
5. Scroll to find the new **"Joomla Fields"** toggle.
5. به پایین بروید تا گزینه جدید **"فیلدهای جوملا"** را پیدا کنید.
6. Enable this option.
6. این گزینه را فعال کنید.

> **Note:** This adds Joomla Custom Field integration to the Admin View.
> Multiple Admin Views can support this integration if needed.
> **توجه:** این کار یکپارچه‌سازی فیلدهای سفارشی جوملا را به ویوی ادمین اضافه می‌کند.
> در صورت نیاز چندین ویوی ادمین می‌توانند از این یکپارچه‌سازی پشتیبانی کنند.

This ensures that custom fields will be available for data entry in the back-end form of that view.
این کار تضمین می‌کند که فیلدهای سفارشی برای ورود داده در فرم سمت-سرور آن ویو در دسترس باشند.

---

## 3. Compile and Install the Component
## ۳. کامپوننت را کامپایل و نصب کنید

[00:02:05](https://www.youtube.com/watch?v=n5RBmP0uNCM&t=00h02m05s)

After enabling Joomla Fields:
پس از فعال‌سازی فیلدهای جوملا:

1. **Compile** your component.
1. کامپوننت خود را **کامپایل** کنید.
2. **Install** it on your Joomla site using the JCB compiler's installation process.
2. **با استفاده از فرایند نصب کامپایلر JCB** آن را در سایت جوملای خود نصب کنید'.

Once installed, navigate to your component in the Joomla back-end.
For example:
پس از نصب، به کامپوننت خود در بخش مدیریت جوملا بروید-.
برای مثال:

```
Components → Demo → Looks
```

You'll now see two new menu items:
اکنون دو گزینه منوی جدید خواهید دید':

* **Looks Fields**
* **فیلدهای ظاهری**
* **Looks Field Groups**
* **گروه‌های فیلد ظاهری**

---

## 4. Creating Fields and Field Groups
## ۴. ایجاد فیلدها و گروه‌های فیلد

[00:02:34](https://www.youtube.com/watch?v=n5RBmP0uNCM&t=00h02m34s)

1. Open **Looks Field Groups**.
1. **Looks Field Groups** را باز کنید.
2. Click **New** → Enter a **Title**, e.g., `Really Easy` → Save & Close.
2. روی **جدید** → یک **عنوان** وارد کنید، برای مثال..، `Really Easy` → ذخیره & بستن.
3. Go to **Looks Fields** → Click **New**.
3. به **فیلدهای Looks** بروید → روی **جدید** کلیک کنید.
4. Choose a **Type** (e.g., `Text`).
4. یک **نوع** انتخاب کنید (برای مثال..، `Text`).
5. Assign it to your `Really Easy` group.
5. آن را به گروه `Really Easy` اختصاص دهید.
6. Save & Close.
6. ذخیره & بستن.

Now, when creating a new **Look** record, a **new tab** named `Really Easy` will appear with your custom field visible for input.
اکنون، هنگام ایجاد یک رکورد **Look** جدید، یک **زبانه جدید** با نام `Really Easy` ظاهر می‌شود که فیلد سفارشی شما برای ورود اطلاعات در آن قابل مشاهده است.

You can:
می‌توانید:

* Add multiple fields by assigning them to the same group.
* با اختصاص دادن چندین فیلد به یک گروه فیلدهای بیشتری اضافه کنید.
* Add additional groups to organize fields.
* برای سازمان‌دهی فیلدها گروه‌های بیشتری اضافه کنید.

> **Example:**
>
> * Field Group: `Really Easy`
> * Fields: `Simple Field`, `More Fields`
> **مثال:**
>
> * گروه فیلد: `Really Easy`
> * فیلدها: `Simple Field`، `More Fields`

---

## 5. Adding Field Display Events to the Front-End
## ۵. افزودن رویدادهای نمایش فیلد به سمت-کاربر

[00:04:42](https://www.youtube.com/watch?v=n5RBmP0uNCM&t=00h04m42s)

By default, fields work out-of-the-box in the **back-end**, but to display them in the **front-end**, you must use **Joomla content plugin events**.
به‌طور پیش‌فرض، فیلدها بدون نیاز به تنظیمات اضافی در --- فرم سمت**سرور-**، کار می‌کنند اما برای نمایش آن‌ها در **سمت-کاربر**، باید از رویدادهای پلاگین محتوای جوملا استفاده کنید****.

JCB provides these through the **Dynamic Get Builder**.
JCB این موارد را از طریق **سازنده Dynamic Get** ارائه می‌کند.

### Steps:
### مراحل:

1. In JCB, go to **Dynamic GETs**.
1. در JCB، به **Dynamic GETs** بروید.
2. Select the **Get Item** for your front-end view (e.g., `Looking`).
2. **Get Item** را برای ویوی سمت-کاربر خود انتخاب کنید (برای مثال..، `Looking`).
3. Under **Content Plugin Events**, select:
3. در بخش **رویدادهای پلاگین محتوا**، موارد زیر را انتخاب کنید:

   * `onContentAfterTitle`
   * `onContentBeforeDisplay`
   * `onContentAfterDisplay`
4. Save and close.
4. ذخیره و بستن.

These events control when and how Joomla fields are displayed.
این رویدادها زمان و نحوه نمایش فیلدهای جوملا را کنترل می‌کنند.

---

## 6. Compiling to Inject Event Code
## ۶. کامپایل برای تزریق کد رویداد

[00:07:30](https://www.youtube.com/watch?v=n5RBmP0uNCM&t=00h07m30s)

After enabling the events:
پس از فعال‌سازی رویدادها:

1. **Recompile** the component in JCB.
1. کامپوننت را در JCB **دوباره کامپایل** کنید.
2. **Inspect** the generated code:
2. کد تولیدشده را **بررسی** کنید:

   ```
   components/com_demo/views/looking/view.html.php
   ```
3. The display function now includes:
3. تابع نمایش اکنون شامل موارد زیر است:

   * Event dispatcher loading
   * بارگذاری توزیع‌کننده رویداد
   * Content plugin triggers:
   * راه‌اندازهای پلاگین محتوا:

     * `onContentAfterTitle`
     * `onContentBeforeDisplay`
     * `onContentAfterDisplay`

These calls notify Joomla to retrieve and render any assigned custom fields.
این فراخوانی‌ها به جوملا اطلاع می‌دهند تا هر فیلد سفارشی اختصاص‌یافته را بازیابی و رندر کند.

---

## 7. Adjusting the Context
## ۷. تنظیم Context

[00:09:51](https://www.youtube.com/watch?v=n5RBmP0uNCM&t=00h09m51s)

If your Admin View name differs from your Site View (e.g., `Look` vs `Looking`), you need to adjust the **Context**.
اگر نام ویوی ادمین شما با ویوی سایت متفاوت است (برای مثال..، `Look` در برابر `Looking`)، باید **Context**. را تنظیم کنید

1. Go to **Site Views**.
1. به **ویوهای سایت** بروید.
2. Open your **front-end view** (e.g., `Looking`).
2. ویوی **front-end view** خود را باز کنید (e.g.، `Looking`).
3. Locate the new **Context** field.
3. فیلد جدید **Context** را پیدا کنید.
4. Set the Context to match the Admin View (`Look`).
4. Context را طوری تنظیم کنید که با ویوی ادمین مطابقت داشته باشد (`Look`).
5. Save & Close.
5. ذخیره & بستن.
6. Recompile.
6. دوباره کامپایل کنید.

This ensures field data linked to `com_demo.look` displays correctly in the front-end.
این کار تضمین می‌کند که داده‌های فیلد پیوندشده به `com_demo.look` به‌درستی در سمت-کاربر. نمایش داده شوند

> **Tip:**
> Joomla fields rely on matching context identifiers.
> Misalignment (e.g., `look` vs `looking`) will prevent field data from displaying.
> **نکته:**
> فیلدهای جوملا به شناسه‌های زمینه منطبق وابسته‌اند.
> ناهماهنگی (برای مثال..، `look` در برابر `looking`) مانع نمایش داده‌های فیلد می‌شود.

---

## 8. Displaying Fields in Your Template
## ۸. نمایش فیلدها در قالب شما

[00:16:42](https://www.youtube.com/watch?v=n5RBmP0uNCM&t=00h16m42s)

To output field values in your template:
برای نمایش مقادیر فیلد در قالب:

1. Open your component's **Site View template file**:
1. فایل قالب ویوی سایت کامپوننت' خود را باز کنید****:

   ```
   components/com_demo/views/looking/tmpl/default.php
   ```
2. Use event placeholders where appropriate:
2. در صورت لزوم از پلیس‌هولدرهای رویداد استفاده کنید:

   ```php
   <?php echo $this->item->event->afterDisplayTitle; ?>
   <?php echo $this->item->event->beforeDisplayContent; ?>
   <?php echo $this->item->event->afterDisplayContent; ?>
   ```
3. Adjust placement based on where you want fields to appear (before title, after content, etc.).
3. جایگاه را بر اساس جایی که می‌خواهید فیلدها نمایش داده شوند تنظیم کنید (قبل از عنوان، پس از محتوا، و غیره.).
4. Save, recompile, and test on the front-end.
4. ذخیره کنید، دوباره کامپایل کنید، و در فرانت-اند تست کنید.

---

## 9. Testing and Troubleshooting
## ۹. آزمایش و عیب‌یابی

[00:20:08](https://www.youtube.com/watch?v=n5RBmP0uNCM&t=00h20m08s)

* If fields don't display:
* اگر فیلدها نمایش داده نمی‌شوند':

  * Confirm the **Context** matches.
  * تأیید کنید که **Context** مطابقت دارد.
  * Ensure the correct **event variables** are used.
  * اطمینان حاصل کنید که از **متغیرهای رویداد** صحیح استفاده شده است.
  * Check that **Dynamic GET events** are selected and compiled.
  * بررسی کنید که **رویدادهای Dynamic GET** انتخاب و کامپایل شده باشند.
* You can reposition field output by editing their **Automatic Display** setting:
* می‌توانید با ویرایش تنظیم **نمایش خودکار** آن‌ها جایگاه نمایش فیلد را تغییر دهید:

  * Before Display
  * پیش از نمایش
  * After Title
  * پس از عنوان
  * After Display
  * پس از نمایش
  * Do Not Automatically Display
  * به‌طور خودکار نمایش داده نشود

> **Example Adjustment:**
>
> * Move "Simple Field" to display after content:
>
>   * Open the field in Joomla → set "Automatic Display" to "After Display".
> **تنظیم نمونه:**
>
> * "فیلد ساده" را طوری جابه‌جا کنید که پس از محتوا نمایش داده شود:
>
>   * فیلد را در جوملا باز کنید → "نمایش خودکار" را روی "پس از نمایش" تنظیم کنید.

---

## 10. Optional: Hide Field Labels
## ۱۰. اختیاری: پنهان کردن برچسب فیلد

[00:22:20](https://www.youtube.com/watch?v=n5RBmP0uNCM&t=00h22m20s)

To hide a field label in the front-end display:
برای پنهان کردن برچسب فیلد در نمایش فرانت-اند:

1. Edit the field in Joomla.
1. فیلد را در جوملا ویرایش کنید.
2. Set **"Show Label" → "Hide"**.
2. **"نمایش برچسب" → "پنهان"**.
3. Save and refresh.
3. ذخیره کنید و صفحه را تازه‌سازی کنید.

Only the field value will appear on the page.
فقط مقدار فیلد در صفحه نمایش داده می‌شود.

---

## 11. Final Notes
## ۱۱. نکات پایانی

This integration provides seamless support for Joomla Custom Fields in JCB-generated components.
You can now:
این یکپارچه‌سازی پشتیبانی یکپارچه‌ای از فیلدهای سفارشی جوملا در کامپوننت‌های تولیدشده توسط JCB فراهم می‌کند-.
اکنون می‌توانید:

* Create and manage **Field Groups** and **Fields**.
* **گروه‌های فیلد** و **فیلدها** را ایجاد و مدیریت کنید.
* Use **Dynamic GET Events** to trigger field rendering.
* از **رویدادهای Dynamic GET** برای راه‌اندازی رندر فیلد استفاده کنید.
* Control field placement and visibility.
* جایگاه و نمایش فیلد را کنترل کنید.
* Extend functionality through **content plugins** and **custom code**.
* قابلیت‌ها را از طریق **پلاگین‌های محتوا** و **کد سفارشی** گسترش دهید.

> **Tip:** This setup mimics Joomla's native article field behavior, ensuring that your JCB components integrate naturally within the Joomla ecosystem.
> **نکته:** این پیکربندی رفتار بومی فیلد مقاله جوملا را شبیه‌سازی می‌کند' و تضمین می‌کند که کامپوننت‌های JCB شما به‌طور طبیعی با اکوسیستم جوملا یکپارچه شوند،.

---

### Summary Workflow
### گردش‌کار خلاصه

| Step | Action                             | Area             |
| ---- | ---------------------------------- | ---------------- |
| 1    | Enable Joomla Fields in Admin View | JCB Admin View   |
| 2    | Compile and Install                | JCB Compiler     |
| 3    | Create Field Groups and Fields     | Joomla Backend   |
| 4    | Enable Content Plugin Events       | JCB Dynamic GET  |
| 5    | Adjust Context                     | JCB Site View    |
| 6    | Recompile Component                | JCB Compiler     |
| 7    | Edit Template to Display Fields    | Site Template    |
| 8    | Test and Adjust Display            | Joomla Front-End |
| مرحله | اقدام                             | بخش             |
| ---- | ---------------------------------- | ---------------- |
| 1    | فعال‌سازی فیلدهای جوملا در ویوی ادمین | ویوی ادمین JCB   |
| 2    | کامپایل و نصب                | کامپایلر JCB     |
| 3    | ایجاد گروه‌ها و فیلدهای فیلد     | بک‌اند جوملا   |
| 4    | فعال‌سازی رویدادهای پلاگین محتوا       | Dynamic GET ‏JCB  |
| 5    | تنظیم زمینه                     | ویوی سایت JCB    |
| 6    | کامپایل مجدد کامپوننت                | کامپایلر JCB     |
| 7    | ویرایش قالب برای نمایش فیلدها    | قالب سایت    |
| 8    | آزمایش و تنظیم نمایش            | فرانت جوملا-اند |

---
