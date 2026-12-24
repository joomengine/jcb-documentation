# How to Filter a List Field Based on Association with Another Field
# نحوه فیلترکردن یک فیلد لیست بر اساس ارتباط با فیلد دیگر

## Overview
## مرور

In many Joomla components, you may need to **filter the options of one list field based on another field's value**.
A common use case is limiting the **Region** list to only show the regions belonging to a selected **Country**.
در بسیاری از کامپوننت‌های جوملا، ممکن است لازم باشد **گزینه‌های یک فیلد فهرست را بر اساس مقدار فیلد دیگری فیلتر کنید's value**.
یک کاربرد رایج محدود کردن فهرست **Region** است تا فقط مناطق متعلق به **Country** انتخاب‌شده را نمایش دهد.

This guide demonstrates how to achieve this dynamically in **Joomla Component Builder (JCB)** using a combination of:
این راهنما نشان می‌دهد چگونه این کار را به‌صورت پویا در **جوملا کامپوننت بیلدر (JCB)** با استفاده از ترکیبی از موارد زیر انجام دهید:

* JavaScript
* جاوااسکریپت
* Ajax (Model + Controller)
* Ajax (مدل + کنترلر)
* PHP in the backend
* PHP در بک‌اند

You will learn how to connect two related fields, fetch data via Ajax, and dynamically update dropdowns without page reloads.
یاد می‌گیرید چگونه دو فیلد مرتبط را به هم متصل کنید، داده‌ها را از طریق Ajax دریافت کنید و بدون بارگذاری مجدد صفحه، فهرست‌های کشویی را به‌صورت پویا به‌روزرسانی کنید.

---

## 1. Understanding the Filtering Goal
## ۱. درک هدف فیلترکردن

**Timestamp:** [00:00:00](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h00m00s)
**مهر زمانی:** [00:00:00](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h00m00s)

The objective is to **limit a dropdown (list) field** based on another field's value - for example:
هدف این است که فیلد**فهرست( کشویی) را** بر اساس مقدار' فیلد دیگر- محدود کنیم:

* When selecting a **Country**, only the corresponding **Regions** are loaded.
* با انتخاب یک **Country**، فقط **Regions** متناظر بارگذاری می‌شوند.
* When a Country is **unselected**, the Region field should also reset.
* وقتی یک Country **لغو انتخاب** شود، فیلد Region نیز باید بازنشانی شود.

This enhances usability and ensures data consistency.
این کار کاربردپذیری را بهبود می‌دهد و سازگاری داده‌ها را تضمین می‌کند.

---

## 2. Example Scenario: Country and Region in "Job Tracking" Component
## ۲. سناریوی نمونه: Country و Region در کامپوننت "Job Tracking"

**Timestamp:** [00:00:43](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h00m43s)
**مُهر زمانی:** [00:00:43](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h00m43s)

Example setup:
پیکربندی نمونه:

* Component: **Job Tracking**
* کامپوننت: **Job Tracking**
* Admin Views: `Country` and `Region`
* ویوهای ادمین: `Country` و `Region`
* Client View: Uses both fields in a related form.
* ویوی کاربر: از هر دو فیلد در یک فرم مرتبط استفاده می‌کند.

When creating or editing a client:
هنگام ایجاد یا ویرایش یک مشتری:

* Selecting a country loads only its related regions.
* با انتخاب یک کشور فقط مناطق مرتبط با آن بارگذاری می‌شوند.
* If a country has no regions, a "Create a Region" option appears.
* اگر کشوری منطقه‌ای نداشته باشد، گزینه‌ی "Create a Region" نمایش داده می‌شود.
* If the country does have regions, it shows "Select a Region."
* اگر کشور منطقه داشته باشد، "Select a Region." نمایش داده می‌شود

---

## 3. JavaScript Implementation
## ۳. پیاده‌سازی جاوااسکریپت

**Timestamp:** [00:04:30](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h04m30s)
**مهر زمانی:** [00:04:30](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h04m30s)

To enable dynamic dropdown updates, add custom JavaScript that handles:
برای فعال‌کردن به‌روزرسانی پویای فهرست‌های کشویی، جاوااسکریپت سفارشی اضافه کنید که موارد زیر را مدیریت کند:

1. Data storage of all regions
1. ذخیره‌سازی داده‌های همه مناطق
2. Ajax requests to fetch filtered regions
2. درخواست‌های Ajax برای دریافت مناطق فیلترشده
3. UI updates on Country selection
3. به‌روزرسانی رابط کاربری هنگام انتخاب Country

### 3.1. Define the Variables
### ۳.۱ تعریف متغیرها

```javascript
var regions = {}; // Object storing all available regions
var region = '';  // Holds the currently selected region (if any)
```

When the page loads, all regions are parsed into the `regions` variable.
Later, only those belonging to the selected country will be reinserted into the dropdown.
هنگام بارگذاری صفحه، همه مناطق در متغیر `regions` تجزیه می‌شوند.
بعداً فقط مواردی که به کشور انتخاب‌شده تعلق دارند، دوباره به فهرست کشویی افزوده می‌شوند.

---

### 3.2. Show the Loading Indicator
### ۳.۲ نمایش نشانگر بارگذاری

**Timestamp:** [00:06:23](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h06m23s)
**مهر زمانی:** [00:06:23](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h06m23s)

To improve UX, show a loader while the dropdown updates:
برای بهبود UX، هنگام به‌روزرسانی فهرست کشویی یک بارگذار نمایش دهید:

```javascript
jQuery("#loading").show();
```

This class can use Joomla's built-in spinner or your custom loader.
این کلاس می‌تواند از اسپینر داخلی جوملا's built-in یا لودر سفارشی شما استفاده کند.

Then, clear existing options from the Region list before repopulating:
سپس، پیش از پرکردن دوباره فهرست Region گزینه‌های موجود را پاک کنید:

```javascript
regionField.find('option').remove();
regionField.trigger('liszt:updated');
```

> **Note:** `liszt:updated` is a legacy Chosen plugin trigger used by Joomla list fields.
> Future versions may use `chosen:updated`.
> **نکته:** `liszt:updated` یک تریگر قدیمی افزونه Chosen است که فیلدهای لیست جوملا از آن استفاده می‌کنند.
> نسخه‌های آینده ممکن است از `chosen:updated` استفاده کنند.

---

### 3.3. Fetch Filtered Regions with Ajax
### ۳.۳ دریافت مناطق فیلترشده با Ajax

**Timestamp:** [00:07:51](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h07m51s)
**مهر زمانی:** [00:07:51](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h07m51s)

Define the `getRegion()` function to send the Ajax request:
تابع `getRegion()` را برای ارسال درخواست Ajax تعریف کنید:

```javascript
function getRegion(countryId) {
  if (!countryId) return;

  jQuery.ajax({
    type: "POST",
    url: "index.php?option=com_jobtracking&task=getRegion",
    data: { country: countryId },
    success: function(result) {
      setRegion(result);
    }
  });
}
```

Once the response is received, it calls `setRegion()` to update the dropdown.
پس از دریافت پاسخ، این تابع `setRegion()` را برای به‌روزرسانی فهرست کشویی فراخوانی می‌کند.

---

### 3.4. Updating the Region Dropdown
### ۳.۴ به‌روزرسانی فهرست کشویی Region

**Timestamp:** [00:09:38](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h09m38s)
**زمان‌مهر:** [00:09:38](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h09m38s)

The `setRegion()` function populates the Region field:
تابع `setRegion()` فیلد Region را پر می‌کند:

```javascript
function setRegion(data) {
  jQuery.each(data, function(i, id) {
    if (regions[id]) {
      regionField.append('<option value="' + id + '">' + regions[id] + '</option>');
    }
  });
  regionField.trigger('liszt:updated');
}
```

If no regions exist for a country:
اگر کشوری منطقه‌ای نداشته باشد:

* Display "Create a Region"
* "Create a Region" را نمایش دهید
* Optionally, open the modal to create one
* در صورت تمایل، پنجرهٔ مودال ایجاد آن را باز کنید

```javascript
var select_a_region = "Select a Region";
var create_a_region = "Create a Region";
```

---

### 3.5. Handle Button Functionality
### ۳.۵ مدیریت عملکرد دکمه

**Timestamp:** [00:12:22](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h12m22s)
**مهر زمانی:** [00:12:22](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h12m22s)

If your list field includes a "Create" or "Edit" button:
اگر فیلد لیست شما دکمهٔ "Create" یا "Edit" دارد:

* Ensure the JS function name follows JCB's naming convention:
  `regionButton()` if your field name is `region`.
* مطمئن شوید نام تابع JS از قرارداد نام‌گذاری JCB's پیروی می‌کند:
  `regionButton()` اگر نام فیلد شما `region` است.
* Run a correction routine if necessary after repopulating the list.
* در صورت نیاز پس از پرکردن دوباره فهرست یک روال اصلاح اجرا کنید.

---

### 3.6. Detect Field Changes
### ۳.۶ تشخیص تغییرات فیلد

**Timestamp:** [00:14:06](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h14m06s)
**مهر زمانی:** [00:14:06](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h14m06s)

Automatically update the Region list whenever the Country changes:
فهرست Region را هر زمان که Country تغییر می‌کند به‌طور خودکار به‌روزرسانی کنید:

```javascript
adminForm.on('change', '#jform_country', function() {
  var countryId = jQuery(this).val();
  getRegion(countryId);
});
```

This ensures `getRegion()` runs both on page load and field change.
این کار تضمین می‌کند که `getRegion()` هم هنگام بارگذاری صفحه و هم هنگام تغییر فیلد اجرا شود.

---

## 4. PHP Backend: Ajax Model and Controller
## ۴. بک‌اند PHP: مدل و کنترلر Ajax

**Timestamp:** [00:15:13](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h15m13s)
**مهر زمانی:** [00:15:13](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h15m13s)

In JCB, Ajax requests are handled through a **centralized Ajax model** and **controller**.
در JCB، درخواست‌های Ajax از طریق یک **مدل Ajax متمرکز** و **کنترلر** مدیریت می‌شوند.

### 4.1. Ajax Controller
### ۴.۱ کنترلر Ajax

Defines the accepted input and the task:
ورودی پذیرفته‌شده و task را تعریف می‌کند:

```php
$input = $this->input->get('country', 0, 'INT');
$this->task = 'getRegion';
```

### 4.2. Ajax Model Method
### ۴.۲ متد مدل Ajax

In the Ajax model (`models/ajax.php`):
در مدل Ajax (`models/ajax.php`):

```php
public function getRegion() {
    $countryId = (int) $this->input->get('country', 0);
    $db = Factory::getDbo();
    $query = $db->getQuery(true)
        ->select($db->quoteName('id'))
        ->from($db->quoteName('#__regions'))
        ->where($db->quoteName('published') . ' = 1')
        ->where($db->quoteName('country') . ' = ' . $db->quote($countryId));
    $db->setQuery($query);
    return $db->loadColumn() ?: false;
}
```

This returns an array of region IDs related to the selected country.
این یک آرایه از شناسه‌های منطقهٔ مرتبط با کشور انتخاب‌شده برمی‌گرداند.

> **Tip:** Adjust table and column names according to your own component.
> **نکته:** نام جدول‌ها و ستون‌ها را بر اساس کامپوننت خود تنظیم کنید.

---

## 5. Custom Field Setup in JCB
## ۵. تنظیم فیلد سفارشی در JCB

**Timestamp:** [00:18:34](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h18m34s)
**برچسب زمانی:** [00:18:34](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h18m34s)

Both the **Country** and **Region** fields are **Custom List Fields** created in JCB.
هر دو فیلد **Country** و **Region** **فیلدهای فهرست سفارشی** هستند که در JCB ایجاد شده‌اند.

### Field: Region
### فیلد: Region

* **Type:** List
* **نوع:** List
* **Button:** `True` (to allow "Create" option)
* **دکمه:** `True` (برای فعال‌کردن گزینهٔ "Create")
* **Source Table:** Regions
* **جدول منبع:** Regions
* **Dynamic Label:** Can use PHP in XML definition for field label or description
* **برچسب پویا:** می‌توان از PHP در تعریف XML برای برچسب یا توضیحات فیلد استفاده کرد

You can add inline PHP in the XML or within the "Type PHP" area of the field definition.
می‌توانید PHP درون‌خطی را در XML یا در بخش "Type PHP" تعریف فیلد اضافه کنید.

> **Best Practice:**
> Keep most logic in the Admin View (JavaScript + Ajax),
> and use the custom field XML only for defining structure and relationships.
> **بهترین روش:**
> بیشتر منطق را در ویوی ادمین نگه دارید (جاوااسکریپت + Ajax)،
> و از XML فیلد سفارشی فقط برای تعریف ساختار و روابط استفاده کنید.

---

## 6. Final Result
## ۶. نتیجه نهایی

**Timestamp:** [00:20:15](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h20m15s)
**زمان‌مهر:** [00:20:15](https://www.youtube.com/watch?v=Z8FLifQOjUk&t=00h20m15s)

When implemented correctly:
وقتی به‌درستی پیاده‌سازی شود:

* Selecting a country dynamically filters the region dropdown.
* انتخاب یک کشور فهرست کشویی منطقه را به‌صورت پویا فیلتر می‌کند.
* Ajax ensures seamless updates.
* Ajax به‌روزرسانی‌های یکپارچه را تضمین می‌کند.
* The same pattern can be applied to **any related fields** - e.g., Categories → Subcategories, Brand → Models, etc.
* همین الگو را می‌توان برای **هر فیلد مرتبطی** - مثلاً..، دسته‌بندی‌ها → زیردسته‌ها، برند → مدل‌ها، و غیره.

---

## 7. Summary
## ۷. خلاصه

| Step   | Description                                                 |
| ------ | ----------------------------------------------------------- |
| **1.** | Create two related custom list fields (Country & Region)    |
| **2.** | Add Ajax method (`getRegion`) to the model and controller   |
| **3.** | Write JS functions (`getRegion`, `setRegion`) in Admin View |
| **4.** | Attach JS listener for Country field changes                |
| **5.** | Optionally manage "Create Region" button behavior           |
| **6.** | Compile and install your component                          |
| مرحله   | شرح                                                 |
| ------ | ----------------------------------------------------------- |
| **1.** | دو فیلد فهرست سفارشی مرتبط ایجاد کنید (کشور & منطقه)    |
| **2.** | متد Ajax را (`getRegion`) به مدل و کنترلر اضافه کنید   |
| **3.** | توابع JS را (`getRegion`، `setRegion`) در ویوی مدیریتی بنویسید |
| **4.** | شنونده JS را برای تغییرات فیلد کشور متصل کنید                |
| **5.** | در صورت تمایل رفتار دکمه "ایجاد منطقه" را مدیریت کنید           |
| **6.** | کامپوننت خود را کامپایل و نصب کنید                          |

---

## Helpful Tips
## نکته‌های کاربردی

* Always sanitize input and validate returned data.
* همیشه ورودی را پاک‌سازی و داده‌های برگشتی را اعتبارسنجی کنید.
* Use consistent naming for fields (e.g., `country`, `region`) to avoid confusion.
* برای فیلدها از نام‌گذاری یکسانی استفاده کنید (مثلاً..، `country`، `region`) تا از سردرگمی جلوگیری شود.
* JCB compiles all Ajax methods into one file (`models/ajax.php`) - no need to manually add multiple controllers.
* JCB همهٔ متدهای Ajax را در یک فایل کامپایل می‌کند (`models/ajax.php`) - نیازی نیست چندین کنترلر را به‌صورت دستی اضافه کنید.
* If targeting another component's table, ensure you know the association field name.
* اگر جدول کامپوننت دیگری's را هدف گرفته‌اید، مطمئن شوید نام فیلد ارتباط را می‌دانید.

---
