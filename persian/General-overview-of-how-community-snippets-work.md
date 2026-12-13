# General Overview of How Community Snippets Work in Joomla Component Builder
# مرور کلی نحوهٔ کار قطعه‌کدهای جامعه در جوملا کامپوننت بیلدر

This guide explains how the **Community Snippets system** works in **Joomla Component Builder (JCB)**. The revamped snippets area now follows the same **Reset → Init → Push** workflow that powers JCB Packages, making it easy to **back up, pull, and share** snippets directly inside the JCB interface.
این راهنما توضیح می‌دهد که سیستم **Community Snippets** در **جوملا کامپوننت بیلدر (JCB)**. چگونه کار می‌کند بخش بازطراحی‌شدهٔ قطعه‌کدها اکنون از همان گردش‌کار **Reset → Init → Push** پیروی می‌کند که زیربنای JCB Packages است، و به‌آسانی امکان می‌دهد **پشتیبان‌گیری، دریافت، و اشتراک‌گذاری** قطعه‌کدها را مستقیماً در رابط JCB انجام دهید.

> **Video Tutorial:** [Watch on YouTube](https://www.youtube.com/watch?v=qr4I1jeCp7I&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)
> **آموزش ویدیویی:** [تماشا در یوتیوب](https://www.youtube.com/watch?v=qr4I1jeCp7I&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE)

---

## 1. Introduction: The New Community Snippet Concept
## ۱. مقدمه: مفهوم جدید قطعه‌کدهای جامعه

[00:00:00](https://www.youtube.com/watch?v=qr4I1jeCp7I&t=00h00m00s)

The **Snippet Manager** in JCB now supports community contributions.
Originally, Snippets were only local assets you could reuse within:
**مدیر قطعه‌کد** در JCB اکنون از مشارکت‌های جامعه پشتیبانی می‌کند.
در ابتدا، قطعه‌کدها فقط دارایی‌های محلی بودند که می‌توانستید در این بخش‌ها دوباره استفاده کنید:

* Custom Admin Views
* ویوهای ادمین سفارشی
* Site Views
* ویوهای سایت
* Templates
* قالب‌ها
* Layouts
* لایه‌ها

Now, with the community feature, you can share and import Snippets from dedicated Git repositories. JCB ships with a reference
repository that the whole community can use, but you can also point the Snippet Manager at your own internal repositories when
needed.
اکنون، با قابلیت جامعه، می‌توانید قطعه‌کدها را از مخازن اختصاصی Git به‌اشتراک بگذارید و وارد کنید. JCB همراه با یک مخزن مرجع
ارائه می‌شود که کل جامعه می‌تواند از آن استفاده کند، اما در صورت
نیاز می‌توانید Snippet Manager را نیز به مخازن داخلی خود هدایت کنید.

---

## 2. The New Snippet Area
## ۲. بخش جدید قطعه‌کدها

[00:00:50](https://www.youtube.com/watch?v=qr4I1jeCp7I&t=00h00m50s)

The Snippets interface shows:
رابط قطعه‌کدها این موارد را نشان می‌دهد:

* **Type** of snippet (e.g., Common, Layout)
* **نوع** قطعه‌کد (e.g.، رایج، لایه Layout)
* **Name** of the snippet
* **نام** قطعه‌کد
* **Library** it belongs to (e.g., *UiKit v2*)
* **کتابخانه** متعلق به (e.g.، *UiKit v2*)

Selecting a Snippet displays:
با انتخاب یک قطعه‌کد موارد زیر نمایش داده می‌شود:

* The snippet's **type**, **library**, and **name**
* قطعه‌کد'ها **نوع**، **کتابخانه**، و **نام**
* A **link** to the library's external documentation (if available)
* **پیوند** به مستندات خارجی کتابخانه'(در صورت موجود بودن)

This helps identify and reuse snippets efficiently during development.
این کار به شناسایی و استفادهٔ مجدد کارآمد از قطعه‌کدها در طول توسعه کمک می‌کند.

---

## 3. Local vs Community Snippets
## ۳. قطعه‌کدهای محلی در برابر قطعه‌کدهای جامعه

[00:01:29](https://www.youtube.com/watch?v=qr4I1jeCp7I&t=00h01m29s)

Two snippet types now exist:
اکنون دو نوع قطعه‌کد وجود دارد:

* **Local Snippets** - Created and stored on your own system.
* **قطعه‌کدهای محلی** - در سیستم خودتان ایجاد و ذخیره می‌شوند.
* **Community Snippets** - Shared through the public JCB Snippet Repository.
* **قطعه‌کدهای جامعه** - از طریق مخزن عمومی قطعه‌کدهای JCB به‌اشتراک گذاشته می‌شوند.

You can now **contribute** your snippets or **import** those shared by others.
اکنون می‌توانید در قطعه‌کدهای خود **مشارکت کنید** یا مواردی را که دیگران به‌اشتراک گذاشته‌اند **وارد کنید**.

---

## 4. Contributing Snippets and Contributor Details
## ۴. مشارکت در قطعه‌کدها و جزئیات مشارکت‌کننده

[00:01:56](https://www.youtube.com/watch?v=qr4I1jeCp7I&t=00h01m56s)

Each snippet includes **contributor information**:
هر قطعه‌کد شامل **اطلاعات مشارکت‌کننده** است:

* Name
* نام
* Email
* ایمیل
* Website
* وب‌سایت

When you create a new snippet, JCB automatically fills in your contributor details (set in **Global Options → Company Tab**).
هنگامی که قطعه‌کد جدیدی ایجاد می‌کنید، JCB به‌طور خودکار جزئیات مشارکت‌کنندهٔ شما را وارد می‌کند (این جزئیات در **Global Options → Company Tab** تنظیم شده‌اند).

You can't edit contributor details of existing snippets - those are fixed to maintain credit integrity.
شما نمی‌توانید جزئیات مشارکت‌کنندگانِ قطعه‌کدهای موجود را ویرایش کنید ' این جزئیات برای حفظ یکپارچگی اعتبار ثابت هستند-.

> **Tip:** If contributor names are missing, update your contributor database under *Snippets → Contributor Area*.
> **نکته:** اگر نام مشارکت‌کنندگان وجود ندارد، پایگاه دادهٔ مشارکت‌کنندگان خود را در *Snippets → Contributor Area* به‌روزرسانی کنید.

---

## 5. Matching Snippet Metadata
## ۵. تطبیق فرادادهٔ قطعه‌کد

[00:03:58](https://www.youtube.com/watch?v=qr4I1jeCp7I&t=00h03m58s)

Ensure your snippets are **mapped the same way** as the community's:
مطمئن شوید قطعه‌کدهای شما **به همان شیوه‌ای نگاشت شده‌اند** که جامعه'ها:

* **Name**
* **نام**
* **Type**
* **نوع**
* **Library**
* **کتابخانه**

These three fields form the **unique identifier**.
If you rename or alter them, JCB treats your snippet as *new* instead of *updated*.
این سه فیلد **شناسهٔ یکتا** را تشکیل می‌دهند.
اگر نام آن‌ها را تغییر دهید یا ویرایش کنید، JCB قطعه‌کد شما را به‌جای *به‌روزشده* *جدید* تلقی می‌کند.

---

## 6. The Git-Based Snippet Workflow (Reset → Init → Push)
## ۶. گردش‌کار قطعه‌کد مبتنی بر Git- (بازنشانی → مقداردهی اولیه → ارسال)

The Snippet Manager now mirrors the same Git-centric workflow used by **JCPackages**. Every snippet lives inside a Git
repository, which means you can keep perfect version history, branch, and collaborate in familiar ways. The toolbar offers
three key actions:
مدیر قطعه‌کد Snippet اکنون همان گردش‌کار مبتنی بر Git- را که **JCPackages**. به‌کار می‌برد بازتاب می‌دهد هر قطعه‌کد درون یک مخزن Git
 قرار دارد،، یعنی می‌توانید تاریخچهٔ نسخهٔ کاملی را حفظ کنید، شاخه‌بندی کنید و به روش‌های آشنا همکاری کنید. نوار ابزار
سه اقدام کلیدی ارائه می‌دهد:

1. **Reset** – Ensures the configured snippet repository is prepared locally. Use this if you need to recreate a clean working
   copy or back up the repository location before pulling updates.
1. **بازنشانی** – اطمینان حاصل می‌کند که مخزن قطعه‌کد پیکربندی‌شده به‌صورت محلی آماده شده است. اگر لازم است یک
   نسخه کاری تمیز را دوباره ایجاد کنید یا پیش از دریافت به‌روزرسانی‌ها از محل مخزن نسخه پشتیبان تهیه کنید از این گزینه استفاده کنید.
2. **Init** – Fetches the latest metadata from the remote repository, shows you everything that is available, and lets you
   select which snippets to import or update. This is where you “pull” snippets into your JCB instance.
2. **آغاز** – فرادادهٔ به‌روز را از مخزن راه‌دور دریافت می‌کند، همهٔ موارد موجود را به شما نشان می‌دهد، و به شما امکان می‌دهد
   انتخاب کنید کدام قطعه‌کدها را وارد یا به‌روزرسانی کنید. اینجا جایی است که “قطعه‌کدها را دریافت می‌کنید” و به نمونهٔ JCB خود وارد می‌کنید.
3. **Push** – Sends any local changes back to the remote repository. Combine this with a forked repository if you want to
   contribute updates to the community.
3. **Push** – هرگونه تغییر محلی را به مخزن راه‌دور می‌فرستد. اگر می‌خواهید
   به‌روزرسانی‌هایی به جامعه ارائه دهید آن را با یک مخزن فورک‌شده ترکیب کنید.

Because snippets now follow the same repository life cycle as packages, you can confidently back up your work, stay in sync with
the community, and automate collaboration using standard Git flows.
از آنجا که قطعه‌کدها اکنون همان چرخهٔ عمر مخزن را مانند بسته‌ها دنبال می‌کنند، می‌توانید با اطمینان از کار خود نسخهٔ پشتیبان تهیه کنید، با
جامعه همگام بمانید و با استفاده از جریان‌های کاری استاندارد Git، همکاری را خودکار کنید.

---

## 7. Initializing Snippets from the Community Repository
## ۷. راه‌اندازی قطعه‌کدها از مخزن جامعه

To bring community snippets into your project:
برای افزودن قطعه‌کدهای جامعه به پروژهٔ خود:

1. Open the **Snippets** view and click **Init** on the toolbar.
1. نمای **Snippets** را باز کنید و در نوار ابزار روی **Init** کلیک کنید.
2. Choose the repository you want to pull from. By default you can point JCB at the community repository hosted at
   [github.com/joomengine/snippets](https://github.com/joomengine/snippets). You can also configure your own Git remote if you
   want a private catalogue.
2. مخزنی را که می‌خواهید از آن دریافت کنید انتخاب کنید. به‌طور پیش‌فرض می‌توانید JCB را به مخزن جامعه که در
   [github.com/joomengine/snippets](https://github.com/joomengine/snippets) میزبانی می‌شود متصل کنید. اگر
   فهرست خصوصی می‌خواهید می‌توانید مخزن راه‌دور Git خود را نیز پیکربندی کنید.
3. After selecting the repository, JCB lists all available snippets together with their type, library, contributor, and
   description. Each entry is version controlled, so you know exactly what you are importing.
3. پس از انتخاب مخزن، JCB همه قطعه‌کدهای موجود را همراه با نوع، کتابخانه، مشارکت‌کننده، و
   توضیحات. فهرست می‌کند، بنابراین دقیقاً می‌دانید چه چیزی را وارد می‌کنید.
4. Tick the snippets you want and confirm. JCB initializes them locally and they immediately become available inside Custom
   Admin Views, Site Views, Layouts, and Templates.
4. قطعه‌کدهایی را که می‌خواهید علامت بزنید و تأیید کنید. JCB آن‌ها را به‌صورت محلی راه‌اندازی می‌کند و بلافاصله در ویوهای ادمین سفارشی
   ویوهای سایت، لایه‌ها، و قالب‌ها، در دسترس قرار می‌گیرند.

Once a snippet is initialized you can reset it at any time to match the version stored in the repository. JCB handles the Git
operations for you, keeping everything consistent between your project and the source repository.
پس از مقداردهی اولیه یک قطعه‌کد می‌توانید در هر زمانی آن را بازنشانی کنید تا با نسخه ذخیره‌شده در مخزن مطابقت داشته باشد. JCB عملیات Git
را برای شما انجام می‌دهد، و همه‌چیز را بین پروژه شما و مخزن منبع سازگار نگه می‌دارد.

---

## 8. Working with Local Changes and Backups
## ۸. کار با تغییرات محلی و نسخه‌های پشتیبان

Because the snippet repository is a normal Git clone under the hood, every change you make is tracked. You can:
از آنجا که مخزن قطعه‌کد در پس‌زمینه یک کلون معمولی Git است، هر تغییری که ایجاد کنید ثبت می‌شود. می‌توانید:

* Review modified snippets before committing them back to a remote.
* قطعه‌کدهای تغییریافته را پیش از ثبت آن‌ها در مخزن راه‌دور بررسی کنید.
* Create branches if you need to experiment with new ideas before sharing them with a team.
* اگر لازم است پیش از اشتراک‌گذاری با یک تیم ایده‌های جدید را آزمایش کنید شاخه ایجاد کنید.
* Use **Reset** to roll back to the clean state of the repository at any time, ensuring you always have a safe baseline.
* برای بازگرداندن مخزن به وضعیت پاک آن در هر زمان از **Reset** استفاده کنید، تا مطمئن شوید همیشه یک نقطهٔ شروع امن دارید.

This approach lets you treat snippets like any other source code asset—perfect for teams that want predictable backups or
integration with CI pipelines.
این روش به شما امکان می‌دهد با قطعه‌کدها مانند هر دارایی کد منبع دیگری رفتار کنید—برای تیم‌هایی که به نسخه‌های پشتیبان قابل‌پیش‌بینی یا
یکپارچه‌سازی با خطوط لوله CI نیاز دارند ایده‌آل است.

---

## 9. Sharing Snippets Back to Git
## ۹. اشتراک‌گذاری قطعه‌کدها در Git

When you are happy with your local improvements:
وقتی از بهبودهای محلی‌تان راضی بودید:

1. Make sure your contributor details are filled out under **Global Options → Company Tab** so the metadata stays accurate.
1. مطمئن شوید اطلاعات مشارکت‌کننده‌تان در **Global Options → Company Tab** تکمیل شده باشد تا فراداده دقیق بماند.
2. Click **Push** inside the Snippet Manager. JCB stages and commits the selected snippets, then pushes them to the configured
   remote.
2. درون Snippet Manager روی **Push** کلیک کنید. JCB قطعه‌کدهای انتخاب‌شده را آماده و ثبت می‌کند، سپس آن‌ها را به مخزن راه‌دور پیکربندی‌شده
   ارسال می‌کند.
3. If you are working against your own repository, the push completes immediately and your teammates can pull the updates.
3. اگر با مخزن خودتان کار می‌کنید، ارسال بلافاصله انجام می‌شود و هم‌تیمی‌هایتان می‌توانند به‌روزرسانی‌ها را دریافت کنند.
4. To contribute to the global catalogue, fork the community repository at
   [github.com/joomengine/snippets](https://github.com/joomengine/snippets), set your fork as the remote inside JCB, push the
   changes, and open a pull request from your fork back to the upstream repository. This mirrors the standard GitHub workflow
   many developers already use.
4. برای مشارکت در کاتالوگ جهانی، مخزن جامعه را در
   [github.com/joomengine/snippets](https://github.com/joomengine/snippets)، فورک کنید، فورک خود را به‌عنوان ریموت در JCB تنظیم کنید تغییرات را
   ارسال کنید، و از فورک خود به مخزن بالادستی یک درخواست ادغام باز کنید. این کار گردش‌کار استاندارد GitHub را که
   بسیاری از توسعه‌دهندگان پیش‌تر از آن استفاده می‌کنند. بازتاب می‌دهد

All snippets in the repository are plain text files stored under version control, so reviewing pull requests and collaborating
with others is straightforward.
همه قطعه‌کدهای مخزن فایل‌های متنی ساده‌ای هستند که تحت کنترل نسخه نگهداری می‌شوند، بنابراین بررسی درخواست‌های ادغام و همکاری
با دیگران ساده است.

---

## 10. Helper Resources
## ۱۰. منابع کمکی

For assistance with Git or the contribution workflow:
برای راهنمایی درباره Git یا جریان کاری مشارکت:

* [Git Quick Start (Udemy)](https://www.udemy.com/git-quick-start/)
* [شروع سریع Git (Udemy)](https://www.udemy.com/git-quick-start/)
* [JCB Snippet Tutorials (YouTube)](https://www.youtube.com)
* [آموزش‌های قطعه‌کد JCB (YouTube)](https://www.youtube.com)
* [Community Snippets Repository Issues](https://github.com/joomengine/snippets/issues)
* [مسائل مخزن قطعه‌کدهای جامعه](https://github.com/joomengine/snippets/issues)

These resources help you learn version control, forking, and pull requests.
این منابع به شما کمک می‌کنند کنترل نسخه،، فورک‌کردن و درخواست‌های ادغام. را یاد بگیرید

---

## 11. Snippet Details and Contributor Recognition
## ۱۱. جزئیات قطعه‌کد و قدردانی از مشارکت‌کنندگان

[00:10:57](https://www.youtube.com/watch?v=qr4I1jeCp7I&t=00h10m57s)

Each snippet includes:
هر قطعه‌کد شامل این موارد است:

* **Description**
* **توضیحات**
* **Usage example**
* **نمونه استفاده**
* **Code preview**
* **پیش‌نمایش کد**
* **Contributor information**
* **اطلاعات مشارکت‌کننده**

### Blame View
### نمای Blame

[00:11:12](https://www.youtube.com/watch?v=qr4I1jeCp7I&t=00h11m12s)
Displays who modified each part of the snippet.
Minor edits are shown here instead of replacing the main contributor.
نمایش می‌دهد چه کسی هر بخش از قطعه‌کد را تغییر داده است.
ویرایش‌های جزئی در اینجا نشان داده می‌شوند نه اینکه جایگزین مشارکت‌کننده اصلی شوند.

Contributors can link their profiles or websites to gain visibility within the JCB community.
مشارکت‌کنندگان می‌توانند پیوندی به نمایه یا وب‌سایت خود اضافه کنند تا در جامعه JCB بیشتر دیده شوند.

---

## 12. Snippet Usage in JCB
## ۱۲. استفاده از قطعه‌کد در JCB

[00:12:52](https://www.youtube.com/watch?v=qr4I1jeCp7I&t=00h12m52s)

Snippets can be inserted into:
قطعه‌کدها را می‌توان در این موارد درج کرد:

* **Custom Admin Views**
* **ویوهای ادمین سفارشی**
* **Site Views**
* **ویوهای سایت**
* **Templates**
* **قالب‌ها**
* **Layouts**
* **لایه‌ها**

After importing new snippets, they appear at the bottom of your local list and include the contributor details automatically.
پس از وارد کردن قطعه‌کدهای جدید، آن‌ها در پایین فهرست محلی شما ظاهر می‌شوند و جزئیات مشارکت‌کننده به‌طور خودکار در آن‌ها درج می‌شود.

---

## 13. Dynamic Contributor Fields
## ۱۳. فیلدهای پویای مشارکت‌کننده

[00:13:38](https://www.youtube.com/watch?v=qr4I1jeCp7I&t=00h13m38s)

If contributor details are missing, JCB automatically uses your **global company details**.
اگر اطلاعات مشارکت‌کننده موجود نباشد، JCB به‌طور خودکار از **اطلاعات شرکت سراسری** شما استفاده می‌کند.

When you create a new snippet:
هنگام ایجاد یک قطعه‌کد جدید:

1. JCB checks if a snippet with the same *Name*, *Type*, and *Library* exists.
1. JCB بررسی می‌کند که آیا قطعه‌کدی با *Name*، *Type*، و *Library* یکسان وجود دارد.
2. If not, it assigns your details as the contributor.
2. اگر وجود نداشته باشد، اطلاعات شما را به‌عنوان مشارکت‌کننده ثبت می‌کند.
3. If yes, it retains the original contributor's data.
3. اگر بله، داده‌های مشارکت‌کننده اصلی را حفظ می‌کند'.

---

## 14. Sharing Updated Snippets
## ۱۴. اشتراک‌گذاری قطعه‌کدهای به‌روزشده

[00:15:48](https://www.youtube.com/watch?v=qr4I1jeCp7I&t=00h15m48s)

When you've created or improved snippets:
وقتی قطعه‌کدهایی ایجاد کرده‌اید یا بهبود داده‌اید':

1. Select them in the list.
1. آن‌ها را در فهرست انتخاب کنید.
2. Click **Share Snippets** to generate a shareable package.
2. برای ایجاد یک بسته قابل‌اشتراک‌گذاری روی **Share Snippets** کلیک کنید.
3. Follow tutorials on **forking** and **pull requests** to submit them to the community.
3. برای ارسال آن‌ها به جامعه آموزش‌های مربوط به **فورک‌گرفتن** و **درخواست‌های ادغام** را دنبال کنید.

---

## 15. Summary
## ۱۵. خلاصه

The Community Snippet System enhances collaboration within JCB by enabling:
سیستم قطعه‌کدهای جامعه با فراهم‌کردن امکان موارد زیر همکاری در JCB را تقویت می‌کند:

* **Contribution** of new snippets
* **مشارکت** در ایجاد قطعه‌کدهای جدید
* **Synchronization** with community updates
* **همگام‌سازی** با به‌روزرسانی‌های جامعه
* **Recognition** of contributors
* **قدردانی** از مشارکت‌کنندگان
* **Seamless sharing** via GitHub integration
* **اشتراک‌گذاری آسان** از طریق یکپارچه‌سازی با GitHub

By maintaining and contributing snippets, developers collectively improve the JCB ecosystem.
توسعه‌دهندگان با نگهداری و مشارکت در قطعه‌کدها، به‌طور جمعی زیست‌بوم JCB را بهبود می‌بخشند.

---
