# JCB Layouts
# لایه‌های JCB

JCB Layouts are Joomla layout files you curate, version, and reuse through the Joomla Component Builder (JCB) interface. They let you share the same markup between multiple templates, admin views, and site views without repeating yourself.
لایه‌های JCB فایل‌های لایهٔ جوملا هستند که آن‌ها را گردآوری، نسخه‌بندی، و از طریق رابط جوملا کامپوننت بیلدر (JCB) دوباره استفاده می‌کنید. آن‌ها به شما امکان می‌دهند نشانه‌گذاری یکسانی را میان چندین قالب، ویوهای ادمین، و ویوهای سایت به اشتراک بگذارید بی‌آنکه چیزی را تکرار کنید.

> 📚 New to Joomla layout overrides? Start with [Layout Setup](./Layout-Setup.md) for a code-level walkthrough, then return here to master the repository workflow that keeps those overrides in sync across projects.
> 📚 اگر با بازنویسی‌های لایهٔ جوملا آشنایی ندارید? با [راه‌اندازی لایه](./Layout-Setup.md) برای راهنمایی در سطح کد- شروع کنید، سپس برای تسلط بر گردش‌کار مخزن که بازنویسی‌ها را در پروژه‌ها همگام نگه می‌دارد به اینجا بازگردید.

---

## What Are JCB Layouts?
## لایه‌های JCB چیستند?

JCB Layouts are **modular Joomla layout files** managed via the [JCB GUI](https://www.joomlacomponentbuilder.com).
They are equivalent to Joomla's native layout override files (`/layouts`) and follow the same design principles.
لایه‌های JCB فایل‌های لایهٔ ماژولار جوملا هستند که از طریق **رابط گرافیکی JCB** مدیریت می‌شوند [JCB GUI](https://www.joomlacomponentbuilder.com).
آن‌ها معادل فایل‌های بازنویسی لایهٔ بومی جوملا' هستند (`/layouts`) و از همان اصول طراحی پیروی می‌کنند.

With JCB Layouts, you can define reusable, customizable HTML+PHP views:
با لایه‌های JCB می‌توانید ویوهای HTML و PHP قابل‌استفادهٔ مجدد و قابل‌سفارشی‌سازی تعریف کنید،،+:

- Rendered from anywhere in your component (administrator or site)
- از هر جای کامپوننت شما (ادمین یا سایت) رندر می‌شوند
- Encapsulated in clean, template-driven blocks
- در بلوک‌های مبتنی‌بر قالب،- تمیز کپسوله شده
- Fully namespace-aware and overridable like native Joomla layouts
- کاملاً آگاه از فضای نام- و مانند لایه‌های بومی جوملا قابل بازنویسی

This lets your components stay **cleaner, more maintainable, and DRY** (Don't Repeat Yourself).
این کار باعث می‌شود کامپوننت‌های شما **تمیزتر، و نگه‌داری‌پذیرتر، و DRY** باشند (Don't Repeat Yourself).

---

## Why Use Layouts in JCB?
## چرا در JCB از لایه‌ها استفاده کنیم?

JCB Layouts help you:
لایه‌های JCB به شما کمک می‌کنند:

- Extract reusable markup from views, fields, and modules
- نشانه‌گذاری‌های قابل استفادهٔ مجدد را از ویوها،، فیلدها و ماژول‌ها استخراج کنید
- Maintain structural consistency across your component
- یکپارچگی ساختاری را در سراسر کامپوننت خود حفظ کنید
- Simplify changes by editing one file instead of many
- با ویرایش یک فایل به‌جای چندین فایل تغییرات را ساده کنید
- Allow for override support via Joomla templates
- امکان پشتیبانی از بازنویسی از طریق قالب‌های جوملا را فراهم کنید

They are ideal for:
این موارد برای : ایده‌آل هستند

- Form row rendering
- رندر کردن ردیف فرم
- Repeated output (like items in a loop)
- خروجی تکرارشونده (مانند آیتم‌ها در یک حلقه)
- Conditionals and dynamic display logic
- شرط‌ها و منطق نمایش پویا

Pair these benefits with the [Adding Templates and Layouts to a Site View](./Adding-Templates-and-Layouts-to-a-Site-View.md) tutorial to see how templates, layouts, and Dynamic Gets weave together at runtime.
این مزایا را با آموزش [افزودن قالب‌ها و لایه‌ها به ویوی سایت](./Adding-Templates-and-Layouts-to-a-Site-View.md) همراه کنید تا ببینید قالب‌ها، لایه‌ها، و Dynamic Getها در زمان اجرا چگونه با هم کار می‌کنند.

---

## How Do You Manage Layouts in JCB?
## چگونه لایه‌ها را در JCB مدیریت می‌کنید?

All layouts are version-controlled and managed inside JCB's GUI under the **Layouts** tab. The workflow mirrors other repository-backed assets in JCB:
همهٔ لایه‌ها نسخه-بندی و در رابط گرافیکی JCB' در زبانهٔ **Layouts** مدیریت می‌شوند. روند کار مانند سایر دارایی‌های متکی به مخزن- در JCB: است

1. Click **Init** inside the Layouts area to connect the project to a layout repository.
1. برای اتصال پروژه به یک مخزن لایه در بخش لایه‌ها روی **Init** کلیک کنید.
2. Choose which repository to load layouts from (official collections, a team fork, or your personal store).
2. مخزنی را که می‌خواهید لایه‌ها را از آن بارگیری کنید انتخاب کنید (مجموعه‌های رسمی،، یک فورک تیمی یا مخزن شخصی خودتان).
3. Select the specific layout(s) you want to import.
3. لایهٔ مشخصی را( که می‌خواهید وارد کنید) انتخاب کنید.
4. Compile or preview your component—the layout is now available anywhere you call `JLayoutHelper::render()`.
4. کامپوننت خود را کامپایل یا پیش‌نمایش کنید—اکنون لایه در هر جایی که `JLayoutHelper::render()` را فراخوانی کنید در دسترس است.

Once imported you can:
پس از وارد کردن می‌توانید:

- **Reset** a layout to sync with the upstream version.
- **Reset** یک لایه را با نسخهٔ بالادستی همگام کنید.
- **Push** your custom layouts if you have write access to the repository.
- **Push** لایه‌های سفارشی خود را اگر دسترسی نوشتن به مخزن دارید ارسال کنید.
- **Fork** the repository to manage your own layout collection without losing upstream improvements.
- **Fork** مخزن را فورک کنید تا مجموعهٔ لایه‌های خود را بدون ازدست‌دادن بهبودهای بالادستی مدیریت کنید.

This gives you a structured way to integrate upstream updates while preserving your project's customisations.
این به شما روشی ساختاریافته می‌دهد تا به‌روزرسانی‌های بالادستی را یکپارچه کنید و در عین حال سفارشی‌سازی‌های پروژه‌تان را حفظ کنید'.

> 🛠️ **Tip:** Treat the Layouts tab like source control. Reset before compiling to catch new upstream changes, and push once your updates are tested. For team projects, document which repository branch a layout points to so collaborators stay aligned.
> 🛠️ **نکته:** با زبانه لایه‌ها مانند کنترل سورس رفتار کنید. پیش از کامپایل، بازنشانی کنید تا تغییرات جدید بالادستی را شناسایی کنید و پس از آزمایش به‌روزرسانی‌ها آن‌ها را پوش کنید. برای پروژه‌های تیمی، مستند کنید که هر لایه به کدام شاخه مخزن اشاره می‌کند تا همکاران هماهنگ بمانند.

---

## Using Layouts During Development
## استفاده از لایه‌ها هنگام توسعه

- Reference layouts from templates, admin views, or helper code using `JLayoutHelper::render('namespace.layout', $displayData)`.
- از لایه‌ها در قالب‌ها، ویوهای ادمین، یا کد هلپر با استفاده از `JLayoutHelper::render('namespace.layout', $displayData)` ارجاع دهید.
- Pass only the data the layout needs; `$displayData` is your contract between the caller and the layout file.
- فقط داده‌هایی را ارسال کنید که لایه به آن‌ها نیاز دارد; `$displayData` قرارداد شما بین فراخواننده و فایل لایه است.
- Chain layouts when you need subcomponents. Nested calls keep complex markup readable while still respecting Joomla's override hierarchy.
- وقتی به زیرکامپوننت‌ها نیاز دارید لایه‌ها را زنجیره کنید. فراخوانی‌های تو‌در‌تو نشانه‌گذاری پیچیده را خوانا نگه می‌دارند و در عین حال سلسله‌مراتب بازنویسی جوملا را رعایت می‌کنند'.
- Rely on Joomla's override directory structure (`templates/<template>/html/layouts/`) when you want site builders to customise your output without editing the component.
- وقتی می‌خواهید سازندگان سایت بدون ویرایش کامپوننت خروجی شما را سفارشی‌سازی کنند به ساختار پوشه بازنویسی جوملا تکیه کنید '(`templates/<template>/html/layouts/`).

If you are building new site views, combine this guide with the revised [Site View architecture overview](./Adding-Site-Views-to-a-Component.md). The interplay between Dynamic Gets, templates, layouts, and custom code placeholders is what keeps large components maintainable.
اگر در حال ساخت ویوهای سایت جدید هستید، این راهنما را با مرور معماری بازنگری‌شده [ویوی سایت](./Adding-Site-Views-to-a-Component.md). ترکیب کنید تعامل میان Dynamic Getها، قالب‌ها، لایه‌ها، و پلیس هولدرهای کد سفارشی است که نگهداشت‌پذیری کامپوننت‌های بزرگ را ممکن می‌کند.

---

## Index of JCB Layouts
## نمایه لایه‌های JCB

When you import layouts from a repository, JCB records them in the Layouts tab. Use this space to keep a quick reference of what each layout is intended to render and where it originates. Example structure:
وقتی لایه‌ها را از یک مخزن وارد می‌کنید، JCB آن‌ها را در زبانه لایه‌ها ثبت می‌کند. از این فضا برای نگهداری مرجعی سریع درباره آنچه هر لایه قرار است نمایش دهد و منشأ آن استفاده کنید. نمونه ساختار:

| Layout key | Purpose | Upstream repository |
| --- | --- | --- |
| `sermonlist.item` | Sermon list card markup shared by Preacher, Series, and Category views | `vdm-io/layouts-sermons` |
| `forms.fieldset.row` | Renders Bootstrap fieldsets for admin edit views | `your-org/layouts-forms` |
| کلید لایه | کاربرد | مخزن بالادستی |
| --- | --- | --- |
| `sermonlist.item` | نشانه‌گذاری کارت فهرست موعظه که میان ویوهای واعظ، مجموعه، و دسته‌بندی مشترک است | `vdm-io/layouts-sermons` |
| `forms.fieldset.row` | مجموعه‌فیلدهای Bootstrap را برای ویوهای ویرایش ادمین نمایش می‌دهد | `your-org/layouts-forms` |

> ✏️ **Customise this table per project.** Recording layout scope next to the repository name makes it easier to decide when to reset, fork, or retire a layout as your component evolves.
> ✏️ **این جدول را برای هر پروژه سفارشی کنید.** ثبت محدوده هر لایه در کنار نام مخزن، تصمیم‌گیری درباره زمان بازنشانی، انشعاب یا کنار گذاشتن یک لایه را با تکامل کامپوننت آسان‌تر می‌کند.

For broader collaboration tips, revisit the [Proposed Collaborative Workflow in JCB](./Proposed-Collaborative-Workflow-in-JCB.md) article once your layout catalogue starts to grow.
برای نکته‌های گسترده‌تر درباره همکاری، وقتی فهرست لایه‌های شما شروع به رشد کرد دوباره به مقاله [گردش کار مشارکتی پیشنهادی در JCB](./Proposed-Collaborative-Workflow-in-JCB.md) مراجعه کنید.
