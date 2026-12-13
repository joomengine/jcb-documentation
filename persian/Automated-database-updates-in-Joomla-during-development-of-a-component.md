# Automated Database Updates in Joomla During Component Development
# به‌روزرسانی‌های خودکار دیتابیس در جوملا هنگام توسعهٔ کامپوننت

## Overview
## مرور

**Timestamps from transcript included for reference**
**مهرهای زمانی رونوشت برای ارجاع گنجانده شده‌اند**

Joomla Component Builder (JCB) automates database table creation and updates during component development by adhering to Joomla's native SQL file conventions. This automation ensures that your component stays synchronized with database changes-whether you're adding new views, creating new fields, or restructuring existing ones.
جوملا کامپوننت بیلدر (JCB) JCB ایجاد و به‌روزرسانی جدول‌های دیتابیس را هنگام توسعه کامپوننت با پیروی از قراردادهای بومی فایل SQL جوملا' خودکار می‌کند. این خودکارسازی تضمین می‌کند که کامپوننت شما با تغییرات دیتابیس همگام بماند- چه در حال افزودن ویوهای جدید' باشید،، چه فیلدهای جدید ایجاد کنید یا ساختار موارد موجود را تغییر دهید.

[00:00:00](https://www.youtube.com/watch?v=zN2M15fzf_M)

When you compile a JCB component, such as **Sermon Distributor**, JCB generates a file structure consistent with Joomla standards. Inside the compiled component (`com_sermondistributor`), navigate to:
هنگام کامپایل یک کامپوننت JCB، مانند **Sermon Distributor**، JCB ساختار فایلی سازگار با استانداردهای جوملا ایجاد می‌کند. در کامپوننت کامپایل‌شده (`com_sermondistributor`)، به این مسیر بروید:

```
admin/sql/
```

Here, you'll find the **install.mysql.utf8.sql** file-Joomla's standard script for creating the initial database tables during installation.
اینجا، شما'll فایل **install.mysql.utf8.sql** استاندارد-جوملا' را برای ایجاد جدول‌های اولیه دیتابیس هنگام نصب پیدا می‌کنید.

---

## Understanding Joomla's SQL Behavior
## درک رفتار SQL جوملا'

[00:01:17](https://www.youtube.com/watch?v=zN2M15fzf_M)

* The `install.mysql.utf8.sql` file runs **only once**-on the first installation.
* فایل `install.mysql.utf8.sql` **فقط یک‌بار** اجرا می‌شود-در نخستین نصب.
* Even if you modify or add new data later, Joomla will **not re-run** this file.
* حتی اگر بعداً داده‌های جدیدی را تغییر دهید یا اضافه کنید، جوملا **این فایل را دوباره اجرا-نمی‌کند** .
* JCB automatically keeps this file updated with any new views (tables) or fields (columns) you add.
* JCB این فایل را به‌طور خودکار با هر ویوی جدید (جدول) یا فیلد (ستون) که اضافه می‌کنید به‌روز نگه می‌دارد.
* However, these updates only matter for **new installations**, not for sites where the component is already installed.
* بااین‌حال، این به‌روزرسانی‌ها فقط برای **نصب‌های جدید** اهمیت دارند، نه برای سایت‌هایی که کامپوننت از قبل روی آن‌ها نصب شده است.

For existing installations, Joomla uses **update SQL files** located in the `updates` folder.
برای نصب‌های موجود، جوملا از **فایل‌های SQL به‌روزرسانی** موجود در پوشه `updates` استفاده می‌کند.

---

## How JCB Handles Updates
## JCB چگونه به‌روزرسانی‌ها را مدیریت می‌کند

[00:02:44](https://www.youtube.com/watch?v=zN2M15fzf_M)

1. **Install the Component**
   Install your component to initialize the database schema.
1. **کامپوننت را نصب کنید**
   کامپوننت خود را نصب کنید تا طرح‌واره دیتابیس مقداردهی اولیه شود.

2. **Add a New Field**
   Example: In the Admin View "Sermon," add a field named **Mobile Phone** in the fourth position (left tab).
2. **افزودن یک فیلد جدید**
   مثال: در ویوی مدیریتی "Sermon،" فیلدی با نام **تلفن همراه** را در جایگاه چهارم (زبانهٔ سمت چپ) اضافه کنید.

3. **Add a New View (Optional)**
   You can add an entirely new view at this stage.
   JCB will detect **both changes** (the new field and the new view) and prepare an **SQL update file** that includes both.
3. **یک ویوی جدید اضافه کنید (اختیاری)**
   در این مرحله می‌توانید یک ویوی کاملاً جدید اضافه کنید.
   JCB **هر دو تغییر** (فیلد جدید و ویوی جدید) را تشخیص می‌دهد و یک **فایل SQL به‌روزرسانی** آماده می‌کند که هر دو را شامل می‌شود.

[00:03:34](https://www.youtube.com/watch?v=zN2M15fzf_M)

4. **Compile the Component**
   After saving your changes, run the **compiler** again.
   JCB automatically increments the component version-e.g., from `2.0.0` to `2.0.1`-and generates a new SQL update file.
4. **کامپوننت را کامپایل کنید**
   پس از ذخیره تغییرات، دوباره **کامپایلر** را اجرا کنید.
   JCB به‌طور خودکار نسخهٔ کامپوننت را افزایش می‌دهد-مثلاً..، از `2.0.0` به `2.0.1`-و یک فایل به‌روزرسانی SQL جدید ایجاد می‌کند.

5. **Check the Generated Files**
   Extract your compiled component and open:
5. **فایل‌های تولیدشده را بررسی کنید**
   کامپوننت کامپایل‌شده خود را استخراج کنید و این مسیر را باز کنید:

   ```
   admin/sql/updates/
   ```

   You'll find the new versioned SQL update file, e.g. `2.0.1.sql`.
   فایل به‌روزرسانی SQL نسخه‌بندی‌شدهٔ جدید را پیدا خواهید کرد'll، e.g. `2.0.1.sql`.

---

## Inside the Update File
## درون فایل به‌روزرسانی

[00:04:53](https://www.youtube.com/watch?v=zN2M15fzf_M)

Each new update file may contain:
هر فایل به‌روزرسانی جدید ممکن است شامل موارد زیر باشد:

* SQL statements to **add new fields** to existing tables.
* دستورهای SQL برای **افزودن فیلدهای جدید** به جدول‌های موجود.
* SQL statements to **create new tables**.
* دستورهای SQL برای **ایجاد جدول‌های جدید**.

For example:
برای مثال:

```sql
ALTER TABLE `#__sermondistributor_sermon` ADD `mobile` VARCHAR(255) NOT NULL;
CREATE TABLE `#__sermondistributor_look` (...);
```

When you install this updated component:
وقتی این کامپوننت به‌روزشده را نصب می‌کنید:

* The **Mobile** field appears in the `Sermon` table.
* فیلد **Mobile** در جدول `Sermon` ظاهر می‌شود.
* The **Look** table is newly created.
* جدول **Look** به‌تازگی ایجاد می‌شود.

---

## Version Management
## مدیریت نسخه

[00:06:09](https://www.youtube.com/watch?v=zN2M15fzf_M)

JCB automatically increments the component version with every compile that includes database changes. Inside JCB:
JCB با هر کامپایلی که شامل تغییرات دیتابیس باشد نسخهٔ کامپوننت را به‌طور خودکار افزایش می‌دهد. در JCB:

* Open your component's **Updates** area.
* بخش به‌روزرسانی'های **Updates** کامپوننت خود را باز کنید.
* You'll see versioned entries with corresponding SQL changes.
* ورودی‌های نسخه‌بندی‌شده را همراه با تغییرات SQL متناظر خواهید دید'.
* Update the **update server URL** manually, as it cannot be dynamically determined.
* **URL سرور به‌روزرسانی** را به‌صورت دستی به‌روزرسانی کنید، زیرا امکان تعیین پویای آن وجود ندارد.

This URL is referenced in the component's **update server XML** file, ensuring Joomla can fetch updates properly.
این URL در فایل XML سرور به‌روزرسانی کامپوننت's **update server XML** file، ارجاع داده شده است تا اطمینان حاصل شود که جوملا می‌تواند به‌روزرسانی‌ها را به‌درستی دریافت کند.

---

## Workflow for Reliable Database Updates
## گردش‌کار به‌روزرسانی مطمئن دیتابیس

1. **Make a change** (new field, view, or relationship).
1. **تغییری ایجاد کنید** (فیلد،، ویو یا رابطهٔ جدید).
2. **Save & Close** the affected item.
2. **ذخیره کنید & بستن** آیتم تحت‌تأثیر را.
3. **Compile the component** to trigger version increment.
3. **کامپوننت را کامپایل کنید** تا افزایش نسخه انجام شود.
4. **Install or update** the component in Joomla.
4. کامپوننت را در جوملا **نصب یا به‌روزرسانی کنید**.
5. **Verify database changes** in phpMyAdmin or another DB tool.
5. **تغییرات دیتابیس را بررسی کنید** در phpMyAdmin یا ابزار دیگری برای دیتابیس.

---

## When JCB's Automation May Not Work as Expected
## وقتی خودکارسازی JCB' ممکن است آن‌طور که انتظار می‌رود کار نکند

[00:07:24](https://www.youtube.com/watch?v=zN2M15fzf_M)

One known scenario involves **importing or exporting** components between JCB instances.
یکی از سناریوهای شناخته‌شده شامل **درون‌ریزی یا برون‌بری** کامپوننت‌ها بین نمونه‌های JCB است.

When you import a component:
وقتی یک کامپوننت را درون‌ریزی می‌کنید:

* JCB recreates all structural data but **does not restore the component's change history** or **asset IDs**.
* JCB همهٔ داده‌های ساختاری را دوباره ایجاد می‌کند اما **تاریخچهٔ تغییرات' کامپوننت** یا **شناسه‌های دارایی**. را بازیابی نمی‌کند
* Without this history, JCB cannot detect what has changed, so it won't generate proper SQL updates.
* بدون این تاریخچه،، JCB نمی‌تواند تشخیص دهد چه چیزی تغییر کرده است بنابراین به‌روزرسانی‌های SQL مناسب را تولید نخواهد کرد'.

---

## Restoring History After Import
## بازیابی تاریخچه پس از درون‌ریزی

[00:08:02](https://www.youtube.com/watch?v=zN2M15fzf_M)

To re-establish change tracking:
برای برقراری دوباره- ردیابی تغییرات:

1. Open each **Admin View** and click **Save & Close**.
1. هر **ویوی مدیریتی** را باز کنید و روی **ذخیره کنید & بستن**. کلیک کنید
2. Open each **Field** in the view and **Save** it again.
2. هر **فیلد** را در ویو باز کنید و دوباره آن را **ذخیره** کنید.

Doing this creates baseline history entries in JCB.
From that point, JCB can detect subsequent changes properly.
با این کار ورودی‌های پایهٔ تاریخچه در JCB ایجاد می‌شوند.
از آن نقطه به بعد، JCB می‌تواند تغییرات بعدی را به‌درستی تشخیص دهد.

[00:08:36](https://www.youtube.com/watch?v=zN2M15fzf_M)

After saving:
پس از ذخیره‌سازی:

* Compile the component.
* کامپوننت را کامپایل کنید.
* Begin making new changes as usual.
* مثل همیشه شروع به ایجاد تغییرات جدید کنید.

This ensures the component's lifecycle and database updates behave naturally again.
این کار تضمین می‌کند که چرخهٔ عمر کامپوننت' و به‌روزرسانی‌های دیتابیس دوباره به‌طور طبیعی عمل کنند.

---

## Best Practices
## بهترین روش‌ها

* **Always save** after editing views or fields before compiling.
* **همیشه ذخیره کنید** بعد از ویرایش ویوها یا فیلدها و پیش از کامپایل.
* **Do not skip** saving after import; it's essential for version tracking.
* **از** ذخیره پس از واردسازی صرف‌نظر نکنید; این' برای ردیابی نسخه ضروری است.
* **Review the SQL updates folder** after each compile to verify new files.
* **پوشه به‌روزرسانی‌های SQL را بررسی کنید** بعد از هر کامپایل تا فایل‌های جدید را تأیید کنید.
* **Use clear versioning** (e.g., 1.0.0 → 1.0.1 → 1.1.0) to maintain update clarity.
* **از نسخه‌بندی واضح استفاده کنید** (مثلاً..، 1.0.0 → 1.0.1 → 1.1.0) تا شفافیت به‌روزرسانی حفظ شود.
* **Keep backups** of your component and database before major updates.
* پیش از به‌روزرسانی‌های عمده **از کامپوننت و دیتابیس خود نسخهٔ پشتیبان تهیه کنید**.

---

## Conclusion
## نتیجه‌گیری

[00:09:51](https://www.youtube.com/watch?v=zN2M15fzf_M)

JCB's integration with Joomla's SQL update convention ensures that database structures evolve smoothly as your component grows.
By following proper save-compile-update workflows, you can maintain robust, version-aware, and auto-updating components without manual SQL management.
یکپارچگی JCB' با قرارداد به‌روزرسانی SQL جوملا' تضمین می‌کند که ساختارهای دیتابیس با رشد کامپوننت شما به‌صورت روان تکامل پیدا کنند.
با پیروی از گردش‌کارهای مناسب ذخیره-کامپایل-به‌روزرسانی،، می‌توانید کامپوننت‌هایی پایدار آگاه از نسخه- و با به‌روزرسانی خودکار، ایجاد کنید بدون آنکه مدیریت دستی SQL لازم باشد-.

[00:10:16](https://www.youtube.com/watch?v=zN2M15fzf_M)

This automated process streamlines Joomla component development, minimizing errors and aligning perfectly with Joomla's standard database update behavior.
این فرایند خودکار، توسعهٔ کامپوننت جوملا را ساده می‌کند خطاها را به حداقل می‌رساند و کاملاً با رفتار استاندارد به‌روزرسانی دیتابیس جوملا هماهنگ است'.

---
