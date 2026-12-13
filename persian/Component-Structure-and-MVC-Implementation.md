## Overview
## مرور
Joomla 5 follows the **Model-View-Controller (MVC)** design pattern, which separates data processing (Model), presentation (View), and user interaction (Controller). This separation enhances modularity, making it easier to extend and maintain components without affecting other sections.
جوملا 5 از الگوی طراحی **مدل-ویو-کنترلر (MVC)** پیروی می‌کند، که پردازش داده‌ها (مدل)، ارائه (ویو)، و تعامل کاربر (کنترلر). را از هم جدا می‌کند این جداسازی پیمانه‌ای‌بودن را افزایش می‌دهد، و گسترش و نگهداری کامپوننت‌ها را بدون تأثیر بر بخش‌های دیگر آسان‌تر می‌کند.

Joomla's autoloading system allows developers to structure controllers, views, and models in separate files without manually including them. However, proper **naming conventions** must be followed to ensure smooth loading and execution.
سیستم بارگذاری خودکار جوملا' به توسعه‌دهندگان امکان می‌دهد کنترلرها، ویوها، و مدل‌ها را در فایل‌های جداگانه سازمان‌دهی کنند بی‌آنکه آن‌ها را به‌صورت دستی وارد کنند. بااین‌حال، برای اطمینان از بارگذاری و اجرا به‌شکلی روان باید از **قراردادهای نام‌گذاری** مناسب پیروی کرد.

## MVC Structure in Joomla 5
## ساختار MVC در جوملا 5
### **File and Naming Conventions**
### **قراردادهای فایل و نام‌گذاری**
Joomla uses **{ComponentName}** as the standard reference for a component (e.g., `Content`). Case sensitivity is important:
جوملا از **{ComponentName}** به‌عنوان مرجع استاندارد برای یک کامپوننت (e.g.، `Content`). استفاده می‌کند حساسیت به حروف بزرگ و کوچک مهم است:
- `{ComponentName}` → CamelCase format
- `{ComponentName}` → قالب CamelCase
- `{componentname}` → Lowercase format
- `{componentname}` → قالب حروف کوچک
- `{ViewName}` → View name in CamelCase
- `{ViewName}` → نام ویو به‌صورت CamelCase
- `{viewname}` → Lowercase view name
- `{viewname}` → نام ویو با حروف کوچک
- `{ModelName}` → Model name in CamelCase
- `{ModelName}` → نام مدل به‌صورت CamelCase
- `{modelname}` → Lowercase model name
- `{modelname}` → نام مدل با حروف کوچک
- `{ControllerName}` → Controller name in CamelCase
- `{ControllerName}` → نام کنترلر به‌صورت CamelCase
- `{controllername}` → Lowercase controller name
- `{controllername}` → نام کنترلر با حروف کوچک

### **Reserved Words**
### **کلمات رزروشده**
Certain words cannot be used as part of class or component names. For example:
برخی کلمات را نمی‌توان به‌عنوان بخشی از نام کلاس یا کامپوننت استفاده کرد. برای مثال:
- The word **"model"** can only appear as the second part of a model class name (e.g., `ContentModelArticles`).
- واژهٔ **"model"** فقط می‌تواند به‌عنوان بخش دوم نام یک کلاس مدل ظاهر شود (e.g.، `ContentModelArticles`).
- Component names cannot contain "Model," as controllers inherit naming conventions from models.
- نام کامپوننت‌ها نمی‌توانند شامل "Model،" باشند زیرا کنترلرها قراردادهای نام‌گذاری را از مدل‌ها به ارث می‌برند.

## **Installation Package and File Placement**
## **بسته نصب و محل قرارگیری فایل‌ها**
All Joomla extensions must be packaged as a `.zip` file and contain at least the following directories:
همه افزونه‌های جوملا باید به‌صورت یک فایل `.zip` بسته‌بندی شوند و دست‌کم شامل دایرکتوری‌های زیر باشند:

```
com_{componentname}/
├── site/
└── admin/
```
- **`site/`**: Holds frontend files.
- **`site/`**: فایل‌های فرانت‌اند را نگه می‌دارد.
- **`admin/`**: Holds backend (administrator) files.
- **`admin/`**: فایل‌های بک‌اند (ادمین) را نگه می‌دارد.

When installed:
هنگام نصب:
- `site/` is placed under `/components/com_{componentname}`
- `site/` در مسیر `/components/com_{componentname}` قرار می‌گیرد
- `admin/` is placed under `/administrator/components/com_{componentname}`
- `admin/` در مسیر `/administrator/components/com_{componentname}` قرار می‌گیرد

## **Frontend (`/site`) Component Structure**
## **ساختار کامپوننت فرانت‌اند (`/site`)**

### **Main Entry Point**
### **نقطه ورود اصلی**
- **`site/{componentname}.php`** → The component's main entry file.
- **`site/{componentname}.php`** → فایل ورودی اصلی کامپوننت'.

### **Controller**
### **کنترلر**
- **`site/controller.php`** → Default controller.
- **`site/controller.php`** → کنترلر پیش‌فرض.
- Defines `{ComponentName}Controller`, extending `\Joomla\CMS\MVC\Controller\BaseController`.
- `{ComponentName}Controller` را تعریف می‌کند، که از `\Joomla\CMS\MVC\Controller\BaseController` ارث‌بری می‌کند.
- Additional controllers go under `site/controllers/{controllername}.php`.
- کنترلرهای اضافی در `site/controllers/{controllername}.php` قرار می‌گیرند.

### **Views**
### **ویوها**
- **`site/views/{viewname}/view.html.php`** → Main view file.
- **`site/views/{viewname}/view.html.php`** → فایل ویوی اصلی.
- Declares `{ComponentName}View{ViewName}` extending `\Joomla\CMS\MVC\View\HtmlView`.
- `{ComponentName}View{ViewName}` را تعریف می‌کند که از `\Joomla\CMS\MVC\View\HtmlView` ارث‌بری می‌کند.
- Templates for the view reside in:
- قالب‌های ویو در این مسیر قرار دارند:
  ```
  site/views/{viewname}/tmpl/
  ├── default.php  (Main template file)
  ```

### **Models**
### **مدل‌ها**
- **`site/models/{modelname}.php`** → Model class.
- **`site/models/{modelname}.php`** → کلاس مدل.
- Declares `{ComponentName}Model{ModelName}` extending `\Joomla\CMS\MVC\Model\BaseDatabaseModel`.
- `{ComponentName}Model{ModelName}` را تعریف می‌کند که از `\Joomla\CMS\MVC\Model\BaseDatabaseModel` ارث‌بری می‌کند.
- By default, a view loads a model with the same name (if it exists).
- به‌طور پیش‌فرض، یک ویو مدلی با همان نام را بارگیری می‌کند (اگر وجود داشته باشد).

## **Backend (`/admin`) Component Structure**
## **ساختار کامپوننت بک‌اند (`/admin`)**
The `/admin` directory follows the same structure as `/site`, but it is entirely separate.
دایرکتوری `/admin` از همان ساختار `/site` پیروی می‌کند، اما کاملاً مجزا است.

Key points:
نکات کلیدی:
- **Admin and site components are distinct**; sharing code is optional.
- **کامپوننت‌های ادمین و سایت مجزا هستند**; اشتراک‌گذاری کد اختیاری است.
- **Shared models** can reduce code duplication.
- **مدل‌های مشترک** می‌توانند تکرار کد را کاهش دهند.
- To avoid security risks, ensure site users cannot execute admin actions.
- برای جلوگیری از خطرات امنیتی، اطمینان حاصل کنید که کاربران سایت نمی‌توانند اقدامات ادمین را اجرا کنند.

### **Code Sharing Between Site and Admin**
### **اشتراک‌گذاری کد بین سایت و ادمین**
Joomla supports shared models and utility classes between frontend and backend. When sharing code:
جوملا از مدل‌ها و کلاس‌های کاربردی مشترک بین فرانت‌اند و بک‌اند پشتیبانی می‌کند. هنگام اشتراک‌گذاری کد:
- Place shared classes in a neutral directory (`/models`, `/helpers`).
- کلاس‌های مشترک را در یک دایرکتوری بی‌طرف (`/models`، `/helpers`) قرار دهید.
- Ensure class design prevents unauthorized access to admin functionalities.
- اطمینان حاصل کنید که طراحی کلاس مانع دسترسی غیرمجاز به قابلیت‌های ادمین می‌شود.

## **Naming Validation in Joomla Core**
## **اعتبارسنجی نام‌گذاری در هسته جوملا**
Joomla enforces naming rules via the `getName()` function in:
**`libraries/src/MVC/Model/BaseDatabaseModel.php`**:
جوملا قوانین نام‌گذاری را از طریق تابع `getName()` در:
**`libraries/src/MVC/Model/BaseDatabaseModel.php`** اعمال می‌کند:
```php
if (!preg_match('/Model(.*)/i', get_class($this), $r)) {
    throw new RuntimeException("Invalid model class name");
}
```
This ensures proper MVC structure is maintained in Joomla 5.
این کار تضمین می‌کند که ساختار مناسب MVC در جوملا 5. حفظ شود

## **Conclusion**
## **نتیجه‌گیری**
By adhering to Joomla's MVC architecture and naming conventions, developers can build maintainable, extensible, and well-structured components. Keeping site and admin logic modular improves reusability and security within the Joomla ecosystem.
با پایبندی به معماری MVC جوملا' و قراردادهای نام‌گذاری، توسعه‌دهندگان می‌توانند کامپوننت‌هایی نگه‌داری‌پذیر، توسعه‌پذیر، و خوش-ساختار. بسازند. ماژولار نگه‌داشتن منطق سایت و ادمین قابلیت استفاده مجدد و امنیت را در اکوسیستم جوملا بهبود می‌دهد
