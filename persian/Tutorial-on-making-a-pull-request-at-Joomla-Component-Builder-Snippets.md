# Making a Pull Request at Joomla Component Builder Snippets
# ثبت درخواست ادغام در Joomla Component Builder Snippets

This guide explains how to **submit your snippet contributions** to the official Joomla Component Builder (JCB) Snippets repository by creating a **pull request** (PR). It follows the exact workflow demonstrated in the [video tutorial](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s) and provides a clear, beginner-friendly explanation of each step. The refreshed Snippet Manager now uses the **Reset → Init → Push** flow, so you can prepare, commit, and push updates straight from within JCB before opening your PR.
این راهنما توضیح می‌دهد چگونه با ایجاد یک **درخواست ادغام** (JCB) مشارکت‌های قطعه‌کد خود را به مخزن رسمی قطعه‌کدهای جوملا کامپوننت بیلدر ارسال کنید**درخواست ادغام** (PR). این راهنما از گردش‌کار دقیقی پیروی می‌کند که در [آموزش ویدیویی](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s) نشان داده شده و توضیحی روشن و،مناسب مبتدیان- درباره هر مرحله ارائه می‌دهد. مدیر قطعه‌کد بازنگری‌شده اکنون از گردش‌کار **Reset → Init → Push** استفاده می‌کند، تا بتوانید پیش از باز کردن PR خود، به‌روزرسانی‌ها را مستقیماً از داخل JCB آماده، ثبت و ارسال کنید.

---

## 1. Overview of the Pull Request Process
## ۱. مرور کلی فرایند Pull Request

[00:00:00](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)

A pull request (PR) allows you to submit your **committed changes** from your **forked version** of the `joomengine/snippets` repository back to the official repository.
یک درخواست ادغام (PR) به شما امکان می‌دهد تغییرات **ثبت‌شدهٔ** خود را از **نسخهٔ فورک‌شده** خود از مخزن `joomengine/snippets` به مخزن رسمی ارسال کنید.

* You'll be contributing to the **Snippets library** used by the JCB community.
* شما در کتابخانهٔ '**Snippets library** که جامعهٔ JCB از آن استفاده می‌کند مشارکت خواهید کرد.
* The JCB team and other community managers will review and merge valid contributions.
* تیم JCB و دیگر مدیران انجمن مشارکت‌های معتبر را بررسی و ادغام خواهند کرد.
* Always work on your **own forked repository** rather than the master branch.
* همیشه به‌جای شاخهٔ master روی مخزن فورک‌شدهٔ خودتان کار کنید****.

---

## 2. Preparing Your Fork for Contribution
## ۲. آماده‌سازی فورک شما برای مشارکت

[00:01:05](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m05s)

Before you create a PR, make sure you have:
پیش از ایجاد یک PR، مطمئن شوید که:

1. **Forked** the main repository (`joomengine/snippets`).
1. **از مخزن اصلی فورک کرد** مخزن اصلی (`joomengine/snippets`).
2. **Configured the Snippet Manager** in JCB to use your fork via the **Reset** dialog.
2. **مدیر قطعه‌کد را در JCB طوری پیکربندی کرد** که از فورک شما از طریق کادر محاوره‌ای **Reset** استفاده کند.
3. **Initialized** the repository so the snippets you plan to edit are available locally.
3. **مخزن را مقداردهی اولیه کرد** تا قطعه‌کدهایی که قصد ویرایششان را دارید به‌صورت محلی در دسترس باشند.
4. **Committed** your changes from JCB using the **Push** action (which writes to your fork).
4. **ثبت** تغییرات خود را از JCB با استفاده از کنش **Push** انجام دادید (که در فورک شما ثبت می‌شود).
5. **Synchronized your branch** with the upstream (usually the `main` branch) before opening a pull request.
5. **شاخهٔ خود را با بالادستی** هماهنگ کنید(معمولاً شاخهٔ `main`) پیش از باز کردن درخواست ادغام.

> **Tip:** If you're unsure about forking or syncing your repository, watch the **previous tutorial** in the playlist before proceeding.
> **نکته:** اگر درباره فورک کردن یا همگام‌سازی مخزن خود مطمئن نیستید'، پیش از ادامه ویدیوی **قبلی** را در فهرست پخش تماشا کنید.

---

## 3. Checking Your Commit Status
## ۳. بررسی وضعیت کامیت شما

[00:01:43](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h01m43s)

Once your commits are ready and pushed to GitHub:
وقتی commitهای شما آماده شدند و در GitHub پوش شدند:

* Go to your forked repository.
* به مخزن فورک‌شدهٔ خود بروید.
* You'll see a message like:
* پیامی شبیه این خواهید دید':

  ```
  This branch is 4 commits ahead of joomengine:main.
  ```
* Click **"Pull request"** to start the PR process.
* برای آغاز فرایند PR روی **"Pull request"** کلیک کنید.

---

## 4. Confirming Repository and Merge Status
## ۴. تأیید وضعیت مخزن و ادغام

[00:02:08](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h02m08s)

GitHub will show:
GitHub نمایش خواهد داد:

* **Base repository:** `joomengine/snippets (main)`
* **مخزن پایه:** `joomengine/snippets (main)`
* **Head repository:** your fork and branch
* **مخزن Head:** فورک و شاخهٔ شما

If GitHub shows **"Able to merge"**, everything is ready.
اگر GitHub نمایش می‌دهد **"قابل ادغام"**، همه‌چیز آماده است.

You can also review:
همچنین می‌توانید بررسی کنید:

* Each **commit message**
* هر **پیام کامیت**
* Each **file change**
* هر **تغییر فایل**
* Examples include snippet name changes like:
* نمونه‌ها شامل تغییر نام قطعه‌کدهایی مانند:

  ```
  FooTable - (Layout) FooTable.json → FooTable - (Table) FooTable.json
  ```

> **Good practice:** Write clear and concise commit messages to make review easier and faster.
> **روش خوب:** پیام‌های کامیت روشن و مختصر بنویسید تا بررسی آسان‌تر و سریع‌تر شود.

---

## 5. Submitting Smaller Contributions
## ۵. ارسال مشارکت‌های کوچک‌تر

[00:04:08](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m08s)

Start small. Submit a few snippets at a time, especially if this is your first contribution.
از موارد کوچک شروع کنید. هر بار چند قطعه‌کد ارسال کنید، به‌ویژه اگر این نخستین مشارکت شماست.

* Avoid submitting **large bulk changes** unless you're a trusted contributor.
* از ارسال **تغییرات حجیم و گسترده** خودداری کنید مگر اینکه شما'یک مشارکت‌کنندهٔ مورداعتماد باشید.
* Smaller PRs are easier to review and merge quickly.
* بررسی و ادغام سریع PRهای کوچک‌تر آسان‌تر است.

---

## 6. Creating the Pull Request
## ۶. ایجاد درخواست Pull

[00:04:41](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h04m41s)

1. Click **"Create pull request"**.
1. روی **"ایجاد درخواست Pull"**. کلیک کنید
2. Provide a **title** and **description** summarizing the contribution.
2. یک **عنوان** و **توضیحات** برای خلاصه‌کردن مشارکت ارائه دهید.

### Example:
### نمونه:

**Title:**
**عنوان:**

> "Added Accordion Snippet and Updated FooTable Layouts"
> "افزودن قطعه‌کد Accordion و به‌روزرسانی لایه‌های FooTable"

**Description:**
**توضیحات:**

> * Added new Accordion snippet
> * Updated FooTable snippet layout to table type
> * Improved usage description field
> * افزودن قطعه‌کد Accordion جدید
> * به‌روزرسانی لایهٔ قطعه‌کد FooTable به نوع جدول
> * بهبود فیلد توضیحات کاربرد

> In future, JCB may include predefined naming conventions and templates for pull request titles.
> در آینده، JCB ممکن است قراردادهای نام‌گذاری و قالب‌های ازپیش‌تعریف‌شده‌ای برای عنوان‌های درخواست Pull ارائه کند.

---

## 7. Admin Review Process
## ۷. فرایند بررسی ادمین

[00:05:43](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h05m43s)

Only administrators can manage the following fields:
فقط مدیران می‌توانند فیلدهای زیر را مدیریت کنند:

* **Reviewers**
* **بازبین‌ها**
* **Assignees**
* **مسئولان**
* **Labels**
* **برچسب‌ها**
* **Projects**
* **پروژه‌ها**
* **Milestones**
* **نقاط عطف**

You don't need to fill these out - the JCB maintainers will handle it.
نیازی نیست این موارد را تکمیل کنید ' نگه‌دارندگان JCB آن را انجام خواهند داد-.

---

## 8. Writing the Pull Request Description
## ۸. نوشتن توضیحات درخواست ادغام

[00:06:27](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h06m27s)

Use your **commit messages** as a foundation for your pull request description.
از **پیام‌های کامیت** خود به‌عنوان پایه‌ای برای توضیحات درخواست ادغام خود استفاده کنید.

1. Review your pull request summary before submission.
1. پیش از ارسال خلاصه درخواست ادغام خود را بازبینی کنید.
2. Click **"Create pull request"** once everything looks good.
2. وقتی همه‌چیز مناسب به نظر می‌رسد روی **"ایجاد درخواست ادغام"** کلیک کنید.

After submission:
پس از ارسال:

* Wait for admins to review.
* منتظر بمانید تا ادمین‌ها آن را بررسی کنند.
* They may ask questions or request clarifications before merging.
* ممکن است پیش از ادغام پرسش‌هایی مطرح کنند یا توضیحات بیشتری بخواهند.

> **Note:** The review process ensures quality control and consistent naming and documentation across all community snippets.
> **توجه:** فرایند بازبینی کنترل کیفیت و یکپارچگی نام‌گذاری و مستندسازی را در همه قطعه‌کدهای انجمن تضمین می‌کند.

Once approved by at least **two reviewers**, your pull request can be merged.
پس از تأیید دست‌کم **دو بازبین**، درخواست ادغام شما می‌تواند ادغام شود.

---

## 9. Merging into the Master Branch
## ۹. ادغام در شاخه Master

[00:08:19](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h08m19s)

Admins have several merge options:
ادمین‌ها چند گزینه برای ادغام دارند:

* Click **"Merge pull request"** directly on GitHub.
* مستقیماً در GitHub روی **"ادغام درخواست ادغام"** کلیک کنید.
* If there are conflicts, advanced admins may resolve them using **command line tools**.
* اگر تداخل‌هایی وجود داشته باشد، ادمین‌های باتجربه می‌توانند با استفاده از **ابزارهای خط فرمان**. آن‌ها را برطرف کنند

For conflicts, follow GitHub's **"command-line instructions"** link to learn how to merge manually.
برای رفع تداخل‌ها، دستورالعمل‌های خط فرمان GitHub' را دنبال کنید **"فرمان- برای آشنایی با نحوه ادغام دستی"** پیوند.

---

## 10. Post-Merge: Visibility in JCB
## ۱۰. مشاهده در JCB پس-از:ادغام

[00:09:12](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m12s)

Once merged:
پس از ادغام:

* The new or updated snippets become visible when users click **Init** in JCB's Snippets view.
* قطعه‌کدهای جدید یا به‌روزشده زمانی نمایان می‌شوند که کاربران در ویوی قطعه‌کدهای JCB روی **Init** کلیک کنند'.
* Other users can now select and pull them directly into their projects from the same repository workflow.
* اکنون کاربران دیگر می‌توانند آن‌ها را از همان گردش کار مخزن انتخاب و مستقیماً به پروژه‌های خود منتقل کنند.

This streamlined integration keeps community snippets synced through GitHub without requiring manual database updates.
این یکپارچه‌سازی ساده‌شده قطعه‌کدهای انجمن را از طریق GitHub همگام نگه می‌دارد و نیازی به به‌روزرسانی دستی دیتابیس ندارد.

---

## 11. Managing Your Snippets
## ۱۱. مدیریت قطعه‌کدهای شما

[00:09:52](https://www.youtube.com/watch?v=vQ-yxVtc-Co&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h09m52s)

Through your forked repository and JCB:
از طریق مخزن انشعابی و JCB:

* You can **add**, **update**, **delete**, and **trash** snippets.
* می‌توانید **اضافه**، **به‌روزرسانی**، **حذف**، و **به زباله‌دان انتقال** قطعه‌کدها. را انجام دهید
* Deleted snippets will no longer appear in your JCB Snippets area.
* قطعه‌کدهای حذف‌شده دیگر در بخش قطعه‌کدهای JCB شما نمایش داده نمی‌شوند.

Example:
مثال:

* Go to **Snippets → Accordion → Trash**
* به **قطعه‌کدها → آکاردئون → زباله‌دان** بروید
* Then **permanently delete** it from the *Trashed* section.
* سپس **آن را برای همیشه حذف کنید** از بخش *زباله‌دان*.

This will mark it as **non-existent** in your snippet repository.
این کار آن را در مخزن قطعه‌کد شما به‌عنوان **ناموجود-** علامت‌گذاری می‌کند.

> **Goal:** To make snippet sharing easy and collaborative without complex database updates.
> **هدف:** آسان و مشارکتی کردن اشتراک‌گذاری قطعه‌کدها بدون به‌روزرسانی‌های پیچیده دیتابیس.

---

## 12. Community Collaboration
## ۱۲. همکاری جامعه

When you contribute snippets:
وقتی در قطعه‌کدها مشارکت می‌کنید:

* Your **name** is associated with the change in Git history.
* **نام** شما در سابقه Git با تغییر مرتبط می‌شود.
* This allows you to **gain recognition** within the JCB community.
* این امکان را به شما می‌دهد که **در جامعه JCB به رسمیت شناخته شوید**.

> "Share your snippets, help others, and make Joomla Component Builder stronger!"
> "قطعه‌کدهای خود را به‌اشتراک بگذارید، به دیگران کمک کنید، و جوملا کامپوننت بیلدر را قدرتمندتر کنید!"

---
