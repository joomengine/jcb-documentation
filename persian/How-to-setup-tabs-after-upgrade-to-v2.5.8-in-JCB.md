# How to Set Up Tabs After Upgrade to JCB v2.5.8
# نحوه تنظیم تب‌ها پس از ارتقا به JCB v2.5.8

This guide explains how to set up and manage **Tabs** in Joomla Component Builder (JCB) after upgrading to **version 2.5.8**.
It reflects the latest JCB interface and workflows, particularly within the **Admin Views** and **Admin Fields** sections.
این راهنما نحوه تنظیم و مدیریت **تب‌ها** را در جوملا کامپوننت بیلدر (JCB) پس از ارتقا به **نسخه 2.5.8**. توضیح می‌دهد
این راهنما منعکس‌کننده جدیدترین رابط کاربری و گردش‌کارهای JCB است، به‌ویژه در بخش‌های **ویوهای ادمین** و **فیلدهای ادمین**.

---

## 1. Understanding the Tab System in JCB
## ۱. آشنایی با سیستم تب‌ها در JCB

[00:00:00](https://www.youtube.com/watch?v=NFp_CtE0LZI&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

In JCB v2.5.8, the way **Tabs** are configured inside an **Admin View** has slightly changed.
Tabs help organize fields into logical sections within the backend of your Joomla component, making your admin interface cleaner and more user-friendly.
در JCB v2.5.8, نحوه پیکربندی **تب‌ها** درون یک **ویوی ادمین** کمی تغییر کرده است.
تب‌ها به سازمان‌دهی فیلدها در بخش‌های منطقی در محیط مدیریت کامپوننت جوملای شما کمک می‌کنند، و رابط ادمین شما را تمیزتر و کاربر-پسندتر. می‌سازند

Tabs are now defined in the **Admin View's Settings** area and linked to fields through their **Tab selection dropdown**.
تب‌ها اکنون در بخش تنظیمات **ویوی ادمین'ها** تعریف می‌شوند و از طریق فهرست کشویی انتخاب تب ** به فیلدها پیوند داده می‌شوند**.

---

## 2. Adding Tabs in Admin View Settings
## ۲. افزودن تب‌ها در تنظیمات ویوی ادمین

[00:00:00](https://www.youtube.com/watch?v=NFp_CtE0LZI&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

### Steps to Add Tabs:
### مراحل افزودن تب‌ها:

1. Open your **Admin View** in Joomla Component Builder.
1. **ویوی ادمین** خود را در جوملا کامپوننت بیلدر باز کنید.
2. Scroll down to the section labeled **Settings**.
2. به پایین بروید تا به بخشی با عنوان **تنظیمات**. برسید
3. Locate the area called **Tabs**.
3. بخشی با نام **تب‌ها**. را پیدا کنید
4. Click the **Add (+)** button to create a new tab entry.
4. برای ایجاد یک ورودی تب جدید روی دکمه **افزودن (+)** کلیک کنید.
5. Name your tabs appropriately (e.g., `General`, `Options`, `Advanced`, `Permissions`).
5. نام‌های مناسبی برای تب‌های خود انتخاب کنید (e.g.، `General`، `Options`، `Advanced`، `Permissions`).
6. After entering all desired tab names, **click "Save"**.
6. پس از وارد کردن نام همه تب‌های موردنظر، **روی "ذخیره"**. کلیک کنید

> **Tip:** Tabs are only stored in the database after saving.
> If you forget to save, your tabs will not appear in the dropdown list later.
> **نکته:** تب‌ها فقط پس از ذخیره در دیتابیس نگهداری می‌شوند.
> اگر فراموش کنید ذخیره کنید، تب‌های شما بعداً در فهرست کشویی ظاهر نخواهند شد.

When you save, JCB stores these tabs and makes them available as selectable options for your Admin Fields.
وقتی ذخیره می‌کنید، JCB این زبانه‌ها را ذخیره می‌کند و آن‌ها را به‌عنوان گزینه‌های قابل انتخاب برای فیلدهای ادمین شما در دسترس قرار می‌دهد.

---

## 3. Assigning Fields to Tabs
## ۳. اختصاص دادن فیلدها به زبانه‌ها

[00:00:52](https://www.youtube.com/watch?v=NFp_CtE0LZI&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m52s)

Once your tabs are created and saved, open the **Admin Fields** associated with that view.
پس از ایجاد و ذخیرهٔ زبانه‌های خود، **فیلدهای ادمین** مرتبط با آن ویو را باز کنید.

1. Go to **Admin Fields** in JCB.
1. در JCB به **ویوهای ادمین** بروید.
2. Edit or create a field.
2. ویرایش یا ایجاد یک فیلد.
3. In the **Tab** dropdown (found under the field settings), you will now see all the tab names you created earlier.
3. در فهرست کشویی **Tab** که (در تنظیمات فیلد یافت می‌شود)، اکنون همه نام‌های زبانه‌ای را که پیش‌تر ایجاد کرده‌اید خواهید دید.
4. Select which tab each field should appear under.
4. زبانه‌ای را که هر فیلد باید در آن نمایش داده شود انتخاب کنید.
5. Save the field.
5. ذخیرهٔ فیلد.

When you later compile and install your component, the backend form will display the fields grouped under their respective tabs.
وقتی بعداً کامپوننت خود را کامپایل و نصب کنید، فرم بک‌اند فیلدها را در زبانه‌های مربوط به هر گروه نمایش می‌دهد.

---

## 4. Behavior When No Tabs Are Defined
## ۴. رفتار در صورت تعریف‌نشدن هیچ زبانه‌ای

[00:01:29](https://www.youtube.com/watch?v=NFp_CtE0LZI&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m29s)

If no tabs are defined in the Admin View's **Settings**, JCB automatically defaults to showing all fields under a single tab called **Details**.
اگر هیچ زبانه‌ای در 'های ویوهای ادمین **تنظیمات**، تعریف نشده باشد JCB به‌طور خودکار همه فیلدها را در یک زبانه به نام **جزئیات**. نمایش می‌دهد

This means:
این یعنی:

* The form will not show multiple tabs.
* فرم چند زبانه را نمایش نمی‌دهد.
* All fields will appear in the "Details" section.
* همه فیلدها در بخش "جزئیات" ظاهر می‌شوند.

To have more than one tab, you must add them in the **Tab Setup Options** as described above.
برای داشتن بیش از یک زبانه، باید آن‌ها را در گزینه‌های تنظیم زبانه**Tab Setup Options** همان‌طور که در بالا توضیح داده شد اضافه کنید.

---

## 5. Managing Tab Setup Options
## ۵. مدیریت گزینه‌های تنظیم تب

If you later wish to rename or rearrange your tabs:
اگر بعداً بخواهید نام تب‌های خود را تغییر دهید یا آن‌ها را جابه‌جا کنید:

1. Reopen your **Admin View**.
1. **ویوی مدیریتی**. را دوباره باز کنید
2. Scroll to **Settings → Tabs**.
2. به **تنظیمات → زبانه‌ها بروید**.
3. Edit the tab names or delete unneeded ones.
3. نام زبانه‌ها را ویرایش یا موارد غیرضروری را حذف کنید.
4. Click **Save** again to apply the changes.
4. برای اعمال تغییرات دوباره روی **Save** کلیک کنید.

> **Note:** Changing tab names will require you to update fields assigned to those tabs so they continue to match.
> **توجه:** تغییر نام زبانه‌ها مستلزم آن است که فیلدهای اختصاص‌یافته به آن زبانه‌ها را به‌روزرسانی کنید تا همچنان با آن‌ها مطابقت داشته باشند.

---

## 6. Compiling and Testing Your Component
## ۶. کامپایل و آزمایش کامپوننت شما

After setting up your tabs and assigning fields:
پس از راه‌اندازی زبانه‌ها و اختصاص فیلدها:

1. Click **Compile** in JCB to build your component package.
1. برای ساخت بستهٔ کامپوننت خود در JCB روی **Compile** کلیک کنید.
2. Install the generated `.zip` file in your Joomla site.
2. فایل `.zip` تولیدشده را در سایت جوملای خود نصب کنید.
3. Open the component's backend view to confirm your tabs appear as expected.
3. برای اطمینان از اینکه زبانه‌های شما مطابق انتظار نمایش داده می‌شوند ویوی پشتیبان کامپوننت' را باز کنید.

You should now see your fields grouped neatly under each tab, just as defined in your Admin View.
اکنون باید فیلدهای خود را ببینید که به‌خوبی زیر هر زبانه گروه‌بندی شده‌اند، دقیقاً همان‌طور که در ویوی مدیریتی تعریف کرده‌اید.

---

## 7. Summary
## ۷. خلاصه

* Tabs are created inside **Admin View → Settings**.
* زبانه‌ها درون **تنظیمات ویوی مدیریتی →**. ساخته می‌شوند
* Fields link to tabs via their **Tab dropdown**.
* فیلدها از طریق فهرست کشویی **زبانه**. به زبانه‌ها پیوند داده می‌شوند
* Always **Save** after creating or editing tabs.
* همیشه پس از ایجاد یا ویرایش زبانه‌ها روی **Save** کلیک کنید.
* If no tabs exist, JCB defaults to the **Details** tab.
* اگر زبانه‌ای وجود نداشته باشد، JCB به‌طور پیش‌فرض از زبانهٔ **جزئیات** استفاده می‌کند.
* Changes in tab setup must be followed by a recompile.
* پس از تغییرات در تنظیم زبانه‌ها باید کامپوننت را دوباره کامپایل کنید.

---

### Example Workflow Recap
### مروری بر روند کار نمونه

| Step | Action                          | Result                 |
| ---- | ------------------------------- | ---------------------- |
| 1    | Add tabs in Admin View Settings | Tabs stored in DB      |
| 2    | Save Admin View                 | Tabs become selectable |
| 3    | Edit Admin Fields               | Assign fields to tabs  |
| 4    | Compile component               | Tabs appear in backend |
| مرحله | اقدام                          | نتیجه                 |
| ---- | ------------------------------- | ---------------------- |
| 1    | افزودن زبانه‌ها در تنظیمات ویوی مدیریتی | زبانه‌ها در DB ذخیره شدند      |
| 2    | ذخیرهٔ ویوی مدیریتی                 | زبانه‌ها قابل انتخاب می‌شوند |
| 3    | ویرایش فیلدهای مدیریتی               | اختصاص فیلدها به زبانه‌ها  |
| 4    | کامپایل کامپوننت               | زبانه‌ها در بخش پشتیبان ظاهر می‌شوند |

---
