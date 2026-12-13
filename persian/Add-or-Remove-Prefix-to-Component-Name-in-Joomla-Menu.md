# Add or Remove Prefix to Component Name in Joomla Menu
# افزودن یا حذف پیشوند به نام کامپوننت در منوی جوملا

This tutorial explains the new Joomla Component Builder (JCB) feature that allows developers to **add or remove a prefix** from the component name displayed in the Joomla menu. This customization helps you brand or visually distinguish your component entries within the Joomla admin interface.
این آموزش قابلیت جدید جوملا کامپوننت بیلدر (JCB) را توضیح می‌دهد که به توسعه‌دهندگان اجازه می‌دهد **پیشوندی را به نام کامپوننت نمایش‌داده‌شده در منوی جوملا اضافه یا از آن حذف کنند**. این سفارشی‌سازی به شما کمک می‌کند ورودی‌های کامپوننت خود را در رابط ادمین جوملا برندسازی کنید یا از نظر بصری متمایز سازید.

---

## 1. Understanding the Menu Prefix
## ۱. آشنایی با پیشوند منو

[00:00:00](https://www.youtube.com/watch?v=vwZyhKp_L38&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

In earlier versions of JCB, components automatically included a prefix symbol (like a small arrow) before their name in the Joomla admin menu. For example, your component might appear as:
در نسخه‌های قبلی JCB، کامپوننت‌ها به‌طور خودکار یک نماد پیشوند (مانند یک پیکان کوچک) را پیش از نامشان در منوی ادمین جوملا درج می‌کردند. برای مثال، کامپوننت شما ممکن بود به این صورت نمایش داده شود:

```
Component Builder
```

With the new feature, you can now **customize or remove this prefix** entirely.
با قابلیت جدید، اکنون می‌توانید این پیشوند را **سفارشی کنید یا کاملاً حذف کنید**.

---

## 2. Accessing the Global Configuration
## ۲. دسترسی به پیکربندی سراسری

[00:00:26](https://www.youtube.com/watch?v=vwZyhKp_L38&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m26s)

1. In JCB, open your component.
1. در JCB، کامپوننت خود را باز کنید.
2. Navigate to the **Global** tab within the component's configuration.
2. به زبانهٔ **سراسری** در پیکربندی' کامپوننت بروید.
3. Look for the **Add Menu Prefix** setting.
3. تنظیم **افزودن پیشوند منو** را پیدا کنید.

Here, you can:
در اینجا، می‌توانید:

* Set **"No"** to remove the prefix completely.
* برای حذف کامل پیشوند **"No"** را تنظیم کنید.
* Enter a **custom prefix** string or symbol.
* یک رشته یا نماد **پیشوند سفارشی** وارد کنید.
* Leave the field as-is to use the **default arrow (>)**.
* فیلد را همان‌طور- بگذارید تا از **پیکان پیش‌فرض (>)**. استفاده شود

> **Tip:** You do not need to manually add a space after the prefix - JCB automatically includes one.
> **نکته:** لازم نیست پس از پیشوند به‌صورت دستی فاصله اضافه کنید - JCB به‌طور خودکار یک فاصله درج می‌کند.

---

## 3. Using HTML Character Entities for Symbols
## ۳. استفاده از موجودیت‌های نویسه‌ای HTML برای نمادها

[00:00:56](https://www.youtube.com/watch?v=vwZyhKp_L38&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m56s)

Because the prefix is stored in an XML file, any special or non-standard characters must be represented as **HTML character entities**.
ازآنجاکه پیشوند در یک فایل XML ذخیره می‌شود، هر نویسهٔ خاص یا غیراستاندارد- باید به‌صورت **موجودیت‌های نویسهٔ HTML**. نمایش داده شود

For example:
برای مثال:

* `&#9658;` → ►
* `&#10003;` → ✓
* `&#8857;` → ⊙

You can find a full list of HTML entities here:
[HTML Character Entities Reference (w3schools.com)](https://www.w3schools.com/html/html_entities.asp)
فهرست کامل موجودیت‌های HTML را می‌توانید اینجا بیابید:
[مرجع موجودیت‌های نویسه‌ای HTML (w3schools.com)](https://www.w3schools.com/html/html_entities.asp)

You may also use your **company name** or a short **text prefix** instead of a symbol. For instance:
همچنین می‌توانید به‌جای نماد از **نام شرکت** یا یک **پیشوند متنی** کوتاه استفاده کنید. برای نمونه:

```
JCB MyComponent
```

---

## 4. Example: Changing the Prefix Symbol
## ۴. مثال: تغییر نماد پیشوند

[00:01:36](https://www.youtube.com/watch?v=vwZyhKp_L38&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m36s)

To demonstrate, let's change the prefix to a small circle symbol:
برای نمونه، بیایید پیشوند را به نماد یک دایرهٔ کوچک تغییر دهیم':

1. Copy the HTML entity:
1. موجودیت HTML را کپی کنید:

   ```
   &#8857;
   ```
2. Paste it into the **Add Menu Prefix** field.
2. آن را در فیلد **افزودن پیشوند منو** جای‌گذاری کنید.
3. Click **Save & Close**.
3. روی **Save & Close** کلیک کنید.
4. Compile one of your demo components.
4. یکی از کامپوننت‌های نمونه خود را کامپایل کنید.
5. Install the compiled package in Joomla.
5. بسته کامپایل‌شده را در جوملا نصب کنید.

**Result:**
The component name in the Joomla menu now appears as:
**نتیجه:**
نام کامپوننت در منوی جوملا اکنون به این صورت نمایش داده می‌شود:

```
⊙ Demo
```

---

## 5. Removing the Prefix Entirely
## ۵. حذف کامل پیشوند

[00:02:45](https://www.youtube.com/watch?v=vwZyhKp_L38&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m45s)

If you prefer a clean menu name without any prefix:
اگر نام منوی تمیز و بدون پیشوند را ترجیح می‌دهید:

1. Set **Add Menu Prefix** to **No**.
1. **افزودن پیشوند منو** را روی **خیر** تنظیم کنید.
2. Save your settings.
2. تنظیمات خود را ذخیره کنید.
3. Recompile and install your component.
3. کامپوننت خود را دوباره کامپایل و نصب کنید.

Now, the component will appear simply as:
اکنون، کامپوننت به‌سادگی به این شکل نمایش داده می‌شود:

```
Demo
```

---

## 6. Summary
## ۶. خلاصه

| Action            | Setting              | Result                                             |
| ----------------- | -------------------- | -------------------------------------------------- |
| Add custom symbol | `&#8857;` or similar | Displays a custom prefix before the component name |
| Remove prefix     | Set to **No**        | Displays the component name only                   |
| Use company name  | e.g. `MyCo`          | Adds branding before the component name            |
| اقدام            | تنظیم              | نتیجه                                             |
| ----------------- | -------------------- | -------------------------------------------------- |
| افزودن نماد سفارشی | `&#8857;` یا نمونهٔ مشابه | پیشوند سفارشی را پیش از نام کامپوننت نمایش می‌دهد |
| حذف پیشوند     | روی **خیر** تنظیم شود        | فقط نام کامپوننت را نمایش می‌دهد                   |
| استفاده از نام شرکت  | مثلاً .. `MyCo`          | نام تجاری را پیش از نام کامپوننت اضافه می‌کند            |

---

### Helpful Tips
### نکته‌های مفید

* Always use **valid HTML entities** for symbols to avoid XML errors during compile.
* همیشه برای نمادها از **موجودیت‌های HTML معتبر** استفاده کنید تا از خطاهای XML هنگام کامپایل جلوگیری شود.
* You can modify this setting anytime without affecting other parts of your component.
* می‌توانید این تنظیم را در هر زمانی و بدون تأثیر بر بخش‌های دیگر کامپوننت تغییر دهید.
* Recompile and reinstall the component after each change to see updates in the Joomla menu.
* پس از هر تغییر کامپوننت را دوباره کامپایل و نصب کنید تا به‌روزرسانی‌ها در منوی جوملا نمایش داده شوند.

---
