## Getting Started as a Joomla Component Builder Beta Tester
## شروع به‌عنوان آزمایشگر بتای جوملا کامپوننت بیلدر

### Overview
### مرور

To help improve the stability and performance of Joomla Component Builder (JCB), the project needs more loyal testers. Beta testers will download, install, and test new beta versions of JCB, then report any issues they find. This document will guide you through the process of becoming a JCB beta tester.
برای کمک به بهبود پایداری و عملکرد جوملا کامپوننت بیلدر (JCB)، این پروژه به آزمایش‌کنندگان وفادارتری نیاز دارد. آزمایش‌کنندگان نسخهٔ بتا، نسخه‌های بتای جدید JCB را دانلود، نصب و آزمایش می‌کنند، سپس هر مشکلی را که پیدا کنند گزارش می‌دهند. این سند شما را در فرایند تبدیل‌شدن به آزمایش‌کنندهٔ نسخهٔ بتای JCB راهنمایی می‌کند.

### Steps to become a JCB Beta Tester
### مراحل تبدیل‌شدن به آزمایشگر بتای JCB

1. Join the JCB releases/update channel: https://t.me/jcb_updates
1. به کانال انتشار/به‌روزرسانی JCB بپیوندید: https://t.me/jcb_updates
2. Watch for beta releases from the Beta repo and download them.
2. نسخه‌های بتا را در مخزن Beta دنبال کنید و آن‌ها را دانلود کنید.
3. Install the downloaded beta version on a blank Joomla website.
3. نسخه بتای دانلودشده را روی یک وب‌سایت خالی جوملا نصب کنید.
4. Perform a series of tasks and test the new features or changes.
4. مجموعه‌ای از کارها را انجام دهید و قابلیت‌ها یا تغییرات جدید را آزمایش کنید.
5. Report any issues you find on Gitea: https://git.vdm.dev/joomla/Component-Builder/issues and tag them with the Beta tag.
5. هر مشکلی را که پیدا کردید در Gitea گزارش کنید: https://git.vdm.dev/joomla/Component-Builder/issues و برچسب Beta را به آن اختصاص دهید.
6. Check for any open issues tagged with Beta before starting your testing.
6. پیش از شروع آزمایش هرگونه مسئله باز با برچسب Beta را بررسی کنید.

### How to Test
### نحوه آزمایش

1. Download the latest release from https://git.vdm.dev/joomla-beta/pkg-component-builder/archive/master.zip
1. آخرین نسخه را از https://git.vdm.dev/joomla-beta/pkg-component-builder/archive/master.zip دانلود کنید
2. Install and test locally
2. به‌صورت محلی نصب و آزمایش کنید
3. Report issues via ticket at https://git.vdm.dev/joomla/Component-Builder/issues
3. مشکلات را از طریق تیکت در https://git.vdm.dev/joomla/Component-Builder/issues گزارش کنید

### Change Logs
### گزارش‌های تغییرات

You can find change logs for each release in the following locations:
گزارش‌های تغییرات هر نسخه را می‌توانید در مکان‌های زیر پیدا کنید:

- Unofficial Beta channel change log: https://git.vdm.dev/joomla-beta/com-componentbuilder/src/branch/master/CHANGELOG.md
- گزارش تغییرات کانال بتای غیررسمی: https://git.vdm.dev/joomla-beta/com-componentbuilder/src/branch/master/CHANGELOG.md
- Official Stable channel change log: https://git.vdm.dev/joomla/Component-Builder/src/branch/staging/CHANGELOG.md
- گزارش تغییرات کانال پایدار رسمی: https://git.vdm.dev/joomla/Component-Builder/src/branch/staging/CHANGELOG.md

Review the change logs and commit history to understand which features/functions/areas have been updated and require testing.
گزارش‌های تغییرات و تاریخچه کامیت را بررسی کنید تا متوجه شوید کدام قابلیت‌ها/توابع/بخش‌ها به‌روزرسانی شده‌اند و به آزمایش نیاز دارند.

### Additional Tips and Detailed Steps
### نکته‌های بیشتر و مراحل دقیق

1. **Understanding changes:** Keep an eye on the change logs in both the beta channel (https://git.vdm.dev/joomla-beta/com-componentbuilder/src/branch/master/CHANGELOG.md) and the stable channel (https://git.vdm.dev/joomla/Component-Builder/src/branch/staging/CHANGELOG.md). This can help you identify areas that require testing. Also, review the commit history to get a better understanding of the changes made, although this might be overwhelming for non-programmers.
1. **درک تغییرات:** گزارش تغییرات را هم در کانال بتا (https://git.vdm.dev/joomla-beta/com-componentbuilder/src/branch/master/CHANGELOG.md) و هم در کانال پایدار (https://git.vdm.dev/joomla/Component-Builder/src/branch/staging/CHANGELOG.md). دنبال کنید. این کار می‌تواند به شما کمک کند حوزه‌هایی را که به آزمایش نیاز دارند شناسایی کنید همچنین، تاریخچه کامیت‌ها را بررسی کنید تا درک بهتری از تغییرات اعمال‌شده به دست آورید، هرچند ممکن است برای افراد غیر-برنامه‌نویس دشوار باشد.

2. **Compiling components:** During the testing process, make sure to compile your components into a git repository. This will allow you to see what has changed and identify any issues. Make it a habit to compile and upload components to git after every update.
2. **کامپایل کامپوننت‌ها:** در طول فرایند آزمایش، حتماً کامپوننت‌های خود را در یک مخزن git کامپایل کنید. این کار به شما امکان می‌دهد تغییرات را ببینید و مشکلات را شناسایی کنید. کامپایل و بارگذاری کامپوننت‌ها در git را پس از هر به‌روزرسانی به عادت خود تبدیل کنید.

3. **Familiarize yourself with JCB's "Powers" feature:** This is an advanced aspect of the platform that can significantly enhance your PHP programming capabilities. As the project evolves, more features will be introduced through Powers, so understanding this aspect is crucial for effective testing.
3. **با قابلیت Powers' جوملا کامپوننت بیلدر" آشنا شوید":** این جنبه‌ای پیشرفته از پلتفرم است که می‌تواند قابلیت‌های برنامه‌نویسی PHP شما را به‌طور چشمگیری افزایش دهد. با تکامل پروژه، قابلیت‌های بیشتری از طریق Powers معرفی خواهند شد، بنابراین درک این جنبه برای آزمایش مؤثر ضروری است.

4. **Actively participate in the JCB updates channel:** Join the JCB updates channel (https://t.me/jcb_updates) and stay up-to-date with the latest beta releases. Engage with the community, share your experiences, and provide valuable feedback to help improve the project.
4. **به‌طور فعال در کانال به‌روزرسانی‌های JCB مشارکت کنید:** به کانال به‌روزرسانی‌های JCB بپیوندید (https://t.me/jcb_updates) و از آخرین نسخه‌های بتا مطلع بمانید--. با جامعه تعامل کنید،، تجربه‌های خود را به اشتراک بگذارید و بازخورد ارزشمند خود را برای کمک به بهبود پروژه ارائه دهید.

5. **Using the release checking component:** JCB has a release checking component (https://git.vdm.dev/joomla/com_release_checking) that can be used to mark and provide feedback on the tested features. This component can be installed on a Joomla system linked to Gitea, and accessed using your Gitea account. Utilize this tool to streamline the testing process and make it more efficient.
5. **استفاده از کامپوننت بررسی انتشار:** جوملا کامپوننت بیلدر یک کامپوننت بررسی انتشار دارد (https://git.vdm.dev/joomla/com_release_checking) که می‌توان از آن برای علامت‌گذاری قابلیت‌های آزمایش‌شده و ارائه بازخورد درباره آن‌ها استفاده کرد. این کامپوننت را می‌توان روی یک سامانه جوملا که به Gitea متصل است نصب کرد، و با استفاده از حساب Gitea شما به آن دسترسی داشت. از این ابزار برای ساده‌سازی فرایند آزمایش و کارآمدتر کردن آن استفاده کنید.

6. **Collaborate with fellow testers:** Coordinate with other beta testers and share your testing experiences. Create a list of areas that need to be checked for each release and divide the tasks among the testers. This will ensure a comprehensive testing process and help identify potential issues more effectively.
6. **همکاری با آزمایش‌کنندگان دیگر:** با سایر آزمایش‌کنندگان بتا هماهنگ شوید و تجربه‌های آزمایش خود را به اشتراک بگذارید. فهرستی از بخش‌هایی که باید در هر نسخه بررسی شوند تهیه کنید و وظایف را میان آزمایش‌کنندگان تقسیم کنید. این کار فرایند آزمایش جامعی را تضمین می‌کند و به شناسایی مؤثرتر مشکلات احتمالی کمک می‌کند.

7. **Reporting issues:** If you find any issues during testing, report them at https://git.vdm.dev/joomla/Component-Builder/issues. Make sure to tag the issue with the "Beta" tag and check for existing issues with the same tag before submitting a new one. This will prevent duplicate issue reports and help the development team prioritize their tasks.
7. **گزارش مشکلات:** اگر هنگام آزمایش با مشکلی مواجه شدید، آن را در https://git.vdm.dev/joomla/Component-Builder/issues. گزارش دهید مطمئن شوید که برچسب "بتا" را به مشکل اضافه کرده‌اید و پیش از ثبت مورد جدید مشکلات موجود با همان برچسب را بررسی کنید. این کار از گزارش مشکلات تکراری جلوگیری می‌کند و به تیم توسعه کمک می‌کند وظایف خود را اولویت‌بندی کند.

This guide assumes you have Git installed on your system. If you don't, please follow the official instructions on how to install Git: [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
این راهنما فرض می‌کند که Git روی سیستم شما نصب شده است. اگر ندارید'، لطفاً دستورالعمل‌های رسمی نصب Git را دنبال کنید: [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

## How to test the compiler (in the [Octojoom setup](https://git.vdm.dev/octoleo/octojoom)):
## نحوهٔ آزمایش کامپایلر (در [راه‌اندازی Octojoom](https://git.vdm.dev/octoleo/octojoom)):

### Step 1: Initialize a Git Repository in Your Component's Target Folder (on your production instance)
### ۱. یک مخزن Git در پوشه مقصد کامپوننت'تان روی نمونه تولید ایجاد کنید()

1. Open your command line interface or terminal.
1. رابط خط فرمان یا ترمینال خود را باز کنید.

2. Navigate to the target folder of your component:
2. به پوشهٔ مقصد کامپوننت خود بروید:

```
cd /path/to/your/component/target/folder
```

3. Initialize a Git repository:
3. یک مخزن Git مقداردهی اولیه کنید:

```
git init
```

### Step 2: Commit Your Component's Initial State
### ۲. وضعیت اولیه کامپوننت'تان را کامیت کنید

1. Add all the files in the target folder to the staging area:
1. همهٔ فایل‌های پوشهٔ مقصد را به ناحیهٔ آماده‌سازی اضافه کنید:

```
git add .
```

2. Commit the files with a meaningful message:
2. فایل‌ها را با پیامی معنادار ثبت کنید:

```
git commit -m "Initial commit of my component"
```

### Step 3: Copy the Target Folder and Set up the Beta JCB Instance
### ۳. پوشهٔ مقصد را کپی و نمونهٔ بتای JCB را راه‌اندازی کنید

1. Copy the target folder to a new location that you can delete when you're done:
1. پوشه مقصد را به مکانی جدید کپی کنید که پس از پایان کار بتوانید آن را حذف کنید':

```
cp -R /path/to/your/component/target/folder /path/to/new/target/folder
```

2. Set up your new blank install of the beta version of JCB to target this new folder.
2. نصب جدید و خالی نسخهٔ بتای JCB را طوری راه‌اندازی کنید که این پوشهٔ جدید را هدف قرار دهد.

3. Initialise your repositories in the beta instance and use **Init**/**Reset** to pull the
   component blueprint from source control.
3. مخازن خود را در نمونه بتا مقداردهی اولیه کنید و از **Init**/**Reset** برای دریافت
   طرح کلی کامپوننت از کنترل منبع استفاده کنید.

### Step 4: Compile Your Component with the Beta JCB Instance
### ۴. کامپوننت خود را با نمونهٔ بتای JCB کامپایل کنید

1. Compile your component.
1. کامپوننت خود را کامپایل کنید.

### Step 5: Review Changes Made by the Beta JCB Instance
### ۵. تغییرات اعمال‌شده توسط نمونهٔ بتای JCB را بررسی کنید

1. In the command line interface or terminal, navigate to the new target folder:
1. در رابط خط فرمان یا ترمینال، به پوشهٔ مقصد جدید بروید:

```
cd /path/to/new/target/folder
```

2. Check the status of the Git repository:
2. وضعیت مخزن Git را بررسی کنید:

```
git status
```

3. If there are any changes, add them to the staging area:
3. اگر تغییری وجود دارد، آن‌ها را به ناحیهٔ آماده‌سازی اضافه کنید:

```
git add .
```

4. Commit the changes with a message indicating that they were made by the beta JCB instance:
4. تغییرات را با پیامی ثبت کنید که نشان دهد توسط نمونهٔ بتای JCB اعمال شده‌اند:

```
git commit -m "Changes made by beta JCB instance"
```

5. To see the differences between the stable JCB instance and the beta JCB instance, use the `git diff` command:
5. برای دیدن تفاوت‌های بین نمونهٔ پایدار JCB و نمونهٔ بتای JCB، از دستور `git diff` استفاده کنید:

```
git diff HEAD~1
```

This command will show the differences between the current commit (HEAD) and the previous commit (HEAD~1).
این دستور تفاوت‌های بین ثبت فعلی (HEAD) و ثبت قبلی (HEAD~1) را نشان می‌دهد.

6. Review the differences and note any changes that appear to break your Joomla component or that are no longer the same as your stable JCB instance.
6. تفاوت‌ها را بررسی کنید و هر تغییری را که به نظر می‌رسد کامپوننت جوملای شما را مختل می‌کند یا دیگر با نمونه پایدار JCB شما یکسان نیست یادداشت کنید.

### Step 6: Report Any Issues
### ۶. هرگونه مشکل را گزارش کنید

If you find any issues, report them to the JCB project by opening a new issue and tagging it with the Beta tag: [https://git.vdm.dev/joomla/Component-Builder/issues](https://git.vdm.dev/joomla/Component-Builder/issues)
اگر مشکلی پیدا کردید، با بازکردن یک مورد جدید و افزودن برچسب Beta به آن مشکل را به پروژه JCB گزارش دهید: [https://git.vdm.dev/joomla/Component-Builder/issues](https://git.vdm.dev/joomla/Component-Builder/issues)

> Remember that thorough testing is crucial to the project's success. The more active and committed testers we have, the more effectively JCB can evolve and improve.
> Happy testing!
> به یاد داشته باشید که آزمون‌کردن کامل برای موفقیت پروژه' حیاتی است. هرچه آزمون‌گران فعال‌تر و متعهدتری داشته باشیم، جوملا کامپوننت بیلدر JCB مؤثرتر می‌تواند تکامل یابد و بهبود پیدا کند.
> آزمون موفقی داشته باشید!
