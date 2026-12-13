# Import JCB Packages with the Repository Engine
# واردکردن بسته‌های JCB با موتور مخزن

The Joomla 4+ generation of Joomla Component Builder (JCB) replaces the legacy ZIP importer with a
Git-backed packaging engine. Instead of uploading encrypted archives, you connect JCB to a
repository, browse the packaged entities, and pull the blueprint you need. This guide walks through
setting up the catalogue, importing blueprints, and controlling which repositories are allowed to
update your installation.
نسل 4+ جوملا کامپوننت بیلدر (JCB) واردکننده قدیمی ZIP را با یک
موتور بسته‌بندی مبتنی بر Git- جایگزین می‌کند. به‌جای بارگذاری آرشیوهای رمزگذاری‌شده، JCB را به یک
مخزن، متصل می‌کنید، موجودیت‌های بسته‌بندی‌شده را مرور می‌کنید و طرح اولیه موردنیازتان را دریافت می‌کنید. این راهنما مراحل
راه‌اندازی کاتالوگ،، وارد کردن طرح‌های اولیه و کنترل مخازنی را که مجاز به
به‌روزرسانی نصب شما هستند. شرح می‌دهد

> 🔄 **Reminder:** A JCB package is a blueprint that lives inside JCB. It is *not* the Joomla
> extension ZIP that you install on a site. Use the packaging engine when you want to share or reuse
> the database definitions of components, fields, snippets, powers, and other entities.
> 🔄 **یادآوری:** یک بسته JCB طرح اولیه‌ای است که داخل JCB قرار دارد. این بسته *نیست* فایل ZIP افزونه جوملا
> که روی یک سایت نصب می‌کنید. وقتی می‌خواهید تعریف‌های دیتابیس
> کامپوننت‌ها،، فیلدها،، قطعه‌کدها powers و موجودیت‌های دیگر را به‌اشتراک بگذارید یا دوباره استفاده کنید. از موتور بسته‌بندی استفاده کنید

---

## 1. Prepare the Repository Catalogue
## ۱. آماده‌سازی کاتالوگ مخزن

The packaging engine reads Git repositories that are registered in **Components → Component Builder →
Repositories**. To load the official catalogue:
موتور بسته‌بندی مخازن Git ثبت‌شده در **Components → Component Builder →
Repositories** را می‌خواند. برای بارگذاری کاتالوگ رسمی:

1. Click **New** and create an entry with:
1. روی **New** کلیک کنید و یک ورودی با این موارد ایجاد کنید:
   * **Organization:** `joomengine`
   * **سازمان:** `joomengine`
   * **Repository:** `repoindex`
   * **مخزن:** `repoindex`
   * **Read Branch:** `master`
   * **شاخهٔ خواندن:** `master`
   * **Type:** `GitHub`
   * **نوع:** `GitHub`
   * **Target Content:** `repositories`
   * **محتوای هدف:** `repositories`
   * **Access:** `global`
   * **دسترسی:** `global`
2. Save the repository and return to the list view.
2. مخزن را ذخیره کنید و به ویوی لیست برگردید.
3. Press **Init** on the toolbar, select the repo index entry, and choose
   **Initialize Selected Repositories**.
3. روی **Init** در نوار ابزار کلیک کنید،، ورودی شاخص مخزن را انتخاب کنید و گزینه
   **Initialize Selected Repositories**. را انتخاب کنید

JCB clones the catalogue and creates local records for every referenced repository. Each repository
includes Markdown documentation that explains what the package provides.
JCB کاتالوگ را کلون می‌کند و برای هر مخزن ارجاع‌شده رکوردهای محلی ایجاد می‌کند. هر مخزن
شامل مستندات Markdown است که توضیح می‌دهد بسته چه چیزی ارائه می‌دهد.

---

## 2. Link the Repositories You Need
## ۲. پیوند دادن مخازن موردنیاز

Each packagable entity (components, field types, snippets, superpowers, etc.) has an **Init** button.
Use it to link the entity to one or more repositories:
هر موجودیت قابل بسته‌بندی(کامپوننت‌ها، انواع فیلد، قطعه‌کدها، ابرقدرت‌ها، و غیره.) یک دکمهٔ **Init** دارد.
از آن برای پیوند دادن موجودیت به یک یا چند مخزن استفاده کنید:

1. Navigate to the entity list (e.g. **Components**) and open an item.
1. به فهرست موجودیت‌ها بروید (برای مثال. . **کامپوننت‌ها**) و یک مورد را باز کنید.
2. Click **Init** in the toolbar.
2. در نوار ابزار روی **Init** کلیک کنید.
3. Choose the repositories that match the entity’s target content.
3. مخزن‌هایی را انتخاب کنید که با محتوای هدف موجودیت مطابقت دارند’.
4. Confirm to link them to your installation.
4. برای پیوند دادن آن‌ها به نصب خود تأیید کنید.

Once linked, the repository appears in the entity’s sidebar with metadata, readme content, and a list
of available blueprints.
پس از پیوند، مخزن در نوار کناری موجودیت’ همراه با فراداده، محتوای readme، و فهرستی
از بلوپرینت‌های موجود. نمایش داده می‌شود

---

## 3. Import Blueprints with Init & Reset
## ۳. وارد کردن بلوپرینت‌ها با Init & بازنشانی

* **Init** imports a blueprint for the first time. Select the item you want from the repository list
  and confirm. JCB creates the entity locally and resolves any dependencies automatically
  (e.g. field types, snippets, or superpowers referenced by the package).
* **Init** برای نخستین بار یک بلوپرینت را وارد می‌کند. مورد دلخواه را از فهرست مخزن انتخاب کنید
  و تأیید کنید. JCB موجودیت را به‌صورت محلی ایجاد می‌کند و هرگونه وابستگی را به‌طور خودکار برطرف می‌کند
  (برای مثال. . انواع فیلد، قطعه‌کدها، یا ابرقدرت‌هایی که بسته به آن‌ها ارجاع می‌دهد).
* **Reset** re-syncs the local entity with the repository. Use it to pull upstream changes after a
  collaborator pushes an update. JCB respects the repository order – move preferred sources to the
  top and unpublish repositories you want to ignore.
* **Reset** موجودیت محلی را با مخزن- دوباره همگام‌سازی می‌کند. پس از اینکه
  همکار تغییری را ارسال کرد. از آن برای دریافت تغییرات بالادستی استفاده کنید– JCB ترتیب مخزن‌ها را رعایت می‌کند منابع دلخواه را به
  ابتدای فهرست منتقل کنید و مخزن‌هایی را که می‌خواهید نادیده بگیرید از انتشار خارج کنید.

Because repositories are prioritised, you can keep multiple upstreams available. Publish only the
repositories you trust before running Reset to avoid accidental overrides.
ازآنجاکه مخازن اولویت‌بندی می‌شوند، می‌توانید چندین منبع بالادستی را در دسترس نگه دارید. پیش از اجرای Reset فقط مخازنی را منتشر کنید که
به آن‌ها اعتماد دارید تا از بازنویسی‌های تصادفی جلوگیری شود.

---

## 4. Review the Repository Documentation
## ۴. بررسی مستندات مخزن

Every repository includes a Markdown readme that JCB renders next to the entity controls. Use it to:
هر مخزن شامل یک فایل readme با قالب Markdown است که JCB آن را در کنار کنترل‌های موجودیت نمایش می‌دهد. از آن برای موارد زیر استفاده کنید:

* Understand the scope of the blueprint before importing it.
* پیش از واردکردن محدودهٔ طرح اولیه را درک کنید.
* Read upgrade or migration notes provided by the package author.
* یادداشت‌های ارتقا یا مهاجرت ارائه‌شده توسط نویسندهٔ بسته را بخوانید.
* Follow links back to GitHub issues, pull requests, or example sites.
* پیوندهایی به مسائل GitHub، درخواست‌های ادغام، یا سایت‌های نمونه را دنبال کنید.

Treat the readme as the authoritative documentation for that package. If something is unclear, open
a discussion or issue in the source repository.
readme را مستندات مرجع آن بسته در نظر بگیرید. اگر چیزی روشن نیست، در مخزن مبدأ یک
گفت‌وگو یا issue باز کنید.

---

## 5. Configure GitHub Tokens for Private Imports
## ۵. پیکربندی توکن‌های GitHub برای واردسازی‌های خصوصی

Public repositories can be read anonymously, but pushing changes or importing from private
repositories requires authentication.
مخازن عمومی را می‌توان به‌صورت ناشناس خواند، اما برای ارسال تغییرات یا واردسازی از مخازن خصوصی
احراز هویت لازم است.

1. Generate a GitHub personal access token with the `repo` scope.
1. یک توکن دسترسی شخصی GitHub با محدودهٔ `repo` ایجاد کنید.
2. Add it globally under *Components → Component Builder → Options → GitHub* **or** edit a
   repository entry and enable **Override Global Settings** to store a per-repository token.
2. آن را به‌صورت سراسری در *کامپوننت‌ها → سازندهٔ کامپوننت → گزینه‌ها → GitHub* اضافه کنید **یا** یک ورودی
   مخزن را ویرایش و **Override Global Settings** را فعال کنید تا توکن مختص هر-مخزن ذخیره شود.
3. For self-hosted Git servers, provide the matching credentials in the repository settings.
3. برای سرورهای Git میزبانی‌شدهٔ شخصی-، اطلاعات ورود متناظر را در تنظیمات مخزن ارائه کنید.

Tokens are stored encrypted inside Joomla. Rotate them periodically according to your organisation’s
security policies.
توکن‌ها به‌صورت رمزگذاری‌شده در جوملا ذخیره می‌شوند. آن‌ها را به‌طور دوره‌ای و مطابق با خط‌مشی‌های امنیتی سازمان’
خود بچرخانید.

---

## 6. Troubleshooting Imports
## ۶. عیب‌یابی واردسازی‌ها

| Symptom | What to check |
| --- | --- |
| Repository list is empty | Confirm that the repo index was initialised and the repository entry is **published**. |
| Reset pulls the wrong version | Reorder repositories for the target content or temporarily unpublish the ones you do not want. |
| Push is disabled | The repository entry needs a **write branch** and valid credentials. Remember that pushes affect **all** published repositories for that target content. |
| Missing dependencies | Import related repositories (e.g. field types or snippets) and ensure they are published before running Reset. |
| نشانه | مواردی که باید بررسی شوند |
| --- | --- |
| فهرست مخزن خالی است | تأیید کنید که نمایهٔ مخزن مقداردهی اولیه شده و ورودی مخزن **منتشر**. شده باشد |
| بازنشانی نسخهٔ نادرستی را دریافت می‌کند | مخازن را برای محتوای هدف جابه‌جا کنید یا موقتاً مخازنی را که نمی‌خواهید از انتشار خارج کنید. |
| ارسال غیرفعال است | ورودی مخزن به یک شاخهٔ **نوشتن** و اعتبارنامه‌های معتبر نیاز دارد. به خاطر داشته باشید که ارسال‌ها بر **همه** مخازن منتشرشده برای آن محتوای هدف تأثیر می‌گذارند. |
| وابستگی‌های گمشده | مخازن مرتبط را وارد کنید(برای.مثال. نوع‌های فیلد یا قطعه‌کدها) و پیش از اجرای بازنشانی مطمئن شوید که منتشر شده‌اند. |

---

## 7. Next Steps
## ۷. مراحل بعدی

* Explore the [JCB Packaging Engine overview](./JCB-Packaging-Engine.md) for a deep dive into
  target content channels and collaborative workflows.
* مروری بر موتور بسته‌بندی JCB را کاوش کنید[](./JCB-Packaging-Engine.md) برای بررسی عمیق کانال‌های محتوای هدف
   و گردش‌کارهای مشارکتی.
* Read the repository-specific docs to learn how each blueprint should be used.
* مستندات ویژهٔ مخزن را بخوانید- تا یاد بگیرید هر بلوپرینت چگونه باید استفاده شود.
* When you are ready to share your own work, follow the
  [package publishing guide](./Add-your-own-JCB-packages-to-the-JCB-Communty-Directory.md) to
  connect your repositories and push updates back to Git.
* وقتی آمادهٔ اشتراک‌گذاری کار خود هستید، برای
  اتصال مخازن خود و ارسال به‌روزرسانی‌ها به Git [راهنمای انتشار بسته](./Add-your-own-JCB-packages-to-the-JCB-Communty-Directory.md) را
  دنبال کنید.

By relying on repositories instead of ad-hoc ZIP files, teams can keep every JCB blueprint
synchronised, reviewable, and version controlled.
با تکیه بر مخازن به‌جای فایل‌های ZIP بداهه-، تیم‌ها می‌توانند هر طرح اولیهٔ JCB را
همگام‌سازی‌شده،، قابل‌بازبینی و تحت کنترل نسخه. نگه دارند
