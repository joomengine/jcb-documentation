# **General Planning: Joomla Component Builder**
# **برنامه‌ریزی کلی: جوملا کامپوننت بیلدر**

### Video Reference
### مرجع ویدئویی

[Watch Tutorial on YouTube](https://www.youtube.com/watch?v=gEgwiVNj6N0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
[تماشای آموزش در YouTube](https://www.youtube.com/watch?v=gEgwiVNj6N0&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)

---

## **1. Be Prepared to Build Components**
## **1. برای ساخت کامپوننت‌ها آماده باشید**

[00:00:00](https://youtu.be/gEgwiVNj6N0?t=0)

Before building with Joomla Component Builder (JCB), preparation is key. You should:
پیش از ساخت با جوملا کامپوننت بیلدر (JCB)، آماده‌سازی کلیدی است. باید:

* Understand **what your component will do**.
* بدانید **کامپوننت شما چه کاری انجام خواهد داد**.
* Plan the **database structure** you want to set up.
* **ساختار دیتابیس** موردنظر برای راه‌اندازی را برنامه‌ریزی کنید.
* Know how your tables and fields will **map to each other**.
* بدانید جدول‌ها و فیلدهایتان چگونه **به یکدیگر نگاشت می‌شوند**.

Revisit the [JCB Fields overview](./JCB-Fields.md) before you start modelling—its breakdown of schema, rendering, validation, and repository workflows will help you translate requirements into reusable field definitions.
پیش از شروع مدل‌سازی [مرور فیلدهای JCB](./JCB-Fields.md) را دوباره بخوانید شرح آن از طرح‌واره رندر اعتبارسنجی و گردش‌کارهای مخزن به شما کمک می‌کند نیازمندی‌ها را به تعریف‌های فیلد قابل‌استفادهٔ مجدد تبدیل کنید—،،،.

> **Tip:** A clear data map will help you define views, relationships, and field connections correctly in JCB.
> **نکته:** یک نقشهٔ دادهٔ روشن به شما کمک می‌کند ویوها،، روابط و اتصال‌های فیلد را به‌درستی در JCB تعریف کنید.

If you are new to database design, review basic **table relationships** (one-to-many, many-to-many) to ensure your component logic aligns with Joomla's MVC structure.
اگر با طراحی دیتابیس آشنایی ندارید، روابط پایهٔ **جدول** را مرور کنید (یک-به-چند، چند-به-چند) تا مطمئن شوید منطق کامپوننت شما با ساختار MVC جوملا' هم‌راستا است.

---

## **2. Using Demo Components as Learning Tools**
## **2. استفاده از کامپوننت‌های نمایشی به‌عنوان ابزارهای یادگیری**

[00:00:49](https://youtu.be/gEgwiVNj6N0?t=49)


This tutorial uses **Sermon Distributor**, a demo component, to illustrate the building process.
By studying it, you'll learn:
این آموزش از **Sermon Distributor**،، یک کامپوننت نمایشی برای نشان‌دادن فرایند ساخت استفاده می‌کند.
با بررسی آن، 'یاد می‌گیرید:

* How **backend views** connect to the database.
* ویوهای **بک‌اند** چگونه به دیتابیس متصل می‌شوند.
* How naming and structuring components affects consistency.
* نام‌گذاری و ساختاربندی کامپوننت‌ها چگونه بر یکپارچگی تأثیر می‌گذارد.

Each backend view in Joomla is **tightly bound to its database table**. Plan accordingly.
هر ویوی بک‌اند در جوملا **به‌شدت به جدول دیتابیس خود وابسته است**. متناسب با آن برنامه‌ریزی کنید.

---

## **3. Understanding the Purpose of Conventions**
## **3. درک هدف قراردادها**

[00:01:40](https://youtu.be/gEgwiVNj6N0?t=100)


JCB allows flexibility but follows established **implementation conventions** for a reason:
JCB انعطاف‌پذیری را ممکن می‌کند اما پیروی از **قراردادهای پیاده‌سازی** تثبیت‌شده دلیلی دارد:

* These ensure smooth integration with Joomla's MVC system.
* این موارد ادغام روان با سیستم MVC جوملا' را تضمین می‌کنند.
* Breaking conventions may lead to issues or the need to rebuild sections later.
* نادیده‌گرفتن قراردادها ممکن است به مشکل یا نیاز به بازسازی بخش‌ها در آینده منجر شود.

> **Recommendation:** Follow JCB's default naming and structure conventions unless you fully understand their implications.
> **پیشنهاد:** از قراردادهای نام‌گذاری و ساختار پیش‌فرض JCB پیروی کنید' مگر آنکه پیامدهای آن‌ها را کاملاً درک کرده باشید.

---

## **4. Backend Views and Database Connections**
## **4. ویوهای بک‌اند و اتصال‌های دیتابیس**

[00:02:16](https://youtu.be/gEgwiVNj6N0?t=136)


Backend views form the **core link** to your database tables.
For example, in *Sermon Distributor*:
ویوهای بک‌اند پیوند **اصلی** به جدول‌های دیتابیس شما هستند.
برای مثال، در *Sermon Distributor*:

* A **list view** shows multiple sermons.
* یک **ویوی لیست** چندین موعظه را نمایش می‌دهد.
* An **edit view** allows editing of individual sermons.
* یک **ویوی ویرایش** امکان ویرایش موعظه‌های منفرد را فراهم می‌کند.

Both share the same database table but represent different entry points.
هر دو از یک جدول دیتابیس استفاده می‌کنند اما نقاط ورود متفاوتی را نشان می‌دهند.

> The backend connects to and manages the database; the frontend presents data dynamically.
> بک‌اند به دیتابیس متصل می‌شود و آن را مدیریت می‌کند; فرانت‌اند داده‌ها را به‌شکل پویا ارائه می‌دهد.

---

## **5. Dynamic Get and Data Relationships**
## **5. Dynamic Get و روابط داده**

[00:04:44](https://youtu.be/gEgwiVNj6N0?t=284)


The **Dynamic Get** feature is central to data handling in JCB. It:
قابلیت **Dynamic Get** در مدیریت داده‌ها در JCB نقش محوری دارد. این قابلیت:

* Connects backend and site views.
* ویوهای بک‌اند و سایت را به هم متصل می‌کند.
* Retrieves and maps data models from database fields.
* مدل‌های داده را از فیلدهای دیتابیس بازیابی و نگاشت می‌کند.
* Can be reused in multiple contexts.
* می‌تواند در زمینه‌های مختلف دوباره استفاده شود.

Think of it as a bridge between database structure and your component's dynamic output.
آن را پلی میان ساختار دیتابیس و خروجی پویا‌ی کامپوننت خود' در نظر بگیرید.

---

## **6. Mapping Views to Database Tables**
## **6. نگاشت ویوها به جدول‌های دیتابیس**

[00:05:40](https://youtu.be/gEgwiVNj6N0?t=340)


Backend views in JCB **map directly to the database**.
Each field defined in JCB corresponds to a column in the database.
This direct mapping ensures Joomla's controllers, models, and classes behave correctly.
ویوهای بک‌اند در JCB **مستقیماً به دیتابیس نگاشت می‌شوند**.
هر فیلدی که در JCB تعریف می‌شود متناظر با یک ستون در دیتابیس است.
این نگاشت مستقیم تضمین می‌کند کنترلرها'، مدل‌ها، و کلاس‌های جوملا به‌درستی کار کنند.

If you require data from external or third-party tables, JCB offers **Custom Backend Views** that act more dynamically, similar to frontend views.
اگر به داده‌های جدول‌های خارجی یا متعلق به شخص ثالث- نیاز دارید، JCB **ویوهای بک‌اند سفارشی** ارائه می‌دهد که پویاتر عمل می‌کنند، و شبیه ویوهای فرانت‌اند هستند.

> **Example Use Case:** Creating a dashboard or report view that aggregates data from multiple tables.
> **نمونه مورد استفاده:** ایجاد یک ویوی داشبورد یا گزارش که داده‌های چندین جدول را تجمیع می‌کند.

---

## **7. Using Dynamic Get for Combined Data**
## **7. استفاده از Dynamic Get برای داده‌های ترکیبی**

[00:09:19](https://youtu.be/gEgwiVNj6N0?t=559)


You can create a **custom backend view** that uses the *Dynamic Get* feature to pull data from multiple related tables (e.g., sermons, preachers, series, and downloads).
می‌توانید یک **ویوی سفارشی در بخش مدیریت** ایجاد کنید که از قابلیت *Dynamic Get* برای دریافت داده‌ها از چندین جدول مرتبط استفاده می‌کند (e.g.، موعظه‌ها، واعظان، مجموعه‌ها، و دانلودها).

A practical example is creating an *Analysis* view to:
یک نمونهٔ کاربردی ایجاد ویوی *تحلیل* برای موارد زیر است:

* Combine data across multiple tables.
* ترکیب داده‌ها از چندین جدول.
* Model and present data dynamically in charts or lists.
* مدل‌سازی و نمایش پویای داده‌ها در نمودارها یا فهرست‌ها.

---

## **8. Structuring Fields and Data Mapping**
## **8. ساختاربندی فیلدها و نگاشت داده‌ها**

[00:13:05](https://youtu.be/gEgwiVNj6N0?t=785)


Before you start, **map out your fields**:
پیش از شروع، **فیلدهای خود را ترسیم کنید**:

* Sermons → name, preacher, series, files
* موعظه‌ها → نام، واعظ، مجموعه، فایل‌ها
* Preachers → name, email, description, website
* واعظان → نام، ایمیل، توضیحات، وب‌سایت
* Series → name, description, statistics
* مجموعه‌ها → نام، توضیحات، آمار
* Files → filename, counter, sermon reference
* فایل‌ها → نام فایل، شمارنده، ارجاع به موعظه

> **Tip:** This planning phase prevents structural errors and simplifies view creation.
> **نکته:** این مرحله برنامه‌ریزی از خطاهای ساختاری جلوگیری می‌کند و ایجاد ویو را ساده‌تر می‌سازد.

---

## **9. Adding Compulsory Fields**
## **9. افزودن فیلدهای اجباری**

[00:15:20](https://youtu.be/gEgwiVNj6N0?t=920)


In JCB, compulsory fields are marked with an asterisk (*).
When creating a new component:
در JCB، فیلدهای اجباری با ستاره (*) مشخص می‌شوند.
هنگام ایجاد یک کامپوننت جدید:

1. Add the required fields (e.g., *name*, *image*).
1. فیلدهای موردنیاز را اضافه کنید (e.g.، *name*، *image*).
2. Set the **component image** (recommended size: *300x300px*).
2. **تصویر کامپوننت** را تنظیم کنید (اندازهٔ پیشنهادی: *300x300px*).
3. Save before proceeding to view creation.
3. پیش از ادامه برای ایجاد ویو ذخیره کنید.

---

## **10. Adding and Creating Views**
## **10. افزودن و ایجاد ویوها**

[00:16:20](https://youtu.be/gEgwiVNj6N0?t=980)


There is a difference between:
تفاوتی وجود دارد بین:

* **Adding views** - attaching existing views to your component.
* **افزودن ویوها** - پیوست‌کردن ویوهای موجود به کامپوننت شما.
* **Creating views** - defining new ones from scratch.
* **ایجاد ویوها** - تعریف ویوهای جدید از صفر.

You add views via the **Settings tab** of your component.
ویوها را از طریق **زبانهٔ تنظیمات** کامپوننت خود اضافه می‌کنید.

---

## **11. Adding Fields to Views**
## **11. افزودن فیلدها به ویوها**

[00:16:44](https://youtu.be/gEgwiVNj6N0?t=1004)


Each view must have fields associated with it.
You cannot add a field to a view unless the field exists in your JCB configuration.
هر ویو باید فیلدهای مرتبط با خود داشته باشد.
نمی‌توانید فیلدی را به یک ویو اضافه کنید مگر اینکه آن فیلد در پیکربندی JCB شما وجود داشته باشد.

Common reusable fields:
فیلدهای قابل‌استفادهٔ مجدد رایج:

* **Name** (can be reused across multiple views)
* **نام** (می‌توان آن را در چندین ویو دوباره استفاده کرد)
* **Hits** (automatically added by default)
* **بازدیدها** (به‌طور پیش‌فرض به‌صورت خودکار اضافه می‌شود)

---

## **12. Admin Views and Field Creation**
## **12. ویوهای ادمین و ایجاد فیلد**

[00:19:11](https://youtu.be/gEgwiVNj6N0?t=1151)


After setting up your component, proceed to create **Admin Views**:
پس از راه‌اندازی کامپوننت خود، به ایجاد **ویوهای ادمین** بپردازید:

1. Go to **Admin Views → New**.
1. به **ویوهای ادمین → جدید** بروید.
2. Enter base information (title, table name, etc.).
2. اطلاعات پایه را وارد کنید (title، نام جدول، و غیره.).
3. Create and attach fields - avoid duplicates.
3. فیلدها را ایجاد و پیوست کنید - از موارد تکراری پرهیز کنید.
4. Mark **custom fields** when linking related data (e.g., preacher IDs).
4. فیلدهای سفارشی را علامت‌گذاری کنید** هنگام پیوند دادن داده‌های مرتبط **برای مثال(..، شناسه‌های واعظان).

> 📚 **Need a refresher on what Admin Views deliver?** Review the
> [JCB Admin Views feature deep dive](./Features/JCB-Admin-Views.md) before modelling your tables.
> 📚 **برای یادآوری قابلیت‌های ویوهای ادمین?** پیش از مدل‌سازی جدول‌هایتان
> [بررسی عمیق قابلیت ویوهای ادمین JCB](./Features/JCB-Admin-Views.md) را ببینید.

Custom fields allow you to pull IDs or values from another view's dataset, like *Preachers* or *Series*.
فیلدهای سفارشی به شما امکان می‌دهند شناسه‌ها یا مقادیر را از مجموعه‌دادهٔ ویوی دیگری'، مانند *Preachers* یا *Series*. دریافت کنید

---

## **13. Creating Normal vs Custom Fields**
## **13. ایجاد فیلدهای عادی در برابر سفارشی**

[00:21:54](https://youtu.be/gEgwiVNj6N0?t=1314)


In Joomla:
در جوملا:

* **Normal fields** are standard data entries.
* **فیلدهای عادی** ورودی‌های دادهٔ استاندارد هستند.
* **Custom fields** link dynamically to another view or table.
* **فیلدهای سفارشی** به‌صورت پویا به ویو یا جدول دیگری پیوند می‌خورند.

Custom fields rely on your backend structure; ensure your base fields are ready before defining them.
فیلدهای سفارشی به ساختار بک‌اند شما متکی هستند; پیش از تعریف آن‌ها مطمئن شوید فیلدهای پایه‌تان آماده‌اند.

---

## **14. Planning Your Component**
## **14. برنامه‌ریزی کامپوننت**

[00:22:51](https://youtu.be/gEgwiVNj6N0?t=1371)


Effective component building requires **planning before development**.
Map your database tables, define view relationships, and identify shared fields.
ساخت مؤثر کامپوننت مستلزم **برنامه‌ریزی پیش از توسعه**.
نگاشت جدول‌های دیتابیس، تعریف روابط ویو، و شناسایی فیلدهای مشترک. است

Paper planning or flow diagrams can help visualize:
برنامه‌ریزی روی کاغذ یا نمودارهای جریان می‌توانند به تجسم موارد زیر کمک کنند:

* Component structure
* ساختار کامپوننت
* Data relationships
* روابط داده‌ها
* Reusable fields
* فیلدهای قابل استفادهٔ مجدد

> This pre-planning prevents confusion and speeds up implementation in JCB.
> این برنامه‌ریزی پیشین-از سردرگمی جلوگیری می‌کند و پیاده‌سازی در JCB را سرعت می‌بخشد.

---

## **15. What's Next**
## **15. چه' چیزی در ادامه است**

[00:23:50](https://youtu.be/gEgwiVNj6N0?t=1430)


Next, the tutorial series covers:
در ادامه، مجموعهٔ آموزش‌ها این موارد را پوشش می‌دهد:

* Creating and managing **field types**.
* ایجاد و مدیریت **نوع‌های فیلد**.
* Building **admin and site views**.
* ساخت **ویوهای ادمین و سایت**.
* Making your component **fully functional**.
* **کاملاً کاربردی** کردن کامپوننت.

Understanding this planning phase ensures you can build structured, maintainable Joomla components efficiently.
درک این مرحلهٔ برنامه‌ریزی تضمین می‌کند که بتوانید کامپوننت‌های جوملا را به‌شکلی ساختاریافته و قابل نگه‌داری، به‌طور کارآمد بسازید.

---

### **Key Takeaways**
### **نکات کلیدی**

* Plan database tables and views **before** opening JCB.
* **پیش از** باز کردن JCB جدول‌های دیتابیس و ویوها را برنامه‌ریزی کنید.
* Use **Dynamic Get** to fetch and reuse structured data.
* برای واکشی و استفادهٔ مجدد از داده‌های ساختاریافته از **Dynamic Get** استفاده کنید.
* Backend views map **directly to tables**, while custom views can aggregate data.
* ویوهای بک‌اند **مستقیماً به جدول‌ها نگاشت می‌شوند**، درحالی‌که ویوهای سفارشی می‌توانند داده‌ها را تجمیع کنند.
* Follow **JCB conventions** to maintain compatibility.
* برای حفظ سازگاری از **قراردادهای JCB** پیروی کنید.
* Always **create fields first**, then add them to views.
* همیشه **ابتدا فیلدها را ایجاد کنید**، سپس آن‌ها را به ویوها اضافه کنید.

---
