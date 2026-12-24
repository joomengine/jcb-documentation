# **Joomla Component Builder - Admin Views**
# **جوملا کامپوننت بیلدر - ویوهای ادمین**

### Based on [Admin Views Tutorial](https://www.youtube.com/watch?v=CdSKSCTzmRA&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
### بر اساس [آموزش ویوهای ادمین](https://www.youtube.com/watch?v=CdSKSCTzmRA&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)

(*Click on timestamps to view sections in the original tutorial video.*)
(*برای مشاهده بخش‌ها در ویدیوی آموزشی اصلی روی مُهرهای زمانی کلیک کنید.*)

---

> 📘 **Need the big-picture feature summary?** Read the [JCB Admin Views feature guide](./Features/JCB-Admin-Views.md) to learn
> why this area supercharges productivity before diving into the detailed tutorial below.
> 📘 **برای آشنایی با قابلیت‌های اصلی -مرور قابلیت‌ها? را بخوانید** راهنمای قابلیت ویوهای ادمین JCB[ را بخوانید](./Features/JCB-Admin-Views.md) تا پیش از ورود به آموزش مفصل زیر بدانید
> چرا این بخش بهره‌وری را به‌شدت افزایش می‌دهد.

---

## **1. Overview**
## **1. مرور**

[00:00:00](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h00m00s)

In this lesson, we explore how to set up **Admin Views** in Joomla Component Builder (JCB).
Admin Views are the **foundation of your component's database structure** - every Admin View corresponds to a **database table** that defines how your component's data is stored and managed.
در این درس، بررسی می‌کنیم که چگونه  **ویوهای ادمین** را در جوملا کامپوننت بیلدر (JCB).راه‌اندازی کنیم
ویوهای ادمین **اساس ساختار دیتابیس کامپوننت'‌ شما هستند** - هر ویوی ادمین با یک **جدول دیتابیس** متناظر است که نحوه ذخیره‌سازی و مدیریت داده‌های کامپوننت' شما را تعریف می‌کند.

Before this stage, you should already understand:
پیش از این مرحله، باید از قبل این موارد را بدانید:

* The [JCB Fields](./JCB-Fields.md) overview that explains how each field definition governs storage, rendering, and sharing
* مرور [JCB Fields](./JCB-Fields.md) که توضیح می‌دهد هر تعریف فیلد چگونه ذخیره‌سازی،، رندر و اشتراک‌گذاری را تعیین می‌کند
* **Field Types** and **Basic Fields** (previous tutorials)
* **انواع فیلد** و **فیلدهای پایه** (آموزش‌های قبلی)
* The **General Planning** structure of your component
* ساختار **برنامه‌ریزی کلی** کامپوننت شما

Admin Views bring those fields together to form the actual backend interface and logic of your component.
ویوهای ادمین این فیلدها را کنار هم قرار می‌دهند تا رابط و منطق واقعی بک‌اند کامپوننت شما را شکل دهند.

### What Are Admin Views?
### ویوهای ادمین چیستند?

Admin Views form the foundational interface layer of every JCB-built Joomla component. Each Admin View is tightly bound to a
database table and automatically generates the required **forms**, **models**, **controllers**, **list and edit views**, as well as
permission handling and field validation. Because Admin Views produce the entire CRUD stack, every JCB component must include at
least one Admin View to be considered valid and to compile correctly. They ensure your component stays aligned with Joomla's
native MVC architecture and provide a consistent administrative experience out-of-the-box.
ویوهای ادمین لایه رابط بنیادی هر کامپوننت جوملای ساخته‌شده با JCB هستند-. هر ویوی ادمین ارتباط نزدیکی با یک جدول
دیتابیس دارد و فرم‌های موردنیاز را به‌طور خودکار تولید می‌کند **فرم‌ها**، **مدل‌ها**، **کنترلرها**، **ویوهای لیست و ویرایش**، و همچنین
مدیریت مجوزها و اعتبارسنجی فیلدها. ازآنجاکه ویوهای ادمین کل پشته عملیات CRUD را تولید می‌کنند، هر کامپوننت JCB باید دست‌کم
یک ویوی ادمین داشته باشد تا معتبر محسوب شود و به‌درستی کامپایل شود. آن‌ها تضمین می‌کنند که کامپوننت شما با معماری بومی MVC جوملا's
هم‌راستا بماند و تجربه‌ای یکپارچه از ادمین را به‌صورت پیش‌فرض فراهم کند---.

### Why Are Admin Views Important?
### چرا ویوهای ادمین مهم هستند?

Admin Views serve as the data anchor for a component:
ویوهای ادمین به‌عنوان لنگر داده یک کامپوننت عمل می‌کنند:

* Link directly to Joomla database tables
* مستقیماً به جداول دیتابیس جوملا پیوند می‌خورند
* Automatically attach multiple fields while respecting their visibility and edit permissions
* چندین فیلد را به‌طور خودکار پیوست کنید و درعین‌حال دیدپذیری و مجوزهای ویرایش آن‌ها را رعایت کنید
* Enable subforms that reference other Admin Views for nested data structures
* زیر‌فرم‌هایی را فعال می‌کنند که برای ساختارهای داده تو‌در‌تو به ویوهای ادمین دیگر ارجاع می‌دهند
* Respect Joomla ACL per view **and** per field
* ACL جوملا را برای هر ویو **و** هر فیلد رعایت می‌کنند
* Remain reusable across multiple components thanks to namespace-aware compilation
* به‌لطف کامپایل آگاه از فضای نام در چندین کامپوننت قابل استفاده مجدد باقی می‌مانند-

This makes Admin Views the heart of every component, defining its schema, edit experience, and administrative backbone. Whereas
Custom Admin Views or Site Views focus on layout and rendering, Admin Views define the structural data definition and baseline logic.
این ویژگی ویوهای ادمین را به قلب هر کامپوننت تبدیل می‌کند، و ساختار داده،، تجربه ویرایش و ستون فقرات مدیریتی آن را تعریف می‌کند. درحالی‌که
ویوهای ادمین سفارشی یا ویوهای سایت بر لایه و رندر تمرکز دارند، ویوهای ادمین تعریف ساختاری داده و منطق پایه را مشخص می‌کنند.

### Versioning and Sharing Admin Views
### نسخه‌بندی و اشتراک‌گذاری ویوهای ادمین

When you need to update Admin Views in any JCB project you can:
وقتی در هر پروژه JCB نیاز به به‌روزرسانی ویوهای ادمین دارید می‌توانید:

1. Select the views you want to update inside JCB.
1. ویوهایی را که می‌خواهید به‌روزرسانی کنید داخل JCB انتخاب کنید.
2. Click **Reset** to pull the latest version from this repository.
2. برای دریافت آخرین نسخه از این مخزن روی **Reset** کلیک کنید.
3. Or **Fork** this repository and point your JCB instance to that fork if you need your own baseline.
3. یا اگر به نسخه پایه خودتان نیاز دارید این مخزن را **Fork** کنید و نمونه JCB خود را به آن فورک متصل کنید.

This workflow keeps shared Admin Views maintainable while giving you the flexibility to customise per project. Remember that Admin
Views are more than UI patterns—they are declarations of how your component manages data. Reviewing the shipped demo component is
an effective way to see best practices in action.
این گردش‌کار نگه‌داری ویوهای ادمین مشترک را آسان می‌کند و درعین‌حال انعطاف‌پذیری لازم برای سفارشی‌سازی در هر پروژه را در اختیار شما می‌گذارد. به‌یاد داشته باشید که ویوهای ادمین
صرفاً الگوهای رابط کاربری نیستند— بلکه نحوه مدیریت داده‌ها در کامپوننت شما را تعریف می‌کنند. بررسی کامپوننت نمایشی ارائه‌شده
روشی مؤثر برای مشاهده بهترین روش‌ها در عمل است.

---

## **2. Naming Conventions**
## **2. قراردادهای نام‌گذاری**

[00:00:35](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h00m35s)

Each Admin View in JCB uses three name identifiers:
هر ویوی ادمین در JCB از سه شناسهٔ نام استفاده می‌کند:

| Type            | Description                                | Example                          |
| --------------- | ------------------------------------------ | -------------------------------- |
| **Single Name** | Used for editing a single record           | `preacher`                       |
| **Plural Name** | Used for listing records                   | `preachers`                      |
| **System Name** | Unique name to differentiate similar views | `com_sermondistributor_preacher` |
| نوع            | توضیحات                                | مثال                          |
| --------------- | ------------------------------------------ | -------------------------------- |
| **نام مفرد** | برای ویرایش یک رکورد استفاده می‌شود           | `preacher`                       |
| **نام جمع** | برای فهرست‌کردن رکوردها استفاده می‌شود                   | `preachers`                      |
| **نام سیستمی** | نام منحصربه‌فرد برای متمایزکردن ویوهای مشابه | `com_sermondistributor_preacher` |

> **Tip:**
> If you create two components that both have a "preacher" Admin View, use the **System Name** to differentiate them (e.g., include the component name).
> **نکته:**
> اگر دو کامپوننت ایجاد می‌کنید که هر دو یک ویوی ادمین "preacher" دارند، از **System Name** برای متمایز کردن آن‌ها استفاده کنید (مثلاً..، نام کامپوننت را بگنجانید).

This naming system enables **version control** and allows you to reuse Admin Views across different components.
این سیستم نام‌گذاری امکان **کنترل نسخه** را فراهم می‌کند و به شما اجازه می‌دهد ویوهای ادمین را در کامپوننت‌های مختلف دوباره استفاده کنید.

---

## **3. Creating an Admin View**
## **3. ایجاد یک ویوی ادمین**

[00:02:49](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h02m49s)

1. In the JCB dashboard, go to **Admin Views** → **New**.
1. در داشبورد JCB، به **ویوهای ادمین** → **جدید** بروید.
2. Fill in the **Single Name** (e.g., `preacher`) and **Plural Name** (`preachers`).
2. **نام مفرد** (e.g.، `preacher`) را وارد کنید و **نام جمع** (`preachers`).
3. Optionally add a **Short Description** and **Full Description**.
3. در صورت تمایل یک **توضیح کوتاه** و **توضیح کامل** اضافه کنید.
4. Set the **Type**:
4. **نوع** را تنظیم کنید:

   * `Read/Write` → fields editable
   * `Read/Write` → فیلدهای قابل ویرایش
   * `Read Only` → view-only access
   * `Read Only` → دسترسی فقط به ویو-

> **Note:**
> Fields like **Modified By** are automatically updated and cannot be manually edited.
> **توجه:**
> فیلدهایی مانند **ویرایش‌شده توسط** به‌طور خودکار به‌روزرسانی می‌شوند و نمی‌توان آن‌ها را به‌صورت دستی ویرایش کرد.

---

## **4. Assigning View Icons**
## **4. اختصاص آیکون‌های ویو**

[00:04:16](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h04m16s)

Icons appear on the admin dashboard for each view.
آیکون‌ها در داشبورد ادمین برای هر ویو نمایش داده می‌شوند.

1. Hover over the icon field to see recommended dimensions.
1. برای دیدن ابعاد پیشنهادی نشانگر را روی فیلد آیکون نگه دارید.
2. Choose **Add Icon** or **Icon** → browse the `/images` folder.
2. **افزودن آیکون** یا **آیکون** → را انتخاب کنید تا پوشهٔ `/images` را مرور کنید.
3. Select an image that visually represents your view (e.g., category, preacher).
3. تصویری را انتخاب کنید که نمایانگر ویوی شما باشد (مثلاً..، دسته‌بندی، preacher).

> **Tip:**
> For consistent design, use matching icons across all related views (e.g., if categories apply to all entities, use the same icon for each).
> **نکته:**
> برای طراحی یکپارچه، از آیکون‌های همسان در همه ویوهای مرتبط استفاده کنید (مثلاً..، اگر دسته‌بندی‌ها برای همه موجودیت‌ها کاربرد دارند، برای هرکدام از یک آیکون یکسان استفاده کنید).

---

## **5. Permissions Setup**
## **5. تنظیم مجوزها**

[00:06:15](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h06m15s)

JCB integrates Joomla's Access Control List (ACL) but extends it with **granular, per-view permissions**.
JCB فهرست کنترل دسترسی جوملا' را ادغام می‌کند (ACL) اما آن را با مجوزهای **دانه‌بندی‌شده، برای هر-ویو گسترش می‌دهد**.

### Common Permission Types
### انواع رایج مجوز

| Permission                        | Description                           |
| --------------------------------- | ------------------------------------- |
| **core.edit** / **view.edit**     | Edit access (global or view-specific) |
| **core.create** / **view.create** | Allow new records                     |
| **core.delete** / **view.delete** | Allow deletion                        |
| **core.edit.state**               | Change publish/unpublish state        |
| **core.edit.own**                 | Edit only one's own records           |
| **core.access**                   | View-only access                      |
| **core.batch.use**                | Control access to batch operations    |
| مجوز                        | توضیحات                           |
| --------------------------------- | ------------------------------------- |
| **core.edit** / **view.edit**     | دسترسی ویرایش (سراسری یا-ویژه) |
| **core.create** / **view.create** | اجازه ایجاد رکوردهای جدید                     |
| **core.delete** / **view.delete** | اجازه حذف                        |
| **core.edit.state**               | تغییر وضعیت انتشار/لغو انتشار        |
| **core.edit.own**                 | فقط رکوردهای خود را ویرایش کنید's own records           |
| **core.access**                   | دسترسی فقط-مشاهده                      |
| **core.batch.use**                | کنترل دسترسی به عملیات دسته‌ای    |

**Core** = global setting (applies to all views)
**View** = specific setting (applies only to the given view)
تنظیم سراسری **Core** = (برای همهٔ ویوها اعمال می‌شود)
تنظیم اختصاصی **View** = (فقط برای ویوی مشخص‌شده اعمال می‌شود)

> **Best Practice:**
> Use **view-prefixed permissions** (`view.edit`, `view.delete`, etc.) for large components where each view has distinct rules.
> **روش برتر:**
> از مجوزهای دارای پیشوند **view-استفاده کنید** (`view.edit`، `view.delete`، و غیره.) برای کامپوننت‌های بزرگ که هر ویو قوانین جداگانه‌ای دارد.

Permissions can also target **individual fields** via the **Permission Switch** in the Field configuration.
همچنین می‌توانید مجوزها را از طریق **کلید مجوز** در پیکربندی فیلد به **فیلدهای مجزا** اختصاص دهید.

---

## **6. Tabs**
## **6. زبانه‌ها**

[00:19:26](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h19m26s)

Tabs organize fields in the backend form layout.
زبانه‌ها فیلدها را در لایهٔ فرم بخش مدیریت سازمان‌دهی می‌کنند.

* **Automatically Created Tabs:**
* **زبانه‌های ایجادشده به‌صورت خودکار:**

  * *Publishing* (default system fields)
  * *انتشار* (فیلدهای پیش‌فرض سیستم)
  * *Permissions* (if permissions are enabled)
  * *مجوزها* (اگر مجوزها فعال باشند)

* **Custom Tabs:**
  You can create tabs like *Details*, *Sermons*, *Settings*, etc.
* **تب‌های سفارشی:**
  می‌توانید تب‌هایی مانند *Details*، *Sermons*، *Settings*، و غیره. ایجاد کنید

Each field must specify its **Tab Number** (1, 2, 3, etc.) in the field settings.
JCB will place the field inside the corresponding tab.
هر فیلد باید **شماره تب** (1, 2, 3, و غیره.) را در تنظیمات فیلد مشخص کند.
JCB فیلد را در تب مربوطه قرار می‌دهد.

---

## **7. Linked Views**
## **7. ویوهای پیوندی**

[00:20:53](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h20m53s)

Linked Views connect two Admin Views (parent-child relationship).
Example: *Preacher → Sermons.*
ویوهای پیوندی دو ویوی مدیریتی را به هم متصل می‌کنند (رابطهٔ والد-فرزند).
مثال: *واعظ → مواعظ.*

### Steps to Create a Linked View
### مراحل ایجاد یک ویوی پیوندی

1. In the **Parent View** (`preacher`), open the **Linked Views** tab.
1. در **ویوی والد** (`preacher`)، زبانهٔ **ویوهای پیوندی** را باز کنید.
2. Select the **Child View** (`sermons`).
2. **ویوی فرزند** را انتخاب کنید (`sermons`).
3. Set:
3. تنظیم کنید:

   * **Tab** (e.g., Sermons tab)
   * **تب** (e.g.، تب Sermons)
   * **Parent Key** → `id` (from parent)
   * **کلید والد** → `id` (از والد)
   * **Child Key** → related field (e.g., `preacher`)
   * **کلید فرزند** → فیلد مرتبط (e.g.، `preacher`)
4. Enable **Add New Button** if you want to allow new child entries from within the parent view.
4. اگر می‌خواهید افزودن ورودی‌های فرزند جدید را از داخل ویوی والد مجاز کنید **دکمه افزودن جدید** را فعال کنید.

> **Tip:**
> Make sure the database relationships match - the child table should store the parent's ID.
> **نکته:**
> مطمئن شوید روابط دیتابیس با این مطابقت دارند - جدول فرزند باید شناسه's جدول والد را ذخیره کند.

---

## **8. Field Configuration**
## **8. پیکربندی فیلد**

[00:32:30](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h32m30s)

Once the view is created, assign fields to it:
پس از ایجاد ویو، فیلدها را به آن اختصاص دهید:

1. Go to **Fields** tab in the Admin View.
1. به زبانهٔ **فیلدها** در ویوی مدیریتی بروید.
2. Use the search bar to find your field.
2. از نوار جست‌وجو برای یافتن فیلد خود استفاده کنید.
3. Configure options:
3. گزینه‌ها را پیکربندی کنید:

   * **Show in Admin List** - display in list view
   * **نمایش در فهرست ادمین** - نمایش در ویوی لیست
   * **Order** - display position
   * **ترتیب** - موقعیت نمایش
   * **Sortable / Searchable / Filterable / Clickable** - enable these features
   * **قابل مرتب‌سازی / قابل جست‌وجو / قابل فیلتر / قابل کلیک** - این قابلیت‌ها را فعال کنید

> **Example:**
> The *Name* field can be made **clickable**, opening the edit view directly.
> **مثال:**
> فیلد *Name* را می‌توان به‌گونه‌ای تنظیم کرد که **قابل‌کلیک**، مستقیماً ویوی ویرایش را باز کند.

> **Joomla Integration Tip:**
> Always include a **Title** and **Alias** field for frontend-ready views (important for SEO, history, and tags).
> **نکته یکپارچه‌سازی جوملا:**
> همیشه یک فیلد **Title** و **Alias** برای ویوهای آماده‌- فرانت‌اند در نظر بگیرید (برای سئو مهم است، تاریخچه، و برچسب‌ها).

---

## **9. Field Alignment**
## **9. تراز فیلد**

[00:37:54](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h37m54s)

Control where a field appears in the edit form:
کنترل کنید که فیلد در کجای فرم ویرایش ظاهر شود:

| Position                | Description                    |
| ----------------------- | ------------------------------ |
| Right / Left **in** tab | Inside the current tab         |
| Right / Left **of** tab | Outside tab area               |
| **Above** tab           | Always visible at top          |
| **Below** tab           | Appears below all tabs         |
| **Full width**          | Spans across full layout width |
| موقعیت                | توضیحات                    |
| ----------------------- | ------------------------------ |
| راست / چپ **درون** زبانه | درون زبانه فعلی         |
| راست / چپ **بیرون از** زبانه | خارج از محدوده زبانه               |
| **بالای** زبانه           | همیشه در بالا قابل مشاهده است          |
| **پایین** زبانه           | زیر همه زبانه‌ها ظاهر می‌شود         |
| **تمام‌عرض**          | تمام عرض لایه را می‌پوشاند |

Full-width fields appear below left and right sections.
You can also **add permission controls** to individual fields.
فیلدهای تمام‌عرض زیر بخش‌های چپ و راست نمایش داده می‌شوند-.
همچنین می‌توانید **کنترل‌های دسترسی** را به فیلدهای جداگانه اضافه کنید.

---

## **10. Field Titles and Aliases**
## **10. عنوان‌ها و نام‌های مستعار فیلدها**

[00:41:39](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h41m39s)

* Each view should have **only one Title** and **one Alias**.
* هر ویو باید **فقط یک Title** و **یک Alias** داشته باشد.
* The system ignores duplicates.
* سیستم موارد تکراری را نادیده می‌گیرد.
* Set **Filter**, **Sortable**, and **Clickable** options as needed.
* در صورت نیاز گزینه‌های **فیلتر**، **مرتب‌سازی**، و **قابل‌کلیک** را تنظیم کنید.

---

## **11. Conditional Fields**
## **11. فیلدهای شرطی**

[00:43:47](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h43m47s)

Conditions define when a field should appear based on the values of others.
شرط‌ها مشخص می‌کنند که یک فیلد بر اساس مقادیر فیلدهای دیگر چه زمانی باید ظاهر شود.

### Example:
### مثال:

> Show *Custom Script* field only when *Add JavaScript* = Yes.
> فیلد *Custom Script* را فقط زمانی نمایش دهید که *Add JavaScript* = بله باشد.

Use:
استفاده کنید از:

* **Target Field:** the field to show/hide
* **فیلد هدف:** فیلدی که باید نمایش داده/پنهان شود
* **Action:** `Show` or `Hide`
* **عمل:** `Show` یا `Hide`
* **Condition Field:** controlling field
* **فیلد شرط:** فیلد کنترل‌کننده
* **Value:** trigger value
* **مقدار:** مقدار راه‌انداز

This system extends Joomla's basic "ShowOn" logic and compiles into custom JavaScript automatically.
این سیستم منطق پایهٔ 'جوملا"ShowOn" را گسترش می‌دهد و به‌طور خودکار آن را به جاوااسکریپت سفارشی کامپایل می‌کند.

---

## **12. Isolate and Chain**
## **12. جداسازی و زنجیره‌سازی**

[00:45:55](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=00h45m55s)

Used when **multiple conditions** must be true.
زمانی استفاده می‌شود که **چندین شرط** باید برقرار باشند.

* **Isolate** - separate conditions (only one triggers)
* **جدا‌سازی** - شرایط را جدا کنید (فقط یکی فعال می‌شود)
* **Chain** - all conditions must be true
* **زنجیره‌ای** - همه شرایط باید برقرار باشند

> **Example:**
> Show "Dropbox Auto Note" only if:
>
> * Source = Dropbox
> * Built Option = Automatic
> **مثال:**
> نمایش "یادداشت خودکار Dropbox" فقط در صورتی که:
>
> * منبع = Dropbox
> * گزینهٔ ساخته‌شده = خودکار

JCB's compiler generates all necessary JavaScript logic automatically.
کامپایلر JCB' به‌طور خودکار تمام منطق لازم جاوااسکریپت را تولید می‌کند.

---

## **13. Adding Custom Code (CSS, JS, AJAX, PHP)**
## **13. افزودن کد سفارشی (CSS، JS، AJAX، PHP)**

[01:00:18](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=01h00m18s)

You can insert **custom scripts** directly within your Admin View:
می‌توانید **اسکریپت‌های سفارشی** را مستقیماً در ویوی ادمین خود درج کنید:

### CSS

Add custom CSS for:
افزودن CSS سفارشی برای:

* **Single (Edit)** view
* ویوی **تکی (ویرایش)**
* **List** view
* ویوی **لیست**

### JavaScript
### جاوااسکریپت

Choose between:
یکی را انتخاب کنید:

* **File inclusion** (adds to JS file)
* **گنجاندن فایل** (به فایل JS اضافه می‌شود)
* **Footer inclusion** (inline script block)
* **گنجاندن در فوتر** (بلوک اسکریپت درون‌خطی)

### AJAX Integration
### یکپارچه‌سازی AJAX

[01:01:48](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=01h01m48s)

JCB generates an `ajax.json.php` controller and `ajax` model automatically.
JCB به‌طور خودکار یک کنترلر `ajax.json.php` و مدل `ajax` تولید می‌کند.

1. Define your **AJAX task** and **method** (public).
1. **وظیفه AJAX** و **متد** (عمومی) خود را تعریف کنید.
2. Add input values like `view`, `type`, or `user`.
2. مقادیر ورودی مانند `view`، `type`، یا `user` را اضافه کنید.
3. Use `checkDropboxListing` (from the tutorial) as a working example.
3. از `checkDropboxListing` (از آموزش) به‌عنوان نمونه‌ای کاربردی استفاده کنید.

AJAX logic ensures secure token validation and can run global events such as updating lists or external data.
منطق AJAX اعتبارسنجی امن توکن را تضمین می‌کند و می‌تواند رویدادهای سراسری مانند به‌روزرسانی فهرست‌ها یا داده‌های خارجی را اجرا کند.

---

## **14. PHP Hook Methods**
## **14. متدهای هوک PHP**

[01:10:41](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=01h10m41s)

You can inject PHP code in these model/controller methods:
می‌توانید کد PHP را در این متدهای مدل/کنترلر تزریق کنید:

| Method                       | Purpose                                |
| ---------------------------- | -------------------------------------- |
| `getItem()`                  | Modify fetched data before rendering   |
| `save()`                     | Run custom code before save            |
| `postSaveHook()`             | Run code after save (controller-level) |
| `batchCopy()`, `batchMove()` | Customize batch operations             |
| متد                       | کاربرد                                |
| ---------------------------- | -------------------------------------- |
| `getItem()`                  | تغییر داده‌های واکشی‌شده پیش از رندر   |
| `save()`                     | اجرای کد سفارشی پیش از ذخیره            |
| `postSaveHook()`             | اجرای کد پس از ذخیره (سطح کنترلر-) |
| `batchCopy()`، `batchMove()` | سفارشی‌سازی عملیات دسته‌ای             |

> **Tip:**
> Write your logic inside the PHP block and use `parent::save($data)` after your modifications.
> **نکته:**
> منطق خود را درون بلوک PHP بنویسید و پس از تغییرات خود از `parent::save($data)` استفاده کنید.

---

## **15. MySQL Dump Test Data**
## **15. داده‌های آزمایشی تخلیه MySQL**

[01:15:06](https://www.youtube.com/watch?v=CdSKSCTzmRA&t=01h15m06s)

JCB can **generate test data dumps** to preload your component with sample records.
JCB می‌تواند **تخلیه‌های داده آزمایشی را تولید کند** تا کامپوننت شما را با رکوردهای نمونه از پیش بارگذاری کند.

1. Go to the **MySQL Dumps** tab.
1. به زبانه **تخلیه‌های MySQL** بروید.
2. Select the table to dump (e.g., `sermon`).
2. جدول موردنظر برای تخلیه را انتخاب کنید (مثلاً..، `sermon`).
3. Click **Export** → generates SQL structure and inserts.
3. روی **Export** → کلیک کنید تا ساختار SQL و دستورهای درج تولید شوند.
4. Replace table prefixes (`cb_` → `#__`) for Joomla compatibility.
4. پیشوندهای جدول (`cb_` → `#__`) را برای سازگاری با جوملا جایگزین کنید.
5. Save to your component for reuse during reinstallation.
5. برای استفادهٔ مجدد هنگام نصب دوباره آن را در کامپوننت خود ذخیره کنید.

> **Benefit:**
> Saves time during testing since you can reinstall your component with demo data preloaded.
> **مزیت:**
> زمان آزمایش را کاهش می‌دهد زیرا می‌توانید کامپوننت خود را با داده‌های نمایشی از پیش بارگذاری‌شده دوباره نصب کنید.

---
