# JCB Custom Codes Overview
# مرور کدهای سفارشی JCB

Joomla Component Builder (JCB) lets you centralise bespoke logic in **Custom Codes** so that you can reuse, share, and automatically maintain behaviour across multiple components. The feature now covers two complementary workflows:
جوملا کامپوننت بیلدر (JCB) به شما امکان می‌دهد منطق اختصاصی را در **کدهای سفارشی Custom Code** متمرکز کنید تا بتوانید رفتار را در چندین کامپوننت دوباره استفاده، کنید، به‌اشتراک بگذارید و به‌طور خودکار نگه‌داری کنید. این قابلیت اکنون دو گردش‌کار مکمل را پوشش می‌دهد:

1. **Reusable code blocks with argument injection** – labelled **JCB (manual)** inside the interface.
1. **بلوک‌های کد قابل‌استفادهٔ مجدد با تزریق آرگومان** – در رابط کاربری با برچسب **JCB (manual)** مشخص شده است.
2. **Persistent file overrides managed by insert/replace tags** – labelled **Hash (automation)**.
2. **بازنویسی‌های پایدار فایل با مدیریت برچسب‌های درج/جایگزینی** – با برچسب **Hash (automation)** مشخص شده است.

This page summarises both approaches, explains how they interact with other JCB tooling, and links to the deeper tutorials already present in the documentation set.
این صفحه هر دو رویکرد را خلاصه می‌کند، توضیح می‌دهد که آن‌ها چگونه با دیگر ابزارهای JCB تعامل دارند، و به آموزش‌های مفصل‌تری پیوند می‌دهد که از پیش در مجموعه مستندات موجودند.

---

## 1. Reusable Code Injection with `[CUSTOMCODE=...]`
## ۱. تزریق کد قابل‌استفادهٔ مجدد با `[CUSTOMCODE=...]`

The **JCB (manual)** method lets you define a code fragment once and then inject it anywhere JCB renders code (PHP, XML, JavaScript, HTML, etc.). Reference the fragment with a placeholder such as:
**راهنمای (جوملا کامپوننت بیلدر)** به شما امکان می‌دهد یک قطعه کد را یک بار تعریف کنید و سپس آن را در هر جایی که JCB کد (PHP،، XML،، جاوااسکریپت HTML و غیره. تولید می‌کند درج کنید). قطعه را با پلیس هولدری مانند این ارجاع دهید:

```text
[CUSTOMCODE=mainReadmePackageFooter]
```

To pass dynamic values, append a `+` separated list of arguments:
برای ارسال مقادیر پویا، فهرستی از آرگومان‌ها را با جداکنندهٔ `+` اضافه کنید:

```text
[CUSTOMCODE=mainReadmePackageFooter+foo,bar,baz]
```

Inside the custom code definition you can reference these values via zero-based placeholders:
در تعریف کد سفارشی می‌توانید از طریق پلیس هولدرهای مبتنی بر صفر به این مقادیر ارجاع دهید-:

* `[[[arg0]]]` → `foo`
* `[[[arg1]]]` → `bar`
* `[[[arg2]]]` → `baz`

> ✅ **Match arguments to placeholders.** If your code references `[[[argN]]]`, you must supply a value for every placeholder when injecting the snippet.
> ✅ **آرگومان‌ها را با پلیس هولدرها تطبیق دهید.** اگر کد شما به `[[[argN]]]` ارجاع می‌دهد، هنگام تزریق قطعه‌کد باید برای هر پلیس هولدر مقداری ارائه کنید.

### Encoding reserved characters
### رمزگذاری نویسه‌های رزروشده

Arguments are parsed by JCB, so reserved characters must be HTML encoded before they reach your custom code:
آرگومان‌ها توسط JCB تجزیه می‌شوند، بنابراین پیش از رسیدن نویسه‌های رزروشده به کد سفارشی شما باید آن‌ها را به‌صورت HTML کدگذاری کنید:

| Character | Encoded form |
| --- | --- |
| `[` | `&#91;` |
| `]` | `&#93;` |
| `,` | `&#44;` |
| `+` | `&#43;` |
| `=` | `&#61;` |
| نویسه | شکل کدگذاری‌شده |
| --- | --- |
| `[` | `&#91;` |
| `]` | `&#93;` |
| `,` | `&#44;` |
| `+` | `&#43;` |
| `=` | `&#61;` |

### Scope and limitations
### دامنه و محدودیت‌ها

* Manual custom codes can be injected in **any JCB code area** and even **inside other custom codes**.
* کدهای سفارشی دستی را می‌توان در **هر بخش کد JCB** و حتی **داخل کدهای سفارشی دیگر** تزریق کرد.
* They **cannot** be used in their own definition or within **Hash automation** code blocks.
* از آن‌ها **نمی‌توان** در تعریف خودشان یا در بلوک‌های کد **Hash automation** استفاده کرد.
* Argument placeholders are currently one-way; once compiled, the generated project no longer contains the `[[[argX]]]` markers. To update an argument-driven custom code, edit it in the **JCB UI** and recompile.
* جای‌نگهدارهای آرگومان در حال حاضر یک-طرفه; هستند، پس از کامپایل پروژهٔ تولیدشده دیگر حاوی نشانگرهای `[[[argX]]]` نیست. برای به‌روزرسانی یک کد سفارشی- مبتنی بر آرگومان، آن را در **رابط کاربری JCB** ویرایش کنید و دوباره کامپایل کنید.

For a video-led walkthrough of the interface, see [JCB Manual Custom Code](./JCB-manual-custom-code-implementation.md) and [Reuse Custom Code](./Reuse-Custom-Code.md).
برای آموزش ویدیویی- دربارهٔ رابط کاربری، به [راهنمای کد سفارشی JCB](./JCB-manual-custom-code-implementation.md) و [استفادهٔ مجدد از کد سفارشی](./Reuse-Custom-Code.md). مراجعه کنید

---

## 2. Persistent File Overrides with Hash Automation
## ۲. جایگزینی‌های پایدار فایل با خودکارسازی هش

When the component compiled by JCB lives on the same Joomla instance, you can inject or replace snippets directly inside the generated files. Wrap the target block with special comment tags and JCB will detect, store, and reapply the code on future compilations. Example PHP insert tag:
وقتی کامپوننتی که JCB کامپایل کرده روی همان نمونه جوملا قرار دارد، می‌توانید قطعه‌کدها را مستقیماً در فایل‌های تولیدشده درج یا جایگزین کنید. بلوک هدف را با برچسب‌های نظر ویژه محصور کنید تا JCB کد را شناسایی،، ذخیره و در کامپایل‌های بعدی دوباره اعمال کند. نمونه برچسب درج PHP:

```php
/***[INSERT<>$$$$]***/
// your code
/***[/INSERT<>$$$$]***/
```

Behind the scenes JCB:
JCB در پشت صحنه:

1. Scans your installation for the tag pairs.
1. نصب شما را برای یافتن جفت‌برچسب‌ها اسکن می‌کند.
2. Extracts the content and saves it in the Custom Code UI.
2. محتوا را استخراج کرده و در رابط کاربری کد سفارشی ذخیره می‌کند.
3. Tracks the file path and the line number context.
3. مسیر فایل و زمینهٔ شمارهٔ خط را ردیابی می‌کند.
4. Re-injects the code whenever you compile again.
4. در هر بار کامپایل مجدد- کد را دوباره درج می‌کند.

Insert/replace automation currently supports **PHP** and **HTML** contexts. If the original location becomes ambiguous, JCB comments out the block, warns you during compilation, and preserves the code so that you can re-home it manually.
اتوماسیون درج/جایگزینی در حال حاضر از زمینه‌های **PHP** و **HTML** پشتیبانی می‌کند. اگر مکان اصلی مبهم شود، JCB بلوک را به‌صورت توضیح درمی‌آورد، هنگام کامپایل به شما هشدار می‌دهد، و کد را حفظ می‌کند تا بتوانید آن را به‌صورت دستی دوباره- در جای مناسب قرار دهید.

Refer to [Automatic Import of Custom Code During Compilation](./Automatic-import-of-custom-code-during-compilation-in-JCB.md) for the full lifecycle, including how hashes are calculated and how to re-trigger updates.
برای چرخهٔ کامل به [Automatic Import of Custom Code During Compilation](./Automatic-import-of-custom-code-during-compilation-in-JCB.md) مراجعه کنید، از جمله نحوهٔ محاسبهٔ هش‌ها و نحوهٔ راه‌اندازی دوبارهٔ به‌روزرسانی‌ها-.

---

## 3. Reverse Engineering Language Strings
## ۳. مهندسی معکوس رشته‌های زبان

When automated imports capture code such as `Text::_('COM_EXAMPLE_LABEL')`, JCB automatically translates the constant back to its human-readable text before displaying it in the editor. This makes it easier to maintain your language strings alongside the code snippets that use them.
وقتی واردسازی‌های خودکار کدی مانند `Text::_('COM_EXAMPLE_LABEL')`، را ثبت می‌کنند JCB پیش از نمایش ثابت در ویرایشگر آن را به متن خوانای انسانی- خودکار ترجمه می‌کند. این کار نگه‌داری رشته‌های زبانی را در کنار قطعه‌کدهایی که از آن‌ها استفاده می‌کنند آسان‌تر می‌کند.

---

## 4. Version Control, Forking, and Collaboration
## ۴. کنترل نسخه، انشعاب‌گیری، و همکاری

Custom Codes adopt the same Git-friendly workflow that other JCB entities use:
کدهای سفارشی همان گردش‌کار سازگار با Git- را به‌کار می‌گیرند که دیگر موجودیت‌های JCB از آن استفاده می‌کنند:

* **Init** – Import the custom code records from a repository.
* **Init** – رکوردهای کد سفارشی را از یک مخزن وارد کنید.
* **Reset** – Overwrite the local definition with the repository version.
* **Reset** – تعریف محلی را با نسخهٔ مخزن بازنویسی کنید.
* **Push** – Publish updates when you have write access.
* **Push** – در صورت داشتن دسترسی نوشتن به‌روزرسانی‌ها را منتشر کنید.
* **Fork** – Maintain a personal or team-specific variant while upstream keeps evolving.
* **انشعاب** – گونه‌ای شخصی یا مخصوص تیم- را نگهداری کنید درحالی‌که نسخهٔ بالادستی به تکامل خود ادامه می‌دهد.

This modular approach encourages teams to share curated sets of reusable snippets and automation rules across multiple projects.
این رویکرد ماژولار تیم‌ها را تشویق می‌کند تا مجموعه‌های گزینش‌شده‌ای از قطعه‌کدهای قابل‌استفادهٔ مجدد و قواعد خودکارسازی را در چندین پروژه به اشتراک بگذارند.

---

## 5. Where to go next
## ۵. در ادامه به کجا بروید

* [TIPS: Custom Code](https://git.vdm.dev/joomla/Component-Builder/wiki/TIPS:-Custom-Code) for the tag syntax reference and edge cases.
* [TIPS: Custom Code](https://git.vdm.dev/joomla/Component-Builder/wiki/TIPS:-Custom-Code) برای مرجع نحو برچسب‌ها و موارد خاص.
* [Reuse Custom Code](./Reuse-Custom-Code.md) to see practical helper patterns.
* [Reuse Custom Code](./Reuse-Custom-Code.md) برای مشاهدهٔ الگوهای کاربردی هلپر.
* [Automatic Import of Custom Code During Compilation](./Automatic-import-of-custom-code-during-compilation-in-JCB.md) for hash automation internals.
* [Automatic Import of Custom Code During Compilation](./Automatic-import-of-custom-code-during-compilation-in-JCB.md) برای آشنایی با جزئیات داخلی خودکارسازی هش.

Use these guides together to design a workflow that blends reusable snippets and on-disk overrides without losing work between compilations.
از این راهنماها در کنار هم استفاده کنید تا گردش‌کاری طراحی کنید که قطعه‌کدهای قابل‌بازتولید و بازنویسی‌های روی دیسک را- با هم ترکیب کند بی‌آنکه کارتان بین کامپایل‌ها از دست برود.
