# Publish Your JCB Packages to the Community Catalogue
# انتشار بسته‌های JCB شما در فهرست جامعه

The modern JCB packaging engine treats every blueprint as a Git repository. Sharing your work now
means publishing the entities (components, field types, snippets, etc.) to a repository and opening a
pull request so the community catalogue can list it. This guide explains how to prepare your package,
document it, and submit it for inclusion.
موتور بسته‌بندی مدرن JCB با هر نقشهٔ راه به‌عنوان یک مخزن Git رفتار می‌کند. اکنون برای به‌اشتراک‌گذاری کارتان
باید موجودیت‌ها (، کامپوننت‌ها،، نوع‌های فیلد قطعه‌کدها و غیره.) را در مخزنی منتشر کنید و یک
درخواست ادغام باز کنید تا فهرست جامعه بتواند آن را نمایش دهد. این راهنما نحوهٔ آماده‌سازی بستهٔ شما را توضیح می‌دهد،
مستندسازی آن، و ارسال آن برای افزودن به فهرست را توضیح می‌دهد.

> 💡 **Terminology refresher:** A *JCB package* is a blueprint stored in Git. A *Joomla package* is the
> compiled ZIP you install on a Joomla site. The instructions below focus on blueprints.
> 💡 **یادآوری اصطلاحات:** یک *بسته JCB* نقشه‌ای است که در Git ذخیره شده است. یک *بسته جوملا* فایل ZIP
> کامپایل‌شده‌ای است که روی یک سایت جوملا نصب می‌کنید. دستورالعمل‌های زیر بر نقشه‌ها تمرکز دارند.

---

## 1. Decide What You’re Publishing
## ۱. تصمیم بگیرید چه چیزی را منتشر می‌کنید’

JCB groups repositories by **target content**. Before creating a repository, decide which entity you
want to share:
JCB مخازن را بر اساس **محتوای هدف** گروه‌بندی می‌کند. پیش از ایجاد یک مخزن، تصمیم بگیرید کدام موجودیت را
می‌خواهید به اشتراک بگذارید:

| Target content | Typical use |
| --- | --- |
| `packages` | Full component blueprints (views, fields, layouts, scripts) |
| `field_types` | Reusable field type libraries |
| `snippets` | HTML/CSS/JS snippets for layouts and forms |
| `super_powers` & `joomla_powers` | Helper classes and integrations |
| `repositories` | Meta catalogue entries (used by maintainers) |
| محتوای هدف | کاربرد معمول |
| --- | --- |
| `packages` | نقشه‌های کامل کامپوننت (ویوها، فیلدها، لایه‌ها، اسکریپت‌ها) |
| `field_types` | کتابخانه‌های نوع فیلد قابل استفاده مجدد |
| `snippets` | قطعه‌کدهای HTML/CSS/JS برای لایه‌ها و فرم‌ها |
| `super_powers` & `joomla_powers` | کلاس‌های هلپر و یکپارچه‌سازی‌ها |
| `repositories` | ورودی‌های فهرست فراداده (مورد استفاده نگه‌دارندگان) |

Separate repositories keep dependencies manageable. If your component relies on custom field types,
publish the field types in their own repository and list them as dependencies in your readme.
مخازن جداگانه مدیریت وابستگی‌ها را آسان‌تر می‌کنند. اگر کامپوننت شما به نوع‌های فیلد سفارشی وابسته است،
نوع‌های فیلد را در مخزن جداگانه خود منتشر کنید و آن‌ها را به‌عنوان وابستگی در فایل readme خود فهرست کنید.

---

## 2. Fork or Create a Repository
## ۲. یک مخزن را فورک کنید یا بسازید

1. If you want to contribute to the official catalogue, **fork** the relevant JoomEngine repository
   (for example `joomengine/packages`).
1. اگر می‌خواهید به فهرست رسمی کمک کنید، مخزن مرتبط JoomEngine را **فورک** کنید
   (برای مثال `joomengine/packages`).
2. For organisation-specific work, create a repository under your own account or company namespace.
2. برای کارهای مختص سازمان-، مخزنی در حساب یا فضای نام شرکت خود ایجاد کنید.
3. Clone the repository locally and add a README that explains what the blueprint provides, how to
   initialise it, and any configuration steps.
3. مخزن را به‌صورت محلی کلون کنید و یک فایل README اضافه کنید که توضیح دهد نقشهٔ راه چه چیزی ارائه می‌کند، چگونه آن را
   راه‌اندازی کنید، و چه مراحل پیکربندی‌ای لازم است.

JCB renders the README inside the interface, so write it for end users.
JCB فایل README را در رابط کاربری نمایش می‌دهد، بنابراین آن را برای کاربران نهایی بنویسید.

---

## 3. Register the Repository in JCB
## ۳. مخزن را در JCB ثبت کنید

1. Go to **Components → Component Builder → Repositories**.
1. به **کامپوننت‌ها → کامپوننت بیلدر → مخازن** بروید.
2. Click **New** and fill in:
2. روی **جدید** کلیک کنید و موارد زیر را وارد کنید:
   * **Organization** and **Repository** (matching the Git remote).
   * **سازمان** و **مخزن** (مطابق با مخزن راه دور Git).
   * **Type** (GitHub, Gitea, etc.).
   * **نوع** (GitHub، Gitea، و غیره.).
   * **Target Content** matching the table above.
   * **محتوای هدف** مطابق با جدول بالا.
   * **Read Branch** (e.g. `main` or `master`).
   * **خواندن شاخه** (مثلاً.. `main` یا `master`).
   * **Write Branch** if you plan to push from this JCB instance.
   * **شاخه نوشتن** اگر قصد دارید از این نمونه JCB ارسال کنید.
   * **Access** (`global`, `protected`, or `private`).
   * **دسترسی** (`global`، `protected`، or `private`).
3. Save and press **Init** to link the repository. JCB will display the README and available
   blueprints.
3. ذخیره کنید و برای پیوند دادن مخزن **Init** را بزنید. JCB فایل README و نقشه‌های
   موجود را نمایش می‌دهد.

If the repository is private, add a GitHub token under **Override Global Settings** or configure the
site-wide token in JCB’s Options.
اگر مخزن خصوصی است، یک توکن GitHub در **بازنویسی تنظیمات سراسری** اضافه کنید یا توکن سراسری
سایت- را در گزینه‌های JCB’s Options. پیکربندی کنید

---

## 4. Prepare the Blueprint Locally
## ۴. نقشه را به‌صورت محلی آماده کنید

Design or update your entity inside JCB as usual. When you are ready to publish:
موجودیت خود را طبق معمول در JCB طراحی یا به‌روزرسانی کنید. وقتی آماده انتشار شدید:

1. Ensure the entity is linked to the correct repository (use **Init** if necessary).
1. مطمئن شوید موجودیت به مخزن درست پیوند دارد (در صورت نیاز از **Init** استفاده کنید).
2. Click **Push**. JCB serialises the entity and commits it to the repository branch.
2. روی **Push** کلیک کنید. JCB موجودیت را سریال‌سازی می‌کند و آن را در شاخه مخزن ثبت می‌کند.
3. Review the changes locally (`git status`, `git diff`) and commit with a clear message.
3. تغییرات را به‌صورت محلی بررسی کنید (`git status`، `git diff`) و با پیامی روشن ثبت کنید.
4. Push the commit to your remote fork.
4. ثبت را به فورک راه دور خود ارسال کنید.

> 🔁 **Tip:** Always run **Reset** after collaborators merge changes so your local copy stays in sync
> with the repository history.
> 🔁 **نکته:** همیشه پس از ادغام تغییرات همکاران **Reset** را اجرا کنید تا نسخه محلی شما با تاریخچه مخزن
> همگام بماند.

---

## 5. Document Dependencies and Usage
## ۵. وابستگی‌ها و نحوه استفاده را مستند کنید

Because repositories double as documentation, include the following in your README:
از آنجا که مخازن نقش مستندات را نیز دارند، موارد زیر را در فایل README خود بگنجانید:

* Overview of what the package contains and when to use it.
* مروری بر محتوای بسته و زمان استفاده از آن.
* Dependencies on other repositories (link to their catalogue entries).
* وابستگی‌ها به مخازن دیگر (پیوند به ورودی‌های آن‌ها در فهرست).
* Setup steps, sample data, or configuration hints.
* مراحل راه‌اندازی، داده‌های نمونه، یا نکات پیکربندی.
* Versioning or migration notes for new releases.
* یادداشت‌های نسخه‌بندی یا مهاجرت برای انتشارهای جدید.

Well-documented packages are more likely to be accepted into the community catalogue.
بسته‌هایی که مستندات خوبی دارند- احتمال بیشتری دارد که در فهرست جامعه پذیرفته شوند.

---

## 6. Submit to the Community Directory
## ۶. بسته خود را به فهرست جامعه ارسال کنید

To list your package alongside the official demos:
برای درج بسته خود در کنار نسخه‌های نمایشی رسمی:

1. Open a pull request against the upstream repository (e.g. `joomengine/packages`).
1. یک درخواست ادغام برای مخزن بالادستی باز کنید (مثلاً.. `joomengine/packages`).
2. Describe what the blueprint provides, how it was tested, and any prerequisites.
2. توضیح دهید که طرح اولیه چه چیزی ارائه می‌دهد، چگونه آزمایش شده است، و پیش‌نیازهای آن چیست.
3. If required, add your repository metadata to the [`repoindex`](https://github.com/joomengine/repoindex)
   so other users can discover it through the Init workflow.
3. در صورت نیاز، فراداده مخزن خود را به [`repoindex`](https://github.com/joomengine/repoindex)
   اضافه کنید تا کاربران دیگر بتوانند از طریق روند Init آن را پیدا کنند.
4. Monitor feedback from maintainers and update your PR if requested.
4. بازخورد نگه‌دارندگان را پیگیری کنید و در صورت درخواست درخواست ادغام خود را به‌روزرسانی کنید.

Once merged, the catalogue will list your package automatically and other JCB installations will see
it after refreshing the repository index.
پس از ادغام، فهرست به‌طور خودکار بسته شما را درج می‌کند و نصب‌های دیگر JCB پس از تازه‌سازی نمایه مخزن آن را
خواهند دید.

---

## 7. Maintain Your Package
## ۷. بسته خود را نگه‌داری کنید

* Keep the README and package metadata up to date with every release.
* فایل README و فراداده‌های بسته را با هر نسخه به‌روز نگه دارید.
* Tag Git releases so users can pin to a known state when needed.
* نسخه‌های Git را برچسب‌گذاری کنید تا کاربران در صورت نیاز بتوانند به یک وضعیت مشخص پایبند بمانند.
* Respond to issues or discussions raised by the community.
* به مسائل یا بحث‌هایی که جامعه مطرح می‌کند پاسخ دهید.
* Archive old repositories if they are no longer supported so users do not accidentally import stale
  blueprints.
* مخزن‌های قدیمی را اگر دیگر پشتیبانی نمی‌شوند بایگانی کنید تا کاربران به‌طور تصادفی طرح‌های اولیهٔ قدیمی
  را وارد نکنند.

Publishing through the packaging engine ensures every blueprint is version controlled, documented,
and ready for collaborative development.
انتشار از طریق موتور بسته‌بندی تضمین می‌کند که هر بلوپرینت تحت کنترل نسخه باشد، مستند شود،
و برای توسعهٔ مشارکتی آماده باشد.
