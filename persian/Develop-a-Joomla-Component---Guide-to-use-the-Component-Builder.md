# Introduction
# معرفی
## What will this guide cover?
## این راهنما چه موضوعاتی را پوشش می‌دهد?
This guide will continuously grow and try cover the complete building process of a component.
این راهنما به‌طور پیوسته گسترش خواهد یافت و تلاش می‌کند فرایند کامل ساخت یک کامپوننت را پوشش دهد.

## What are we going to build?
## قرار است چه چیزی بسازیم?
We're going to build an archive component, so that f.e. a museum can manage their objects and know where everything is. The component will have the following features:
ما' می‌خواهیم یک کامپوننت آرشیو بسازیم، تا موزه بتواند اشیای خود را مدیریت کند و بداند هر چیزی کجا است. . این کامپوننت قابلیت‌های زیر را خواهد داشت. :
* Object: Add, manage, delete
* شیء: افزودن، مدیریت، حذف

## Prerequisites
## پیش‌نیازها
First of all, you will need the Component Builder installed and ready to use.
پیش از هر چیز، باید Component Builder را نصب کرده و آمادهٔ استفاده داشته باشید.

## Tips and tricks
## نکته‌ها و ترفندها
Here some important things to think about when using the _Component Builder_:
در اینجا چند نکتهٔ مهم وجود دارد که هنگام استفاده از _Component Builder_ باید در نظر بگیرید:
* If there are numbers used, start with 1 and not with 0. You can have functionality problems, if you don't think about that point. And they can become some kind of annoying to resolve.
* اگر از اعداد استفاده می‌شود، با 1 شروع کنید و نه با 0. ممکن است با مشکلاتی در عملکرد مواجه شوید، اگر به این نکته فکر نکنید' حل‌کردن آن‌ها می‌تواند آزاردهنده باشد..

# Our first component
# اولین کامپوننت ما
## A new component
## یک کامپوننت جدید
To start off, we begin by making a new component.
برای شروع، کار را با ساخت یک کامپوننت جدید آغاز می‌کنیم.
* Go to `Component Builder --> Joomla Components --> New`
* به `Component Builder --> Joomla Components --> New` بروید
  * Tab Details
  * زبانهٔ جزئیات
    * System name `Archiver` (This is the system name, used by the component builder
    * نام سیستم `Archiver` (این نام سیستم است، و توسط کامپوننت بیلدر استفاده می‌شود
    * Name `Archiver` (This is the component name)
    * نام `Archiver` (نام کامپوننت)
    * Name in code `Archiver` (This is the component name used in the code)
    * نام در کد `Archiver` (نام کامپوننتی که در کد استفاده شده است)
    * Version `0.0.1` (This is the component's version. This will be used for the update process)
    * نسخه `0.0.1` (این نسخه' کامپوننت است. این برای فرایند به‌روزرسانی استفاده خواهد شد)
    * Debug (line numbers) `No`
    * اشکال‌زدایی (شماره خطوط) `No`
    * Custom Code Placeholders `No`
    * پلیس هولدرهای کد سفارشی `No`
    * Use View Version & Date `No`
    * از نسخه ویو استفاده کنید & تاریخ `No`
    * Short description `Archiver helps to get away with all archive objects.`
    * توضیح کوتاه `Archiver helps to get away with all archive objects.`
    * Copyright `Copyright (C) 2017. All Rights Reserved`
    * حق نشر `Copyright (C) 2017. All Rights Reserved`
    * Company name `Component Builder Beginner`
    * نام شرکت `Component Builder Beginner`
    * Author `My Name`
    * نویسنده `My Name`
    * Email `iForgotMyEmail@oh-no.com`
    * ایمیل `iForgotMyEmail@oh-no.com`
    * Website `https://www.find-me-here-or-not.ch`
    * وب‌سایت `https://www.find-me-here-or-not.ch`
    * Add License (whmcs) `No`
    * افزودن مجوز (whmcs) `No`
    * License `GNU/GPL Version 2 or later - http://www.gnu.org/licenses/gpl-2.0.html` 
    * مجوز `GNU/GPL Version 2 or later - http://www.gnu.org/licenses/gpl-2.0.html` 

  * Tab `Libs & Helpers`
  * تب `Libs & Helpers`
    * Set everything to `No` 
    * تنظیم همه‌چیز روی `No` 
* Save and close
* ذخیره و بستن

## Compiler
## کامپایلر
To check what we did and how our component works and looks, we want to compile our component and install it.
برای بررسی کاری که انجام داده‌ایم و نحوهٔ کارکرد و ظاهر کامپوننت، می‌خواهیم کامپوننت خود را کامپایل و نصب کنیم.
* Go to `Component Builder --> Compiler`
* به `Component Builder --> Compiler` بروید
  * Add to Git Folder `No`
  * افزودن به پوشهٔ Git `No`
  * Select Component `Archiver`
  * انتخاب کامپوننت `Archiver`
  * Click on `Compile Component`
  * روی `Compile Component` کلیک کنید
  * Click on `Install`
  * روی `Install` کلیک کنید

## The first admin view
## نخستین ویوی ادمین
As you can see, until now, we're not able to install the component. The problem is that until now, we don't have any views connected to our component. So let's start to resolve this issue and build our first admin view.
همان‌طور که می‌بینید، تا اینجا، ما' نتوانسته‌ایم کامپوننت را نصب کنیم. مشکل این است که تا اینجا، ما' هیچ ویویی به کامپوننت خود متصل نکرده‌ایم. پس' بیایید این مشکل را حل کنیم و نخستین ویوی مدیریتی خود را بسازیم.
* Go to `Component Builder --> Admin Views --> New`
* به `Component Builder --> Admin Views --> New` بروید
  * System name `Archiver - Object` ( I like to name my views with their component name in front. Like that, I can easily distinguish between my admin views I'd like to use and at the same time, I am forced to have individual views for each component. So each component has it's own adaption to a certain situation.)
  * نام سیستمی `Archiver - Object` ( من دوست دارم نام ویوهایم را با نام کامپوننتشان در ابتدا انتخاب کنم. به این شکل، می‌توانم به‌راحتی ویوهای ادمینی را که می‌خواهم استفاده کنم از هم تشخیص دهم' و هم‌زمان، مجبورم برای هر کامپوننت ویوهای جداگانه داشته باشم. بنابراین هر کامپوننت سازگاری خودش را با یک موقعیت خاص دارد'.)
  * Name (single record) `Object`
  * نام (رکورد منفرد) `Object`
  * Name (list of records) `Objects`
  * نام (فهرست رکوردها) `Objects`
  * Short Description `The object view collects all object data`
  * توضیح کوتاه `The object view collects all object data`
  * Click on `Fields --> Add`, add the title and alias field like shown in this picture, and click on `Save`.
  * روی `Fields --> Add` کلیک کنید، فیلد عنوان و نام مستعار را همان‌طور که در این تصویر نشان داده شده است اضافه کنید، و روی `Save` کلیک کنید.
[img]
  * Save the admin view
  * ویوی ادمین را ذخیره کنید

## Add an admin view to our component
## افزودن ویوی ادمین به کامپوننت ما
* Go to `Component Builder --> Joomla Components` and select `Archiver`
* به `Component Builder --> Joomla Components` بروید و `Archiver` را انتخاب کنید
  * Tab `Settings`
  * زبانه `Settings`
    * `Admin Views --> Add` (_Important: If it doesn't load with all options chosen, close it and open it again._)
    * `Admin Views --> Add` (_مهم: اگر با انتخاب همه گزینه‌ها بارگذاری نشد' آن را ببندید و دوباره باز کنید،._)
      * Select `Archiver - Object`
      * `Archiver - Object` را انتخاب کنید
      * Enter it like shown on this picture, `Save`
      * آن را همان‌طور که در این تصویر نشان داده شده وارد کنید، `Save`
[img]

## Check our first component (V. 0.0.1)
## نخستین کامپوننت خود را بررسی کنید (V. 0.0.1)
* Compile and install (See [Chapter Compiler](#compiler))
* کامپایل و نصب کنید (به [فصل کامپایلر](#compiler) مراجعه کنید)
As you can see, the installation process now worked as we connected our first admin view to our component. You're able to use your first component. 
همان‌طور که می‌بینید، فرایند نصب اکنون با اتصال اولین ویوی مدیریتی به کامپوننت ما انجام شد. شما' می‌توانید از اولین کامپوننت خود استفاده کنید. 

## References
## منابع

# Our first update
# نخستین به‌روزرسانی ما
As we continue our component, we will often have to adapt our tables to new fields, remove old unused fields and so on. To easily do that, and for the reason that we can update our components instead of always re-installing it with the problem of losing or always remembering to backup our data, we have to add that information to component builder.
هم‌زمان با ادامه کار روی کامپوننت خود، اغلب باید جدول‌هایمان را با فیلدهای جدید سازگار کنیم، فیلدهای قدیمی و استفاده‌نشده را حذف کنیم و غیره. برای انجام آسان این کار، و به این دلیل که بتوانیم کامپوننت‌هایمان را به‌روزرسانی کنیم به‌جای آنکه همیشه آن را دوباره- نصب کنیم و با مشکل ازدست‌دادن داده‌ها یا به‌یادداشتن همیشگی تهیه نسخه پشتیبان از داده‌ها روبه‌رو شویم، باید آن اطلاعات را به کامپوننت بیلدر اضافه کنیم.

## Preparation
## آماده‌سازی
To continue with the next step, we repeat everything mentioned to make a new admin view (Starts here: [The first admin view](#the-first-admin-view) ). This time we call the view `Place` instead of `Object`. **Don't compile yet!**
برای ادامه با مرحله بعد، هر آنچه را برای ساخت یک ویوی مدیریتی جدید گفته شد تکرار می‌کنیم (از اینجا شروع می‌شود: [اولین ویوی مدیریتی](#the-first-admin-view) ). این بار نام ویو را `Place` می‌گذاریم نه `Object`. **هنوز' کامپایل نکنید!**

## Adjust the component settings for the update
## تنظیمات کامپوننت را برای به‌روزرسانی تنظیم کنید
Now as we added a new view, we have to adjust our component.
حالا که یک ویوی جدید اضافه کردیم، باید کامپوننت خود را تنظیم کنیم.
* Go to `Component Builder --> Joomla Components` and select `Archiver`
* به `Component Builder --> Joomla Components` بروید و `Archiver` را انتخاب کنید
  * Add the new view if you haven't done it yet. Pay attention for the load of all fields. If they're not set, reopen the fields modal.
  * اگر هنوز ویوی جدید را اضافه نکرده‌اید' همین حالا این کار را انجام دهید. به بارگذاری همه فیلدها توجه کنید. اگر آن‌ها' تنظیم نشده‌اند، پنجره محاوره‌ای فیلدها را دوباره باز کنید.
  * Change the current version to `0.0.2`
  * نسخه فعلی را به `0.0.2` تغییر دهید
  * Click on `Add Update SQL`
  * روی `Add Update SQL` کلیک کنید
  * Make a new entry for version 0.0.1 with the following content:
  * برای نسخه 0.0.1 یک ورودی جدید با محتوای زیر ایجاد کنید:

    CREATE TABLE IF NOT EXISTS `#__archiver_place` (  
        `id` INT(11) NOT NULL AUTO_INCREMENT,  
        `asset_id` INT(10) unsigned NOT NULL DEFAULT 0 COMMENT 'FK to the #__assets table.',  
        `alias` CHAR(64) NOT NULL DEFAULT '',  
        `title` CHAR(64) NOT NULL DEFAULT '',  
        `params` text NOT NULL DEFAULT '',  
        `published` TINYINT(3) NOT NULL DEFAULT 1,  
        `created_by` INT(10) unsigned NOT NULL DEFAULT 0,  
        `modified_by` INT(10) unsigned NOT NULL DEFAULT 0,  
        `created` DATETIME NOT NULL DEFAULT '0000-00-00 00:00:00',  
        `modified` DATETIME NOT NULL DEFAULT '0000-00-00 00:00:00',  
        `checked_out` int(11) unsigned NOT NULL DEFAULT 0,  
        `checked_out_time` DATETIME NOT NULL DEFAULT '0000-00-00 00:00:00',  
        `version` INT(10) unsigned NOT NULL DEFAULT 1,  
        `hits` INT(10) unsigned NOT NULL DEFAULT 0,  
        `access` INT(10) unsigned NOT NULL DEFAULT 0,  
        `ordering` INT(11) NOT NULL DEFAULT 0,  
        `metakey` TEXT NOT NULL DEFAULT '',  
        `metadesc` TEXT NOT NULL DEFAULT '',  
        `metadata` TEXT NOT NULL DEFAULT '',  
        PRIMARY KEY  (`id`),  
        KEY `idx_access` (`access`),  
        KEY `idx_checkout` (`checked_out`),  
        KEY `idx_createdby` (`created_by`),  
        KEY `idx_modifiedby` (`modified_by`),  
        KEY `idx_state` (`published`),  
        KEY `idx_title` (`title`),  
        KEY `idx_alias` (`alias`)  
    ) ENGINE=MyISAM AUTO_INCREMENT=0 DEFAULT CHARSET=utf8;
  * Save the component
  * کامپوننت را ذخیره کنید

## Check our first component update (V. 0.0.2)
## به‌روزرسانی نخست کامپوننت خود را بررسی کنید (V. 0.0.2)
* Compile and install (See [Chapter Compiler](#compiler))
* کامپایل و نصب کنید (به [فصل کامپایلر](#compiler) مراجعه کنید)
As you can see, the installation process now worked as we expected, as we added the update for our database. Without that part, you wouldn't be able to use the place's view, as there weren't any table.
همان‌طور که می‌بینید، فرایند نصب حالا همان‌طور که انتظار داشتیم کار کرد، چون به‌روزرسانی دیتابیس خود را اضافه کردیم. بدون آن بخش، نمی‌توانستید از ویوی's استفاده کنید' زیرا هیچ جدول،ی وجود نداشت'.

## References
## منابع

