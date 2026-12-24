# Manage a Component's Global Config Option Field in Relation with Menu Params
# مدیریت یک فیلد گزینه پیکربندی سراسری کامپوننت'در ارتباط با پارامترهای منو

## Overview
## مرور

This tutorial explains how to **manage global configuration option fields** in your Joomla Component Builder (JCB) component and how those same fields can be linked to **menu parameters** for specific site views.
این آموزش توضیح می‌دهد چگونه فیلدهای گزینه پیکربندی سراسری را در کامپوننت **مدیریت کنید** در کامپوننت جوملا کامپوننت بیلدر (JCB) خود و چگونه همین فیلدها می‌توانند به **پارامترهای منو** برای ویوهای سایت مشخص پیوند داده شوند.

You'll learn:
شما' یاد خواهید گرفت:

* How global options relate to menu view options.
* گزینه‌های سراسری چگونه با گزینه‌های ویوی منو مرتبط هستند.
* How to control where certain fields appear - either in **Global Config**, **Menu Params**, or **both**.
* چگونه محل نمایش فیلدهای مشخص را کنترل کنید - چه در **پیکربندی سراسری**، **پارامترهای منو**، یا **هر دو**.
* How to use the `display` property in JCB to dynamically assign field visibility.
* چگونه از ویژگی `display` در JCB برای تعیین پویای قابلیت مشاهده فیلد استفاده کنید.

---

## 1. Understanding Global Configuration Options
## ۱. آشنایی با گزینه‌های پیکربندی سراسری

**[00:00:18](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h00m18s)**

In Joomla, **Global Configuration Options** define default behaviors for your component. These can later be overridden by **menu parameters** for individual menu items.
در جوملا، **گزینه‌های پیکربندی سراسری** رفتارهای پیش‌فرض کامپوننت شما را تعریف می‌کنند. این گزینه‌ها را می‌توان بعداً با **پارامترهای منو** برای آیتم‌های منوی جداگانه جایگزین کرد.

> For example, you may want a setting to appear:
>
> * Only in your component's *Global Configuration* area.
> * Only in a *Menu Item's* parameters.
> * Or in *both*.
> برای مثال، ممکن است بخواهید تنظیمی نمایش داده شود:
>
> * فقط در بخش 'کامپوننت* خود یعنی *پیکربندی سراسری.
> * فقط در پارامترهای *آیتم منو'*.
> * یا در *هر دو*.

JCB allows you to achieve this distinction easily using a `display` property.
JCB به شما امکان می‌دهد به‌آسانی با استفاده از ویژگی `display` این تمایز را ایجاد کنید.

---

## 2. Reviewing Existing Configuration Fields
## ۲. بررسی فیلدهای پیکربندی موجود

**[00:01:43](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h01m43s)**

Open your component in JCB (for example, **Member Manager**) and locate the **Global Config Fields** area.
کامپوننت خود را در JCB باز کنید (برای مثال، **Member Manager**) و بخش **Global Config Fields** را پیدا کنید.

1. Navigate to your component in **Components** → **Member Manager**.
1. به کامپوننت خود در **Components** → **Member Manager**. بروید
2. Observe existing config fields - these are used in both the component's config and menu options.
2. فیلدهای پیکربندی موجود را بررسی کنید - این فیلدها هم در پیکربندی کامپوننت' و هم در گزینه‌های منو استفاده می‌شوند.
3. If none exist, click **➕ (Add New Field)** to begin.
3. اگر موردی وجود ندارد، برای شروع روی **➕ (Add New Field)** کلیک کنید.

You'll notice that each field's behavior is largely determined by its **extra properties**, which we'll look at next.
شما' متوجه خواهید شد که رفتار هر فیلد' تا حد زیادی با **ویژگی‌های اضافی** آن تعیین می‌شود، که در ادامه ما' آن‌ها را بررسی خواهیم کرد.

---

## 3. Understanding the `display` Property
## ۳. آشنایی با ویژگی `display`

**[00:04:31](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h04m31s)**

Each field in JCB's Field Manager has an *Extra Properties* section.
A key property is **`display`**, which determines where the field appears:
هر فیلد در مدیر فیلد JCB' بخشی به نام *Extra Properties* دارد.
یکی از ویژگی‌های مهم **`display`**، است که محل نمایش فیلد را تعیین می‌کند:

| Property Value | Field Appears In                   |
| -------------- | ---------------------------------- |
| *(empty)*      | Both Global Config and Menu Params |
| `menu`         | Menu Params only                   |
| `config`       | Global Config only                 |
| مقدار ویژگی | فیلد در کجا نمایش داده می‌شود                   |
| -------------- | ---------------------------------- |
| *(خالی)*      | هم پیکربندی سراسری و هم پارامترهای منو |
| `menu`         | فقط پارامترهای منو                   |
| `config`       | فقط پیکربندی سراسری                 |

> **Tip:**
> Leaving `display` blank is equivalent to the legacy behavior - the field appears in both Global and Menu contexts.
> **نکته:**
> خالی گذاشتن `display` معادل رفتار قدیمی است - فیلد هم در زمینه پیکربندی سراسری و هم در زمینه منو نمایش داده می‌شود.

Example:
مثال:

```text
display = menu
```

This setting ensures that the field is visible **only** in menu parameters.
این تنظیم تضمین می‌کند که فیلد **فقط** در پارامترهای منو قابل مشاهده باشد.

---

## 4. Demonstration: Field Visibility Control
## ۴. نمایش کنترل قابلیت مشاهده فیلد:

**[00:05:10](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h05m10s)**

When the `display` value is set to **menu**, the field will **not appear** in the Global Configuration area, but **will appear** under a site view's menu parameters.
وقتی مقدار `display` روی **menu**، تنظیم شود فیلد **نمایش داده نمی‌شود** در بخش پیکربندی سراسری، اما **نمایش داده می‌شود** زیر پارامترهای منوی ویوی سایت'.

If you:
اگر شما:

* Go to **Global Config** → your component → *members* tab → the field won't be visible.
* به **پیکربندی سراسری** → کامپوننت خود → *بروید* زبانه → فیلد نمایش داده نمی'شود.
* Go to **Menus** → *Add Menu Item* → select the corresponding view → the field **is** visible.
* به **Menus** → *Add Menu Item* → بروید نمای متناظر را انتخاب کنید → تا فیلد **است** قابل مشاهده. باشد

This confirms the field's correct placement.
این موضوع جای‌گذاری صحیح فیلد' را تأیید می‌کند.

---

## 5. Creating a New Field for Both Global Config and Menu Params
## ۵. ایجاد یک فیلد جدید برای پیکربندی سراسری و پارامترهای منو

**[00:07:08](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h07m08s)**

Let's add a new field called **"Show Title"**.
بیایید یک فیلد جدید به نام '**"Show Title"**. اضافه کنیم

### Steps:
### مراحل:

1. Go to **JCB → Fields → New**.
1. به **JCB → Fields → New**. بروید
2. Set:
2. تنظیم کنید:

   * **Name:** `show_title`
   * **نام:** `show_title`
   * **Label:** `Show Title`
   * **برچسب:** `Show Title`
   * **Type:** `Radio`
   * **نوع:** `Radio`
   * **Description:** "Select if the title should be shown."
   * **توضیحات:** "انتخاب کنید که عنوان نمایش داده شود یا نه."
   * **Options:** Yes / No
   * **گزینه‌ها:** بله / خیر
   * **Default:** `1` (Yes)
   * **پیش‌فرض:** `1` (بله)
3. Leave **`display`** blank to make it appear in both Config and Menu areas.
3. **`display`** را خالی بگذارید تا در هر دو بخش پیکربندی و منو نمایش داده شود.
4. Save the field.
4. فیلد را ذخیره کنید.

Next, add this field to your component's **Global Config**.
سپس، این فیلد را به ' کامپوننت**Global Config**. خود اضافه کنید

### Add Field to Config Tab:
### افزودن فیلد به زبانه پیکربندی:

1. Open your component (e.g., *Member Manager*).
1. کامپوننت خود را باز کنید (مث.لاً.، *Member Manager*).
2. Click the **Global Config (+)** button.
2. روی دکمه **Global Config (+)** کلیک کنید.
3. Create a tab with the same name as the target **site view** (e.g., `cpanel`).
3. زبانه‌ای با همان نام ویوی **سایت** هدف (مث.لاً.، `cpanel`). ایجاد کنید
4. Add your new field `show_title` to this tab.
4. فیلد جدید خود `show_title` را به این زبانه اضافه کنید.
5. Save and close.
5. ذخیره کنید و ببندید.

Compile and install the component to apply the changes.
برای اعمال تغییرات کامپوننت را کامپایل و نصب کنید.

---

## 6. Verifying the Field in Joomla
## ۶. تأیید فیلد در جوملا

**[00:08:37](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h08m37s)**

After installation:
پس از نصب:

* Open **System → Global Configuration → Member Manager**
  You'll see a **Cpanel** tab with the new **Show Title (Yes/No)** field.
* باز کنید **System → Global Configuration → Member Manager**
  خواه'ید دید یک تب **Cpanel** با فیلد جدید **Show Title (Yes/No)** خواهید دید.
* Create or edit a **menu item** linked to this component's site view.
  Under the **Member Manager** tab, the **Show Title** field also appears, including an option to *"Use Global"*.
* یک **آیتم منو** مرتبط با ویوی سایت این کامپوننت' را ایجاد یا ویرایش کنید.
  در تب **Member Manager**، فیلد  **Show Title** نیز نمایش داده می‌شود، از جمله گزینه‌ای برای *"Use Global"*.

> This allows Joomla menu items to **inherit or override** the component's global value.
> این امکان به آیتم‌های منوی جوملا اجازه می‌دهد تا **مقدار سراسری کامپوننت را به ارث ببرند یا لغو کنند** '.

---

## 7. Restricting a Field to Global Config Only
## ۷. محدود کردن یک فیلد به پیکربندی سراسری בלבד

**[00:09:33](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h09m33s)**

To make a field appear **only in Global Config**:
برای اینکه فیلد **فقط در پیکربندی سراسری**: نمایش داده شود

1. Edit the field in JCB → **Fields Manager**.
1. فیلد را در JCB → **مدیریت فیلدها**. ویرایش کنید
2. Under *Extra Properties*, set:
2. در بخش *ویژگی‌های اضافی*، تنظیم: کنید

   ```text
   display = config
   ```
3. Save, compile, and reinstall the component.
3. ذخیره،، کامپایل و کامپوننت را دوباره نصب کنید.

### Verify:
### تأیید:

* The field **disappears** from the menu item parameters.
* فیلد **ناپدید می‌شود** از پارامترهای آیتم منو.
* It **remains visible** in the component's global configuration area.
* فیلد **همچنان قابل مشاهده می‌ماند** در بخش پیکربندی سراسری کامپوننت'.

---

## 8. Restricting a Field to Menu Params Only
## ۸. محدود کردن یک فیلد فقط به پارامترهای منو

**[00:10:30](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h10m30s)**

To move the field exclusively to the **menu area**:
برای انتقال فیلد به‌طور انحصاری به **بخش منو**:

1. Edit the same field again.
1. همان فیلد را دوباره ویرایش کنید.
2. Set:
2. تنظیم کنید:

   ```text
   display = menu
   ```
3. Save, compile, and reinstall.
3. ذخیره،، کامپایل و دوباره نصب کنید.

Now:
اکنون:

* The field is **only visible in Menu Params**.
* فیلد **فقط در پارامترهای منو قابل مشاهده است**.
* It is **hidden** from the Global Config screen.
* فیلد **پنهان است** از صفحه پیکربندی سراسری.

> **Note:**
> In JCB version 2.9.15 and later, this behavior has been fixed to properly remove the "Global" reference when the field is menu-only.
> **توجه:**
> در نسخهٔ JCB 2.9.15 و نسخه‌های بعدی، این رفتار اصلاح شده است تا ارجاع "Global" را زمانی که فیلد فقط برای منو است به‌درستی حذف کند-.

---

## 9. Field Naming & Site View Alignment
## ۹. نام‌گذاری فیلد & هم‌ترازی ویوی سایت

**[00:12:02](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h12m02s)**

When assigning fields to config tabs, the **tab name must match** the **site view name**.
هنگام اختصاص دادن فیلدها به زبانه‌های پیکربندی، نام **زبانه باید با** نام **ویوی سایت**. مطابقت داشته باشد

To find this:
برای یافتن این مورد:

1. Go to **Site Views** in JCB.
1. در جوملا کامپوننت بیلدر به **ویوهای سایت** بروید.
2. Open the desired site view (e.g., `cpanel` or `members`).
2. ویوی سایت موردنظر را باز کنید (برای مثال..، `cpanel` یا `members`).
3. Use the **Name** value (not the title) as the **tab name**.
3. از مقدار **نام** استفاده کنید (نه عنوان) به‌عنوان نام زبانه****.

This ensures that menu parameters properly connect to the corresponding site view tab.
این کار تضمین می‌کند که پارامترهای منو به‌درستی به زبانه ویوی سایت مربوطه متصل شوند.

---

## 10. Scope and Behavior Notes
## ۱۰. نکات مربوط به دامنه و رفتار

**[00:12:52](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h12m52s)**

* The `display` property only applies to **configuration fields** that belong to a tab matching a site view.
* ویژگی `display` فقط برای فیلدهای پیکربندی **** که به تبی تعلق دارند که با ویوی سایت مطابقت دارد کاربرد دارد.
* It does **not** affect **admin views** or regular fields within backend forms.
* این مورد **تأثیری** بر **ویوهای ادمین** یا فیلدهای معمولی در فرم‌های بخش مدیریت. ندارد
* When a field is used across multiple components, its `display` behavior remains consistent in each.
* وقتی فیلدی در چندین کامپوننت استفاده می‌شود، رفتار `display` آن در هرکدام یکسان می‌ماند.

---

## 11. Wrapping Up
## ۱۱. جمع‌بندی

**[00:14:18](https://www.youtube.com/watch?v=dhVVQP4KS3Q&t=00h14m18s)**

You've now learned how to:
اکنون یاد گرفته‌اید چگونه':

* Create and configure global fields in JCB.
* فیلدهای سراسری را در جوملا کامپوننت بیلدر ایجاد و پیکربندی کنید.
* Control their display between Global Config and Menu Params using the `display` property.
* نمایش آن‌ها را بین پیکربندی سراسری و پارامترهای منو با استفاده از ویژگی `display` کنترل کنید.
* Correctly assign fields to tabs that align with your site view names.
* فیلدها را به‌درستی به تب‌هایی اختصاص دهید که با نام‌های ویوی سایت شما هم‌خوانی دارند.

If you encounter issues or have feature requests:
اگر با مشکلی روبه‌رو شدید یا درخواست قابلیتی دارید:

* Visit the [JCB Forum](https://github.com/orgs/joomengine/discussions)
* به [انجمن JCB](https://github.com/orgs/joomengine/discussions) سر بزنید
* Or open an issue on [GitHub](https://github.com/vdm-io/Joomla-Component-Builder/issues)
* یا در [گیت‌هاب](https://github.com/vdm-io/Joomla-Component-Builder/issues) یک مشکل ثبت کنید

---

### **Summary Table**
### **جدول خلاصه**

| Goal               | `display` Setting | Visible In    |
| ------------------ | ----------------- | ------------- |
| Both Global + Menu | *(blank)*         | Both          |
| Global Config only | `config`          | Global Config |
| Menu Params only   | `menu`            | Menu Options  |
| هدف               | `display` تنظیم | قابل‌مشاهده در    |
| ------------------ | ----------------- | ------------- |
| هر دو سراسری + منو | *(خالی)*         | هر دو          |
| فقط پیکربندی سراسری | `config`          | پیکربندی سراسری |
| فقط پارامترهای منو   | `menu`            | گزینه‌های منو  |

---
