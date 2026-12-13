# Join Fields in the Admin List View with Field Relations
# پیوند دادن فیلدها در ویوی لیست ادمین با روابط فیلد

## Introduction
## مقدمه

[00:00:00](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

Joomla Component Builder (JCB) version **2.8** introduced a powerful new feature: **Field Relations** for joining fields directly within the **Admin List View**.
This allows you to **combine multiple field values into a single display column** while keeping the ability to **filter and search** using those same fields.
جوملا کامپوننت بیلدر (JCB) نسخه **2.8** قابلیت قدرتمند جدیدی را معرفی کرد: **روابط فیلد** برای پیوند مستقیم فیلدها در **ویوی لیست ادمین**.
این قابلیت به شما امکان می‌دهد **مقادیر چندین فیلد را در یک ستون نمایشی ترکیب کنید** و در عین حال امکان **فیلتر و جست‌وجو** با استفاده از همان فیلدها را حفظ کنید.

> If you've used **custom scripting** in your component list views before upgrading, note that the new build structure may affect your custom code placement. After upgrading, review and reinsert any custom code snippets where needed.
> اگر پیش از ارتقا از '**اسکریپت‌نویسی سفارشی** در ویوهای لیست کامپوننت خود استفاده کرده‌اید، توجه داشته باشید که ساختار بیلد جدید ممکن است بر محل قرارگیری کد سفارشی شما تأثیر بگذارد. پس از ارتقا، قطعه‌کدهای سفارشی را در صورت نیاز بازبینی و دوباره درج کنید.

---

## What the Feature Does
## این قابلیت چه کاری انجام می‌دهد

[00:01:27](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m27s)

The **Admin Field Relations** feature lets you **join multiple field values** into one combined display column.
For example, you can combine a **preacher's name**, **email**, and **website** into a single list entry that shows whichever field has a value - while still keeping filtering and linking functionality intact.
قابلیت **روابط فیلدهای ادمین** به شما امکان می‌دهد **مقادیر چندین فیلد را به هم پیوند دهید** و آن‌ها را در یک ستون نمایشی ترکیب‌شده نمایش دهید.
برای مثال، می‌توانید نام **واعظ'**، **ایمیل**، و **وب‌سایت** را در یک ورودی فهرست ترکیب کنید که هر فیلد دارای مقدار را نمایش دهد- در حالی که قابلیت‌های فیلترکردن و پیونددهی همچنان حفظ می‌شوند.

### Example Scenario
### سناریوی نمونه

Using the *Sermon Distributor* component, you may want your Preachers list to display:
با استفاده از کامپوننت *توزیع‌کننده موعظه*، ممکن است بخواهید فهرست واعظان شما نمایش داده شود:

* **Name**
* **نام**
* **Email (if present)**, or
* **ایمیل (در صورت وجود)**، یا
* **Website (if no email)**
* **وب‌سایت (اگر ایمیلی نیست)**

All in one column beside the preacher's name.
همه در یک ستون کنار نام مبلغ's name.

---

## Creating an Admin Field Relation
## ایجاد یک رابطه فیلد ادمین

[00:02:35](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m35s)

1. Open **Component Builder → Admin Views**.
1. باز کنید **Component Builder → ویوهای ادمین**.
2. Choose your target admin view (e.g., *Preachers*).
2. ویوی مدیریتی مقصدتان را انتخاب کنید (e.g.، *Preachers*).
3. Scroll to the **Fields** area.
3. به بخش **Fields** بروید.
4. At the bottom, click **"Create admin fields relations for this admin view"**.
4. در پایین، کلیک کنید **"ایجاد روابط فیلدهای ادمین برای این ویوی ادمین"**.
5. You'll be taken to the **Admin Fields Relations Builder**.
5. به '**Admin Fields Relations Builder**. منتقل می‌شوید

Here you can define how the fields should be joined and in which area the relation will act.
در اینجا می‌توانید تعیین کنید فیلدها چگونه به هم پیوند داده شوند و رابطه در کدام ناحیه اعمال شود.

---

## Understanding the "Area" Column
## شناخت ستون "Area"

[00:03:43](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h03m43s)

The **Area** setting determines where your relation logic applies:
تنظیم **Area** مشخص می‌کند منطق ارتباط شما در کجا اعمال می‌شود:

* **Model (Before Modelling):** modify data before JCB processes it.
* **مدل (پیش از مدل‌سازی):** داده‌ها را پیش از پردازش آن توسط JCB تغییر دهید.
* **Model (After Modelling):** modify data after JCB structures it.
* **مدل‌سازی (پس از مدل‌سازی):** داده‌ها را پس از ساختاربندی آن توسط JCB تغییر دهید.
* **View:** modify or combine the generated HTML output.
* **ویو:** خروجی HTML تولیدشده را تغییر دهید یا ترکیب کنید.

If you need to modify raw values (e.g., plain text or numbers), use **Model**.
If you want to manipulate how the HTML renders, use **View**.
اگر لازم است مقادیر خام را تغییر دهید (e.g.، متن ساده یا اعداد)، از **Model**.
اگر می‌خواهید نحوه رندر شدن HTML را دست‌کاری کنید، از **View**. استفاده کنید

---

## Example: Targeting the Model Area
## مثال: هدف‌گیری ناحیهٔ مدل

[00:06:52](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m52s)

1. In the **Admin Field Relations Builder**, choose your **Name** field.
1. در **سازندهٔ روابط فیلد ادمین**، فیلد **نام** خود را انتخاب کنید.
2. Add **Email** and **Website** as the joined fields.
2. افزودن **Email** و **Website** به‌عنوان فیلدهای پیوسته.
3. Set **Area** to **Model**.
3. **منطقه** را روی **مدل**. تنظیم کنید
4. Choose **Joint Type: Concatenation**.
4. انتخاب **نوع اتصال: الحاق**.
5. Under **Glue**, specify what separates the values (e.g., comma, arrow, or space).
5. در بخش **Glue**، مشخص کنید چه چیزی مقادیر را از هم جدا می‌کند (e.g.، کاما، پیکان، یا فاصله).

When compiled, the joined output appears in the list view like this:
پس از کامپایل، خروجیِ پیوسته در ویوی لیست به این شکل نمایش داده می‌شود:

```
John Doe, johndoe@example.com
```

You can customize the glue or use PHP logic for dynamic behavior.
می‌توانید چسب را سفارشی‌سازی کنید یا برای رفتار پویا از منطق PHP استفاده کنید.

---

## Using PHP Code in Relations
## استفاده از کد PHP در روابط

[00:09:32](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m32s)

You can replace the glue option with **custom PHP code** by selecting the **"Code"** type.
JCB uses field IDs wrapped in curly braces `{}` to reference fields (e.g., `{1222}` for email, `{280}` for website).
می‌توانید گزینهٔ اتصال را با **کد PHP سفارشی** جایگزین کنید با انتخاب نوع **"Code"**.
JCB برای ارجاع به فیلدها از شناسه‌های فیلد که در آکولاد قرار می‌گیرند استفاده می‌کند `{}` برای نمونه (e.g.، `{1222}` برای ایمیل، `{280}` برای وب‌سایت).

Example PHP snippet:
قطعه‌کد PHP نمونه:

```php
if (!empty($item->{1222})) {
    $details = $item->{1222};
} elseif (!empty($item->{280})) {
    $details = $item->{280};
} else {
    $details = '';
}
```

> **Tip:** Once you confirm which field IDs map to which values, remove JCB's generated comments for cleaner output.
> **نکته:** پس از اطمینان از اینکه کدام شناسه‌های فیلد با کدام مقادیر مطابقت دارند، توضیحات تولیدشده توسط JCB' را برای خروجی تمیزتر حذف کنید.

You can use any valid PHP logic or even call functions for advanced behavior.
برای رفتارهای پیشرفته می‌توانید از هر منطق معتبر PHP استفاده کنید یا حتی توابع را فراخوانی کنید.

---

## Limitation: One Target per List Field
## محدودیت: فقط یک هدف برای هر فیلد لیست

[00:13:28](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h13m28s)

Each list field can only be targeted **once** in the Field Relations.
If you attempt to use the same field multiple times, only one relation will apply.
هر فیلد فهرست را می‌توان فقط یک‌بار هدف قرار داد **once** در روابط فیلد.
اگر تلاش کنید از یک فیلد چندین بار استفاده کنید، فقط یک رابطه اعمال خواهد شد.

---

## Testing the Output
## آزمایش خروجی

[00:14:44](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h14m44s)

After compiling and installing your component:
پس از کامپایل و نصب کامپوننت خود:

* Records with an email display the **email**.
* رکوردهای دارای ایمیل **ایمیل**. را نمایش می‌دهند
* Records without an email display the **website**.
* رکوردهای بدون ایمیل **وب‌سایت**. را نمایش می‌دهند
* Records with neither show a blank entry.
* رکوردهایی که هیچ‌کدام را ندارند ورودی خالی نشان می‌دهند.

---

## Targeting the View Area
## هدف‌گذاری ناحیهٔ ویو

[00:15:53](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h15m53s)

When **Area** is set to **View**, you're joining the **HTML code blocks** JCB builds for each field, not the raw database values.
وقتی **Area** روی **View**، تنظیم شود' بلوک‌های کد **HTML** را که JCB برای هر فیلد می‌سازد به هم متصل می‌کنید، نه مقادیر خام دیتابیس را.

Example placeholders:
پلیس‌هولدرهای نمونه:

```
[field=199]
[field=1222]
[field=280]
```

These placeholders represent full HTML blocks for each field (including links, permissions, and formatting).
You can combine them, remove unnecessary comments, and even insert HTML tags or PHP as needed.
این پلیس‌هولدرها بلوک‌های کامل HTML را برای هر فیلد نشان می‌دهند (، از جمله پیوندها، مجوزها و قالب‌بندی).
می‌توانید آن‌ها را ترکیب کنید،، توضیحات غیرضروری را حذف کنید و حتی در صورت نیاز برچسب‌های HTML یا PHP درج کنید.

---

## Example: Concatenation in View Area
## نمونه: الحاق در ناحیهٔ ویو

[00:18:32](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h18m32s)

1. Use the **Concatenation** joint type.
1. از نوع اتصال **Concatenation** استفاده کنید.
2. Set the glue to `<br/>` to separate each value on a new line.
2. اتصال را روی `<br/>` تنظیم کنید تا هر مقدار در خطی جدید جدا شود.
3. Compile and install.
3. کامپایل و نصب کنید.

Now, your list view displays:
اکنون، ویوی لیست شما نمایش می‌دهد:

```
Leonard Ravenhill
leonard@example.com
ravenhill.org
```

Each field's HTML (links, permissions, etc.) is preserved.
HTML هر فیلد' (پیوندها،، مجوزها و غیره.) حفظ می‌شود.

---

## Advanced Demonstration: Combining Linked Fields
## نمایش پیشرفته: ترکیب فیلدهای پیونددار

[00:22:15](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h22m15s)

You can join **related table fields** (like Preacher and Sermon) while keeping both links active.
می‌توانید فیلدهای جدول مرتبط **** (مانند Preacher و Sermon) را به هم متصل کنید و هر دو پیوند را فعال نگه دارید.

Steps:
مراحل:

1. In the **Sermons Admin View**, open **Fields**.
1. در ویوی مدیریتی موعظه‌ها **Sermons Admin View**، را باز کنید و **فیلدها**. را انتخاب کنید
2. Remove *Preacher* from "Show in List View" but keep it as a **Filter** and **Link**.
2. *واعظ* را از "نمایش در ویوی لیست" حذف کنید اما آن را به‌عنوان **فیلتر** و **پیوند**. نگه دارید
3. Go to **Field Relations → New Relation**.
3. به **روابط فیلد → رابطه جدید**. بروید
4. Choose:
4. انتخاب کنید:

   * **List Field:** Name
   * **فیلد لیست:** نام
   * **Join Field:** Preacher
   * **فیلد اتصال:** واعظ
   * **Area:** View
   * **ناحیه:** ویو
   * **Glue:** Space
   * **جداکننده:** فاصله
5. Compile and install.
5. کامپایل و نصب کنید.

The list view now shows:
ویوی لیست اکنون نمایش می‌دهد:

```
Ten Shekels and a Shirt  Paris Reidhead
```

Both values remain clickable, linking to their respective views.
هر دو مقدار همچنان قابل کلیک هستند، و به ویوهای مربوطه پیوند می‌دهند.

---

## How It Works in the Code
## نحوه کار در کد

[00:26:16](https://www.youtube.com/watch?v=hh4IIPmYIY8&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h26m16s)

In the model:
در مدل:

```php
$query->select($db->quoteName('a.name'));
$query->select($db->quoteName('preacher.name', 'preacher_name'));
```

In the view:
در ویو:

```php
<?php echo $this->escape($item->preacher_name); ?>
```

JCB automatically handles:
JCB به‌طور خودکار مدیریت می‌کند:

* Table joins
* اتصال‌های جدول
* Permission checks
* بررسی‌های مجوز
* Link generation
* ایجاد پیوند
* Proper escaping and rendering
* گریزدهی و رندر مناسب

---

## Best Practices and Tips
## بهترین روش‌ها و نکته‌ها

* **Always test** your joined fields after compilation and installation.
* **همیشه آزمایش کنید** فیلدهای متصل خود را پس از کامپایل و نصب.
* **Use "View"** area when you want to preserve HTML and links.
* **از ناحیه "ویو"** زمانی استفاده کنید که می‌خواهید HTML و پیوندها را حفظ کنید.
* **Use "Model"** area for manipulating raw values or adding PHP logic.
* **از ناحیه "مدل"** برای دست‌کاری مقادیر خام یا افزودن منطق PHP استفاده کنید.
* **Don't reuse a target field** more than once per view.
* **از '** فیلد هدف را بیش از یک بار در هر ویو استفاده نکنید.
* **Keep track of field IDs** when writing custom code.
* **هنگام نوشتن کد سفارشی Custom Code شناسه‌های فیلد را پیگیری کنید** .
* **Use JCB's GitHub issues** to report unexpected behaviors.
* **برای گزارش رفتارهای غیرمنتظره از issues گیت‌هاب JCB استفاده کنید'**.

---

## Summary
## خلاصه

This feature simplifies what previously required custom PHP manipulation.
Now, you can easily **join multiple fields in admin list views** using JCB's GUI while keeping full control over filtering, linking, and display logic.
این قابلیت کاری را ساده می‌کند که پیش‌تر به دست‌کاری سفارشی PHP نیاز داشت.
اکنون، می‌توانید به‌آسانی **چندین فیلد را در ویوهای لیست ادمین به هم پیوند دهید** و با استفاده از رابط گرافیکی JCB'، کنترل کامل بر فیلترکردن، پیونددهی و منطق نمایش را حفظ کنید.

It's a major quality-of-life improvement for developers creating advanced Joomla components with dynamic, readable, and powerful list views.
این یک بهبود چشمگیر در کیفیت زندگی توسعه‌دهندگانی است که کامپوننت‌های پیشرفته جوملا را با ویوهای لیست پویا' خوانا- و قدرتمند- ایجاد می‌کنند، ، .

---
