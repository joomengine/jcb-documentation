# Adding Site Views to a Component in Joomla Component Builder (JCB)
# افزودن ویوهای سایت به یک کامپوننت در جوملا کامپوننت بیلدر (JCB)

Site Views in JCB define what users see on the front end of your Joomla component.
They consume the same fields you design in the back-end—review the [JCB Fields](./JCB-Fields.md) overview to understand how each field's schema, validation, and rendering rules carry over to the public interface.
ویوهای سایت در JCB مشخص می‌کنند کاربران در بخش جلویی کامپوننت جوملای شما چه چیزی را می‌بینند.
آن‌ها از همان فیلدهایی استفاده می‌کنند که در بخش پشتی طراحی می‌کنید-پایان—مرور کنید [JCB Fields](./JCB-Fields.md) تا متوجه شوید طرح‌واره هر فیلد'، اعتبارسنجی، و قواعد رندر چگونه به رابط عمومی منتقل می‌شوند.

## Site View fundamentals
## مبانی ویوی سایت

**Site Views** are the public-facing view of your Joomla component—JCB generates the Joomla-native model, view, and controller files for you while you decide how information appears. Each view combines:
**ویوهای سایت** نمای عمومی-کامپوننت جوملای شما هستند—JCB فایل‌های مدل-بومی،، ویو و کنترلر جوملا را برایتان تولید می‌کند درحالی‌که شما نحوه نمایش اطلاعات را تعیین می‌کنید. هر ویو ترکیب می‌کند:

- A **Main Dynamic Get** that determines how data loads (single record or lists).
- یک **Dynamic Get اصلی** که نحوه بارگذاری داده‌ها را تعیین می‌کند (یک رکورد یا فهرست‌ها).
- Any number of **Custom Dynamic Gets** to provide supplemental datasets.
- هر تعداد **Dynamic Get سفارشی** برای ارائه مجموعه‌داده‌های تکمیلی.
- Integrated **Templates** and **Layouts** so you can organise markup and reuse presentation logic.
- **قالب‌ها** و **لایه‌ها**ی یکپارچه تا بتوانید نشانه‌گذاری را سازمان‌دهی کنید و منطق ارائه را دوباره به کار ببرید.
- Optional **Custom Code placeholders** where you can inject reusable frontend logic from snippets or repositories.
- **پلیس هولدرهای کد سفارشی** اختیاری که می‌توانید در آن‌ها منطق قابل‌استفاده مجدد فرانت‌اند را از قطعه‌کدها یا مخزن‌ها تزریق کنید.
- Optional **JavaScript and CSS libraries** to enhance interaction or styling.
- کتابخانه‌های **جاوااسکریپت و CSS** اختیاری برای بهبود تعامل یا سبک‌دهی.


Because every part is modular, you can reset a Site View to the maintained baseline whenever a repository updates, or fork it into your own repository when you need long-term customisation.
از آنجا که هر بخش ماژولار است، می‌توانید هر زمان که یک مخزن به‌روزرسانی می‌شود، ویوی سایت را به خط مبنای نگه‌داری‌شده بازنشانی کنید- یا هنگامی که به سفارشی‌سازی بلندمدت نیاز دارید. آن را به مخزن خودتان فورک کنید

---

## [00:00:00](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h00m00s) - Accessing Component Settings
## [00:00:00](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h00m00s) - دسترسی به تنظیمات کامپوننت

1. **Login to Joomla Administrator.**
   Open your Joomla backend and log in as an administrator.
1. **وارد مدیریت جوملا شوید.**
   بک‌اند جوملا را باز کنید و به‌عنوان ادمین وارد شوید.

2. **Navigate to Component Builder.**
   From the main menu, go to **Components → Component Builder → Components**.
2. **به Component Builder بروید.**
   از منوی اصلی، به **Components → Component Builder → Components** بروید.

3. **Select Your Component.**
   Open your existing component (for example, *Sermon Distributor*).
3. **کامپوننت خود را انتخاب کنید.**
   کامپوننت موجود خود را باز کنید (برای مثال، *Sermon Distributor*).

4. **Go to the Settings Tab.**
   Inside your component, locate the **Settings** tab.
   This is where both **Admin Views** and **Site Views** are managed.
4. **به زبانه تنظیمات بروید.**
   در کامپوننت خود، زبانه **تنظیمات** را پیدا کنید.
   در اینجا هم **ویوهای ادمین** و هم **ویوهای سایت** مدیریت می‌شوند.

---

## [00:00:25](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h00m25s) - Understanding Views
## [00:00:25](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h00m25s) - آشنایی با ویوها

* **Admin Views:** Used to manage backend data and configuration.
* **ویوهای ادمین:** برای مدیریت داده‌ها و پیکربندی بک‌اند استفاده می‌شوند.
* **Custom Admin Views:** Allow adding custom pages in the admin area.
* **ویوهای ادمین سفارشی:** امکان افزودن صفحه‌های سفارشی در بخش ادمین را فراهم می‌کنند.
* **Site Views:** Define the structure and data presented on the front end of your Joomla site.
* **ویوهای سایت:** ساختار و داده‌های نمایش‌داده‌شده در فرانت‌اند سایت جوملای خود را تعریف کنید.

To add or manage Site Views:
برای افزودن یا مدیریت ویوهای سایت:

* Go to the **Custom Admin Views** and **Site Views** sections.
* به بخش‌های **ویوهای ادمین سفارشی** و **ویوهای سایت** بروید.
* Click **"Add Custom Admin View"** if you need new ones (Sermon Distributor, for example, has none).
* برای نمونه**"افزودن ویوی ادمین سفارشی"** را کلیک کنید اگر به موارد جدید نیاز دارید (Sermon Distributor، هیچ موردی ندارد،).
* Move on to **Site Views** to configure your public-facing component views.
* به **ویوهای سایت** بروید تا ویوهای کامپوننت قابل‌مشاهده برای عموم را پیکربندی کنید-.

---

## [00:01:11](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h01m11s) - Fixing the Site Views Selection Glitch
## [00:01:11](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h01m11s) - رفع اشکال انتخاب ویوهای سایت

You may notice that some Site View checkboxes or toggles appear **unselected** even though you selected and saved them earlier.
ممکن است متوجه شوید که بعضی از چک‌باکس‌ها یا کلیدهای تغییر وضعیت ویوی سایت با وجود اینکه قبلاً آن‌ها را انتخاب و ذخیره کرده‌اید **انتخاب‌نشده** به نظر می‌رسند.

### Important
### مهم

This is a **Joomla JavaScript glitch** - not an issue with JCB.
این یک **اشکال جاوااسکریپت جوملا** است - نه مشکلی در JCB.

**How to handle it:**
**نحوه رسیدگی:**

1. If the Site View options look unselected after saving:
1. اگر گزینه‌های ویوی سایت پس از ذخیره‌سازی انتخاب‌نشده به نظر می‌رسند:

   * Close the Site View editor.
   * ویرایشگر ویوی سایت را ببندید.
   * Reopen it again.
   * دوباره آن را باز کنید.
2. The selections should now appear correctly.
2. اکنون انتخاب‌ها باید به‌درستی نمایش داده شوند.
3. Avoid saving while the boxes are unchecked - this would save `null` values and cause unexpected results.
3. از ذخیره‌سازی درحالی‌که کادرها علامت نخورده‌اند خودداری کنید - این کار مقادیر `null` را ذخیره می‌کند و باعث نتایج غیرمنتظره می‌شود.

> **Tip:** The same issue can occasionally occur in Admin Views. Always double-check before saving.
> **نکته:** همین مشکل گاهی در ویوهای ادمین نیز رخ می‌دهد. همیشه پیش از ذخیره دوباره بررسی کنید-.

---

## [00:02:21](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h02m21s) - Exploring Site View Options
## [00:02:21](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h02m21s) - بررسی گزینه‌های ویوی سایت

Each Site View in JCB offers **four key switches**:
هر ویوی سایت در JCB **چهار کلید اصلی** دارد:

| Option           | Description                                                       | Typical Use                                                  |
| :--------------- | :---------------------------------------------------------------- | :----------------------------------------------------------- |
| **Menu**         | Adds this Site View as a selectable menu item in Joomla.          | Allows users to link the view from Joomla's menu system.     |
| **Metadata**     | Enables metadata (title, description, keywords) for this page.    | For SEO and browser metadata display.                        |
| **Default View** | Sets this view as the fallback (default) page for your component. | Used when no specific view is requested or access is denied. |
| **Access**       | Enables access control (permissions and groups).                  | Restricts who can view specific pages or data.               |
| گزینه           | توضیحات                                                       | کاربرد معمول                                                  |
| :--------------- | :---------------------------------------------------------------- | :----------------------------------------------------------- |
| **منو**         | این ویوی سایت را به‌عنوان یک گزینه منوی قابل‌انتخاب در جوملا اضافه می‌کند.          | به کاربران امکان می‌دهد ویو را از طریق سیستم منوی جوملا پیوند دهند'.     |
| **فراداده**     | فراداده (عنوان، توضیحات، کلیدواژه‌ها) را برای این صفحه فعال می‌کند.    | برای سئو و نمایش فراداده در مرورگر.                        |
| **ویوی پیش‌فرض** | این ویو را به‌عنوان صفحه پیش‌فرض جایگزین (پیش‌فرض) کامپوننت شما تنظیم می‌کند. | زمانی استفاده می‌شود که ویوی مشخصی درخواست نشده باشد یا دسترسی رد شود. |
| **دسترسی**       | کنترل دسترسی (مجوزها و گروه‌ها) را فعال می‌کند.                  | تعیین می‌کند چه کسانی می‌توانند صفحات یا داده‌های خاصی را ببینند.               |

Let's break down each option below.
بیایید هر گزینه را در ادامه بررسی کنیم'.

---

### [00:02:46](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h02m46s) - Menu Option
### [00:02:46](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h02m46s) - گزینه منو

When **Menu = Yes**, JCB automatically creates an XML definition so Joomla recognizes the Site View as a menu type.
وقتی **منو = بله** باشد، JCB به‌طور خودکار یک تعریف XML ایجاد می‌کند تا جوملا ویوی سایت را به‌عنوان یک نوع منو بشناسد.

**Effect:**
After compiling the component:
**اثر:**
پس از کامپایل کامپوننت:

1. Go to **Menus → Add New Menu Item** in Joomla.
1. در جوملا به **منوها → افزودن آیتم منوی جدید** بروید.
2. Under **Select Menu Item Type**, your component's view (e.g., "List of Sermons") will now appear.
2. در بخش **انتخاب نوع آیتم منو**، ویوی کامپوننت شما'( برای مثال..، "فهرست موعظه‌ها") اکنون نمایش داده می‌شود.
3. Selecting it will link the front-end display directly to that Site View.
3. انتخاب آن نمایش بخش کاربری را مستقیماً به آن ویوی سایت پیوند می‌دهد-.

> **Tip:** This saves time - you don't have to manually write XML for Joomla menu types.
> **نکته:** این کار در وقت صرفه‌جویی می‌کند- و نیازی نیست XML را برای انواع منوی جوملا به‌صورت دستی بنویسید'.

---

### [00:03:47](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h03m47s) - Metadata Option
### [00:03:47](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h03m47s) - گزینه فراداده

When **Metadata = Yes**, JCB adds metadata-handling scripts to your generated view.
وقتی **فراداده = بله**، باشد JCB اسکریپت‌های مدیریت فراداده را به ویوی تولیدشده شما اضافه می‌کند-.

**To make this work properly:**
**برای اینکه این قابلیت درست کار کند:**

1. Ensure your model passes metadata fields into the view.
1. مطمئن شوید مدل شما فیلدهای فراداده را به ویو منتقل می‌کند.

   * Typically found in the `$this->item` or `$this->items` arrays.
   * این فیلدها معمولاً در آرایه‌های `$this->item` یا `$this->items` یافت می‌شوند.
2. Compile your component.
2. کامپوننت خود را کامپایل کنید.
3. Open the generated file:
   `/components/com_yourcomponent/views/viewname/view.html.php`
3. فایل تولیدشده را باز کنید:
4. Check that metadata is loaded and assigned properly.
4. بررسی کنید که فراداده به‌درستی بارگذاری و تخصیص داده شده باشد.

If the data isn't present, Joomla won't display metadata even if the switch is enabled.
اگر داده موجود نباشد'، جوملا فراداده را نمایش نمی‌دهد' حتی اگر این گزینه فعال باشد.

> **Tip:** Always verify that the model returns metadata for your Site View items.
> **نکته:** همیشه بررسی کنید که مدل فراداده را برای آیتم‌های ویوی سایت شما برمی‌گرداند.

---

### [00:04:53](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h04m53s) - Default View Option
### [00:04:53](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h04m53s) - گزینه ویوی پیش‌فرض

The **Default View** acts as the component's **home page** or fallback route.
**ویوی پیش‌فرض** به‌عنوان صفحه اصلی کامپوننت' شما **یا مسیر جایگزین** عمل می‌کند.

**Guidelines:**
**رهنمودها:**

* You can **only have one default view** per component.
* برای هر کامپوننت **فقط می‌توانید یک ویوی پیش‌فرض داشته باشید**.
* When Joomla can't determine which view to load, it automatically redirects to this one.
* وقتی جوملا نتواند تشخیص دهد کدام ویو را بارگذاری کند'، به‌طور خودکار به این ویو هدایت می‌شود.
* It's also used as the fallback when a user lacks permission to access other views.
* همچنین وقتی کاربری مجوز دسترسی به ویوهای دیگر را نداشته باشد از این ویو به‌عنوان جایگزین استفاده می‌شود'.

Example:
If your default view is **Preachers**, and a user visits a restricted "Sermon" view, they will be redirected back to "Preachers" with a message.
مثال:
اگر ویوی پیش‌فرض شما **واعظان** باشد، و کاربری از ویوی محدودشدهٔ "موعظه" بازدید کند، با پیامی به "واعظان" هدایت خواهد شد.

> **Important:** Do not select multiple default views. Only one should be active.
> **مهم:** چند ویوی پیش‌فرض انتخاب نکنید. فقط یکی باید فعال باشد.

---

### [00:05:37](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h05m37s) - Access Option
### [00:05:37](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h05m37s) - گزینه دسترسی

The **Access** switch enables permission control for each Site View.
کلید **دسترسی** کنترل مجوزها را برای هر ویوی سایت فعال می‌کند.

**Purpose:**
Allows JCB to include the necessary access tables so that:
**هدف:**
به JCB امکان می‌دهد جدول‌های دسترسی لازم را اضافه کند تا:

* Users only see views they have permission for.
* کاربران فقط ویوهایی را ببینند که مجوز دسترسی به آن‌ها را دارند.
* Joomla's Access Levels (Public, Registered, Special, etc.) are respected.
* سطوح دسترسی جوملا 'عمومی( ثبت‌شده، ویژه، و غیره،. رعایت می‌شوند).

**Implementation Details:**
**جزئیات پیاده‌سازی:**

* Access can be handled at both **item** and **view** levels.
* دسترسی را می‌توان هم در سطح **آیتم** و هم در سطح **ویو** مدیریت کرد.
* Uses **user groups** and **access levels** to control who can view what.
* برای کنترل اینکه چه کسی چه چیزی را ببیند از **گروه‌های کاربری** و **سطوح دسترسی** استفاده می‌شود.
* When this option is checked, JCB ensures the access fields and logic are built into your component.
* وقتی این گزینه علامت خورده باشد، JCB اطمینان می‌دهد که فیلدهای دسترسی و منطق مربوط به آن‌ها در کامپوننت شما پیاده‌سازی شوند.

> **Tip:** Always configure access levels in Joomla after installation to match your component's logic.
> **نکته:** پس از نصب همیشه سطوح دسترسی را در جوملا طوری پیکربندی کنید که با منطق کامپوننت شما مطابقت داشته باشند'.

---

## [00:06:32](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h06m32s) - Final Step: Compile and Test
## [00:06:32](https://www.youtube.com/watch?v=zZ_HJeYL8ps&t=00h06m32s) - مرحله نهایی: کامپایل و آزمایش

Once you've configured your Site Views:
پس از پیکربندی ویوهای سایت':

1. Click **Save & Close** in JCB.
1. در JCB روی **Save & Close** کلیک کنید.
2. Go to **Component Builder → Compile** and compile your component.
2. به **کامپوننت بیلدر → کامپایل** بروید و کامپوننت خود را کامپایل کنید.
3. Install or update the generated component package in Joomla.
3. بسته کامپوننت تولیدشده را در جوملا نصب یا به‌روزرسانی کنید.
4. Open your Joomla front end and test:
4. نمای سمت کاربر جوملا را باز کنید و موارد زیر را آزمایش کنید:

   * The menu links.
   * پیوندهای منو.
   * Metadata presence.
   * وجود فراداده.
   * Access restrictions.
   * محدودیت‌های دسترسی.
   * Default view redirection.
   * هدایت به ویوی پیش‌فرض.

> **Result:** Your Site Views are now active, accessible, and properly configured.
> **نتیجه:** اکنون ویوهای سایت شما فعال،، در دسترس و به‌درستی پیکربندی شده‌اند.

---

## Keep Site Views in sync across projects
## ویوهای سایت را در پروژه‌ها همگام نگه دارید

Site Views ship from curated repositories. Whenever an upstream definition improves:
ویوهای سایت از مخزن‌های گزینش‌شده ارائه می‌شوند. هرگاه تعریفی بالادستی بهبود یابد:

1. **Select** the Site Views you want to refresh in JCB.
1. **انتخاب کنید** که کدام ویوهای سایت در JCB بازخوانی شوند.
2. Click **Reset** to pull in the latest maintained version.
2. برای دریافت آخرین نسخه نگهداری‌شده روی **بازنشانی** کلیک کنید.
3. Recompile your component so the generated MVC files include the updates.
3. کامپوننت خود را دوباره کامپایل کنید تا فایل‌های MVC تولیدشده شامل به‌روزرسانی‌ها شوند.

If you need to diverge permanently, **fork the repository** that maintains the Site View, adjust it to your needs, and point JCB to your fork. This keeps your custom logic version-controlled while still benefiting from JCB's automatic generation.
اگر نیاز دارید برای همیشه مسیر متفاوتی در پیش بگیرید، **مخزن را فورک کنید** که ویوی سایت را نگه‌داری می‌کند، آن را مطابق نیازهای خود تنظیم کنید، و JCB را به فورک خود ارجاع دهید. با این کار منطق سفارشی شما تحت کنترل نسخه باقی می‌ماند- و همچنان از تولید خودکار JCB بهره می‌برید'.

---

## Summary
## خلاصه

| Step | Action                                          | Notes                               |
| :--- | :---------------------------------------------- | :---------------------------------- |
| 1    | Open your component in JCB.                     | Go to *Settings → Site Views*.      |
| 2    | Fix unselected toggles if needed.               | Reopen before saving.               |
| 3    | Configure Menu, Metadata, Default View, Access. | Each adds key functionality.        |
| 4    | Compile your component.                         | Generates XML and PHP structure.    |
| 5    | Test in Joomla front end.                       | Confirm menu, access, and metadata. |
| مرحله | اقدام                                          | یادداشت‌ها                               |
| :--- | :---------------------------------------------- | :---------------------------------- |
| 1    | کامپوننت خود را در JCB باز کنید.                     | به *تنظیمات → ویوهای سایت بروید*.      |
| 2    | در صورت نیاز گزینه‌های انتخاب‌نشده را اصلاح کنید.               | پیش از ذخیره‌سازی دوباره باز کنید.               |
| 3    | منو، فراداده، ویوی پیش‌فرض، دسترسی. را پیکربندی کنید | هرکدام قابلیت کلیدی‌ای اضافه می‌کند.        |
| 4    | کامپوننت خود را کامپایل کنید.                         | ساختار XML و PHP را تولید می‌کند.    |
| 5    | در بخش فرانت‌اند جوملا آزمایش کنید.                       | منو، دسترسی، و فراداده را تأیید کنید. |

---

## Helpful Tips
## نکات مفید

* Always **reopen the Site View editor** before saving if selections appear off.
* اگر انتخاب‌ها نادرست به نظر می‌رسند همیشه پیش از ذخیره **ویرایشگر ویوی سایت را دوباره باز کنید**.
* Use **Menu = Yes** to expose the view to Joomla's menu manager.
* از **منو = بله** استفاده کنید تا ویو در مدیر منوی جوملا نمایش داده شود'.
* Only **one Default View** should ever be active.
* همیشه باید فقط **یک ویوی پیش‌فرض** فعال باشد.
* Use **Access Control** wisely to protect sensitive pages.
* از **کنترل دسترسی** برای محافظت از صفحه‌های حساس به‌درستی استفاده کنید.
* After major changes, **recompile and reinstall** the component to apply updates.
* پس از تغییرات عمده، برای اعمال به‌روزرسانی‌ها **کامپوننت را دوباره کامپایل و نصب کنید**.

---

**Video Reference:**
*Watch the full tutorial on YouTube:*
[Adding Site Views to a Component - Joomla Component Builder](https://www.youtube.com/watch?v=zZ_HJeYL8ps&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
**مرجع ویدئو:**
*آموزش کامل را در YouTube تماشا کنید:*
[افزودن ویوهای سایت به یک کامپوننت - جوملا کامپوننت بیلدر](https://www.youtube.com/watch?v=zZ_HJeYL8ps&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)

---
