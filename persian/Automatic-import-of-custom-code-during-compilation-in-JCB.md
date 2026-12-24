# Automatic Import of Custom Code During Compilation In JCB
# درون‌ریزی خودکار کد سفارشی هنگام کامپایل در JCB

[00:00:00](https://www.youtube.com/watch?v=DFMfIl-VkSk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
(_Click on these time links to see Youtube video_)
(_برای دیدن ویدیوی Youtube روی پیوندهای زمانی کلیک کنید_)

---

## 1. Introduction to Custom Code
## ۱. معرفی کد سفارشی

**[00:00:00](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h00m00s)**

The **Custom Code** feature in Joomla Component Builder (JCB) is a powerful addition that allows developers to seamlessly integrate their manually written code into the component workflow. This feature works alongside the **Dynamic Get** system and ensures that any custom modifications added to compiled components are automatically tracked, stored, and re-applied on subsequent compilations.
قابلیت **Custom Code** در جوملا کامپوننت بیلدر (JCB) افزوده‌ای قدرتمند است که به توسعه‌دهندگان اجازه می‌دهد کدهایی را که خودشان نوشته‌اند به‌طور یکپارچه در روند کار کامپوننت ادغام کنند. این قابلیت در کنار سیستم **Dynamic Get** کار می‌کند و تضمین می‌کند هرگونه تغییر سفارشی که به کامپوننت‌های کامپایل‌شده افزوده می‌شود، به‌طور خودکار ردیابی، ذخیره و در کامپایل‌های بعدی دوباره- اعمال شود.

You will rarely need to edit these custom code entries directly in JCB's UI. Instead, most editing happens inside your preferred **code editor** (e.g., VS Code, PHPStorm, Sublime Text).
به‌ندرت لازم است این ورودی‌های کد سفارشی را مستقیماً در رابط کاربری JCB'ویرایش کنید. در عوض، بیشتر ویرایش‌ها در **ویرایشگر کد** دلخواه شما انجام می‌شود (برای.مثال.، VS Code، PHPStorm، Sublime Text).

---

## 2. Purpose of the Custom Code Feature
## ۲. هدف قابلیت کد سفارشی

**[00:00:39](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h00m39s)**

This feature is designed for developers who prefer to code directly in their editor. The typical workflow looks like this:
این قابلیت برای توسعه‌دهندگانی طراحی شده است که ترجیح می‌دهند مستقیماً در ویرایشگر خود کدنویسی کنند. گردش‌کار معمول به این صورت است:

1. **Create** a component using JCB.
1. با استفاده از JCB یک کامپوننت **ایجاد کنید**.
2. **Compile and install** it on the same Joomla site.
2. آن را در همان سایت جوملا **کامپایل و نصب کنید**.
3. **Modify or add code** manually in the compiled files.
3. **تغییر دهید یا کد اضافه کنید** به‌صورت دستی در فایل‌های کامپایل‌شده.
4. On the next **compilation**, JCB automatically:
4. در **کامپایل** بعدی، JCB به‌طور خودکار:

   * Extracts that new or modified code.
   * کد جدید یا تغییر‌یافته را استخراج می‌کند.
   * Stores it in the **Custom Code** section.
   * آن را در بخش **کد سفارشی** ذخیره می‌کند.
   * Re-inserts it into the correct location within the component.
   * آن را-دوباره در مکان درست درون کامپوننت درج می‌کند.

This system prevents you from losing your changes when recompiling.
این سامانه مانع از دست رفتن تغییرات شما هنگام کامپایل مجدد می‌شود.

> **Note:** The feature is still in **beta**, and users are encouraged to provide feedback for refinement.
> **[00:01:45](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h01m45s)**
> **یادداشت:** این قابلیت هنوز در **نسخهٔ بتا** است، و کاربران تشویق می‌شوند برای بهبود آن بازخورد ارائه دهند.
> **[00:01:45](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h01m45s)**

---

## 3. Editing Code in Your Editor
## ۳. ویرایش کد در ویرایشگر شما

**[00:02:28](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h02m28s)**

To test the feature:
برای آزمایش این قابلیت:

1. Open your Joomla site's root directory in a code editor.
1. دایرکتوری ریشه سایت جوملای خود را'در یک ویرایشگر کد باز کنید.
2. Navigate to `administrator/components/com_demo` (assuming you're using the **Demo Component**).
2. به `administrator/components/com_demo` (بروید با فرض اینکه' از **کامپوننت نمایشی**). استفاده می‌کنید
3. Open a main PHP file such as `index.php`.
3. یک فایل PHP اصلی مانند `index.php` را باز کنید.
4. Add some simple custom scripting or comments.
4. چند اسکریپت یا توضیح سادهٔ سفارشی اضافه کنید.

This modification will later be detected by JCB during compilation.
این تغییر بعداً هنگام کامپایل توسط JCB شناسایی می‌شود.

---

## 4. Custom Code Conventions
## ۴. قراردادهای کد سفارشی

**[00:03:04](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h03m04s)**

Custom code uses specific placeholder tags that JCB can recognize and manage. These placeholders mark where your code begins and ends.
کد سفارشی از برچسب‌های پلیس هولدر مشخصی استفاده می‌کند که JCB می‌تواند آن‌ها را شناسایی و مدیریت کند. این پلیس هولدرها محل آغاز و پایان کد شما را مشخص می‌کنند.

### a. Insertion Tags
### الف. برچسب‌های درج

To **insert** new code:
برای **درج** کد جدید:

```php
/***[INSERT<>$$$$]***/
// Your custom PHP code here
/***[/INSERT<>$$$$]***/
```

For HTML blocks, wrap the same markers with HTML comments:
برای بلوک‌های HTML، همان نشانگرها را با توضیحات HTML دربر بگیرید:

```html
<!--***[INSERT<>$$$$]***-->
<!-- Your custom markup here -->
<!--***[/INSERT<>$$$$]***-->
```

### b. Replacement Tags
### ب. برچسب‌های جایگزینی

To **replace** existing code:
برای **جایگزینی** کد موجود:

```php
/***[REPLACE<>$$$$]***/
// Your replacement PHP code here
/***[/REPLACE<>$$$$]***/
```

### c. After Compilation
### ج. پس از کامپایل

Once compiled, JCB updates these placeholders:
پس از کامپایل، JCB این پلیس هولدرها را به‌روزرسانی می‌کند:

* It changes `[INSERT<>$$$$]` to `[INSERTED<>$$$$23]`, where `23` is the **custom code ID** in JCB.
* `[INSERT<>$$$$]` را به `[INSERTED<>$$$$23]` تغییر می‌دهد، که در آن `23` **شناسهٔ کد سفارشی** در JCB است.
* **Do not modify this number.** It's critical for future compilations.
* **این عدد را تغییر ندهید.** این' عدد برای کامپایل‌های بعدی حیاتی است.

> **Tip:**
> If you later modify your code, re-add the diamond brackets `<>` to indicate that JCB should update the stored version.
> **نکته:**
> اگر بعداً کد خود را تغییر دادید، براکت‌های لوزی را دوباره- اضافه کنید `<>` تا نشان دهید JCB باید نسخه ذخیره‌شده را به‌روزرسانی کند.

For a side-by-side comparison of manual snippet injection and hash automation, see the [JCB Custom Codes Overview](./JCB-Custom-Codes.md).
برای مقایسه‌ای کنار-به-کنارِ تزریق دستی قطعه‌کد و خودکارسازی با هش، به [مرور کدهای سفارشی JCB](./JCB-Custom-Codes.md). مراجعه کنید

---

## 5. Limitations of Custom Code
## ۵. محدودیت‌های کد سفارشی

**[00:05:30](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h05m30s)**

There are a few important limitations when using custom code tags:
هنگام استفاده از برچسب‌های کد سفارشی چند محدودیت مهم وجود دارد:

* **Spacing:** Custom code blocks must be at least **6-8 lines apart**.
* **فاصله‌گذاری:** بلوک‌های کد سفارشی باید دست‌کم **6-8 خط با هم فاصله داشته باشند**.
* **Fingerprinting:** JCB creates a **fingerprint** (context snapshot) of a few lines before and after your insertion. If that context changes too much, JCB won't recognize where to re-insert the code.
* **اثر انگشت‌گذاری:** JCB یک **اثر انگشت** (تصویر فوری از بافت) چند خط پیش و پس از محل درج شما ایجاد می‌کند. اگر آن بافت بیش از حد تغییر کند، JCB تشخیص'نمی‌دهد که کد را کجا دوباره-درج کند.
* If the fingerprint changes, JCB will:
* اگر اثر انگشت تغییر کند، JCB:

  * Skip reinsertion and display a **warning** during compilation.
  * از درج مجدد صرف‌نظر می‌کند و هنگام کامپایل یک **هشدار** نمایش می‌دهد.
  * Insert the code as **escaped**, preventing it from breaking your component.
  * کد را به‌صورت **گریز داده‌شده** درج کنید، تا از مختل‌شدن کامپوننتتان جلوگیری شود.

> This fingerprinting system prevents accidental overwrites and ensures stable automated merging.
> این سامانهٔ اثر انگشت‌گذاری از بازنویسی تصادفی جلوگیری می‌کند و ادغام خودکار پایدار را تضمین می‌کند.

---

## 6. Demonstration - Replace Example
## ۶. نمایش - مثال جایگزینی

**[00:08:00](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h08m00s)**

1. Open the **Demo Component's** main file.
1. فایل اصلی **کامپوننت نمایشی's** را باز کنید.
2. Add your replacement tags:
2. برچسب‌های جایگزین خود را اضافه کنید:

   ```php
   /***[REPLACE<>$$$$]***/
   echo 'hi, it worked!';
   /***[/REPLACE<>$$$$]***/
   ```
3. Save your file and re-compile the component in JCB.
3. فایل خود را ذخیره کنید و کامپوننت را در JCB دوباره-کامپایل کنید.

After compilation, check the **Custom Code** tab in JCB:
پس از کامپایل، زبانه **Custom Code** را در JCB بررسی کنید:

* You'll see your entry listed with its **path** and **fingerprint hashes**.
* ورودی‌تان را در فهرست همراه با 'مسیر** و **هش‌های اثرانگشت** خواهید دید**.
* The interface shows both **start** and **end** fingerprints for replacements.
* رابط کاربری اثرانگشت‌های **start** و **end** را برای جایگزینی‌ها نشان می‌دهد.

---

## 7. Verifying Replacement in the Editor
## ۷. بررسی جایگزینی در ویرایشگر

**[00:10:03](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h10m03s)**

Once you reinstall the compiled component:
پس از نصب دوباره کامپوننت کامپایل‌شده:

* The code will appear correctly inserted and tagged as **replaced**.
* کد به‌درستی درج‌شده و با برچسب **جایگزین‌شده** نمایش داده می‌شود.
* An ID number (e.g., `23`) will be added to track it in the system.
* یک شماره شناسه(e.g.، `23`) برای پیگیری آن در سیستم اضافه خواهد شد.
* If you later edit this code, remember to add back the `<>` symbols before recompiling.
* اگر بعداً این کد را ویرایش کردید، پیش از کامپایل مجدد به یاد داشته باشید که نمادهای `<>` را دوباره اضافه کنید.

---

## 8. Demonstration - Insert Example
## ۸. نمایش - مثال درج

**[00:11:32](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h11m32s)**

Follow these steps to test **insertions**:
برای آزمایش **درج‌ها** این مراحل را دنبال کنید:

1. In your editor, move at least **8 lines** below any existing tag.
1. در ویرایشگر خود، دست‌کم **8 خط** پایین‌تر از هر برچسب موجود بروید.
2. Add an insertion block:
2. یک بلوک درج اضافه کنید:

   ```php
   /***[INSERT<>$$$$]***/
   echo 'New insert block added!';
   /***[/INSERT<>$$$$]***/
   ```
3. Save and compile your component again.
3. کامپوننت خود را ذخیره و دوباره کامپایل کنید.

Before reinstalling, open the **Custom Code** tab in JCB:
پیش از نصب مجدد، زبانه **Custom Code** را در JCB باز کنید:

* You should see the new insertion listed.
* باید درج جدید را در فهرست ببینید.
* Only the **start hash** is required for insertions (no ending hash).
* برای درج‌ها فقط **هش آغاز** لازم است (بدون هش پایانی).

After installation, your code will appear with `INSERTED` status and a unique ID.
پس از نصب، کد شما با وضعیت `INSERTED` و یک شناسه منحصربه‌فرد نمایش داده می‌شود.

---

## 9. Updating Custom Code
## ۹. به‌روزرسانی کد سفارشی

**[00:14:34](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h14m34s)**

To update inserted or replaced code:
برای به‌روزرسانی کد درج‌شده یا جایگزین‌شده:

1. Edit your code in the editor.
1. کد خود را در ویرایشگر ویرایش کنید.
2. Add the diamond symbols `<>` back to the tag.
2. نمادهای لوزی `<>` را دوباره به برچسب اضافه کنید.
3. Save the file.
3. فایل را ذخیره کنید.
4. Re-compile and reinstall your component.
4. کامپوننت خود را دوباره-کامپایل و نصب کنید.

JCB will automatically detect the change and update its stored version in the database.
JCB به‌طور خودکار تغییر را تشخیص می‌دهد و نسخه ذخیره‌شده آن را در دیتابیس به‌روزرسانی می‌کند.

---

## 10. Handling Fingerprint Warnings
## ۱۰. رسیدگی به هشدارهای اثرانگشت

**[00:15:18](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h15m18s)**

If the code surrounding your insertion or replacement changes:
اگر کد پیرامون درج یا جایگزینی شما تغییر کند:

* JCB may not find the original fingerprint.
* ممکن است JCB اثرانگشت اصلی را پیدا نکند.
* The system will **insert the code escaped** (disabled), so it doesn't break your component.
* سیستم **کد را به‌صورت escape** (غیرفعال)، درج می‌کند تا کامپوننت شما را خراب نکند't.
* This ensures your manually added code is never lost or misplaced.
* این کار تضمین می‌کند که کد افزوده‌شده به‌صورت دستی هرگز از بین نمی‌رود یا در جای نادرستی قرار نمی‌گیرد.

For replacements, this process is more complex because the replaced code might not be removed automatically. Always review warnings in the compiler output.
برای جایگزینی‌ها، این فرایند پیچیده‌تر است زیرا ممکن است کد جایگزین‌شده به‌طور خودکار حذف نشود. همیشه هشدارهای خروجی کامپایلر را بررسی کنید.

---

## 11. Distribution Settings
## ۱۱. تنظیمات توزیع

**[00:16:21](https://www.youtube.com/watch?v=DFMfIl-VkSk&t=00h16m21s)**

When your component is ready for **distribution**:
وقتی کامپوننت شما برای **توزیع** آماده است:

1. In JCB, switch the component to **"Production mode."**
1. در JCB، کامپوننت را به **"حالت تولید."** تغییر دهید
2. On the next compilation, JCB will:
2. در کامپایل بعدی، JCB موارد زیر را انجام می‌دهد:

   * Remove all placeholder tags.
   * همه برچسب‌های پلیس هولدر را حذف می‌کند.
   * Exclude the custom code management markers.
   * نشانگرهای مدیریت کد سفارشی را مستثنا می‌کند.

This ensures your distributed component is clean and ready for deployment.
این کار تضمین می‌کند که کامپوننت توزیع‌شده شما پاک‌سازی شده و آماده استقرار باشد.

---

## 12. Summary
## ۱۲. خلاصه

| Feature                    | Description                                                         |
| -------------------------- | ------------------------------------------------------------------- |
| **Automatic Extraction**   | JCB reads and stores your custom scripts on compilation.            |
| **Automatic Reinsertion**  | When recompiled, your scripts are added back in the correct places. |
| **Insert & Replace Tags**  | Use `INSERT` for new code, `REPLACE` for existing code.             |
| **Fingerprint Protection** | Keeps your manual edits safe by validating code context.            |
| **Production Switch**      | Removes tags for public release.                                    |
| قابلیت                    | توضیحات                                                         |
| -------------------------- | ------------------------------------------------------------------- |
| **استخراج خودکار**   | JCB اسکریپت‌های سفارشی شما را هنگام کامپایل می‌خواند و ذخیره می‌کند.            |
| **درج مجدد خودکار**  | هنگام کامپایل مجدد، اسکریپت‌های شما در مکان‌های صحیح دوباره اضافه می‌شوند. |
| **درج & جایگزینی برچسب‌ها**  | برای کد جدید از `INSERT` استفاده کنید، برای کد موجود از `REPLACE` استفاده کنید.             |
| **محافظت با اثرانگشت** | با اعتبارسنجی بافت کد ویرایش‌های دستی شما را ایمن نگه می‌دارد.            |
| **تغییر وضعیت تولید**      | برچسب‌ها را برای انتشار عمومی حذف می‌کند.                                    |

---

## 13. Key Takeaways
## ۱۳. نکات کلیدی

* Always space custom code blocks at least 8 lines apart.
* همیشه بین بلوک‌های کد سفارشی دست‌کم 8 خط فاصله بگذارید.
* Never change the auto-generated ID after compilation.
* هرگز شناسهٔ خودکار-تولیدشده را پس از کامپایل تغییر ندهید.
* Use the diamond brackets `<>` when you want JCB to detect an update.
* هرگاه می‌خواهید JCB یک به‌روزرسانی را تشخیص دهد از کروشه‌های لوزی `<>` استفاده کنید.
* Test your custom code with a **Demo Component** before production use.
* پیش از استفاده در محیط عملیاتی کد سفارشی خود را با یک **کامپوننت آزمایشی** آزمایش کنید.
* Monitor the **Custom Code** tab for all extracted and managed scripts.
* زبانه **کد سفارشی** را برای همهٔ اسکریپت‌های استخراج‌شده و مدیریت‌شده زیر نظر داشته باشید.

---
