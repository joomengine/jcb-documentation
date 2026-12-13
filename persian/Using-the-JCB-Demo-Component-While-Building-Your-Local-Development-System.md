The directories, folders and files of the JCB Demo component, found in the JCB Demo installation package named com_demo_v2_0_0__J3.zip are presented here for your convenience. Other topics are presented that will facilitate the process. For simplicity, it is recommended you install only Joomla! and the JCB component without installing the JCB Demo component using the Joomla! installer. This allows you to focus on the following:
پوشه‌ها، و فایل‌های کامپوننت JCB Demo، که در بسته نصب JCB Demo با نام com_demo_v2_0_0__J3.zip یافت می‌شوند برای سهولت شما در اینجا ارائه شده‌اند. موضوعات دیگری نیز ارائه شده‌اند که این فرایند را تسهیل می‌کنند. برای سادگی، توصیه می‌شود فقط جوملا! و کامپوننت JCB را نصب کنید و کامپوننت JCB Demo را با استفاده از نصب‌کننده جوملا نصب نکنید!. این کار به شما امکان می‌دهد بر موارد زیر تمرکز کنید:

* JCB
* JCB Demo package import
* واردکردن بسته JCB Demo
* JCB areas containing the Demo component code
* بخش‌های JCB حاوی کد کامپوننت Demo
* JCB functionalities and features used while building the Demo component
* قابلیت‌ها و ویژگی‌های JCB که هنگام ساخت کامپوننت Demo استفاده شده‌اند
* JCB interaction with the Joomla! API
* تعامل JCB با API جوملا!

Take notice of the last bullet above. There will be directories, files and code in the JCB Demo component package you may ponder over; you will wonder how they got there. JCB leverages the Joomla! API to accomplish this. To see how this is done, go the extra mile and cross reference everything as was done here. The process is tedious, but will reinforce your understanding of the many areas of JCB where the component's directories and files were created automatically by JCB. This includes the code snippets you have written and placed in various areas of the JCB component during the build process while using JCB's standard features and functionality to enhance your code snippet, but did not write any code for. This process also allows one to understand that JCB reuses and extends Joommla!'s core code classes, methods and properties supplied by the Joomla! API as much as possible.
به آخرین مورد فهرست بالا توجه کنید. در بستهٔ کامپوننت نمونهٔ JCB، دایرکتوری‌ها فایل‌ها و کدهایی وجود خواهند داشت که ممکن است دربارهٔ آن‌ها کنجکاو شوید; و از خود بپرسید چگونه به آنجا رسیده‌اند. JCB از Joomla! API برای انجام این کار استفاده می‌کند. برای دیدن چگونگی انجام این کار، بیشتر تلاش کنید و همه‌چیز را با یکدیگر تطبیق دهید همان‌طور که در اینجا انجام شده است. این فرایند زمان‌بر است، اما درک شما را از حوزه‌های متعدد JCB تقویت می‌کند حوزه‌هایی که در آن‌ها دایرکتوری‌ها و فایل‌های کامپوننت's به‌طور خودکار توسط JCB ایجاد شده‌اند. این موارد شامل قطعه‌کدهایی نیز می‌شود که هنگام ساخت با استفاده از قابلیت‌ها و عملکردهای استاندارد JCB برای ارتقای قطعه‌کدتان در بخش‌های مختلف کامپوننت JCB نوشته و قرار داده‌اید's، اما برای آن‌ها کدی ننوشته‌اید. این فرایند همچنین کمک می‌کند درک کنید که JCB تا حد امکان از کلاس‌های کد هستهٔ Joommla!'، متدها و ویژگی‌های ارائه‌شده توسط Joomla API استفادهٔ مجدد می‌کند و آن‌ها را گسترش می‌دهد!.

The JCB Demo component analysis presented in this chapter will introduce you to a typical MVC directory structure and the files it contains, for a component that should be easy to understand. However, the MVC paradigm applies to all components, regardless of complexity, so the analysis can be applied to any component. As the complexity increases, developing with the following greatly reduces the time required to build a component:
تحلیل کامپوننت نمایشی JCB که در این فصل ارائه می‌شود، شما را با ساختار معمول دایرکتوری MVC و فایل‌های موجود در آن آشنا می‌کند برای کامپوننتی که باید درک آن آسان باشد. بااین‌حال، الگوی MVC برای همهٔ کامپوننت‌ها، صرف‌نظر از پیچیدگی آن‌ها، کاربرد دارد بنابراین این تحلیل را می‌توان برای هر کامپوننتی به‌کار برد. با افزایش پیچیدگی، توسعه با موارد زیر زمان موردنیاز برای ساخت یک کامپوننت را به‌طور چشمگیری کاهش می‌دهد:

* A local development environment like [WAMP](http://wampserver.aviatechno.net/?lang=en&prerequis=afficher) with native [XDEBUG](https://xdebug.org/) capabilities.
* یک محیط توسعهٔ محلی مانند [WAMP](http://wampserver.aviatechno.net/?lang=en&prerequis=afficher) با قابلیت‌های بومی [XDEBUG](https://xdebug.org/).
* Joomla! Component Builder.
* جوملا! کامپوننت بیلدر.
* [NetBeans](https://netbeans.org/) or a similar Integrated Development Environment (IDE) with native XDEBUG and GitHub functionality.
* [NetBeans](https://netbeans.org/) یا یک محیط توسعهٔ یکپارچه (IDE) مشابه با قابلیت‌های بومی XDEBUG و GitHub.
* [Chrome](https://www.google.com/chrome/) plus its [Developer Tools](https://developers.google.com/web/tools/chrome-devtools/) and [developer extensions](https://chrome.google.com/webstore/category/ext/11-web-development) or, others like [Firefox](https://www.mozilla.org/en-US/firefox/new/) with similar features and add-ons.
* [Chrome](https://www.google.com/chrome/) به‌همراه [Developer Tools](https://developers.google.com/web/tools/chrome-devtools/) و [developer extensions](https://chrome.google.com/webstore/category/ext/11-web-development) یا، موارد دیگری مانند [Firefox](https://www.mozilla.org/en-US/firefox/new/) با قابلیت‌های مشابه و افزونه‌های-ons.
* Joomla! Debug, especially its Stack Trace, and XDEBUG compatibly including links to the source in each trace
* اشکال‌زدایی جوملا!، به‌ویژه Stack Trace آن، و سازگاری با XDEBUG ازجمله پیوندهایی به کد منبع در هر ردگیری
* [Joomla J!Dump](https://extensions.joomla.org/extension/j-dump/) which works well for dumping within Joomla! components instead of using PHP echo and var_dump.
* [Joomla J!Dump](https://extensions.joomla.org/extension/j-dump/) که برای تخلیهٔ داده‌ها در کامپوننت‌های جوملا! به‌جای استفاده از echo و var_dump در PHP به‌خوبی کار می‌کند.
* Developer Tools in Chrome is a very good source for debugging JavaScript in real time with features similar to NetBeans debugger.
* ابزارهای توسعه‌دهنده در Chrome منبع بسیار خوبی برای اشکال‌زدایی جاوااسکریپت در زمان واقعی هستند و قابلیت‌هایی مشابه اشکال‌زدای NetBeans دارند.
* Developer Tools in Chrome has many other features to assist you with debugging and tweaking your site on-the fly.
* Developer Tools در Chrome قابلیت‌های بسیار دیگری دارد تا به شما در اشکال‌زدایی و تنظیم سایتتان در-حین اجرا. کمک کند

There are [many other possibilities](https://docs.joomla.org/Setting_up_your_workstation_for_web_development), especially with the IDE, but this combination integrates well, and much of its features are native to the applications comprising it. This also applies to any other components used as examples in the videos and chapters accompanying them in this manual. The directory tree will also look more complex as you progress, and contain many additional files. However, they all share one thing in common which is the [MVC Paradigm](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller); all follow its basic directory structure and naming conventions, including the files contained in the dorectories. This also includes the locations of the files. The code and necessary constructs specific to a Model, View or Controller for each to function and interconnect with each other and the Joomla! API at the most basic level are common to all, if developed using the MVC paradigm in its strictest sense.
احتمال‌های [بسیار دیگری](https://docs.joomla.org/Setting_up_your_workstation_for_web_development)، وجود دارد، به‌ویژه با IDE، اما این ترکیب به‌خوبی یکپارچه می‌شود و بسیاری از قابلیت‌های آن در برنامه‌های تشکیل‌دهنده‌اش به‌صورت بومی وجود دارند. این موضوع درباره هر کامپوننت دیگری که به‌عنوان نمونه در ویدیوها و فصل‌های همراه آن‌ها در این راهنما استفاده شده نیز صدق می‌کند. درخت دایرکتوری نیز با پیشرفت شما پیچیده‌تر به نظر می‌رسد، و فایل‌های اضافی بسیاری را دربرمی‌گیرد. بااین‌حال، همه آن‌ها یک ویژگی مشترک دارند یعنی [الگوی MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller); همگی از ساختار پایه دایرکتوری و قراردادهای نام‌گذاری آن پیروی می‌کنند، از جمله فایل‌های موجود در دایرکتوری‌ها. این موضوع مکان فایل‌ها را نیز شامل می‌شود. کد و ساختارهای لازم که مختص یک Model، View یا Controller هستند تا هرکدام کار کنند و با یکدیگر و API جوملا! در ابتدایی‌ترین سطح ارتباط برقرار کنند، در همه مشترک‌اند اگر با استفاده از الگوی MVC به دقیق‌ترین معنای آن توسعه داده شده باشند.

Unzip com_demo_v2_0_0__J3.zip and using the shell or command line, list its directories, sub-directories and all the files contained in them, by changing to the root of the directory and typing for example dir > demoDirectory.txt /s if using the Microsoft Windows command line. Other operating systems have a similar command in their shell. Then, browse through the directories and files using the file manager for your operating system like Windows Explorer or better yet, an Integrated Development Environment (IDE) like [NetBeans](https://netbeans.org/) or a similar Integrated Development Environment (IDE) with native XDEBUG and GitHub functionality. An IDE is recommended since it has many features facilitating this analysis. Some of these include:
com_demo_v2_0_0__J3.zip را از حالت فشرده خارج کنید و با استفاده از shell یا خط فرمان،، دایرکتوری‌های آن زیردایرکتوری‌ها- و همهٔ فایل‌های موجود در آن‌ها را فهرست کنید، برای این کار به ریشهٔ دایرکتوری بروید و برای نمونه dir > demoDirectory.txt /s را تایپ کنید اگر از خط فرمان Microsoft Windows استفاده می‌کنید. سایر سیستم‌عامل‌ها دستور مشابهی در shell خود دارند. سپس، با استفاده از مدیر فایل سیستم‌عامل خود، مانند Windows Explorer یا بهتر از آن یک محیط توسعهٔ یکپارچه (IDE) مانند [NetBeans](https://netbeans.org/) یا یک محیط توسعهٔ یکپارچهٔ مشابه (IDE) با قابلیت‌های بومی XDEBUG و GitHub دایرکتوری‌ها و فایل‌ها را مرور کنید. استفاده از IDE توصیه می‌شود زیرا قابلیت‌های زیادی دارد که این تحلیل را آسان می‌کنند. برخی از این قابلیت‌ها عبارت‌اند از:

* A file manager to browse through the directory tree and files
* مدیر فایل برای مرور درخت دایرکتوری و فایل‌ها
* The ability to open one or several files at a time in separate windows
* امکان بازکردن هم‌زمان یک یا چند فایل در پنجره‌های جداگانه
* Using the IDE to quickly locate base classes in the Joomla! API that are reused and extended by JCB
* استفاده از IDE برای یافتن سریع کلاس‌های پایه در API جوملا! که JCB از آن‌ها استفادهٔ مجدد می‌کند و آن‌ها را گسترش می‌دهد
* Searching through a development site or file to produce a list of all occurrences where the search word or phrase occurs
* جست‌وجو در یک سایت یا فایل توسعه برای تهیهٔ فهرستی از همهٔ مواردی که واژه یا عبارت جست‌وجوشده در آن‌ها آمده است
* Availability of many other tools in the IDE, including [downloadable plugins](http://plugins.netbeans.org/) to extend its capabilities
* دسترسی به ابزارهای بسیار دیگری در IDE، ازجمله [افزونه‌های قابل‌دانلود](http://plugins.netbeans.org/) برای گسترش قابلیت‌های آن
* Extensive debugging capabilities; NetBeans has native support for [XDEBUG debugging](https://netbeans.org/kb/docs/php/debugging.html) and [GitHub versioning](https://netbeans.org/kb/docs/ide/git.html)
* قابلیت‌های گستردهٔ اشکال‌زدایی; NetBeans به‌صورت بومی از [اشکال‌زدایی با XDEBUG](https://netbeans.org/kb/docs/php/debugging.html) و [نسخه‌بندی GitHub](https://netbeans.org/kb/docs/ide/git.html) پشتیبانی می‌کند
* [Interaction with Chrome](https://chrome.google.com/webstore/detail/netbeans-connector/hafdlehgocfcodbgjnpecfajgkeejnaa?hl=en) or Firefox browsers e.g. Chrome's NetBeans and XDEBUG extensions plus [Firebug Lite](https://getfirebug.com/releases/lite/chrome/)
* [تعامل با مرورگرهای Chrome](https://chrome.google.com/webstore/detail/netbeans-connector/hafdlehgocfcodbgjnpecfajgkeejnaa?hl=en) یا Firefox برای نمونه.. Chrome' افزونه‌های NetBeans و XDEBUG به‌علاوهٔ [Firebug Lite](https://getfirebug.com/releases/lite/chrome/)

Debugging tools are an essential part of any developer's IDE. Spending hours trying to locate a run-time bug by reading through hundreds or perhaps thousands of lines of code to find a single misplaced character is exasperating and non-productive. [Good debugging skills](https://docs.joomla.org/How_to_debug_your_code) usually allow one to locate the offending line or lines of code in minutes. It's usually easy to correct an issue, it's almost always difficult to find where it occurred, especially with all the interconnections one finds in a component using the MVC paradigm, much less ones using the Joomla! API extensively such as JCB does. It also may be used to facilitate your analysis and your development efforts. Some of the functionality offered by a good IDE debugger are:
ابزارهای اشکال‌زدایی بخش ضروری IDE هر توسعه‌دهنده' هستند. صرف ساعت‌ها برای یافتن یک اشکال زمان- اجرا با خواندن صدها یا شاید هزاران خط کد به‌منظور پیدا کردن یک نویسهٔ جابه‌جا کلافه‌کننده و غیر-سودمند. است[]مهارت‌های خوب در اشکال‌زدایی(https://docs.joomla.org/How_to_debug_your_code) معمولاً به فرد امکان می‌دهند خط یا خطوط کد مشکل‌ساز را در چند دقیقه پیدا کند. معمولاً' اصلاح یک مشکل آسان است، اما' تقریباً همیشه یافتن محل وقوع آن دشوار است،، به‌ویژه با وجود همهٔ پیوندهای متقابلی که در یک کامپوننت مبتنی بر پارادایم MVC می‌توان یافت چه رسد به کامپوننت‌هایی که مانند JCB به‌طور گسترده از API جوملا! استفاده می‌کنند. همچنین می‌توان از آن برای تسهیل تحلیل و تلاش‌های توسعهٔ خود استفاده کرد. برخی از قابلیت‌هایی که یک اشکال‌زدای IDE خوب ارائه می‌کند عبارت‌اند از:

* Single stepping through code while it executes
* اجرای کد به‌صورت گام‌به‌گام
* Adding breakpoints and watches to suspend execution and examine contents of variables
* افزودن نقاط توقف و واچ‌ها برای متوقف‌کردن اجرا و بررسی محتوای متغیرها
* Stack traces that show the path of each script and resource used during execution
* ردگیری‌های پشته که مسیر هر اسکریپت و منبع استفاده‌شده هنگام اجرا را نشان می‌دهند
* Watches to examine the contents of variables based on their contents
* واچ‌ها برای بررسی محتوای متغیرها بر اساس مقدار آن‌ها
* A dump of all variables in play while single stepping through the code
* تخلیهٔ همهٔ متغیرهای در حال استفاده هنگام اجرای گام‌به‌گام کد
* Easily examining classes, methods, and properties including their source on the fly during execution
* بررسی آسان کلاس‌ها، متدها و ویژگی‌ها، ازجمله کد منبع آن‌ها در حین اجرا

There are [many other features](https://netbeans.org/kb/docs/php/debugging.html) and functionalities not mentioned here. Effective debugging is indispensable during the development cycle of a component. It enhances the JCB build process and allows you to quickly identify and resolve issues in the component after JCB has compiled it successfully, but the component has run-time errors. Also, make use of Joomla's! built in debugging enabled in its configuration settings. The stack trace it displays, including links if using XDEBUG, are also indispensable. Plus, it integrates with an IDE like NetBeans using the [Chrome NetBeans extension](https://chrome.google.com/webstore/detail/netbeans-connector/hafdlehgocfcodbgjnpecfajgkeejnaa?hl=en).
قابلیت‌های[بسیاری دیگر](https://netbeans.org/kb/docs/php/debugging.html) و کارکردهای دیگری نیز وجود دارند که در اینجا ذکر نشده‌اند. اشکال‌زدایی مؤثر در چرخه توسعه یک کامپوننت ضروری است. این کار فرایند ساخت JCB را بهبود می‌بخشد و به شما امکان می‌دهد پس از آنکه JCB کامپوننت را با موفقیت کامپایل کرد، اما کامپوننت با خطاهای زمان-اجرا مواجه شد. همچنین، از اشکال‌زدایی داخلی جوملا's! که در تنظیمات پیکربندی آن فعال شده است استفاده کنید. ردیابی پشته‌ای که نمایش می‌دهد، از جمله پیوندها در صورت استفاده از XDEBUG، نیز ضروری است. افزون بر این، با یک IDE مانند NetBeans از طریق افزونه [Chrome NetBeans extension] یکپارچه می‌شود(https://chrome.google.com/webstore/detail/netbeans-connector/hafdlehgocfcodbgjnpecfajgkeejnaa?hl=en).

Getting XDEBUG to work with your browser and IDE can be a daunting task. [This guide](https://quantumwarp.com/kb/articles/87-netbeans/928-debugging-with-netbeans-xdebug-and-xampp-in-windows) and [another one](https://articlebin.michaelmilette.com/making-xdebug-work-with-netbeans-on-windows/) have excellent tips on using XDEBUG with NetBeans and other IDE's and include using it with a browser. They also have instructions on how to troubleshoot the default port it uses and how to differentiate if the default port (9000) used by XDEBUG is the issue such as it is blocked by your firewall and needs a rule to punch through it or the required lines in the php.ini aren't there or are incorrect, or some other reason. It is also recommended to use [this excellent tool](https://xdebug.org/wizard.php) as it creates the necessary php.ini lines you will need to replace what NetBeans puts there which is just a stub except for the line that loads the correct DLL. The two links before that one are for understanding XDEBUG and what must be done to install it properly plus excellent troubleshooting instructions. The php.ini lines both suggest are not needed usually so use the php.ini lines generated by the tool in the last link in this paragraph.
راه‌اندازی XDEBUG برای کار با مرورگر و IDE شما می‌تواند کار دشواری باشد. [این راهنما](https://quantumwarp.com/kb/articles/87-netbeans/928-debugging-with-netbeans-xdebug-and-xampp-in-windows) و [یکی دیگر](https://articlebin.michaelmilette.com/making-xdebug-work-with-netbeans-on-windows/) نکته‌های عالی درباره استفاده از XDEBUG با NetBeans و IDEهای دیگر دارند's و استفاده از آن با مرورگر را نیز شامل می‌شوند. آن‌ها همچنین دستورالعمل‌هایی درباره عیب‌یابی درگاه پیش‌فرضی که استفاده می‌کند و تشخیص این‌که آیا درگاه پیش‌فرض (9000) مورد استفاده XDEBUG عامل مشکل است ارائه می‌دهند برای مثال ممکن است فایروال شما آن را مسدود کرده باشد و برای عبور از آن به یک قانون نیاز باشد یا خطوط موردنیاز در php.ini وجود نداشته باشند' یا نادرست باشند، یا دلیل دیگری وجود داشته باشد. همچنین توصیه می‌شود از [این ابزار عالی](https://xdebug.org/wizard.php) استفاده کنید زیرا خطوط php.ini موردنیازتان را ایجاد می‌کند تا جایگزین خطوطی کنید که NetBeans در آنجا قرار می‌دهد این خطوط فقط یک اسکلت هستند به‌جز خطی که DLL درست را بارگذاری می‌کند. دو پیوند پیش از آن برای آشنایی با XDEBUG و کارهایی هستند که باید برای نصب درست آن انجام شوند و همچنین دستورالعمل‌های عالی برای عیب‌یابی ارائه می‌دهند. خطوط php.ini که هر دو پیشنهاد می‌کنند معمولاً لازم نیستند بنابراین از خطوط php.ini استفاده کنید که ابزارِ پیوند آخر این پاراگراف ایجاد می‌کند.

WAMP allows switching between 5.x and 7.x versions of PHP. To facilitate XDEBUG WAMP uses a different XDEBUG DLL in the php.ini that WAMP switches between when different PHP versions are used. WAMP current version allows switching between that last 5.x version and three 7.x versions. So, do not change what was installed by WAMP at the end of php.ini. Comment out all the lines underneath using a semicolon (;) in each php.ini used by WAMP for each PHP version it allows you to switch to which is very nice for let's say looking at latest Joomla! version, e.g Joomla! 4 alpha.
WAMP امکان جابه‌جایی بین نسخه‌های 5.x و 7.x از PHP. را فراهم می‌کند برای تسهیل XDEBUG WAMP از DLL متفاوتی برای XDEBUG در php.ini استفاده می‌کند که هنگام استفاده از نسخه‌های مختلف PHP WAMP بین آن‌ها جابه‌جا می‌شود. نسخه فعلی WAMP امکان جابه‌جایی بین آخرین نسخه 5.x و سه نسخه 7.x را فراهم می‌کند. بنابراین، آنچه WAMP در انتهای php.ini نصب کرده است را تغییر ندهید. همه خطوط زیر را با استفاده از نقطه‌ویرگول کامنت کنید (;) در هر php.ini که WAMP برای هر نسخه PHP که امکان جابه‌جایی به آن را فراهم می‌کند استفاده می‌کند که برای مثلاً نگاه کردن به آخرین نسخه جوملا بسیار خوب است'! version، e.g Joomla! 4 alpha.

Not using the correct DLL is the most common error when using XDEBUG and WAMP sets this up correctly. The other error that is very common is not having the  [Visual C++ Packages](http://wampserver.aviatechno.net/?lang=en&prerequis=afficher) installed for the corresponding version of PHP that was compiled. Let WAMP do this for you. The previous link appears to be the best one to use for a comprehensive installation of WAMP that is a one-page-stop for everything you need. Since there are many versions of WAMP, although you should be using the current one, it will not hurt to install all of the Visual C++ Packages. It takes some time and you must install the 32 and 64 bit versions and I suggest doing it in date order starting with the earliest and ending with the latest. Read through the page completely so you install everything that is required. Follow all the recommendations that are also on the page.
استفاده‌نکردن از DLL درست رایج‌ترین خطا هنگام استفاده از XDEBUG است و WAMP این مورد را به‌درستی تنظیم می‌کند. خطای رایج دیگر نصب‌نبودن بسته‌های [Visual C++ Packages](http://wampserver.aviatechno.net/?lang=en&prerequis=afficher) برای نسخهٔ مربوطهٔ PHP است که کامپایل شده. بگذارید WAMP این کار را برایتان انجام دهد. به نظر می‌رسد پیوند قبلی بهترین گزینه برای نصب جامع WAMP باشد که همه‌چیز موردنیازتان را در یک صفحه-page- گرد آورده است. ازآنجاکه نسخه‌های زیادی از WAMP وجود دارد، هرچند باید از نسخهٔ فعلی استفاده کنید، نصب همهٔ بسته‌های Visual C++ Packages. ضرری نداردJCBPUNC020 این کار کمی زمان می‌برد و باید نسخه‌های 32 و 64 بیتی را نصب کنید و پیشنهاد می‌کنم آن‌ها را به‌ترتیب تاریخ از قدیمی‌ترین تا جدیدترین نصب کنید. صفحه را کامل بخوانید تا همه‌چیز موردنیاز را نصب کنید. همهٔ توصیه‌های موجود در صفحه را نیز دنبال کنید.

You can install all of the Visual C++ Packages as you will have then have whatever version of the package is needed for whatever version you have of PHP. Do not worry that two are French. They work fine but you may need to be sure you click the OK button instead of Cancel as they are in French. Other than that all else on the page installs in English. The dependency the PHP version has with each Visual C++ Package version depends on the version of the Visual C++ Package that was used to compile the PHP version. Like anything worth the effort, do the work and read the information in the sites I have mentioned previously.
می‌توانید همهٔ بسته‌های Visual C++ Packages را نصب کنید تا بستهٔ موردنیاز برای هر نسخه‌ای از PHP که دارید در دسترس باشد. نگران نباشید که دو مورد به زبان فرانسوی هستند. آن‌ها به‌خوبی کار می‌کنند اما شاید لازم باشد مطمئن شوید به‌جای Cancel روی دکمهٔ OK کلیک می‌کنید چون به زبان فرانسوی هستند. به‌جز این مورد همه‌چیز دیگری که در صفحه است به زبان انگلیسی نصب می‌شود. وابستگی نسخهٔ PHP به نسخهٔ هر Visual C++ Package به نسخهٔ Visual C++ Packageای بستگی دارد که برای کامپایل نسخهٔ PHP استفاده شده است. مثل هر کاری که ارزش تلاش‌کردن دارد، زحمت بکشید و اطلاعات سایت‌هایی را که قبلاً ذکر کردم بخوانید.

Often, XDEBUG will work if you just install it and let the installation took care of everything. Try doing that first and if everything works correctly you have the right Visual C++ Package installed and php.ini had the correct XDEBUG section that works with it. If you switch PHP versions and it stops working then you will need to ensure the environment is set up correctly for that version. This will not occur if you install all the Visual C++ Packages 32 and 64 bit. But it seems like many have issues with it as they depended on the install to do everything, including their environment, despite switching to another version of PHP.
اغلب، XDEBUG با نصب‌کردن آن و سپردن همه‌چیز به فرایند نصب کار می‌کند. ابتدا این کار را امتحان کنید و اگر همه‌چیز درست کار کرد بستهٔ Visual C++ درستی را نصب کرده‌اید و php.ini بخش XDEBUG درستی را دارد که با آن کار می‌کند. اگر نسخه‌های PHP را عوض کنید و کارکرد آن متوقف شود باید مطمئن شوید محیط برای آن نسخه به‌درستی تنظیم شده است. اگر همهٔ بسته‌های Visual C++ Packages 32 و 64 بیتی را نصب کنید این اتفاق نمی‌افتد. اما به نظر می‌رسد بسیاری با آن مشکل دارند، چون به نصب برای انجام همه‌چیز، ازجمله تنظیم محیط وابسته بوده‌اند حتی پس از تغییر به نسخهٔ دیگری از PHP.

XAMPP will install XDEBUG without much effort from you but WAMP is a much better environment to work in. The same applies for LAMP and MAMP. It is beyond the scope of this manual to go into Linux and Mac operating systems also but the same concepts apply and many of the links also refer to these operating systems.
XAMPP بدون زحمت زیادی از طرف شما XDEBUG را نصب می‌کند اما WAMP محیط بسیار بهتری برای کار است. همین موضوع دربارهٔ LAMP و MAMP نیز صدق می‌کند. پرداختن به سیستم‌عامل‌های لینوکس و مک نیز خارج از محدودهٔ این راهنماست اما همین مفاهیم صدق می‌کنند و بسیاری از پیوندها نیز به این سیستم‌عامل‌ها ارجاع می‌دهند.

It should be mentioned for those wishing to take the quick path you can browse com_demo_v2_0_0__J3.zip directly using Windows File Explorer as one example and skim through the tree and files without extracting it. However, this is a [Joomla! component install package](https://docs.joomla.org/File_Structure_and_Naming_Conventions) so it will not match the directory structure. If you are familiar with the Joomla! installation package requirements and structure this should not be a problem. For some, this is all they require, especially if they are very experienced PHP developers, have used the Joomla! API extensively and found JCB was not very difficult to learn by using the JCB Component Builder after it is installed, plus browsing through its code.
برای کسانی که می‌خواهند مسیر سریع را انتخاب کنند باید اشاره کرد که می‌توانید com_demo_v2_0_0__J3.zip را مستقیماً با استفاده از Windows File Explorer به‌عنوان یک نمونه مرور کنید و بدون استخراج آن درخت پوشه‌ها و فایل‌ها را بررسی کنید. بااین‌حال، این یک بستهٔ نصب کامپوننت [جوملا! است](https://docs.joomla.org/File_Structure_and_Naming_Conventions) بنابراین با ساختار پوشه‌ها مطابقت نخواهد داشت. اگر با الزامات و ساختار بستهٔ نصب جوملا! آشنا باشید این نباید مشکلی باشد. برای برخی، همین مقدار کافی است، به‌ویژه اگر توسعه‌دهندگان PHP بسیار باتجربه‌ای باشند، از API جوملا! به‌طور گسترده استفاده کرده باشند و پس از نصب JCB، با استفاده از JCB Component Builder و مرور کد آن دریافته باشند که یادگیری JCB چندان دشوار نیست.

If you have not reached this level yet, creating the text file and performing the same analysis done here is an excellent exercise. Do the same for your own components and when ready, import the more complex JCB freely distributed components into JCB and do the same. Make notes in your text file as you browse through the directories and files on your development site for later review or revisiting concepts that perhaps were not very clear at the time. Follow along as you go through the directory tree on your system. Locate and open the files in each one shown below and view its contents. Good study habits will enable you to progress quickly to become an advanced developer of Joomla! components built using the MVC paradignm, JCB and the Joomla! API. It, along with the other tools mentioned here, allows you to save a lot of time, develop more components and most importantly, adhere to the [MVC paradigm](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) which is a time-saver in itself.
اگر هنوز به این سطح نرسیده‌اید، ایجاد فایل متنی و انجام همان تحلیلی که اینجا انجام شده است تمرین بسیار خوبی است. همین کار را برای کامپوننت‌های خودتان انجام دهید و وقتی آماده شدید، کامپوننت‌های پیچیده‌تر JCB که آزادانه توزیع شده‌اند را به JCB وارد کنید و همین کار را انجام دهید. هنگام مرور پوشه‌ها و فایل‌های سایت توسعه‌تان در فایل متنی خود یادداشت‌برداری کنید تا بعداً آن‌ها را مرور کنید یا به مفاهیمی بازگردید که شاید در آن زمان کاملاً روشن نبوده‌اند. هنگام پیمودن درخت پوشه‌ها در سیستم خود همراه شوید. فایل‌های هرکدام را که در زیر نشان داده شده‌اند پیدا و باز کنید و محتوای آن‌ها را ببینید. عادت‌های خوب مطالعه به شما امکان می‌دهد به‌سرعت پیشرفت کنید و به توسعه‌دهنده‌ای پیشرفته برای کامپوننت‌های جوملا تبدیل شوید! که با استفاده از الگوی MVC ساخته شده‌اند، JCB و API جوملا! API. آن، همراه با ابزارهای دیگری که در اینجا ذکر شده‌اند، به شما امکان می‌دهد در زمان زیادی صرفه‌جویی کنید، کامپوننت‌های بیشتری توسعه دهید و از همه مهم‌تر، به الگوی [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) پایبند باشید که خود باعث صرفه‌جویی در زمان می‌شود-.

Beneath the directory structure and files presented next you will find a short explanation of their relation to the component, the areas of the JCB component that builds each and JCB's interaction with the Joomla! API. You'll see how JCB reuses and extends Joomla!'s abstract base classes, including their methods and properties to implement the many features and functions built into JCB which are utilized by you while building a component. As you peruse the directory structure and files, links are available allowing you to quickly go to the explanatory text below the directory structure for that file, including a reference to where in JCB it originated from and any interaction between JCB and the Joomla! API.
در زیر ساختار پوشه‌ها و فایل‌هایی که در ادامه ارائه شده‌اند، توضیح کوتاهی درباره ارتباط آن‌ها با کامپوننت بخش‌هایی از کامپوننت JCB که هرکدام را می‌سازند و تعامل JCB' با جوملا! API. آن' را خواهید یافت خواهید دید که JCB چگونه کلاس‌های پایه انتزاعی جوملا!' را به‌همراه متدها و ویژگی‌هایشان دوباره استفاده و گسترش می‌دهد، تا قابلیت‌ها و توابع فراوانی را که در JCB تعبیه شده‌اند و شما هنگام ساخت یک کامپوننت از آن‌ها استفاده می‌کنید پیاده‌سازی کند. هنگام مرور ساختار پوشه‌ها و فایل‌ها، پیوندهایی در دسترس هستند که به شما امکان می‌دهند به‌سرعت به متن توضیحی زیر ساختار پوشه‌ها برای آن فایل بروید، این متن شامل ارجاعی به محل منشأ آن در JCB و هرگونه تعامل میان JCB و جوملا! API. است
***
\administrator  
***
	\components	
		\com_demo	
			\assets	
				\css	
					\admin.css
					\dashboard.css
					\index.html
					\look.css
					\looks.css
				\images
					\icons
						\index.html
					\import.gif
					\index.html
				\js
					\admin.js
					\index.html

			\controllers
				\demo.php  
[demo.php](https://github.com/vdm-io/Joomla-Component-Builder/wiki/4a.-JCB-Demo-Component-Directory,-Folders-and-Files#administratorcomponentscom_democontrollersdemophp)  
[demo.php](https://github.com/vdm-io/Joomla-Component-Builder/wiki/4a.-JCB-Demo-Component-Directory,-Folders-and-Files#administratorcomponentscom_democontrollersdemophp)  

				\import.php  
[import.php](https://github.com/vdm-io/Joomla-Component-Builder/wiki/4a.-JCB-Demo-Component-Directory,-Folders-and-Files#administratorcomponentscom_democontrollersimportphp)  

				\index.html  

				\look.php  
[look.php](https://github.com/vdm-io/Joomla-Component-Builder/wiki/4a.-JCB-Demo-Component-Directory,-Folders-and-Files#administratorcomponentscom_democontrollerslookphp)  

				\looks.php  
[looks.php](https://github.com/vdm-io/Joomla-Component-Builder/wiki/4a.-JCB-Demo-Component-Directory,-Folders-and-Files#administratorcomponentscom_democontrollerslooksphp) 

			\helpers
				\html
					\batch.php
					\index.html
				\PHPExcel
				\demo.php
				\headercheck.php
				\index.html
				\PHPExcel.php
			\language
				\en-GB
					\en-GB.com_demo.ini
					\en-GB.com_demo.sys.ini
					\index.html
				\index.html
			\layouts
				\look
					\details_above.php
					\details_fullwidth.php
					\details_under.php
					\index.html
					\metadata.php
					\more_left.php
					\more_right.php
					\publishing.php
				\batchselection.php
				\index.html
			\models
				\fields
					\index.html
				\forms
					\index.html
					\look.js
					\look.xml
				\rules
					\index.html
				\demo.php
				\import.php
				\index.html
				\look.php
				\looks.php
			\sql
				\updates
					\mysql
						\1.0.5.sql
						\index.html
					\index.html
				\index.html
				\install.mysql.utf8.sql
				\uninstall.mysql.utf8.sql
			\tables
				\index.html
				\look.php
			\views
				\demo
					\tmpl
						\default.php
						\default_main.php
						\default_vdm.php
						\index.html
					\index.html
					\view.html.php
				\import
					\tmpl
						\default.php					
						\index.html					
					\index.html
					\view.html.php
				\look
					\tmpl
						\edit.php
						\index.html
					*\index.html
					\submitbutton.js
					\view.html.php
				\looks
					\tmpl
						\default.php
						\default_batch_body.php
						\default_batch_footer.php
						\default_body.php
						\default_foot.php
						\default_head.php
						\default_toolbar.php
						\index.html
				\index.html
				\view.html.php  

***
\components  
***
	\com_demo
		\assets
			\css
				\index.html
				\look.css
				\looking.css
				\looks.css
				\site.css
			\images
				\index.html
			\js
				\index.html
				\site.js
			\index.html
		\index.html
		\controllers
			\index.html
			\look.php
		\helpers
			\category.php
			\demo.php
			\headercheck.php
			\index.html
			\route.php
		\language
			\en-GB
				\en-GB.com_demo.ini
				\en-GB.com_demo.sys.ini
				\index.html
			\index.html
		\layouts
			\look
				\details_above.php
				\details_fullwidth.php
				\details_under.php
				\index.html
				\metadata.php
				\more_left.php
				\more_right.php
				\publishing
			\index.html
		\media
			\css
				\index.html
			\images
				\index.html
			\js
				\index.html
			\uikit-v2
			\index.html  

		\models
			\forms
				\index.html
				\look.js
				\look.xml
			\index.html
			\look.php
			\looking.php
			\looks.php
		\views
			\look
				\tmpl
					\edit.php
					\index.html
				\submitbutton.js
				\view.html.php
			\looking
				\tmpl
					\default.php
					\index.html
				\index.html
				\view.html.php
			\looks
				\tmpl
					\default.php
					\default.xml
					\index.html
				\index.html
				\view.html.php

		\controller.php  
		\demo.php  
[demo.php](https://github.com/vdm-io/Joomla-Component-Builder/wiki/4a.-JCB-Demo-Component-Directory,-Folders-and-Files#com_demodemophp)  

		\index.html  
		\router.php
***
Always keep in mind, JCB is doing most of the tasks related to items below referring to Joomla directories, files, classes, methods and properties. You do not have to, for example, put an index.html file in the root of every directory; you are not required to add the check for direct access to the file; you do not have to write code for the admin or site views unless you extend JCB with your own custom code.
همواره به خاطر داشته باشید، JCB بیشتر کارهای مربوط به موارد زیر را که به دایرکتوری‌های جوملا مربوط می‌شوند، انجام می‌دهد، فایل‌ها، کلاس‌ها متدها و ویژگی‌ها. لازم نیست، برای مثال، یک فایل index.html را در ریشه هر دایرکتوری قرار دهید; لازم نیست بررسی دسترسی مستقیم به فایل را اضافه کنید; لازم نیست برای ویوهای ادمین یا سایت کد بنویسید مگر اینکه JCB را با کد سفارشی خود گسترش دهید.

Some of the links below and seen previously in this document may be outdated and many Joomla! classes in use have early origins and are stated as such in the documentation. Locations of class files vary by release, and finding them and reviewing the code within each is made a bit more elusive with Joomla! 4 namespace changes but the standardization is worth it. There is current backwards compatibility and hence, lists of aliases do exist as seen next.
برخی از پیوندهای زیر و پیوندهایی که پیش‌تر در این سند دیده‌اید ممکن است منسوخ شده باشند و بسیاری از کلاس‌های جوملا! که استفاده می‌شوند ریشه‌های اولیه دارند و در مستندات نیز به همین شکل بیان شده‌اند. مکان فایل‌های کلاس در نسخه‌های مختلف متفاوت است، و یافتن آن‌ها و بررسی کد درون هرکدام با تغییرات فضای نام جوملا! 4 کمی دشوارتر شده است اما استانداردسازی ارزشش را دارد. در حال حاضر سازگاری با نسخه‌های قبلی وجود دارد و ازاین‌رو، فهرست‌هایی از نام‌های مستعار وجود دارند همان‌طور که در ادامه می‌بینید.

There is a class map of aliases for classes that do not conform to Joomla 4! namespace naming convention. When writing your own components, this file should be looked at:  
یک نگاشت کلاس از نام‌های مستعار برای کلاس‌هایی وجود دارد که از قرارداد نام‌گذاری فضای نام جوملا 4! پیروی نمی‌کنند. هنگام نوشتن کامپوننت‌های خودتان، باید این فایل را بررسی کنید:  
* \libraries\classmap.php  

The path on the right has the current locations along with the new standard naming convention aliased to it on the left. There are a few more areas where this occurs that is included below the list. Take a look at this example that calls a class method:  
مسیر سمت راست مکان‌های فعلی را نشان می‌دهد و قرارداد جدید نام‌گذاری استاندارد در سمت چپ به آن نام مستعار داده شده است. چند بخش دیگر نیز وجود دارند که این مورد در آن‌ها رخ می‌دهد و در زیر فهرست آمده‌اند. به این نمونه که یک متد کلاس را فراخوانی می‌کند نگاهی بیندازید:  
* JLoader::registerAlias('JControllerLegacy', '\\Joomla\\CMS\\MVC\\Controller\\BaseController', '5.0')  

The physical path in Joomal! version 3.8.12 is:
مسیر فیزیکی در Joomal! نسخه 3.8.12 است:
* \libraries\src\Application\BaseController.php

The Joomla! class in the file in this example is named BaseController which extends JObject.  
کلاس جوملا! در فایل این نمونه BaseController نام دارد که JObject را گسترش می‌دهد.  
***
Note, the following applies in general for any component:  
**index.html**  
File containing one line of HTML that causes the background of the page to be white which blocks the directory view. Must be in root of each folder.  
توجه، موارد زیر به‌طور کلی برای هر کامپوننتی صدق می‌کنند:  
**index.html**  
فایلی حاوی یک خط HTML که پس‌زمینه صفحه را سفید می‌کند و نمای پوشه را مسدود می‌کند. باید در ریشه هر پوشه باشد.  
 
**All Joomla class files must begin with this code:**  
// No direct access to this file  
defined('_JEXEC') or die('Restricted access');  
**همه فایل‌های کلاس جوملا باید با این کد آغاز شوند:**  
***  
## \demo.php  
Sign in as a Super Administrator to the admin area. JCB's Editing the Site View in the admin area of the site is where you add the code for the site view entry point for the JCB Demo component; its path is /demo.php. This code has been inserted for you. You will need to supply code for your own components and the code in the JCB Demo component provides the basic elements for any component allowing CRUD (Create, Read, Update Delete) on database table records, in this case, look.
به‌عنوان مدیر ارشد وارد بخش ادمین شوید. JCB's ویرایش ویوی سایت در بخش ادمین سایت جایی است که کد نقطه ورود ویوی سایت را برای کامپوننت دمو JCB اضافه می‌کنید; مسیر آن /demo.php. این کد برای شما درج شده است. باید کد کامپوننت‌های خود را فراهم کنید و کد کامپوننت دمو JCB عناصر پایه را برای هر کامپوننتی که امکان عملیات CRUD (ایجاد، خواندن، به‌روزرسانی حذف) رکوردهای جدول دیتابیس را فراهم می‌کند، در این مورد، look. ارائه می‌دهد

Super Administrator can:
مدیر ارشد می‌تواند:
* Login to admin as super administrator and create a look.
* به‌عنوان مدیر ارشد وارد ادمین شوید و یک look بسازید.
* Add a registered user.
* یک کاربر ثبت‌شده اضافه کنید.
* Create a Joomla! menu item for the demo component looks, access should be registered.
* یک آیتم منوی جوملا! برای lookهای کامپوننت دمو ایجاد کنید، سطح دسترسی باید ثبت‌شده باشد.
* Ensure when creating a look for a registered user the look ownership is changed to the one who should own the look, if applicable. Otherwise, they will not be able to view or edit it from the site area.  
* اطمینان حاصل کنید هنگام ایجاد یک ظاهر برای کاربر ثبت‌نام‌شده، مالکیت ظاهر به کسی تغییر کند که باید مالک آن باشد در صورت کاربرد. در غیر این صورت، آن‌ها نمی‌توانند آن را از بخش سایت مشاهده یا ویرایش کنند.  
 
Registered Users can:
کاربران ثبت‌نام‌شده می‌توانند:
* Edit the look record in the demo_look table, reusing the adminForm form to do so. To display, the registered user id of the logged in user must match the created_by value in the record.
* رکورد look را در جدول demo_look ویرایش کنید، و برای این کار از فرم adminForm دوباره استفاده کنید. برای نمایش، شناسه کاربر ثبت‌نام‌شده‌ای که وارد سیستم شده است باید با مقدار created_by در رکورد مطابقت داشته باشد.
* Login as the registered user and select the looks option from the main menu.
* به‌عنوان کاربر ثبت‌نام‌شده وارد شوید و گزینه looks را از منوی اصلی انتخاب کنید.
* Observe the site view looks displays with the Name and Description of the registered user's look and an edit toolbar underneath.
* مشاهده کنید که ویوی سایت looks نمایش داده می‌شود و نام و توضیحات look کاربر ثبت‌نام‌شده را نشان می‌دهد' و نوار ابزار ویرایش در زیر آن قرار دارد.
* Click the edit toolbar and display the admin view look, displaying only the buttons representing the form actions defined for that user group which are Save, Save and Close, Close.
* روی نوارابزار ویرایش کلیک کنید و ظاهر ویوی ادمین را نمایش دهید فقط دکمه‌های مربوط به کنش‌های فرم تعریف‌شده برای آن گروه کاربری، یعنی ذخیره، ذخیره و بستن، بستن نمایش داده شوند.
* Click the More button, enabled when the record was entered by the Super Administrator using the admin area of the site. This allows the Registered User to access additional fields on the form.
* روی دکمه More کلیک کنید که وقتی رکورد توسط Super Administrator با استفاده از بخش ادمین سایت ثبت شده باشد، فعال است. این امکان را به کاربر ثبت‌نام‌شده می‌دهد تا به فیلدهای اضافی فرم دسترسی داشته باشد.

Editing the Admin View - System Name Look - Settings - Permission Implementation - Settings  
Only if you add permissions here will this view have permissions. [Please watch this tutorial](https://youtu.be/CdSKSCTzmRA?list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=6m19score.edit) for more info.
ویرایش ویوی ادمین - نام سیستمی Look - تنظیمات - پیاده‌سازی مجوز - تنظیمات  
تنها در صورتی که در اینجا مجوز اضافه کنید این ویو مجوز خواهد داشت. [لطفاً این آموزش را ببینید](https://youtu.be/CdSKSCTzmRA?list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=6m19score.edit) تا اطلاعات بیشتری کسب کنید.

By default, the site view looks is not authorized for any user besides the Super Administrator although it displays on the main menu after logging in to a Registered User and above. If access is given in Joomla!'s ACL to the JCB Demo component for the Registered Group of Joomla! users, the view will display after logging in as a Registered User. For this to happen, the Joomla! ACL must allow access to the component as follows using the admin area main menu option:  
به‌طور پیش‌فرض، ویوی سایت برای هیچ کاربری به‌جز سوپر ادمین مجاز نیست اگرچه پس از ورود به‌عنوان یک کاربر ثبت‌شده در منوی اصلی نمایش داده می‌شود و در بالا. اگر در ACL جوملا!' برای کامپوننت JCB Demo به گروه ثبت‌شدهٔ کاربران جوملا! دسترسی داده شود، ویو پس از ورود به‌عنوان یک کاربر ثبت‌شده نمایش داده خواهد شد. برای انجام این کار، ACL جوملا! باید اجازهٔ دسترسی به کامپوننت را به‌شکل زیر و با استفاده از گزینهٔ منوی اصلی بخش ادمین بدهد:  

Components - Demo - Looks - Options - Permissions tab - Registered  
کامپوننت‌ها - دمو - ظاهر - گزینه‌ها - برگه مجوزها - ثبت‌شده  
* Looking (Site) Access Allowed  
* دسترسی Looking (Site) مجاز  
* Looks Access  	Allowed  
* دسترسی Looks  	مجاز  
* Looks (Site) Access  	Allowed  
* دسترسی Looks (Site)  	مجاز  
* Looks Edit Own  	Allowed  
* ویرایش Looks خود  	مجاز  

The first option only allows access to the site. The view will display a look but that's all. The second allows access and therefore all looks will display and can be accessed (but not edited) as long as the third access is also granted. The fourth allows editing the look if the user's id matches the one in the look_demo table. More details about the Joomla! ACL on this can be seen in [this video](https://www.youtube.com/watch?v=gWjQjdhYqXI&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&index=36).
گزینه اول فقط دسترسی به سایت را مجاز می‌کند. ویو یک look را نمایش می‌دهد اما همین' و بس. گزینه دوم دسترسی را مجاز می‌کند و بنابراین همه lookها نمایش داده می‌شوند و می‌توان به آن‌ها دسترسی داشت (اما ویرایش نمی‌شوند) تا زمانی که دسترسی سوم نیز اعطا شده باشد. گزینه چهارم اجازه ویرایش look را می‌دهد اگر شناسه کاربر' با شناسه موجود در جدول look_demo مطابقت داشته باشد. جزئیات بیشتر درباره ACL جوملا! در این مورد را می‌توانید در [این ویدیو] ببینید(https://www.youtube.com/watch?v=gWjQjdhYqXI&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&index=36).

Be sure to add a filter using the admin area of the site, main menu option by selecting:
حتماً با استفاده از بخش ادمین سایت، از طریق گزینه منوی اصلی فیلتری اضافه کنید و این گزینه را انتخاب کنید:

Components - Component Builder - Dynamic Gets - Looks - Tweak  
کامپوننت‌ها - کامپوننت بیلدر - Dynamic Getها - Looks - Tweak  
* Where Table Key a.created_by equal = $this->user->id
* جایی که کلید جدول a.created_by برابر با = $this->user->id

This Tweak is applied to to the Dynamic Get in JCB for the Demo component:
این Tweak در Dynamic Get در JCB برای کامپوننت Demo اعمال می‌شود:
* Site view looks - Dynamic Get - getListQuery
* ویوی سایت looks - Dynamic Get - getListQuery

It extends it to only include records from the table that were created by the user having the same id as the current user. This is available from: 
این کار آن را گسترش می‌دهد تا فقط رکوردهایی از جدول را شامل شود که توسط کاربری با همان شناسه کاربر فعلی ایجاد شده‌اند. این مورد در اینجا موجود است: 
* Site view looks - $this variable - user id form element
* ویوی سایت looks - $متغیر this - عنصر فرم شناسه کاربر

The change takes effect once you use JCB to compile the component and install it again using the Joomla! extension installer. The same Tweak is required in:
این تغییر پس از آن اعمال می‌شود که از JCB برای کامپایل کامپوننت و نصب دوباره آن با استفاده از نصب‌کننده افزونه جوملا! استفاده کنید. همین Tweak در این مورد نیز لازم است:
* Site view looking - Dynamic Get - getItem.  
* ویوی سایت looking - Dynamic Get - getItem.  

Doing the above also ensures only certain actions are allowed for certain users. In our case, a Registered User should only be allowed to:  
انجام موارد بالا همچنین تضمین می‌کند که فقط اقدامات مشخصی برای کاربران مشخصی مجاز باشد. در مورد ما، کاربر ثبت‌نام‌شده فقط باید اجازه انجام این کارها را داشته باشد:  
* Save  
* ذخیره  
* Save and Close  
* ذخیره و بستن  
* Close  
* بستن  

The filter allows them to edit only their own look records in the demo_look table. If you need to see all of the demo records, using all the edit features and available buttons, and more, login to the site area as a Super Administrator to see all records in the admin view. If you perform the previous instructions a Registered User's actions will be restricted to display only the following buttons in the looking view:  
این فیلتر به آن‌ها اجازه می‌دهد فقط رکوردهای look خودشان را در جدول demo_look ویرایش کنند. اگر لازم است همه رکوردهای demo را ببینید، و از همه قابلیت‌های ویرایش و دکمه‌های موجود استفاده کنید، و موارد دیگر، برای مشاهده همه رکوردها در ویوی ادمین به‌عنوان مدیر ارشد وارد بخش سایت شوید. اگر دستورالعمل‌های قبلی را اجرا کنید کارهای کاربر ثبت‌نام‌شده' به نمایش دکمه‌های زیر در ویوی looking محدود خواهد شد:  

* Save button  
* دکمه Save  
* Save and Close button  
* دکمه Save and Close  
* Close button  
* دکمه Close  

If you add more permissions such as Create, two more buttons will appear, Save and Copy plus Save and New. You can remove buttons by changing the permissions back to inherited which should then display as not allowed. Remember they must have been defined first, as mentioned previously, to appear in the list of Permissions. After adding the appropriate actions and permissions to the view and compiling it, the changes will take effect. Note, you can change the JCB Demo component Joomla! ACL permissions and see the effect since components do not need to be compiled by JCB for these settings to change since the change is being done within Joomla!.
اگر مجوزهای بیشتری مانند Create، اضافه کنید، دو دکمهٔ دیگر ظاهر می‌شوند Save and Copy به‌علاوهٔ Save and New. می‌توانید با تغییر مجوزها به حالت ارث‌بری‌شده دکمه‌ها را حذف کنید در این حالت باید به‌صورت مجاز نیست نمایش داده شوند. به خاطر داشته باشید که آن‌ها باید ابتدا تعریف شده باشند،، همان‌طور که پیش‌تر اشاره شد تا در فهرست مجوزها ظاهر شوند. پس از افزودن اقدامات و مجوزهای مناسب به ویو و کامپایل آن، تغییرات اعمال خواهند شد. توجه، می‌توانید مجوزهای ACL کامپوننت JCB Demo را در جوملا تغییر دهید و اثر آن را ببینید زیرا برای اعمال تغییر این تنظیمات نیازی به کامپایل کامپوننت‌ها توسط JCB نیست چون این تغییر در خود جوملا انجام می‌شود! ACL!.

Continuing with the edit functionality:  
در ادامه قابلیت ویرایش را بررسی می‌کنیم:  
* Edit the look record in the demo_look table. It is important you understand this is reusing the admin view look, edit look. If you use Chrome Developer tools to view the page source and go to the form tag you will see it is using the admin form in the looks view:  
* رکورد look را در جدول demo_look ویرایش کنید. مهم است بدانید که این کار از ویوی ادمین look، یعنی edit look استفاده مجدد می‌کند. اگر از ابزارهای توسعه‌دهنده Chrome برای مشاهده منبع صفحه استفاده کنید و به تگ فرم بروید خواهید دید که از فرم ادمین در ویوی looks استفاده می‌کند:  
<form action="/comdemo/index.php?option=com_demo&amp;view=looks&amp;Itemid=104" method="post" name="adminForm" id="adminForm">  

* The registered user id of the logged in user must match the created_by value for it to display and allow the user to edit the record. Use the Published tab in any Joomla! to change this for a Joomla! User for example to ensure they are the creator of a specific look record in the demo_look table.  
* شناسه کاربر ثبت‌نام‌شده‌ای که وارد شده است باید با مقدار created_by مطابقت داشته باشد تا رکورد نمایش داده شود و به کاربر اجازه ویرایش آن داده شود. برای مثال از زبانه Published در هر جوملا! استفاده کنید تا این مورد را برای یک کاربر جوملا! تغییر دهید و مطمئن شوید که او سازنده یک رکورد look مشخص در جدول demo_look است.  

The above still allows all user types except public and guest user groups to view all looks, whether they created them or not. To restrict the looks view to only list records owned by a specific user, besides the changes to the Joomla! ACL, one must filter the look records in the demo_looks table by the created_by column. Note, these will take effect without compiling the JCB Demo and other components built using it. The reason is the Joomla! ACL or the global options permissions of the JCB Demo component are being changed for Joomla!'s Registered User Group and not individual permissions within the JCB component. The latter allows for granularity but normally you should use default values whenever possible. As granularity increases so does required maintenance.
موارد بالا همچنان به همه انواع کاربران، به‌جز گروه‌های کاربری عمومی و مهمان اجازه می‌دهد همه lookها را ببینند خواه آن‌ها را ایجاد کرده باشند یا نه. برای محدود کردن ویوی lookها به فهرست کردن فقط رکوردهای متعلق به یک کاربر مشخص، علاوه بر تغییرات در !ACL، جوملا باید رکوردهای look را در جدول demo_looks بر اساس ستون created_by فیلتر کرد. توجه، داشته باشید که این تغییرات بدون کامپایل JCB Demo و کامپوننت‌های دیگری که با استفاده از آن ساخته شده‌اند اعمال می‌شوند. دلیل این است که !ACL جوملا یا مجوزهای گزینه‌های سراسری کامپوننت JCB Demo برای گروه کاربری Registered جوملا تغییر داده می‌شوند!' و نه مجوزهای جداگانه درون کامپوننت JCB. مورد دوم امکان جزئی‌سازی را فراهم می‌کند اما معمولاً باید هر زمان که ممکن است از مقادیر پیش‌فرض استفاده کنید. با افزایش جزئی‌سازی میزان نگه‌داری موردنیاز نیز افزایش می‌یابد.

* First, login as the registered user and select the looks option from the main menu.  
* ابتدا، به‌عنوان کاربر ثبت‌شده وارد شوید و گزینه looks را از منوی اصلی انتخاب کنید.  
* The site view looks displays with the Name and Description of the registered user's look and an edit toolbar underneath.  
* ویوی سایت نام و توضیحات کاربر ثبت‌شده را نمایش می‌دهد شبیه به ' و نوارابزار ویرایش را در زیر آن نمایش می‌دهد.  

Then, click the edit toolbar and display the admin view look, displaying only the form actions defined for that user group:  
سپس، روی نوار ابزار ویرایش کلیک کنید و ظاهر ویوی ادمین را نمایش دهید، به‌طوری‌که فقط کنش‌های فرم تعریف‌شده برای آن گروه کاربری نمایش داده شوند:  

* Save  
* ذخیره  
* Save and Close  
* ذخیره و بستن  
* Close  
* بستن  

The role of libraries should be mentioned at this point since they format the elements seen in all views, templates, and layouts. The code in the JCB Demos's looking view allows one to:  
در این مرحله باید به نقش کتابخانه‌ها اشاره شود، زیرا آن‌ها عناصری را قالب‌بندی می‌کنند که در همهٔ ویوها، قالب‌ها و لایه‌ها. دیده می‌شوند کد در ویوی شبیه به JCB Demos's به فرد امکان می‌دهد:  
* Look - using the looking site view at a  
* Look - استفاده از ویوی سایت looking در یک a  
* Look - using the look site view using  
* Look - استفاده از ویوی سایت look با استفاده از  
* Looks - which is the site view that lists looks
* Looks - که همان ویوی سایتی است که looks را فهرست می‌کند

The admin view look allows editing in the admin and site areas. All views use the demo_look table records which stores all look records.
ظاهر ویوی مدیریتی امکان ویرایش در بخش‌های ادمین و سایت را فراهم می‌کند. همهٔ ویوها از رکوردهای جدول ظاهر نمایشی استفاده می‌کنند که همهٔ رکوردهای ظاهر را ذخیره می‌کند_.

It's vital to understand the UIkit library and gain some familiarity with [FooTable](https://fooplugins.github.io/FooTable/docs/getting-started.html) and [Bootstrap](https://getbootstrap.com/docs/4.1/getting-started/introduction/) since JCB implements them. UIKit components are used quite a bit in the JCB freely distributed components. To construct a view in JCB, you must familiarize yourself with it. It has a small but powerful footprint. It is suggested to have the following link close by in your browser tabs as you code your site views using its button component as the example.
درک کتابخانه UIkit و آشنایی با 'FooTable[](https://fooplugins.github.io/FooTable/docs/getting-started.html) و [Bootstrap](https://getbootstrap.com/docs/4.1/getting-started/introduction/) ضروری است زیرا JCB آن‌ها را پیاده‌سازی می‌کند. کامپوننت‌های UIKit در کامپوننت‌های رایگان توزیع‌شدهٔ JCB بسیار استفاده می‌شوند. برای ساخت یک ویو در JCB، باید با آن آشنا شوید. حجم کمی دارد اما قدرتمند است. پیشنهاد می‌شود هنگام کدنویسی ویوهای سایت خود پیوند زیر را در یکی از زبانه‌های مرورگر در دسترس داشته باشید و از کامپوننت دکمهٔ آن به‌عنوان نمونه استفاده کنید.

https://getuikit.com/docs/button

JCB uses the following version of UIkit:
/*! UIkit 2.27.4 | http://www.getuikit.com | (c) 2014 YOOtheme | MIT License */
JCB از نسخهٔ زیر UIkit استفاده می‌کند:
/*! UIkit 2.27.4 | http://www.getuikit.com | (c) 2014 YOOtheme | MIT License */

UIkit JavaScript for the button component is located at:
\media\com_componentbuilder\uikit-v2\js\components\button.js
جاوااسکریپت UIkit برای کامپوننت دکمه در:

A button is called a component in the UIkit and there are many others that encapsulate client side code into more generalized functions that can be treated as objects with individual methods and properties. They are identified with the prefix "ui-". An example is the uk-comment class found in the UIkit CSS file located at:  
یک دکمه در UIkit کامپوننت نامیده می‌شود و نمونه‌های دیگری نیز وجود دارند که کد سمت کاربر را در تابع‌های عمومی‌تر کپسوله می‌کنند تا بتوان با آن‌ها مانند اشیایی دارای متدها و ویژگی‌های مستقل رفتار کرد. آن‌ها با پیشوند "ui-". شناسایی می‌شوند نمونه‌ای از آن کلاس uk-comment است که در فایل CSS مربوط به UIkit و واقع در: یافت می‌شود  
* \media\com_componentbuilder\uikit-v2\css\uikit.css  

JCB adds this and other classes by adding the UIkit files to:  
JCB این و کلاس‌های دیگر را با افزودن فایل‌های UIkit به: اضافه می‌کند  
* \media\com_demo\uikit-v2 in the Joomla! Demo installation package.  
* \media\com_demo\uikit-v2 در بستهٔ نصب دمو Joomla!.  

For details see the link and list of UIkit components and code required to implement them as was done below in the area in JCB labeled Site View's Default View. Much of the code is straightforward PHP. Use the view's $this reference to the current object to get the value of an element on the page. For example, the template for the JCB Demo component exposes the logged in user's id in $this. The value of the id is obtained using $this->user->id and a good explanation of what $this is can be found [here ](http://www.php.net/manual/en/language.oop5.basic.php). Other values are also available and observe the code reuse of Joomla! API classes, plus standard HTML. As seen in the example, JCB also uses tags like ComponentHelper.  
* Looking Site View  
* نگاهی به ویوی سایت  

The code to do this is located in JCB in the view prefaced by:  
کد انجام این کار در JCB در ویویی قرار دارد که پیشوند آن چنین است:  
* Custom Script - Add PHP (after getting the items) * - Yes - PHP getItems Method - Target (array) $items values *  
* کد سفارشی - افزودن PHP (پس از دریافت آیتم‌ها) * - بله - متد PHP getItems - هدف (array) $مقادیر items *  

## [JCB - Editing the Site View](/administrator/index.php?option=com_componentbuilder&view=dynamic_get&layout=edit&id=36)  
## [JCB - ویرایش ویوی سایت](/administrator/index.php?option=com_componentbuilder&view=dynamic_get&layout=edit&id=36)  

Next, we look at demo.php in the root of the JCB Demo component directory and step through its contents, summarizing the actions that lines of code within each perform including the locations of class files behind each.
در ادامه، نگاهی به demo.php در ریشهٔ پوشهٔ کامپوننت JCB Demo می‌اندازیم و محتوای آن را بررسی می‌کنیم، اقداماتی را که خطوط کد در هر بخش انجام می‌دهند خلاصه می‌کنیم و مکان فایل‌های کلاسِ پشت هرکدام را نیز مشخص می‌کنیم.
- [Add unobtrusive JavaScript support to keep a tab state.](https://api.joomla.org/cms-3/classes/JHtmlBehavior.html#method_tabstate)  
- [افزودن پشتیبانی از جاوااسکریپت غیرمزاحم برای حفظ وضعیت یک زبانه.](https://api.joomla.org/cms-3/classes/JHtmlBehavior.html#method_tabstate)  
\libraries\cms\html\behavior.php
- [Get a document object and set the component css/js.](https://api.joomla.org/cms-2.5/classes/JFactory.html#method_getDocument)  
- [دریافت یک شیء سند و تنظیم css کامپوننت/js.](https://api.joomla.org/cms-2.5/classes/JFactory.html#method_getDocument)  
\libraries\src\Factory.php  
\components\com_demo\assets\css\site.css  
\components\com_demo\assets\js\site.js  
- [Require helper files.](https://api.joomla.org/cms-3/classes/JLoader.html#method_register)  
- [فایل‌های هلپر را الزامی کنید.](https://api.joomla.org/cms-3/classes/JLoader.html#method_register)  
\libraries\Joomla\JLoader.php
\helpers\demo.php  
\helpers\route.php  
- [Import joomla controller library](https://docs.joomla.org/J2.5:Developing_a_MVC_Component/Basic_backend#Basic_backend)  
- [کتابخانهٔ کنترلر جوملا را وارد کنید](https://docs.joomla.org/J2.5:Developing_a_MVC_Component/Basic_backend#Basic_backend)  
\libraries\Joomla\Controllers\controller.php  
- Get an instance of the controller prefixed by demo  
- یک نمونه از کنترلر با پیشوند demo دریافت کنید  
[Method to get a single controller instance.](https://api.joomla.org/cms-2.5/classes/JControllerLegacy.html#method_getInstance)  
[متدی برای دریافت یک نمونهٔ کنترلر.](https://api.joomla.org/cms-2.5/classes/JControllerLegacy.html#method_getInstance)  
- Perform the request task. Initially, this is the default.  
- اجرای وظیفهٔ درخواست. در ابتدا، این مقدار پیش‌فرض است.  
[Perform the request task.](https://api.joomla.org/cms-2.5/classes/JFactory.html)  
[Get the request.](https://docs.joomla.org/Retrieving_request_data_using_JInput)  
[اجرای وظیفهٔ درخواست.](https://api.joomla.org/cms-2.5/classes/JFactory.html)  
[دریافت درخواست.](https://docs.joomla.org/Retrieving_request_data_using_JInput)  
- Redirect if set by the controller.
- در صورت تنظیم توسط کنترلر تغییرمسیر دهید.
