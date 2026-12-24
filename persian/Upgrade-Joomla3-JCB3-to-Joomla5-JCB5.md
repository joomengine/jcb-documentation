# Upgrading Joomla 3 + JCB 3 Sites to Joomla 5 + JCB 5
# ارتقای سایت‌های جوملا 3 + JCB 3 به جوملا 5 + JCB 5

Upgrading long-running projects from Joomla 3 and Joomla Component Builder (JCB) 3.x to the modern Joomla 5 and JCB 5.x stack requires a phased approach. This guide consolidates the legacy JCB 2.5.8/2.6.0 migration videos with the current Joomla 5 upgrade path so you can confidently move production sites without losing data or custom code.
ارتقای پروژه‌های قدیمی-در حال اجرا از جوملا 3 و جوملا کامپوننت بیلدر (JCB) 3.x به پشته مدرن جوملا 5 و JCB 5.x به رویکردی مرحله‌ای نیاز دارد. این راهنما ویدیوهای مهاجرت JCB قدیمی 2.5.8/2.6.0 را با مسیر ارتقای کنونی جوملا 5 یکپارچه می‌کند تا بتوانید با اطمینان سایت‌های عملیاتی را بدون از دست دادن داده یا کد سفارشی منتقل کنید.

The process is broken into preparation, conversion, core upgrades, and post-upgrade validation. Follow the checklists in order—each stage assumes the previous one has been completed and verified.
این فرایند به مراحل آماده‌سازی، تبدیل، ارتقای هسته، و اعتبارسنجی پس از-ارتقا تقسیم می‌شود. چک‌لیست‌ها را به‌ترتیب دنبال کنید—هر مرحله فرض می‌کند مرحله پیشین تکمیل و تأیید شده است.

---

## 1. Review the upgrade scope and prerequisites
## ۱. محدوده و پیش‌نیازهای ارتقا را بررسی کنید

Before changing anything, understand what is going to move and what will stay behind.
پیش از ایجاد هرگونه تغییر، مشخص کنید چه چیزهایی منتقل می‌شوند و چه چیزهایی باقی می‌مانند.

* JCB 5.x no longer supports Joomla 3. Your site must land on Joomla 5 (or 6 when released) for ongoing updates.
* JCB 5.x دیگر از جوملا 3. پشتیبانی نمی‌کند سایت شما باید به جوملا 5 (یا 6 منتقل شود) تا به‌روزرسانی‌های مستمر را دریافت کند.
* Repeatable fields in JCB 3 must be converted to subforms and dedicated tables. This was first introduced in the JCB 2.5.8/2.6.0 releases and remains a prerequisite for modern versions.
* فیلدهای تکرارشونده در JCB 3 باید به ساب‌فرم‌ها و جدول‌های اختصاصی تبدیل شوند. این قابلیت نخستین‌بار در نسخه‌های JCB 2.5.8/2.6.0 معرفی شد و همچنان پیش‌نیاز نسخه‌های جدید است.
* Ensure you have administrator access to Joomla, SSH/FTP credentials, and database access for backups.
* برای تهیه نسخه پشتیبان، مطمئن شوید به جوملا دسترسی ادمین/ اعتبارنامه‌های SSH،FTP. و دسترسی به دیتابیس دارید

> **Checklist**
> 1. Audit installed extensions and note any Joomla 3-only packages.
> 2. Confirm PHP 8.1+ availability—the minimum for Joomla 5.
> 3. Schedule a maintenance window that covers database backups, file backups, and validation time.
> **چک‌لیست**
> 1. افزونه‌های نصب‌شده را بررسی کنید و هر بسته‌ای را که فقط برای جوملا 3 است یادداشت کنید-.
> 2. در دسترس بودن PHP 8.1+ را تأیید کنید—حداقل نسخه موردنیاز برای جوملا 5.
> 3. بازه‌ای برای نگهداری برنامه‌ریزی کنید که تهیه نسخه پشتیبان از دیتابیس، تهیه نسخه پشتیبان از فایل‌ها، و زمان اعتبارسنجی را پوشش دهد.

---

## 2. Back up and stage the Joomla 3 site
## ۲. از سایت جوملا 3 نسخه پشتیبان تهیه و آن را در محیط آزمایشی آماده کنید

Always work from a copy of production. Use your preferred backup solution or manually export the database (`mysqldump` or phpMyAdmin) and archive the web root. Restore the backup on a staging server that matches your target PHP version.
همیشه روی یک کپی از محیط عملیاتی کار کنید. از راهکار دلخواه خود برای تهیه نسخه پشتیبان استفاده کنید یا دیتابیس را به‌صورت دستی صادر کنید (`mysqldump` یا با phpMyAdmin) و از ریشه وب آرشیو تهیه کنید. نسخه پشتیبان را روی سرور آزمایشی‌ای بازیابی کنید که با نسخه PHP مقصد شما مطابقت دارد.

Once staging is online:
پس از آنلاین‌شدن محیط آزمایشی:

1. Disable cron jobs and third-party integrations that could change data during the upgrade.
1. کارهای زمان‌بندی‌شدهٔ cron و یکپارچه‌سازی‌های شخص ثالثی را که ممکن است هنگام ارتقا داده‌ها را تغییر دهند غیرفعال کنید-.
2. Enable Joomla's debug logging to capture deprecation notices and SQL errors.
2. ثبت اشکال جوملا' را فعال کنید تا اعلان‌های منسوخ‌شدن و خطاهای SQL ثبت شوند.
3. Document any template overrides or manually written custom code—they may require adjustments after the upgrade.
3. هرگونه بازنویسی قالب یا کد سفارشی نوشته‌شده به‌صورت دستی را مستند کنید—ممکن است پس از ارتقا به تنظیماتی نیاز داشته باشند.

---

## 3. Convert repeatable fields to subforms in JCB 3
## ۳. فیلدهای تکرارشونده را در JCB 3 به ساب‌فرم تبدیل کنید

The oldest JCB 3 installations still rely on repeatable fields. Before upgrading JCB itself, run through your component schema and convert every repeatable field to the newer subform layout:
نصب‌های قدیمی‌تر JCB 3 همچنان به فیلدهای تکرارشونده متکی هستند. پیش از ارتقای خود JCB، طرح‌واره کامپوننت خود را بررسی کنید و هر فیلد تکرارشونده را به لایه ساب‌فرم جدیدتر تبدیل کنید:

1. Update the staging site to the latest JCB 3 package available to Joomla 3 users.
1. سایت آزمایشی را به جدیدترین بسته JCB 3 موجود برای کاربران جوملا 3 به‌روزرسانی کنید.
2. Inside JCB, open each admin view that contains repeatable fields. Use the conversion tools introduced in JCB 2.5.8/2.6.0 to migrate those fields into subforms. The scripts create dedicated database tables and adjust the admin view XML automatically.
2. در JCB، هر ویوی ادمینی را که شامل فیلدهای تکرارشونده است باز کنید. از ابزارهای تبدیلی استفاده کنید که در JCB 2.5.8/2.6.0 معرفی شدند تا این فیلدها را به ساب‌فرم منتقل کنید. اسکریپت‌ها جدول‌های اختصاصی دیتابیس را ایجاد می‌کنند و XML ویوی ادمین را به‌طور خودکار تنظیم می‌کنند.
3. Recompile the component and install it on the staging site to verify the converted views.
3. کامپوننت را دوباره کامپایل و روی سایت آزمایشی نصب کنید تا ویوهای تبدیل‌شده را بررسی کنید.
4. Review Dynamic GET configurations—clean up joins and filters flagged by the migration scripts.
4. پیکربندی‌های Dynamic GET را بررسی کنید—اتصال‌ها و فیلترهایی را که اسکریپت‌های مهاجرت مشخص کرده‌اند پاک‌سازی کنید.

Do not proceed until every component compiles successfully without repeatable field warnings.
تا زمانی که همه کامپوننت‌ها بدون هشدار درباره فیلدهای تکرارشونده با موفقیت کامپایل نشده‌اند ادامه ندهید.

---

## 4. Prepare the codebase for Joomla 4 and 5
## ۴. پایگاه کد را برای جوملا 4 و 5 آماده کنید

Joomla only supports incremental major upgrades. Move through the versions in order:
جوملا فقط از ارتقاهای عمده افزایشی پشتیبانی می‌کند. نسخه‌ها را به‌ترتیب طی کنید:

1. Upgrade Joomla 3 to the latest 3.10 release and resolve any warnings on the Pre-Update Check page.
1. جوملا 3 را به آخرین نسخه 3.10 ارتقا دهید و هرگونه هشدار را در صفحه بررسی پیش از به-روزرسانی برطرف کنید.
2. Install Joomla 4 on staging using the built-in updater. Reapply your template overrides and confirm that the site loads as expected.
2. جوملا 4 را در محیط آزمایشی با استفاده از به‌-روزرسان داخلی نصب کنید. بازنویسی‌های قالب را دوباره اعمال کنید و تأیید کنید که سایت مطابق انتظار بارگذاری می‌شود.
3. After Joomla 4 is stable, run the Joomla 5 upgrade. Verify that all extensions—including JCB—show as compatible.
3. پس از پایدار شدن جوملا 4, ارتقای جوملا 5 را اجرا کنید. بررسی کنید که همه افزونه‌ها—ازجمله JCB—سازگار باشند.

Throughout this process, clear Joomla's cache and your browser cache between steps to prevent stale assets from masking issues.
در طول این فرایند، حافظهٔ نهان جوملا' و حافظهٔ نهان مرورگر را بین مراحل پاک کنید تا از پنهان‌شدن مشکلات به‌دلیل دارایی‌های قدیمی جلوگیری شود.

---

## 5. Install JCB 5.x and update your components
## ۵. نصب JCB 5.x و به‌روزرسانی کامپوننت‌های شما

Once Joomla 5 is running:
پس از راه‌اندازی جوملا 5:

1. Install the latest JCB 5 package through the Joomla extension manager.
1. جدیدترین بستهٔ JCB 5 را از طریق مدیر افزونه‌های جوملا نصب کنید.
2. Run the JCB database update check to ensure all schema changes are applied.
2. بررسی به‌روزرسانی دیتابیس JCB را اجرا کنید تا مطمئن شوید همهٔ تغییرات طرح‌واره اعمال شده‌اند.
3. Open each component in JCB to trigger the new admin layout. Review tabs, subforms, and translation settings—JCB 5 reorganizes these areas compared to JCB 3.
3. هر کامپوننت را در JCB باز کنید تا لایهٔ مدیریتی جدید فعال شود. زبانه‌ها، زیر‌فرم‌ها، و تنظیمات ترجمه را بررسی کنید—JCB 5 این بخش‌ها را در مقایسه با JCB 3. سازمان‌دهی مجدد می‌کند
4. Recompile your components and install the generated packages on the staging site. Pay attention to compiler logs for deprecated code references.
4. کامپوننت‌های خود را دوباره کامپایل کنید و بسته‌های تولیدشده را روی سایت آزمایشی نصب کنید. به گزارش‌های کامپایلر برای ارجاع‌های کد منسوخ‌شده توجه کنید.

If you maintain custom repositories or shared snippets, synchronize them so that new field definitions and library changes propagate to all projects.
اگر مخازن سفارشی یا قطعه‌کدهای مشترک را نگهداری می‌کنید، آن‌ها را همگام‌سازی کنید تا تعریف‌های جدید فیلد و تغییرات کتابخانه به همه پروژه‌ها منتقل شوند.

---

## 6. Validate multilingual and translation settings
## ۶. تنظیمات چندزبانه و ترجمه را اعتبارسنجی کنید

JCB 5 ships with an integrated translation checker and improved language package support. After recompiling:
JCB 5 با بررسی‌کننده ترجمه یکپارچه و پشتیبانی بهبودیافته از بسته‌های زبان عرضه می‌شود. پس از کامپایل مجدد:

1. Open the Translation Checker inside JCB and ensure your components meet the required completion percentage.
1. بررسی‌کننده ترجمه را در JCB باز کنید و مطمئن شوید کامپوننت‌هایتان درصد تکمیل موردنیاز را دارند.
2. Verify that language strings render correctly in both the backend and frontend.
2. بررسی کنید که رشته‌های زبان در هر دو بخش پشتی و رویه به‌درستی نمایش داده شوند.
3. Update language overrides or translation files if keys changed during the upgrade.
3. اگر کلیدها تغییر کرده‌اند بازنویسی‌های زبان یا فایل‌های ترجمه را به‌روزرسانی کنید.

---

## 7. Final verification and production rollout
## ۷. تأیید نهایی و راه‌اندازی در محیط عملیاتی

Before going live:
پیش از راه‌اندازی:

1. Run Joomla's database fix and clear caches.
1. اصلاح دیتابیس جوملا' را اجرا و حافظه‌های نهان را پاک کنید.
2. Test frontend and backend workflows, including dynamic GET-driven lists, custom admin tabs, and custom code triggers.
2. گردش‌کارهای فرانت‌اند و بک‌اند را آزمایش کنید، از جمله فهرست‌های مبتنی بر Dynamic GET-،، زبانه‌های ادمین سفارشی و محرک‌های کد سفارشی.
3. Confirm that user permissions, menu items, and modules behave as expected.
3. تأیید کنید که مجوزهای کاربر، گزینه‌های منو، و ماژول‌ها مطابق انتظار عمل می‌کنند.
4. Take a fresh backup of the upgraded staging site, then repeat the process on production.
4. از سایت آزمایشی ارتقایافته نسخه پشتیبان تازه‌ای بگیرید، سپس فرایند را در محیط عملیاتی تکرار کنید.

Document any manual clean-up or code adjustments so the rest of the team knows how to maintain the new stack.
هرگونه پاک‌سازی دستی- یا اصلاح کد را مستند کنید تا بقیهٔ تیم بدانند چگونه پشتهٔ جدید را نگه‌داری کنند.

---

## 8. Troubleshooting tips
## ۸. نکات عیب‌یابی

* **Dynamic GET conflicts** – Re-save each GET after the upgrade so JCB rewrites its joins with the new schema helpers.
* **تعارض‌های Dynamic GET** – هر GET را پس از ارتقا -دوباره ذخیره کنید تا JCB پیوندهای آن را با هلپرهای جدید طرح‌واره بازنویسی کند.
* **Compiler errors** – Clear the `/tmp` directory and rebuild. If problems persist, reinstall the latest JCB package to refresh compiler templates.
* **خطاهای کامپایلر** – دایرکتوری `/tmp` را پاک کنید و دوباره بسازید. اگر مشکل ادامه داشت، جدیدترین بسته JCB را دوباره نصب کنید تا قالب‌های کامپایلر تازه‌سازی شوند.
* **Translation checker warnings** – Adjust the required completion percentage or finish missing strings before shipping.
* **هشدارهای بررسی‌کننده ترجمه** – درصد تکمیل موردنیاز را تنظیم کنید یا پیش از انتشار رشته‌های ترجمه‌نشده را تکمیل کنید.
* **Admin view layout issues** – Reapply the subform conversion scripts; fields that were skipped the first time can still be migrated manually.
* **مشکلات لایه ویوی ادمین** – اسکریپت‌های تبدیل زیر‌فرم را دوباره اجرا کنید; فیلدهایی که بار اول نادیده گرفته شده‌اند را همچنان می‌توان به‌صورت دستی منتقل کرد.

If you encounter issues that are not covered here, capture the error logs and consult the JoomEngine discussion board for community guidance.
اگر با مشکلاتی روبه‌رو شدید که در اینجا پوشش داده نشده‌اند، گزارش‌های خطا را ثبت کنید و برای راهنمایی جامعه کاربری به تالار گفت‌وگوی JoomEngine مراجعه کنید.
