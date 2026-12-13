# Quick Subform Demonstration
# نمایش سریع Subform

**Tutorial Source:** [YouTube - Quick Subform Demonstration](https://www.youtube.com/watch?v=3j4xPQC4apI&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
**منبع آموزش:** [YouTube - نمایش سریع Subform](https://www.youtube.com/watch?v=3j4xPQC4apI&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
---

## 1. Introduction - Community Request
## ۱. معرفی - درخواست جامعه

**[00:00:00](https://www.youtube.com/watch?v=3j4xPQC4apI&t=0s)**

A community member asked for guidance on how to generate and handle subforms in Joomla Component Builder (JCB), specifically:
یکی از اعضای جامعه راهنمایی خواست تا بداند چگونه در جوملا کامپوننت بیلدر (JCB) ساب‌فرم‌ها را ایجاد و مدیریت کند، به‌طور مشخص:

* How to generate a subform directly within JCB.
* چگونه یک ساب‌فرم را مستقیماً در JCB ایجاد کنیم.
* Where to find the XML details for repeated subform fields.
* جزئیات XML فیلدهای تکرارشونده ساب‌فرم را کجا پیدا کنیم.
* How subform data is populated, validated, and saved.
* نحوهٔ پر شدن داده‌های ساب‌فرم،، اعتبارسنجی و ذخیره‌شدن آن‌ها.

They assumed this functionality was automated within JCB, without needing manual XML editing.
While earlier tutorials covered *repeatable fields*, those have since been **discontinued** and replaced by the more powerful **subform field type**.
آن‌ها تصور می‌کردند این قابلیت در JCB، بدون نیاز به ویرایش دستی XML. خودکار شده است
درحالی‌که آموزش‌های قبلی به *فیلدهای تکرارپذیر*، می‌پرداختند این فیلدها از آن زمان **متوقف شده‌اند** و با **نوع فیلد ساب‌فرم**. قدرتمندتر جایگزین شده‌اند

---

## 2. Understanding Subforms
## ۲. آشنایی با ساب‌فرم‌ها

**[00:01:13](https://www.youtube.com/watch?v=3j4xPQC4apI&t=73s)**

A **subform** in Joomla allows you to group several fields together into a single fieldset that can be repeated.
Each instance of a subform acts as a mini form inside your main form - ideal for storing related sets of data.
یک **ساب‌فرم** در جوملا به شما امکان می‌دهد چندین فیلد را در یک مجموعه‌فیلد واحد گروه‌بندی کنید که قابلیت تکرار دارد.
هر نمونه از ساب‌فرم مانند یک فرم کوچک درون فرم اصلی شما عمل می‌کند - و برای ذخیره مجموعه‌داده‌های مرتبط ایدئال است.

**Example use case:**
**نمونه کاربرد:**

* A "Team Members" section where each member has *Name*, *Email*, and *Website* fields.
* بخشی برای "اعضای تیم" که هر عضو فیلدهای *نام*، *ایمیل*، و *وب‌سایت* را دارد.

### In JCB
### در JCB

JCB simplifies this by:
JCB این کار را با موارد زیر ساده می‌کند:

* Automatically generating the correct XML for the subform.
* ایجاد خودکار XML صحیح برای ساب‌فرم.
* Handling JSON storage automatically.
* مدیریت خودکار ذخیره‌سازی JSON.
* Managing both the loading and saving of subform data through its compiler.
* مدیریت بارگذاری و ذخیره‌سازی داده‌های ساب‌فرم از طریق کامپایلر آن.

---

## 3. Step 1 - Create the Fields for Your Subform
## ۳. مرحله 1 - ایجاد فیلدهای ساب‌فرم

**[00:01:44](https://www.youtube.com/watch?v=3j4xPQC4apI&t=104s)**

Each subform requires a set of standard fields (for example: *Name*, *Email*, *Website*, *Description*).
Before creating the subform field itself, these individual fields must exist in JCB.
هر ساب‌فرم به مجموعه‌ای از فیلدهای استاندارد نیاز دارد (برای مثال: *نام*، *ایمیل*، *وب‌سایت*، *توضیحات*).
پیش از ایجاد خود فیلد ساب‌فرم، این فیلدهای جداگانه باید در JCB وجود داشته باشند.

### To Create the Fields
### ایجاد فیلدها

1. In JCB, go to **Admin → Fields**.
1. در JCB، به **فیلدهای → ادمین** بروید.
2. Click **New**.
2. روی **New** کلیک کنید.
3. Choose the appropriate **field type** (e.g., *Text*, *Email*, *Checkbox*, *List*).
3. نوع فیلد مناسب را انتخاب کنید**** (e.g.، *متن*، *ایمیل*، *چک‌باکس*، *فهرست*).
4. Configure each field as desired.
4. هر فیلد را مطابق نیاز پیکربندی کنید.
5. Save each one individually.
5. هرکدام را جداگانه ذخیره کنید.

**Tip:** Use clear field names and labels - they will appear inside the subform.
**نکته:** از نام‌ها و برچسب‌های روشن برای فیلدها استفاده کنید - آن‌ها درون ساب‌فرم نمایش داده می‌شوند.

---

## 4. Step 2 - Create the Subform Field
## ۴. مرحله 2 - ایجاد فیلد ساب‌فرم

**[00:02:06](https://www.youtube.com/watch?v=3j4xPQC4apI&t=126s)**

Once your base fields exist, you can create the subform that will reference them.
پس از ایجاد فیلدهای پایه، می‌توانید ساب‌فرمی ایجاد کنید که به آن‌ها ارجاع می‌دهد.

### Procedure
### رویه

1. Go to **Admin → Fields** and click **New**.
1. به **فیلدهای → ادمین** بروید و روی **New** کلیک کنید.
2. Set **Field Type** to `Subform`.
2. **نوع فیلد** را روی `Subform` تنظیم کنید.
3. JCB will automatically populate a basic XML structure for the subform.
3. JCB به‌طور خودکار یک ساختار XML پایه برای ساب‌فرم ایجاد می‌کند.
4. Give the field a **label** and **name** (for example: `Options` or `options_test`).
4. برای فیلد **برچسب** و **نام** تعیین کنید (برای مثال: `Options` یا `options_test`).
5. Assign a **data type** - usually `TEXT` or `MEDIUMTEXT`.
5. یک **نوع داده** اختصاص دهید - معمولاً `TEXT` یا `MEDIUMTEXT`.

   * JCB automatically detects that this field is a subform and handles JSON encoding/decoding when storing or loading data.
   * JCB به‌طور خودکار تشخیص می‌دهد که این فیلد ساب‌فرم است و هنگام ذخیره یا بارگذاری داده‌ها رمزگذاری/رمزگشایی JSON را مدیریت می‌کند.
6. Save the new field.
6. فیلد جدید را ذخیره کنید.

---

## 5. Step 3 - Assign the Fields to the Subform
## ۵. مرحله 3 - اختصاص فیلدها به ساب‌فرم

**[00:04:57](https://www.youtube.com/watch?v=3j4xPQC4apI&t=297s)**

Each subform must reference existing field IDs to know which fields to include.
هر ساب‌فرم باید به شناسه‌های فیلدهای موجود ارجاع دهد تا مشخص شود کدام فیلدها را شامل کند.

### How to Add Fields by ID
### افزودن فیلدها با شناسه

1. Find the **IDs** of the fields you previously created.
1. **شناسه‌های** فیلدهایی را که پیش‌تر ایجاد کرده‌اید پیدا کنید.

   * Go to **Admin → Fields** and note the numerical IDs in the list view.
   * به **فیلدهای → ادمین** بروید و شناسه‌های عددی را در نمای فهرست یادداشت کنید.
2. In your subform field configuration, locate the **"Fields"** input area.
2. در پیکربندی فیلد ساب‌فرم خود، ناحیه ورودی **"فیلدها"** را پیدا کنید.
3. Enter a comma-separated list of field IDs (e.g., `199,280,100`).
3. فهرستی از شناسه‌های فیلد را که با ویرگول- از هم جدا شده‌اند وارد کنید (e.g.، `199,280,100`).

   * Example:
   * مثال:

     ```
     Fields: 199,280,100
     ```

   This will include *Name*, *Website*, and *Email* in your subform.
   این کار *نام*، *وب‌سایت*، و *ایمیل* را در ساب‌فرم شما قرار می‌دهد.

---

## 6. Step 4 - Configure Additional Options
## ۶. مرحله 4 - پیکربندی گزینه‌های اضافی

**[00:05:33](https://www.youtube.com/watch?v=3j4xPQC4apI&t=333s)**

JCB allows you to customize the behavior and validation of your subform fields.
JCB به شما امکان می‌دهد رفتار و اعتبارسنجی فیلدهای ساب‌فرم خود را سفارشی‌سازی کنید.

| Option          | Description                                                                 |
| --------------- | --------------------------------------------------------------------------- |
| **Description** | Optional text describing what this subform does.                            |
| **Maximum**     | The maximum number of repeatable entries allowed.                           |
| **Filter**      | Defines how each field value is validated (e.g., `string`, `email`, `url`). |
| **Showon**      | Controls conditional display of the subform based on another field's value. |
| گزینه          | توضیحات                                                                 |
| --------------- | --------------------------------------------------------------------------- |
| **توضیحات** | متن اختیاری برای توضیح کاری که این زیر‌فرم انجام می‌دهد.                            |
| **حداکثر**     | حداکثر تعداد ورودی‌های تکرارشونده مجاز.                           |
| **فیلتر**      | نحوه اعتبارسنجی مقدار هر فیلد را تعریف می‌کند (e.g.، `string`، `email`، `url`). |
| **نمایش بر اساس**      | نمایش شرطی زیر‌فرم را بر اساس مقدار فیلد دیگری کنترل می‌کند' . |

**Validation Notes:**
Each field in a subform is validated according to its own field type and filter.
You do not need to add custom validation unless you want advanced logic.
JCB automatically integrates Joomla's native field validation when compiling.
**یادداشت‌های اعتبارسنجی:**
هر فیلد در یک زیر‌فرم بر اساس نوع فیلد و فیلتر خودش اعتبارسنجی می‌شود.
نیازی به افزودن اعتبارسنجی سفارشی ندارید مگر اینکه بخواهید منطق پیشرفته‌ای داشته باشید.
JCB هنگام کامپایل اعتبارسنجی بومی فیلد جوملا' را به‌طور خودکار ادغام می‌کند.

---

## 7. Step 5 - Optional: Form Source File
## ۷. مرحله 5 - اختیاری: فایل منبع فرم

**[00:03:51](https://www.youtube.com/watch?v=3j4xPQC4apI&t=231s)**

The **Formsource** option allows you to load an external XML file defining the subform layout.
However, this is **optional** in JCB since it already generates XML automatically.
گزینه **Formsource** به شما امکان می‌دهد یک فایل XML خارجی را که لایه زیر‌فرم را تعریف می‌کند بارگذاری کنید.
بااین‌حال، این کار در JCB **اختیاری** است زیرا JCB از قبل XML را به‌طور خودکار تولید می‌کند.

* Use **Formsource** only if you maintain custom XML outside JCB (for example, an XML file in your component's `models/forms` folder).
* از **Formsource** فقط زمانی استفاده کنید که XML سفارشی را خارج از JCB نگهداری می‌کنید (برای مثال، یک فایل XML در پوشه 's `models/forms` کامپوننت).
* You can use **either** the `Fields` option **or** `Formsource` - not both.
* می‌توانید از **یا** گزینه `Fields` **یا** `Formsource` - استفاده کنید نه هر دو.

If you include a `Formsource`, JCB's compiler recognizes it and handles it correctly during component compilation.
اگر یک `Formsource`، کامپایلر JCB' را وارد کنید کامپایلر آن را تشخیص می‌دهد و هنگام کامپایل کامپوننت به‌درستی مدیریت می‌کند.

---

## 8. Step 6 - Add the Subform to a View
## ۸. مرحله 6 - افزودن زیر‌فرم به یک ویو

**[00:08:19](https://www.youtube.com/watch?v=3j4xPQC4apI&t=499s)**

Once your subform field is created, add it to any **Admin View** in your component.
پس از ایجاد فیلد زیر‌فرم خود، آن را به هر **ویوی مدیریتی** در کامپوننت خود اضافه کنید.

### Example
### مثال

To add the subform `Options (test)` to the **Look** view:
برای افزودن زیر‌فرم `Options (test)` به ویوی **Look**:

1. Open your **Admin Views** in JCB.
1. **ویوهای ادمین** خود را در JCB باز کنید.
2. Select the **Look** view (from the *Demo* component).
2. ویوی **Look** را از کامپوننت (*Demo* انتخاب کنید).
3. In the *Fields* tab, add the subform field `Options (test)` under the **Details** section.
3. در زبانه *فیلدها*، فیلد زیر‌فرم `Options (test)` را در بخش **جزئیات** اضافه کنید.
4. Set the display width (for example, full width).
4. عرض نمایشی را تنظیم کنید (برای مثال، تمام‌عرض).
5. Save the view.
5. ویو را ذخیره کنید.

---

## 9. Step 7 - Compile and Install the Component
## ۹. مرحله 7 - کامپوننت را کامپایل و نصب کنید

**[00:08:49](https://www.youtube.com/watch?v=3j4xPQC4apI&t=529s)**

Now that your subform is part of a view:
اکنون که ساب‌فرم شما بخشی از یک ویو است:

1. Go to **Components → Joomla Component Builder → Compile**.
1. به **کامپوننت‌ها → جوملا کامپوننت بیلدر → کامپایل**. بروید
2. Compile the component that contains your subform.
2. کامپوننتی را که ساب‌فرم شما را دربر دارد کامپایل کنید.
3. Install or update it in Joomla via the **Extensions Installer**.
3. آن را از طریق **نصب‌کننده افزونه‌ها**. در جوملا نصب یا به‌روزرسانی کنید

---

## 10. Step 8 - Test the Subform in Joomla
## ۱۰. مرحله 8 - ساب‌فرم را در جوملا آزمایش کنید

**[00:09:26](https://www.youtube.com/watch?v=3j4xPQC4apI&t=566s)**

Navigate to your component in the Joomla backend:
به کامپوننت خود در بخش مدیریت جوملا بروید:

1. Open the view that contains your subform (e.g., *Looks* in the Demo component).
1. ویویی را که ساب‌فرم شما را دربر دارد باز کنید (e.g.، *Looks* در کامپوننت Demo).
2. Add data in the subform fields (e.g., Name, Website, Email).
2. داده‌ها را در فیلدهای ساب‌فرم وارد کنید (e.g.، Name، Website، Email).
3. Click the **"+" (Add)** button to add another set of fields.
3. برای افزودن مجموعه دیگری از فیلدها روی دکمه **"+" (Add)** کلیک کنید.
4. Enter multiple entries and save.
4. چندین ورودی وارد کنید و ذخیره کنید.

**Result:**
The subform data is stored as JSON in the database, and when you reopen the record, the values are loaded and displayed correctly.
**نتیجه:**
داده‌های ساب‌فرم به‌صورت JSON در دیتابیس ذخیره می‌شوند، و وقتی رکورد را دوباره باز می‌کنید، مقادیر بارگذاری و به‌درستی نمایش داده می‌شوند.

**[00:10:45](https://www.youtube.com/watch?v=3j4xPQC4apI&t=645s)**
You can reorder entries (drag and drop or using the ordering arrows), save again, and the order will persist.
**[00:10:45](https://www.youtube.com/watch?v=3j4xPQC4apI&t=645s)**
می‌توانید ورودی‌ها را جابه‌جا کنید (با کشیدن و رها کردن یا با استفاده از پیکان‌های مرتب‌سازی)،، دوباره ذخیره کنید و ترتیب حفظ خواهد شد.

---

## 11. Summary
## ۱۱. خلاصه

Subforms in Joomla Component Builder allow for powerful, flexible data structures inside your components without writing manual XML or PHP.
ساب‌فرم‌ها در جوملا کامپوننت بیلدر امکان ایجاد ساختارهای داده‌ای قدرتمند، و انعطاف‌پذیر را در کامپوننت‌های شما بدون نوشتن XML یا PHP دستی فراهم می‌کنند.

### Key Points:
### نکات کلیدی:

* Create all individual fields first.
* ابتدا همه فیلدهای مستقل را ایجاد کنید.
* Use the Subform field type to group them.
* برای گروه‌بندی آن‌ها از نوع فیلد Subform استفاده کنید.
* Assign fields by their IDs.
* فیلدها را بر اساس شناسه‌هایشان اختصاص دهید.
* Set data type to `TEXT` or `MEDIUMTEXT`.
* نوع داده را روی `TEXT` یا `MEDIUMTEXT`. تنظیم کنید
* Add the subform to your desired view.
* زیر‌فرم را به ویوی دلخواه خود اضافه کنید.
* JCB automatically handles saving and loading logic.
* JCB منطق ذخیره و بارگذاری را به‌طور خودکار مدیریت می‌کند.

---

## 12. Additional Resources
## ۱۲. منابع بیشتر

* **Joomla Component Builder Tutorials (YouTube):**
  [https://www.youtube.com/playlist?list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE](https://www.youtube.com/playlist?list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
* **آموزش‌های جوملا کامپوننت بیلدر (YouTube):**
  [https://www.youtube.com/playlist?list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE](https://www.youtube.com/playlist?list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)

* **Official JCB Documentation:**
  [https://git.vdm.dev/joomla/pkg-component-builder/wiki](https://git.vdm.dev/joomla/pkg-component-builder/wiki)
* **مستندات رسمی JCB:**
  [https://git.vdm.dev/joomla/pkg-component-builder/wiki](https://git.vdm.dev/joomla/pkg-component-builder/wiki)

---

### Helpful Tips
### نکته‌های مفید

* Always test subforms on a small scale before implementing complex logic.
* همیشه پیش از پیاده‌سازی منطق پیچیده زیر‌فرم‌ها را در مقیاسی کوچک آزمایش کنید.
* Avoid nesting subforms (they can cause complex data structures).
* از تو در تو کردن زیر‌فرم‌ها خودداری کنید (آن‌ها ممکن است ساختارهای داده‌ای پیچیده‌ای ایجاد کنند).
* Use **Custom Code Areas** in JCB if you need to manipulate subform data programmatically.
* اگر نیاز دارید داده‌های زیر‌فرم را به‌صورت برنامه‌نویسی دست‌کاری کنید از **ناحیه‌های کد سفارشی** در JCB استفاده کنید.
