# The Custom Dashboard Option in Joomla Component Builder (JCB)
# گزینه داشبورد سفارشی در جوملا کامپوننت بیلدر (JCB)

> **Tutorial Reference:** [Video 60 - The Custom Dashboard Option in JCB](https://www.youtube.com/watch?v=tU7TeYn1Djo)
> **مرجع آموزش:** [ویدئو 60 - گزینه داشبورد سفارشی در JCB](https://www.youtube.com/watch?v=tU7TeYn1Djo)
---

## Overview
## مرور

[00:00:00](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h00m00s)

JCB now offers developers the ability to **add their own custom dashboard** to any Joomla component created with it.
This enhancement allows for **greater UI flexibility** and a **unique administrative experience**-no longer limited to the default dashboard layout.
JCB اکنون به توسعه‌دهندگان امکان می‌دهد **داشبورد سفارشی خود را اضافه کنند** به هر کامپوننت جوملایی که با آن ساخته شده است.
این بهبود امکان **انعطاف‌پذیری بیشتر رابط کاربری** و **تجربه مدیریتی منحصربه‌فرد**- را فراهم می‌کند که دیگر به چیدمان پیش‌فرض داشبورد محدود نیست.

In previous versions of JCB, all components used the same default dashboard. The layout and icons were auto-generated based on your component's configuration. Now, you can **replace or redesign** that dashboard entirely to match your brand or functionality needs.
در نسخه‌های قبلی JCB، همهٔ کامپوننت‌ها از یک داشبورد پیش‌فرض یکسان استفاده می‌کردند. چیدمان و آیکون‌ها به‌صورت خودکار- بر اساس پیکربندی کامپوننت' شما تولید می‌شدند. اکنون، می‌توانید **آن داشبورد را به‌طور کامل جایگزین یا بازطراحی کنید** تا با برند یا نیازهای عملکردی شما مطابقت داشته باشد.

---

## 1. Default Dashboard Behavior
## ۱. رفتار پیش‌فرض داشبورد

When you create a new component in JCB without defining a custom dashboard, the system automatically generates one based on your:
وقتی در JCB یک کامپوننت جدید ایجاد می‌کنید، بدون اینکه داشبورد سفارشی تعریف کنید سیستم به‌طور خودکار یک داشبورد بر اساس: شما ایجاد می‌کند

* Admin views
* ویوهای ادمین
* Icons
* آیکون‌ها
* Field layouts
* لایه‌های فیلد

This is the **default JCB dashboard** - functional, but not customizable.
این **داشبورد پیش‌فرض JCB** است - کاربردی، اما قابل سفارشی‌سازی نیست.

> **Tip:** If you don't add your own dashboard, JCB continues to build this default layout for you.
> **نکته:** اگر داشبورد خودتان را اضافه نکنید'، JCB همچنان این لایه پیش‌فرض را برای شما می‌سازد.

---

## 2. Adding Tabs (Optional)
## ۲. افزودن زبانه‌ها (اختیاری)

[00:00:43](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h00m43s)

JCB's default dashboard supports **tabs**, which allow you to structure the admin interface into sections. Tabs are quite powerful, letting you embed lists, stats, or even dynamic content.
However, for many developers, this still looks *"too JCB-like"* and lacks originality.
داشبورد پیش‌فرض JCB از ' **تب‌ها**، پشتیبانی می‌کند که به شما امکان می‌دهند رابط ادمین را به بخش‌هایی ساختاربندی کنید. تب‌ها بسیار قدرتمند هستند، و به شما امکان می‌دهند فهرست‌ها، آمار، یا حتی محتوای پویا را جاسازی کنید.
بااین‌حال، برای بسیاری از توسعه‌دهندگان، این هنوز *"بیش‌ازحد شبیه JCB- به نظر می‌رسد"* و اصالت ندارد.

[00:01:22](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h01m22s)

JCB was designed to help developers **build unique components**, not cookie-cutter ones. If you're comfortable with HTML, CSS, and JavaScript, you can design a completely **custom admin dashboard view**.
JCB برای کمک به توسعه‌دهندگان طراحی شد **کامپوننت‌های منحصربه‌فرد بسازند**، نه کامپوننت‌های قالبی- آماده. اگر' با HTML،، CSS، و JavaScript راحت هستید می‌توانید یک ویوی داشبورد ادمین سفارشی کاملاً **طراحی کنید**.

> **Tip:** A custom dashboard lets you express your own brand and layout while keeping the same JCB backend logic.
> **نکته:** یک داشبورد سفارشی به شما امکان می‌دهد برند و لایه‌بندی دلخواهتان را پیاده‌سازی کنید و در عین حال همان منطق بک‌اند JCB را حفظ کنید.

---

## 3. Viewing the Dashboard in the Hello World Component
## ۳. مشاهده داشبورد در کامپوننت Hello World

[00:02:41](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h02m41s)

Let's open the well-known **Hello World component** in JCB as an example.
بیایید' نمونهٔ شناخته-شدهٔ **کامپوننت Hello World** را در JCB به‌عنوان نمونه باز کنیم.

1. Go to **Components → Hello World** in Joomla.
1. به **کامپوننت‌ها → Hello World** در جوملا. بروید
2. You'll see the default dashboard layout.
2. لایه پیش‌فرض داشبورد را خواهید دید'.
3. We'll now remove or replace this dashboard.
3. اکنون این داشبورد را حذف یا جایگزین می‌کنیم'.

---

## 4. Accessing the Dashboard Settings
## ۴. دسترسی به تنظیمات داشبورد

[00:03:27](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h03m27s)

Inside JCB:
درون JCB:

1. Navigate to your component.
1. به کامپوننت خود بروید.
2. Open the **"Dash & Install"** tab in the component configuration.
2. برگهٔ **"Dash & Install"** را در پیکربندی کامپوننت باز کنید.
3. You'll find two key options under **Dashboard Type**:
3. دو گزینه کلیدی را در بخش '**Dashboard Type**: خواهید یافت

   * **Default** - the standard JCB-generated dashboard.
   * **Default** - داشبورد استاندارد تولیدشده توسط JCB-.
   * **Dynamic** - allows selecting a custom admin or site view to serve as the new dashboard.
   * **Dynamic** - امکان انتخاب یک ویوی ادمین یا سایت سفارشی را برای جایگزینی داشبورد فراهم می‌کند.

When you select **Dynamic**, JCB displays a list of all available **Admin and Custom Admin Views** associated with your component.
وقتی **Dynamic**، را انتخاب می‌کنید JCB فهرستی از همهٔ **ویوهای ادمین و ویوهای ادمین سفارشی** مرتبط با کامپوننت شما را نمایش می‌دهد.

---

## 5. Setting a Custom Dashboard
## ۵. تنظیم داشبورد سفارشی

[00:03:52](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h03m52s)

To change the dashboard:
برای تغییر داشبورد:

1. Choose **Dynamic** from the dropdown.
1. **Dynamic** را از فهرست کشویی انتخاب کنید.
2. Select any available Admin or Custom Admin View (e.g., "Compiler" or "Snippets").
2. هر ویوی ادمین یا ویوی ادمین سفارشی موجود را انتخاب کنید (e.g.، "Compiler" یا "Snippets").
3. Click **Save & Close**.
3. روی **Save & Close**. کلیک کنید
4. Rebuild your component by opening the **Compiler** in JCB and clicking **Compile**.
4. با باز کردن **Compiler** در JCB و کلیک روی **Compile**. کامپوننت خود را بازسازی کنید
5. Install the updated component in Joomla.
5. کامپوننت به‌روزشده را در جوملا نصب کنید.

[00:04:17](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h04m17s)

After reinstalling:
پس از نصب مجدد:

* The old dashboard disappears.
* داشبورد قدیمی ناپدید می‌شود.
* The selected view (for example, a list view) becomes the **default admin landing page**.
* ویوی انتخاب‌شده (برای مثال، یک ویوی لیست) به **صفحهٔ فرود پیش‌فرض ادمین**. تبدیل می‌شود

> **Result:** Your Hello World component now opens directly into the chosen view instead of the default dashboard.
> **نتیجه:** اکنون کامپوننت Hello World شما مستقیماً در ویوی انتخاب‌شده باز می‌شود نه در داشبورد پیش‌فرض.

---

## 6. Using a Custom Dashboard (Example: JCB Compiler View)
## ۶. استفاده از داشبورد سفارشی (مثال: ویوی JCB Compiler)

[00:04:34](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h04m34s)

Let's test this feature using JCB itself.
بیایید این قابلیت را با خود JCB آزمایش کنیم'.

JCB has several **Custom Admin Views**, such as:
JCB چندین **ویوی ادمین سفارشی**، دارد از جمله:

* **Compiler**
* **کامپایلر**
* **Snippets**
* **قطعه‌کدها**
* **Fields**
* **فیلدها**
* **Layouts**
* **لایه‌ها**

To assign one as the dashboard:
برای تعیین یکی از آن‌ها به‌عنوان داشبورد:

1. Open JCB's component configuration.
1. پیکربندی کامپوننت JCB'.
2. In **Dash & Install**, select **Dynamic**.
2. در **Dash & Install**، **Dynamic** را انتخاب کنید.
3. Choose one of the views (for example, "Compiler").
3. یکی از ویوها را انتخاب کنید (برای مثال، "Compiler").
4. Click **Save & Close**.
4. روی **Save & Close** کلیک کنید.
5. Recompile and reinstall JCB.
5. JCB را دوباره کامپایل و نصب کنید.

---

### Testing the Custom Dashboard
### آزمایش داشبورد سفارشی

[00:05:20](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h05m20s)

After recompiling:
پس از کامپایل مجدد:

* JCB's dashboard is replaced by the **Compiler view**.
* داشبورد JCB' با ویوی **Compiler**. جایگزین می‌شود
* Some dashboard elements (like version info, tabs, and updates) are no longer available - because the dashboard files were removed.
* برخی عناصر داشبورد (مانند اطلاعات نسخه، زبانه‌ها، و به‌روزرسانی‌ها) دیگر در دسترس نیستند - زیرا فایل‌های داشبورد حذف شده‌اند.

If you refresh the admin page:
اگر صفحه ادمین را تازه‌سازی کنید:

* The new **Compiler dashboard** appears as the landing screen.
* **داشبورد Compiler** جدید به‌عنوان صفحه فرود نمایش داده می‌شود.
* All previous dashboard code and files are deleted from the build.
* تمام کدها و فایل‌های قبلی داشبورد از بیلد حذف می‌شوند.

[00:06:23](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h06m23s)

The change is **clean and complete** - no residual dashboard files remain in the component structure.
این تغییر **تمیز و کامل** است - هیچ فایل باقی‌مانده‌ای از داشبورد در ساختار کامپوننت باقی نمی‌ماند.

---

## 7. Reverting to the Default Dashboard
## ۷. بازگشت به داشبورد پیش‌فرض

[00:07:17](https://www.youtube.com/watch?v=tU7TeYn1Djo&t=00h07m17s)

To restore the original dashboard:
برای بازگرداندن داشبورد اصلی:

1. Reopen the component in JCB.
1. کامپوننت را در JCB دوباره باز کنید.
2. In **Dash & Install**, set the dashboard type back to **Default**.
2. در **Dash & Install**، نوع داشبورد را دوباره روی **Default** تنظیم کنید.
3. Click **Save & Close**.
3. روی **Save & Close** کلیک کنید.
4. Compile and reinstall the component.
4. کامپوننت را کامپایل و دوباره نصب کنید.

Once done:
پس از انجام این کار:

* The original JCB dashboard is restored.
* داشبورد اصلی JCB بازیابی می‌شود.
* All dashboard files are re-added automatically.
* همهٔ فایل‌های داشبورد به‌طور خودکار دوباره افزوده می‌شوند-.

> **Tip:** Switching between dashboards doesn't harm your component.
> You can safely experiment with different layouts or restore defaults anytime.
> **نکته:** جابه‌جایی بین داشبوردها به کامپوننت شما آسیبی نمی'رساند.
> می‌توانید با خیال راحت طرح‌بندی‌های مختلف را آزمایش کنید یا هر زمان تنظیمات پیش‌فرض را بازیابی کنید.

---

## 8. Why Use a Custom Dashboard?
## ۸. چرا از داشبورد سفارشی استفاده کنیم?

Creating a custom dashboard gives your component a **distinct identity** and better **user experience**.
ایجاد یک داشبورد سفارشی به کامپوننت شما **هویتی متمایز** و **تجربه کاربری** بهتری می‌دهد.

You can design dashboards that:
می‌توانید داشبوردهایی طراحی کنید که:

* Display **custom data summaries**
* **خلاصه‌های داده سفارشی** را نمایش دهند
* Integrate **graphs, charts, or stats**
* ادغام **نمودارها، نمودارها، یا آمار**
* Provide **quick access buttons**
* **دکمه‌های دسترسی سریع** فراهم کنند
* Embed **custom HTML, JavaScript, or modules**
* جاسازی کنید **HTML سفارشی، جاوااسکریپت، یا ماژول‌ها**

> **Example Use Cases:**
>
> * A sales management component could display revenue stats or sales charts.
> * A content builder might show quick actions to create or publish items.
> **موارد استفاده نمونه:**
>
> * یک کامپوننت مدیریت فروش می‌تواند آمار درآمد یا نمودارهای فروش را نمایش دهد.
> * یک سازنده محتوا ممکن است کنش‌های سریعی برای ایجاد یا انتشار آیتم‌ها نشان دهد.

---

## 9. Summary
## ۹. خلاصه

| Feature               | Description                                                           |
| --------------------- | --------------------------------------------------------------------- |
| **Default Dashboard** | Auto-generated by JCB with standard layout and tabs.                  |
| **Dynamic Dashboard** | Lets you assign a custom Admin or Custom Admin View as the dashboard. |
| **Compile & Install** | Required after making changes to reflect them in Joomla.              |
| **Revert Option**     | Switch back to default anytime without loss of data or structure.     |
| قابلیت               | توضیحات                                                           |
| --------------------- | --------------------------------------------------------------------- |
| **داشبورد پیش‌فرض** | به‌صورت خودکار- توسط JCB با لایه و تب‌های استاندارد تولید می‌شود.                  |
| **داشبورد پویا** | به شما امکان می‌دهد یک ادمین سفارشی یا ویوی ادمین سفارشی را به‌عنوان داشبورد اختصاص دهید. |
| **کامپایل & نصب** | برای اعمال تغییرات در جوملا ضروری است.              |
| **گزینه بازگردانی**     | هر زمان بدون از دست دادن داده‌ها یا ساختار به پیش‌فرض بازگردید.     |

---

### Final Thoughts
### اندیشه‌های پایانی

The **Custom Dashboard** feature is a major step toward flexibility in JCB.
You now have the power to make your component's backend truly **your own** - blending JCB's automation with your design creativity.
قابلیت **داشبورد سفارشی** گامی بزرگ به‌سوی انعطاف‌پذیری در JCB.
اکنون این امکان را دارید که بخش مدیریت کامپوننت خود را واقعاً '**مختص خودتان** کنید - و خودکارسازی JCB' را با خلاقیت طراحی خود ترکیب کنید.
