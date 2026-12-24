# Forking JCB Snippets to Share with the Community
# فورک‌کردن قطعه‌کدهای JCB برای اشتراک‌گذاری با جامعه

[Watch Full Tutorial on YouTube](https://www.youtube.com/watch?v=0hgHeQVTLOk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
[تماشای آموزش کامل در YouTube](https://www.youtube.com/watch?v=0hgHeQVTLOk&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)

This guide explains how to **fork**, **configure**, and **contribute** JCB community snippets through GitHub using the refreshed
**Snippet Manager** workflow. The snippets area now uses the same **Reset → Init → Push** tooling that powers JCPackages, so you
can pull updates, work locally, and contribute changes without leaving the JCB interface.
این راهنما توضیح می‌دهد چگونه **fork**، **configure**، و **contribute** قطعه‌کدهای جامعه JCB را از طریق GitHub و با استفاده از گردش‌کار تازه‌شده
**مدیریت قطعه‌کد** گردش‌کار. ناحیه قطعه‌کدها اکنون از همان ابزارهای **بازنشانی → مقداردهی اولیه → ارسال** استفاده می‌کند که JCPackages را پشتیبانی می‌کنند، بنابراین می‌توانید
به‌روزرسانی‌ها را دریافت کنید، به‌صورت محلی کار کنید، و بدون ترک رابط JCB تغییرات را مشارکت دهید.

---

## Overview
## مرور

Once familiar with the Snippet Manager you can:
پس از آشنایی با مدیر قطعه‌کد می‌توانید:

1. Fork the global snippets repository so you have your own remote.
1. مخزن سراسری قطعه‌کدها را فورک کنید تا یک ریموت متعلق به خودتان داشته باشید.
2. Use **Reset** and **Init** to prepare and pull snippets directly into JCB.
2. برای آماده‌سازی و دریافت مستقیم قطعه‌کدها در JCB از **Reset** و **Init** استفاده کنید.
3. Improve or create snippets inside the application.
3. قطعه‌کدها را درون برنامه بهبود دهید یا ایجاد کنید.
4. Use **Push** to send your work back to GitHub and open a pull request.
4. برای ارسال کارتان به GitHub و ایجاد یک درخواست ادغام از **Push** استفاده کنید.

The community repository lives at [github.com/joomengine/snippets](https://github.com/joomengine/snippets). Everyone can pull
from this remote, and contributions are shared with the wider community through pull requests.
مخزن جامعه در نشانی [github.com/joomengine/snippets](https://github.com/joomengine/snippets). قرار دارد همه می‌توانند
از این ریموت دریافت کنند، و مشارکت‌ها از طریق درخواست‌های ادغام با جامعه گسترده‌تر به اشتراک گذاشته می‌شوند.

---

## Step 1. Fork the JCB Snippets Repository
## ۱. مرحلهٔ 1 فورک‌کردن مخزن قطعه‌کدهای JCB

You'll need a **GitHub account** and a basic understanding of Git.
شما'به یک **GitHub account** و درک ابتدایی از Git. نیاز دارید

1. Visit [github.com/joomengine/snippets](https://github.com/joomengine/snippets).
1. به [github.com/joomengine/snippets](https://github.com/joomengine/snippets) بروید.
2. Click **Fork** (top right).
2. روی **Fork** (بالا سمت راست) کلیک کنید.
3. Choose your personal account or organization as the fork destination.
3. حساب شخصی یا سازمان خود را به‌عنوان مقصد فورک انتخاب کنید.
4. GitHub will copy the repository into your account. The URL of your fork will look like
   `https://github.com/<your-user>/snippets`.
4. GitHub مخزن را در حساب شما کپی می‌کند. نشانی اینترنتی فورک شما چیزی شبیه به
   `https://github.com/<your-user>/snippets` خواهد بود.

You now have a writable repository that you can push to from JCB.
اکنون یک مخزن قابل‌نوشتن دارید که می‌توانید از JCB به آن Push کنید.

---

## Step 2. Configure Your Fork Inside JCB
## ۲. مرحلهٔ 2 پیکربندی فورک در JCB

The Snippet Manager keeps a list of repositories just like the JCPackages area.
مدیر قطعه‌کد فهرستی از مخازن را درست مانند بخش JCPackages نگه می‌دارد.

1. Open **Components → Joomla Component Builder → Snippets**.
1. **Components → Joomla Component Builder → Snippets** را باز کنید.
2. Click **Reset** on the toolbar to open the repository configuration dialog.
2. برای بازکردن پنجرهٔ پیکربندی مخزن روی **Reset** در نوار ابزار کلیک کنید.
3. Add a new repository (or edit an existing entry) with:
3. یک مخزن جدید اضافه کنید (یا مدخل موجودی را ویرایش کنید) و موارد زیر را وارد کنید:
   * **Name** – Any label that helps you identify the remote (e.g. “My Fork”).
   * **نام** – هر برچسبی که به شما کمک کند ریموت را شناسایی کنید (م.ث. “My Fork”).
   * **Remote URL** – The HTTPS or SSH URL of your fork (`https://github.com/<your-user>/snippets.git`).
   * **Remote URL** – نشانی HTTPS یا SSH فورک شما (`https://github.com/<your-user>/snippets.git`).
   * **Branch** – Usually `main` unless you created a different default branch.
   * **Branch** – معمولاً `main` مگر اینکه شاخهٔ پیش‌فرض دیگری ایجاد کرده باشید.
4. Confirm the dialog. JCB prepares a local working copy of that repository on your filesystem.
4. پنجرهٔ محاوره را تأیید کنید. JCB یک نسخهٔ کاری محلی از آن مخزن را در سیستم فایل شما آماده می‌کند.

After Reset completes you can switch between remotes at any time by opening the repository selector and choosing the entry you
added.
پس از پایان Reset با بازکردن انتخابگر مخزن و انتخاب مدخلی که
اضافه کرده‌اید می‌توانید هر زمان بین ریموت‌ها جابه‌جا شوید.

---

## Step 3. Initialize Snippets from a Repository
## ۳. مرحلهٔ 3 مقداردهی اولیهٔ قطعه‌کدها از یک مخزن

1. With your repository selected, click **Init**.
1. پس از انتخاب مخزن، روی **Init** کلیک کنید.
2. Choose the remote you want to load from (community upstream or your fork).
2. ریموتی را که می‌خواهید از آن بارگیری کنید (مخزن بالادستی جامعه یا فورک خودتان) انتخاب کنید.
3. JCB retrieves the latest metadata and lists every available snippet grouped by library and type.
3. JCB جدیدترین فراداده را دریافت می‌کند و همهٔ قطعه‌کدهای موجود را بر اساس کتابخانه و نوع فهرست می‌کند.
4. Tick the snippets you wish to pull in and confirm.
4. قطعه‌کدهایی را که می‌خواهید دریافت کنید علامت بزنید و تأیید کنید.

JCB clones or updates the underlying Git repository automatically and adds the selected snippets to your local catalogue. You can
repeat **Init** whenever you want to fetch additional snippets or refresh the local copy of a snippet.
JCB به‌طور خودکار مخزن Git زیربنایی را کلون یا به‌روزرسانی می‌کند و قطعه‌کدهای انتخاب‌شده را به فهرست محلی شما می‌افزاید. می‌توانید
هر زمان که خواستید برای دریافت قطعه‌کدهای بیشتر یا تازه‌سازی نسخهٔ محلی یک قطعه‌کد **Init** را تکرار کنید.

---

## Step 4. Add or Improve Snippets in JCB
## ۴. مرحلهٔ 4 افزودن یا بهبود قطعه‌کدها در JCB

Work directly inside the Snippet Manager:
مستقیماً در مدیر قطعه‌کد کار کنید:

* Create new snippets with clear descriptions, usage notes, and accurate library/type assignments.
* قطعه‌کدهای جدید را با توضیحات روشن،، یادداشت‌های کاربردی و انتساب‌های دقیق نوع کتابخانه/ ایجاد کنید.
* Update existing snippets while keeping the **Library**, **Type**, and **Name** consistent so JCB tracks them as updates instead
  of new entries.
* قطعه‌کدهای موجود را به‌روزرسانی کنید و **Library**، **Type**، و **Name** را یکسان نگه دارید تا JCB آن‌ها را به‌جای ورودی‌های جدید به‌روزرسانی تشخیص دهد
  .
* Make sure your contributor details are set under **Global Options → Company Tab** so JCB tags your changes correctly.
* مطمئن شوید جزئیات مشارکت‌کننده‌تان در **گزینه‌های سراسری → زبانه شرکت** تنظیم شده‌اند تا JCB تغییراتتان را به‌درستی برچسب‌گذاری کند.

Every change is written to the local Git working copy, allowing you to review differences before pushing.
هر تغییر در نسخه محلی Git ثبت می‌شود، و به شما امکان می‌دهد پیش از ارسال تفاوت‌ها را بررسی کنید.

---

## Step 5. Push Changes Back to GitHub
## ۵. ارسال تغییرات به GitHub

1. Select the snippets you want to publish.
1. قطعه‌کدهایی را که می‌خواهید منتشر کنید انتخاب کنید.
2. Click **Push**.
2. روی **ارسال**. کلیک کنید
3. Provide a short, descriptive commit message summarizing your work if prompted.
3. در صورت درخواست، پیام کامیت کوتاهی توصیفی بنویسید که کارتان را خلاصه کند.
4. JCB stages the selected snippets, commits them to the local repository, and pushes the commit to the remote you configured.
4. JCB قطعه‌کدهای انتخاب‌شده را مرحله‌بندی می‌کند، آن‌ها را به مخزن محلی کامیت می‌کند، و کامیت را به ریموتی که پیکربندی کرده‌اید ارسال می‌کند.

If you are using a personal fork, the push updates your repository instantly. Team members or automation can pull those changes
from the same remote.
اگر از یک فورک شخصی استفاده می‌کنید، ارسال مخزن شما را فوراً به‌روزرسانی می‌کند. اعضای تیم یا خودکارسازی می‌توانند آن تغییرات را
از همان ریموت دریافت کنند.

---

## Step 6. Open a Pull Request
## ۶. ایجاد یک درخواست ادغام

To share your improvements with the global community:
برای به‌اشتراک‌گذاشتن بهبودهای خود با جامعه جهانی:

1. Visit your fork on GitHub after pushing. You will see a banner inviting you to **Compare & pull request**.
1. پس از ارسال به فورک خود در GitHub بروید. نواری خواهید دید که از شما دعوت می‌کند **مقایسه & درخواست ادغام**.
2. Review the diff to ensure it contains only the intended snippet changes.
2. تفاوت‌ها را بررسی کنید تا مطمئن شوید فقط تغییرات موردنظر در قطعه‌کد را شامل می‌شود.
3. Describe why the update is valuable and reference any related issues or discussions.
3. توضیح دهید چرا این به‌روزرسانی ارزشمند است و به هرگونه مسئله یا گفت‌وگوی مرتبط ارجاع دهید.
4. Submit the pull request back to `joomengine/snippets`.
4. درخواست ادغام را به `joomengine/snippets`. ارسال کنید

Project maintainers will review your contribution, offer feedback if needed, and merge it so everyone can benefit.
نگه‌دارندگان پروژه مشارکت شما را بررسی می‌کنند، در صورت نیاز بازخورد می‌دهند، و آن را ادغام می‌کنند تا همه بهره‌مند شوند.

---

## Best Practices & Recommendations
## بهترین شیوه‌ها & توصیه‌ها

* Always make edits through JCB so metadata stays correct.
* همیشه ویرایش‌ها را از طریق JCB انجام دهید تا فراداده درست بماند.
* Keep the **Library**, **Type**, and **Snippet Name** fields stable unless you are intentionally moving a snippet.
* فیلدهای **کتابخانه**، **نوع**، و **نام قطعه‌کد** را ثابت نگه دارید مگر اینکه عمداً بخواهید قطعه‌کدی را جابه‌جا کنید.
* Use clear commit messages whenever you push.
* هر بار که تغییرات را ارسال می‌کنید از پیام‌های کامیت روشن استفاده کنید.
* Pull from the upstream repository regularly (via **Init**) to stay aligned with community updates.
* به‌طور منظم از مخزن بالادستی دریافت کنید (از طریق **آغاز**) تا با به‌روزرسانی‌های جامعه همگام بمانید.
* If you manage internal snippets, add a separate repository entry so you can switch between private and community catalogues.
* اگر قطعه‌کدهای داخلی را مدیریت می‌کنید، یک ورودی مخزن جداگانه اضافه کنید تا بتوانید بین فهرست‌های خصوصی و جامعه جابه‌جا شوید.

By following this workflow you can confidently collaborate on snippets, reuse community contributions, and keep your own projects
in sync with the global catalogue.
با دنبال‌کردن این گردش‌کار می‌توانید با اطمینان در قطعه‌کدها همکاری کنید، از مشارکت‌های جامعه دوباره استفاده کنید، و پروژه‌های خود را
با فهرست جهانی همگام نگه دارید.
