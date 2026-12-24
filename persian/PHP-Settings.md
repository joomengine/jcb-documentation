## PHP Settings Documentation for Joomla Component Builder (JCB)
## مستندات تنظیمات PHP برای جوملا کامپوننت بیلدر (JCB)JCB

Proper configuration of PHP settings is crucial for optimizing the performance and reliability of your Joomla Component Builder (JCB) environment. Below, we'll discuss the importance of each PHP setting specified in the code and provide step-by-step instructions for configuring these settings across various platforms.
پیکربندی درست تنظیمات PHP برای بهینه‌سازی عملکرد و قابلیت اطمینان محیط جوملا کامپوننت بیلدر (JCB) بسیار مهم است. در ادامه، به' اهمیت هر یک از تنظیمات PHP مشخص‌شده در کد می‌پردازیم و دستورالعمل‌های گام-به-گام پیکربندی این تنظیمات را در پلتفرم‌های مختلف ارائه می‌کنیم.

### Important PHP Settings
### تنظیمات مهم PHP

#### 1. `upload_max_filesize` (128M)
#### ۱. `upload_max_filesize` (128M)
This setting determines the maximum size of an uploaded file. For JCB, where large files such as components and media may be uploaded, it's vital to have a high limit to prevent upload failures.
این تنظیم حداکثر اندازه یک فایل بارگذاری‌شده را تعیین می‌کند. برای JCB، که ممکن است فایل‌های بزرگی مانند کامپوننت‌ها و رسانه در آن بارگذاری شوند، داشتن محدودیت بالا برای جلوگیری از شکست بارگذاری' حیاتی است.

#### 2. `post_max_size` (128M)
#### ۲. `post_max_size` (128M)
This setting limits the size of POST data that PHP will accept, which includes uploaded files. Setting this to a value larger than `upload_max_filesize` ensures that data isn't truncated during submissions, which is essential for the integrity of data in forms and uploads.
این تنظیم، اندازهٔ داده‌های POST را که PHP می‌پذیرد محدود می‌کند که شامل فایل‌های آپلودشده نیز می‌شود. تنظیم این مقدار به عددی بزرگ‌تر از `upload_max_filesize` تضمین می‌کند که داده‌ها هنگام ارسال' قطع نشوند، که برای حفظ یکپارچگی داده‌ها در فرم‌ها و آپلودها ضروری است.

#### 3. `max_execution_time` (60 seconds)
#### ۳. `max_execution_time` (60 ثانیه)
This setting controls the maximum time a script is allowed to run before it is terminated by the parser. A longer time allows for the execution of complex operations without interruptions, which is crucial during the installation or updates of large components.
این تنظیم حداکثر زمانی را کنترل می‌کند که یک اسکریپت مجاز است پیش از متوقف‌شدن توسط تجزیه‌گر اجرا شود. زمان بیشتر امکان اجرای عملیات پیچیده را بدون وقفه فراهم می‌کند، که هنگام نصب یا به‌روزرسانی کامپوننت‌های بزرگ بسیار مهم است.

#### 4. `max_input_vars` (7000)
#### ۴. `max_input_vars` (7000)
The `max_input_vars` setting limits the number of input variables (e.g., from GET, POST, and COOKIE data). Increasing this limit supports more detailed forms and complex configurations in JCB.
تنظیم `max_input_vars` تعداد متغیرهای ورودی را محدود می‌کند(e.g.، از داده‌های GET، POST، و COOKIE). افزایش این محدودیت از فرم‌های جزئی‌تر و پیکربندی‌های پیچیده در JCB پشتیبانی می‌کند.

#### 5. `max_input_time` (60 seconds)
#### ۵. `max_input_time` (60 ثانیه)
This setting determines how much time PHP will wait to receive file uploads and POST data, important for handling large data volumes under heavy load conditions.
این تنظیم تعیین می‌کند PHP برای دریافت بارگذاری فایل‌ها و داده‌های POST چه مدت منتظر بماند، این موضوع برای مدیریت حجم بالای داده‌ها در شرایط بار زیاد.

#### 6. `memory_limit` (256M)
#### ۶. `memory_limit` (256M)
This setting specifies the maximum amount of memory a script may consume. It is essential to process large data sets and perform complex calculations without interruptions or crashes.
این تنظیم حداکثر میزان حافظه‌ای را مشخص می‌کند که یک اسکریپت می‌تواند مصرف کند. این مقدار برای پردازش مجموعه‌داده‌های بزرگ و انجام محاسبات پیچیده بدون وقفه یا خرابی ضروری است.

### Configuring PHP Settings
### پیکربندی تنظیمات PHP

#### On Local Machines (Windows, Mac, and Linux)
#### روی ماشین‌های محلی (Windows، Mac، و Linux)

1. **Locate your PHP.ini File:**
1. **فایل PHP.ini: خود را پیدا کنید**
   - **Windows:** Typically found in `C:\php\php.ini`.
   - **Windows:** معمولاً در `C:\php\php.ini` یافت می‌شود.
   - **Mac/Linux:** Usually `/etc/php/{version}/php.ini` or `/usr/local/etc/php/{version}/php.ini`.
   - **Mac/Linux:** معمولاً `/etc/php/{version}/php.ini` یا `/usr/local/etc/php/{version}/php.ini` است.

2. **Edit the PHP.ini File:**
2. **ویرایش فایل PHP.ini:**
   - Use a text editor to open `php.ini`.
   - برای باز کردن `php.ini`. از یک ویرایشگر متن استفاده کنید
   - Modify the settings as follows:
   - تنظیمات را به‌شکل زیر تغییر دهید:
     ```
     upload_max_filesize = 128M
     post_max_size = 128M
     max_execution_time = 60
     max_input_vars = 7000
     max_input_time = 60
     memory_limit = 256M
     ```
   - Save the changes.
   - تغییرات را ذخیره کنید.

3. **Restart Your Web Server:**
3. **وب‌سرور خود را راه‌اندازی مجدد کنید:**
   - Restart Apache/Nginx to apply the changes.
   - برای اعمال تغییرات Apache/Nginx را راه‌اندازی مجدد کنید.

#### On Development Ubuntu Server (OctoJoom->Docker, cPanel, VirtualMin, or CWP)
#### در سرور توسعه Ubuntu (OctoJoom->Docker، cPanel، VirtualMin، یا CWP)

**Using [OctoJoom](https://git.vdm.dev/octoleo/octojoom)->Docker:**
**با استفاده از [OctoJoom](https://git.vdm.dev/octoleo/octojoom)->Docker:**
- Set Octojoom to expert mode, and then during the creation of a new Joomla container it will ask if you would like to set custom PHP values.
- Octojoom را روی حالت expert قرار دهید، سپس هنگام ایجاد یک کانتینر جدید جوملا از شما پرسیده می‌شود که آیا می‌خواهید مقادیر PHP سفارشی را تنظیم کنید.

**Using cPanel:**
**با استفاده از cPanel:**
- Navigate to "Software" and find "Select PHP Version".
- به "Software" بروید و "Select PHP Version" را پیدا کنید.
- Click on "Switch to PHP Options".
- روی "Switch to PHP Options" کلیک کنید.
- Adjust the values as needed and save the settings.
- مقادیر را در صورت نیاز تنظیم کنید و تنظیمات را ذخیره کنید.

**Using VirtualMin:**
**با استفاده از VirtualMin:**
- Go to "Services" > "PHP Configuration".
- به "Services" > "PHP Configuration" بروید.
- Adjust the PHP settings in the provided UI.
- تنظیمات PHP را در رابط کاربری ارائه‌شده تنظیم کنید.

**Using CWP (CentOS Web Panel):**
**با استفاده از CWP (CentOS Web Panel):**
- Access the PHP Configuration editor under "PHP Settings".
- به ویرایشگر پیکربندی PHP در بخش "تنظیمات PHP" دسترسی پیدا کنید.
- Modify and save the desired values.
- مقادیر موردنظر را تغییر دهید و ذخیره کنید.

### Required PHP Modules for Joomla
### ماژول‌های PHP موردنیاز برای جوملا

To ensure optimal operation of Joomla, the following PHP modules should be enabled. These are typically included in standard PHP installations and can be verified via the `phpinfo()` function or command line (`php -m`):
برای اطمینان از عملکرد بهینه جوملا، ماژول‌های PHP زیر باید فعال باشند. این ماژول‌ها معمولاً در نصب‌های استاندارد PHP گنجانده شده‌اند و می‌توان آن‌ها را از طریق تابع یا خط فرمان `phpinfo()` (`php -m`) بررسی کرد:

- **mysqli** or **pdo_mysql** (for MySQL databases)
- **mysqli** یا **pdo_mysql** (برای دیتابیس‌های MySQL)
- **gd** (for image processing)
- **gd** (برای پردازش تصویر)
- **curl** (for data fetching from external sources)
- **curl** (برای دریافت داده از منابع خارجی)
- **xml** and **json** (for XML and JSON parsing, respectively)
- **xml** و **json** (برای پردازش XML و JSON، به‌ترتیب)
- **mbstring** (for multi-byte string processing)
- **mbstring** (برای پردازش رشته‌های چند-بایتی)
- **zip** (for handling zip archives)
- **zip** (برای کار با آرشیوهای zip)
- **openssl** (for secure data transmission)
- **openssl** (برای انتقال ایمن داده)

For more detailed configuration and additional modules, consider the instructions provided by the [official Joomla Docker image](https://github.com/joomla/docker-joomla).
برای پیکربندی دقیق‌تر و ماژول‌های بیشتر، دستورالعمل‌های ارائه‌شده در [ایمیج رسمی داکر جوملا](https://github.com/joomla/docker-joomla) را در نظر بگیرید.

### Conclusion
### نتیجه‌گیری

Configuring your PHP environment correctly is essential for efficient and reliable Joomla Component Builder operation. These settings provide the necessary resources to handle complex operations, large files, and high data loads typical in component development and management. For further details and the latest recommendations, always refer to the [PHP official documentation](https://www.php.net/manual/en/ini.core.php).
پیکربندی صحیح محیط PHP برای عملکرد کارآمد و قابل‌اعتماد جوملا کامپوننت بیلدر ضروری است. این تنظیمات منابع لازم را برای مدیریت عملیات پیچیده، فایل‌های بزرگ و حجم بالای داده که در توسعه و مدیریت کامپوننت معمول هستند، فراهم می‌کنند. برای جزئیات بیشتر و تازه‌ترین توصیه‌ها، همیشه به [مستندات رسمی PHP](https://www.php.net/manual/en/ini.core.php) مراجعه کنید.
