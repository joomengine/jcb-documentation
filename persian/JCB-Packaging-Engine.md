# JCB Packaging Engine
# موتور بسته‌بندی JCB

<a id="why-the-packaging-engine-matters"></a>
## 📦 Why the Packaging Engine Matters
## 📦 چرا موتور بسته‌بندی اهمیت دارد

Joomla Component Builder (JCB) now ships with a **Git-driven packaging engine** that replaces the
legacy ZIP package workflow used during the Joomla 3 era. Instead of exporting encrypted archives
and passing them around manually, you can link any JCB entity to a Git repository, read its
documentation, synchronise the blueprint, and collaborate through standard pull requests.
جوملا کامپوننت بیلدر (JCB) اکنون به یک موتور بسته‌بندی مبتنی بر **Git- مجهز است** که جایگزین گردش کار بسته ZIP
قدیمی مورد استفاده در دوران 3 جوملا می‌شود. به‌جای خروجی گرفتن از بایگانی‌های رمزگذاری‌شده
و جابه‌جایی دستی آن‌ها، می‌توانید هر موجودیت JCB را به یک مخزن Git پیوند دهید، مستندات آن را بخوانید
، بلوپرینت را همگام‌سازی کنید، و از طریق درخواست‌های ادغام استاندارد همکاری کنید.

Think of the packaging engine as the **blueprint exchange** for JCB:
موتور بسته‌بندی را به‌عنوان **مبادلهٔ نقشهٔ راه** برای JCB: در نظر بگیرید

* A **Joomla component package** (the ZIP you install into Joomla) contains the compiled PHP, XML,
  and assets that power a site.
* یک **بستهٔ کامپوننت جوملا** (فایل ZIP که در جوملا نصب می‌کنید) شامل PHP کامپایل‌شده، XML،
  و دارایی‌هایی است که یک سایت را راه‌اندازی می‌کنند.
* A **JCB package** stores the *definition* of that component – the admin views, fields, field
  types, snippets, templates, superpowers, and other metadata that lives inside the JCB database.
* یک **بستهٔ JCB** تعریف* آن کامپوننت را* ذخیره می‌کند– ویوهای ادمین،، فیلدها انواع
  فیلد،، قطعه‌کدها،، قالب‌ها قابلیت‌های ویژه و فراداده‌های دیگری که در دیتابیس JCB قرار دارند.

By publishing those definitions to Git repositories, teams can fork, branch, review, and merge
changes exactly like any other code base.
با انتشار این تعریف‌ها در مخازن Git، تیم‌ها می‌توانند فورک کنند، شاخه ایجاد کنند، بازبینی کنند، و ادغام کنند
تغییرات را درست مانند هر پایگاه کد دیگری.

---

<a id="what-can-be-packaged"></a>
## 🧱 What Can Be Packaged
## 🧱 چه چیزهایی را می‌توان بسته‌بندی کرد

Every major entity inside JCB can be exported, versioned, and synchronised via the packaging engine:
هر موجودیت اصلی در JCB را می‌توان صادر کرد، نسخه‌بندی کرد، و از طریق موتور بسته‌بندی همگام‌سازی کرد:

* Fields and Field Types
* فیلدها و نوع‌های فیلد
* Admin Views, Site Views, and Custom Admin Views
* ویوهای ادمین، ویوهای سایت، و ویوهای ادمین سفارشی
* Components and their settings
* کامپوننت‌ها و تنظیمات آن‌ها
* Snippets, Layouts, and Templates
* قطعه‌کدها، لایه‌ها، و قالب‌ها
* Superpowers and Joomla Powers
* ابرقدرت‌ها و قدرت‌های جوملا
* Any other entity that appears in the packaging interface
* هر موجودیت دیگری که در رابط بسته‌بندی نمایش داده می‌شود

To make the system predictable, JCB groups entities into **target content channels**. Each channel
maps to one or more repositories:
برای پیش‌بینی‌پذیر کردن سیستم، JCB موجودیت‌ها را در **کانال‌های محتوای مقصد**. گروه‌بندی می‌کند هر کانال
به یک یا چند مخزن نگاشت می‌شود:

1. **Superpowers** – PHP classes that live entirely within JCB
1. **ابرقدرت‌ها** – کلاس‌های PHP که کاملاً درون JCB قرار دارند
2. **Joomla Powers** – references to Joomla core services
2. **قدرت‌های جوملا** – ارجاع‌ها به سرویس‌های هستهٔ جوملا
3. **Field Types** – templates and logic for reusable form inputs
3. **نوع‌های فیلد** – قالب‌ها و منطق برای ورودی‌های فرم قابل استفادهٔ مجدد
4. **Snippets** – HTML/CSS/JS building blocks
4. **قطعه‌کدها** – بلوک‌های سازندهٔ HTML/CSS/JS
5. **Packages** – full components, views, layouts, and other blueprints
5. **بسته‌ها** – کامپوننت‌های کامل، ویوها، لایه‌ها، و نقشه‌های راه دیگر
6. **Repositories** – metadata used to bootstrap the entire network
6. **مخازن** – فراداده‌های مورد استفاده برای راه‌اندازی کل شبکه

JCB will read and write to every repository that shares the same target content and is published.
JCB از هر مخزنی که محتوای هدف یکسانی داشته باشد و منتشر شده باشد می‌خواند و در آن می‌نویسد.

---

<a id="repository-index"></a>
## 🗂 Repository Index & Documentation Engine
## 🗂 نمایهٔ مخزن & موتور مستندسازی

The packaging engine doubles as a documentation browser. Each repository contains a `package.json`
file plus Markdown readme content that JCB renders directly in the interface. When you browse or
initialise a repository, you are not only importing the data – you are also seeing the repository’s
own documentation about how that blueprint works.
موتور بسته‌بندی همچنین نقش مرورگر مستندات را دارد. هر مخزن شامل یک فایل `package.json`
 و محتوای readme با قالب Markdown است که JCB مستقیماً در رابط نمایش می‌دهد. وقتی مخزنی را مرور می‌کنید یا
راه‌اندازی می‌کنید، نه‌تنها داده‌ها را وارد می‌کنید – بلکه مستندات خود مخزن’s
را نیز دربارهٔ نحوهٔ کار آن نقشهٔ راه می‌بینید.

To load the official catalogue:
برای بارگذاری فهرست رسمی:

1. Open **Components → Component Builder → Repositories**.
1. **کامپوننت‌ها → کامپوننت بیلدر → مخازن** را باز کنید.
2. Click **New** and enter:
2. روی **جدید** کلیک کنید و موارد زیر را وارد کنید:
   * **Organization:** `joomengine`
   * **سازمان:** `joomengine`
   * **Repository:** `repoindex`
   * **مخزن:** `repoindex`
   * **Read Branch:** `master`
   * **شاخه خواندن:** `master`
   * **Type:** `GitHub`
   * **نوع:** `GitHub`
   * **Target Content:** `repositories`
   * **محتوای هدف:** `repositories`
   * **Access:** `global`
   * **دسترسی:** `global`
   * **Name:** any descriptive label (e.g. *JoomEngine Repo Index*)
   * **نام:** هر برچسب توصیفی (e.g. *JoomEngine Repo Index*)
3. Save the repository entry and click **Init** from the Repositories list.
3. ورودی مخزن را ذخیره کنید و از فهرست مخازن روی **Init** کلیک کنید.
4. Select the new entry and choose **Initialize Selected Repositories**.
4. ورودی جدید را انتخاب کنید و **Initialize Selected Repositories** را برگزینید.

JCB clones the repo index, reads its catalogue, and creates local records for every referenced
repository. Their readme files appear directly in the UI so that you always import blueprints with
context.
JCB نمایهٔ مخزن را کلون می‌کند، فهرست آن را می‌خواند، و برای هر مخزن ارجاع‌شده
 رکوردهای محلی ایجاد می‌کند. فایل‌های readme آن‌ها مستقیماً در رابط کاربری نمایش داده می‌شوند تا همیشه طرح‌های اولیه را همراه با
زمینه. وارد کنید

---

<a id="init-reset-push"></a>
## 🚀 Button Flow: Init → Reset → Push
## 🚀 جریان دکمه‌ها: Init → Reset → Push

Once repositories exist, every packagable entity exposes three actions:
پس از ایجاد مخازن، هر موجودیت قابل بسته‌بندی سه کنش را ارائه می‌دهد:

### 🔹 Init
### 🔹 آغاز
Links the current entity to a repository and lists remote blueprints that can be imported. Use it
when you want to bring an entity into your installation for the first time.
موجودیت فعلی را به مخزنی پیوند می‌دهد و طرح‌های اولیه راه دوری را فهرست می‌کند که می‌توان وارد کرد. وقتی می‌خواهید موجودیتی را برای نخستین بار به نصب خود بیاورید از آن
استفاده کنید.

### 🔹 Reset
### 🔹 بازنشانی
Refreshes the local entity from the latest version in the repository. JCB honours repository order
for the same target content – publish the sources you trust and unpublish or archive the rest. When
you only want to read from one repository, temporarily unpublish the others before pressing Reset.
موجودیت محلی را با جدیدترین نسخه موجود در مخزن تازه‌سازی می‌کند. JCB ترتیب مخازن را
برای محتوای هدف یکسان رعایت می‌کند – منابع مورداعتماد خود را منتشر کنید و بقیه را از انتشار خارج کنید یا بایگانی کنید. اگر
فقط می‌خواهید از یک مخزن بخوانید، پیش از فشردن Reset انتشار سایر مخازن را موقتاً لغو کنید.

### 🔹 Push
### 🔹 هل دادن
Sends your local changes back to the repository. Requirements:
تغییرات محلی شما را به مخزن می‌فرستد. الزامات:

* The repository entry must define a **write branch** and be published.
* ورودی مخزن باید **شاخه نوشتن** را تعریف کرده و منتشر شده باشد.
* Your Joomla site must have a valid **GitHub token** – either globally in
  *Options → GitHub Settings* or per repository via **Override Global Settings**.
* وب‌سایت جوملای شما باید **توکن GitHub** معتبری داشته باشد – چه به‌صورت سراسری در
  *گزینه‌ها → تنظیمات GitHub* و چه برای هر مخزن از طریق **لغو تنظیمات سراسری**.
* Your user account needs write access to the destination repository.
* حساب کاربری شما باید دسترسی نوشتن به مخزن مقصد داشته باشد.

Push runs for **every published repository** assigned to the same target content. Remove the write
branch or unpublish unused repositories when you want to limit the push destination.
Push برای **هر مخزن منتشرشده‌ای** اجرا می‌شود که به همان محتوای هدف اختصاص یافته باشد. برای
محدود کردن مقصد Push شاخه نوشتن را حذف کنید یا انتشار مخازن بلااستفاده را لغو کنید.

---

<a id="git-authentication"></a>
## 🔐 Git Authentication
## 🔐 احراز هویت Git

You can store a personal access token in two places:
می‌توانید یک توکن دسترسی شخصی را در دو محل ذخیره کنید:

* **Global token** – set it once under *Components → Component Builder → Options → GitHub*.
* **توکن سراسری** – آن را یک بار در *کامپوننت‌ها → کامپوننت بیلدر → گزینه‌ها → GitHub* تنظیم کنید.
* **Repository override** – edit a repository entry, enable *Override Global Settings*, and add a
* **لغو تنظیمات مخزن** – یک ورودی مخزن را ویرایش کنید، گزینهٔ *Override Global Settings* را فعال کنید، و یک
token that should only be used for that repository.
توکن اضافه کنید که فقط برای آن مخزن استفاده شود.

Tokens are stored encrypted inside JCB. Make sure they allow the `repo` scope so pushes succeed.
توکن‌ها به‌صورت رمزنگاری‌شده در JCB ذخیره می‌شوند. مطمئن شوید که مجوز `repo` را دارند تا Push با موفقیت انجام شود.

---

<a id="dependency-resolution"></a>
## 🔄 Dependency Resolution & Ordering
## 🔄 حل وابستگی & ترتیب

Importing or resetting a blueprint pulls in every linked entity automatically. If an admin view
uses a field type or a component depends on snippets, those references are resolved from the active
repositories. When multiple repositories provide the same entity, JCB honours the list order within
that target content:
وارد کردن یا بازنشانی یک طرح اولیه همه موجودیت‌های پیوندشده را به‌طور خودکار وارد می‌کند. اگر یک ویوی ادمین
از نوع فیلدی استفاده کند یا کامپوننتی به قطعه‌کدها وابسته باشد، آن ارجاعات از مخازن فعال
حل می‌شوند. وقتی چند مخزن یک موجودیت یکسان را ارائه می‌کنند، JCB ترتیب فهرست را در
همان محتوای هدف رعایت می‌کند:

1. Publish only the repositories you trust.
1. فقط مخازن مورداعتماد خود را منتشر کنید.
2. Drag them into the preferred priority order.
2. آن‌ها را با کشیدن و رها کردن به ترتیب اولویت دلخواه مرتب کنید.
3. Use **Reset** to rehydrate your local entities.
3. برای بازسازی موجودیت‌های محلی خود از **Reset** استفاده کنید.

This makes it possible to stage experimental repositories, keep a canonical upstream, and only
switch sources when you deliberately change the order.
این امکان را فراهم می‌کند که مخازن آزمایشی را آماده کنید، یک بالادست معیار نگه دارید، و تنها
هنگامی که عمداً ترتیب را تغییر می‌دهید منبع را عوض کنید.

---

<a id="example-workflow"></a>
## 🧰 Example Workflow
## 🧰 گردش کار نمونه

1. **Create a repository** for your component blueprints (e.g. `your-org/component-blueprints`).
1. **برای طرح‌های اولیهٔ کامپوننت خود یک مخزن ایجاد کنید** (e.g. `your-org/component-blueprints`).
2. In JCB, add a repository entry with the correct target content (`packages` for full components,
   `field_types` for field libraries, etc.) and define read/write branches.
2. در JCB، یک ورودی مخزن با محتوای هدف درست اضافه کنید (`packages` برای کامپوننت‌های کامل،
   `field_types` برای کتابخانه‌های فیلد، و غیره.) و شاخه‌های خواندن/نوشتن را تعریف کنید.
3. Design your component as usual inside JCB.
3. کامپوننت خود را طبق معمول در JCB طراحی کنید.
4. Click **Push** on the component to publish the blueprint to Git.
4. برای انتشار طرح اولیه در Git روی کامپوننت **Push** را کلیک کنید.
5. Team members add the same repository entry, press **Init**, and select the component to import.
5. اعضای تیم همان ورودی مخزن را اضافه می‌کنند، **Init**، را فشار می‌دهند و کامپوننت موردنظر برای واردکردن را انتخاب می‌کنند.
6. Everyone edits in their own JCB instance, pushes changes, and collaborates through pull requests
   exactly like any other Git project.
6. همه در نمونهٔ JCB خودشان ویرایش می‌کنند، تغییرات را پوش می‌کنند، و از طریق درخواست‌های ادغام همکاری می‌کنند
   درست مانند هر پروژهٔ Git دیگر.

Because repositories include Markdown documentation, your blueprint can ship with usage guides,
configuration notes, sample data, or upgrade instructions.
از آنجا که مخازن شامل مستندات Markdown هستند، طرح اولیهٔ شما می‌تواند همراه با راهنماهای استفاده منتشر شود،
یادداشت‌های پیکربندی، داده‌های نمونه، یا دستورالعمل‌های ارتقا.

---

<a id="fork-and-pr"></a>
## 🤝 Forks, Pull Requests & Community Repos
## 🤝 فورک‌ها، درخواست‌های ادغام & مخازن جامعه

The official JoomEngine catalogue lives at [github.com/joomengine](https://github.com/joomengine).
To contribute:
فهرست رسمی JoomEngine در [github.com/joomengine](https://github.com/joomengine) قرار دارد.
برای مشارکت:

1. **Fork** the repository that matches the target content (for example `joomengine/packages`).
1. مخزنی را که با محتوای هدف مطابقت دارد **Fork** کنید (برای مثال `joomengine/packages`).
2. Add your fork inside JCB so it appears alongside the official upstream.
2. انشعاب خود را در JCB اضافه کنید تا در کنار بالادست رسمی نمایش داده شود.
3. Develop locally, press **Push**, and commit from your Git client.
3. به‌صورت محلی توسعه دهید، **Push**، را فشار دهید و از کلاینت Git خود کامیت کنید.
4. Open a pull request describing what changed. Linking to issues or discussions is encouraged.
4. یک درخواست Pull باز کنید و تغییرات را توضیح دهید. پیوند دادن به مسئله‌ها یا گفتگوها توصیه می‌شود.

Because blueprints live in Git, you can review diffs, tag releases, and automate testing just like
any software project.
از آنجا که طرح‌های اولیه در Git قرار دارند، می‌توانید تفاوت‌ها را بررسی کنید، نسخه‌ها را برچسب‌گذاری کنید، و آزمون‌ها را خودکار کنید درست مانند
هر پروژهٔ نرم‌افزاری.

---

<a id="best-practices"></a>
## ✅ Best Practices
## ✅ بهترین روش‌ها

* **Segment repositories** by purpose: keep field types separate from component blueprints to avoid
  unnecessary dependencies.
* **مخزن‌ها را بر اساس کاربرد تفکیک کنید**: برای جلوگیری از وابستگی‌های
  غیرضروری نوع‌های فیلد را از بلوپرینت‌های کامپوننت جدا نگه دارید.
* **Name repositories clearly** and match the JCB system name to the Git slug for easy discovery.
* **مخزن‌ها را به‌روشنی نام‌گذاری کنید** و برای یافتن آسان نام سیستم JCB را با اسلاگ Git یکسان کنید.
* **Document everything** in the repository readme – JCB surfaces it directly in the interface.
* **همه‌چیز را مستند کنید** در فایل readme مخزن – JCB آن را مستقیماً در رابط کاربری نمایش می‌دهد.
* **Always Init before Push** when working on a new machine so your local entities are linked to the
  correct repository history.
* **هنگام کار روی یک دستگاه جدید همیشه پیش از Push Init کنید** تا موجودیت‌های محلی شما به
  تاریخچه مخزن درست پیوند داده شوند.
* **Unpublish unused repositories** to prevent accidental pushes or resets.
* **مخزن‌های استفاده‌نشده را از انتشار خارج کنید** تا از Push یا بازنشانی تصادفی جلوگیری شود.
* **Treat the repository as the source of truth** – the Joomla database is just your working copy.
* **مخزن را مرجع اصلی حقیقت در نظر بگیرید** – دیتابیس جوملا فقط نسخهٔ کاری شماست.

---

<a id="further-reading"></a>
## 📚 Further Reading
## 📚 مطالعهٔ بیشتر

* Official repository index: [https://github.com/joomengine/repoindex](https://github.com/joomengine/repoindex)
* نمایهٔ رسمی مخزن‌ها: [https://github.com/joomengine/repoindex](https://github.com/joomengine/repoindex)
* Packaging discussion thread: [JoomEngine Discussions #995](https://github.com/orgs/joomengine/discussions/995)
* رشتهٔ گفت‌وگوی بسته‌بندی: [گفت‌وگوهای JoomEngine #995](https://github.com/orgs/joomengine/discussions/995)
* Collaborative workflow guide: [Proposed Collaborative Workflow in JCB](./Proposed-Collaborative-Workflow-in-JCB.md)
* راهنمای گردش‌کار مشارکتی: [گردش‌کار مشارکتی پیشنهادی در JCB](./Proposed-Collaborative-Workflow-in-JCB.md)
* Publishing tutorials: [Add Your Own JCB Packages to the Directory](./Add-your-own-JCB-packages-to-the-JCB-Communty-Directory.md)
* آموزش‌های انتشار: [افزودن بسته‌های JCB خودتان به فهرست](./Add-your-own-JCB-packages-to-the-JCB-Communty-Directory.md)

Use these resources to design repeatable workflows where every change to your JCB blueprints is
reviewed, versioned, and shareable.
از این منابع برای طراحی گردش‌کارهای تکرارپذیر استفاده کنید که در آن‌ها هر تغییری در طرح‌های اولیهٔ JCB شما
بازبینی‌شده، نسخه‌بندی‌شده، و قابل‌اشتراک‌گذاری باشد.
