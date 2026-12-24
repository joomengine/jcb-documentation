# JCB Fields
# فیلدهای JCB

Joomla Component Builder (JCB) revolves around **fields**. They shape your database schema, drive the Joomla forms that administrators and site users interact with, and coordinate how information moves through every extension you compile. This chapter consolidates the latest guidance on how fields behave, where they are used, and how to keep them maintainable across projects.
جوملا کامپوننت بیلدر (JCB) حول **فیلدها**. می‌چرخد آن‌ها ساختار دیتابیس شما را شکل می‌دهند، فرم‌های جوملا را که ادمین‌ها و کاربران سایت با آن‌ها تعامل دارند به کار می‌اندازند، و هماهنگ می‌کنند که اطلاعات چگونه در هر افزونه‌ای که کامپایل می‌کنید جابه‌جا شود. این فصل تازه‌ترین راهنمایی‌ها را دربارهٔ نحوهٔ عملکرد فیلدها، محل استفاده از آن‌ها، و چگونگی حفظ قابلیت نگهداری آن‌ها در پروژه‌های مختلف گردآوری می‌کند.

---

## What Are Fields?
## فیلدها چیستند?

Fields are the **foundation** of every JCB project. Each field simultaneously describes your data and how JCB should render, validate, and persist it inside a compiled extension.
فیلدها **بنیاد** هر پروژهٔ JCB هستند. هر فیلد هم‌زمان داده‌های شما و نحوهٔ رندر، اعتبارسنجی، و ذخیرهٔ آن‌ها در افزونهٔ کامپایل‌شده را توصیف می‌کند.

A field definition is more than a label and input type. It controls the full lifecycle of a value:
تعریف فیلد چیزی بیش از یک برچسب و نوع ورودی است. این تعریف چرخهٔ عمر کامل یک مقدار را کنترل می‌کند:

- **Database structure** – Define the storage engine, type, length, defaults, nullability, unique constraints, and indexes that JCB should create when installing or upgrading your component.
- **ساختار دیتابیس** – موتور ذخیره‌سازی، نوع، طول، مقادیر پیش‌فرض، امکان تهی‌بودن، محدودیت‌های یکتا، و نمایه‌هایی را تعریف کنید که JCB هنگام نصب یا ارتقای کامپوننت شما باید ایجاد کند.
- **Rendering** – Bind the field to a field type so Joomla knows how to display it: classic inputs such as `text`, `list`, and `calendar`, but also richer experiences like subforms, modal selects, or toggle switches.
- **رندر** – فیلد را به یک نوع فیلد متصل کنید تا جوملا بداند چگونه آن را نمایش دهد: ورودی‌های معمولی مانند `text`، `list`، و `calendar`، و نیز تجربه‌های غنی‌تری مانند زیرفرم‌ها، انتخاب‌های مودال، یا کلیدهای تغییر وضعیت.
- **Validation & permissions** – Combine Joomla ACL checks, required flags, filters, and validation rules to decide who can interact with the value and which formats are accepted.
- **اعتبارسنجی & مجوزها** – بررسی‌های ACL جوملا، پرچم‌های الزامی، فیلترها، و قواعد اعتبارسنجی را ترکیب کنید تا مشخص شود چه کسی می‌تواند با مقدار تعامل داشته باشد و چه قالب‌هایی پذیرفته می‌شوند.
- **Model integration** – Extend saving and retrieval through custom PHP hooks (`onGet`, `onSave`, `onBeforeLoadForm`, etc.) without forking core files.
- **یکپارچه‌سازی مدل** – ذخیره‌سازی و بازیابی را از طریق هوک‌های PHP سفارشی گسترش دهید (`onGet`، `onSave`، `onBeforeLoadForm`، etc.) بدون ایجاد فورک از فایل‌های اصلی.
- **Presentation details** – Configure classes, HTML attributes, inline scripts, language strings, and layout overrides directly inside the field definition.
- **جزئیات ارائه** – کلاس‌ها، ویژگی‌های HTML، اسکریپت‌های درون‌خطی، رشته‌های زبانی، و بازنویسی‌های لایه را مستقیماً در تعریف فیلد پیکربندی کنید.

Because all of these decisions live in one record, the field becomes a single source of truth that JCB can reuse everywhere the data appears.
از آنجا که همهٔ این تصمیم‌ها در یک رکورد قرار دارند، فیلد به تنها منبع حقیقتی تبدیل می‌شود که JCB می‌تواند در هر جایی که داده ظاهر می‌شود دوباره از آن استفاده کند.

---

## Where Are Fields Used in JCB?
## فیلدها در JCB کجا استفاده می‌شوند?

Fields travel with the structures that consume them. Once defined, a field can be mapped to:
فیلدها همراه با ساختارهایی جابه‌جا می‌شوند که از آن‌ها استفاده می‌کنند. پس از تعریف، یک فیلد را می‌توان به موارد زیر نگاشت:

- ✅ **Admin views** – The edit and list views in Joomla's administrator interface.
- ✅ **ویوهای ادمین** – ویوهای ویرایش و فهرست در رابط مدیریتی جوملا'.
- ✅ **Site views** – Frontend forms and detail screens.
- ✅ **ویوهای سایت** – فرم‌های فرانت‌اند و صفحه‌های جزئیات.
- ✅ **Modules** – Configuration forms that power module positions.
- ✅ **ماژول‌ها** – فرم‌های پیکربندی که جایگاه‌های ماژول را راه‌اندازی می‌کنند.
- ✅ **Plugins** – Event-driven integrations that expose options in the plugin manager.
- ✅ **پلاگین‌ها** – یکپارچه‌سازی‌های رویدادمحور که گزینه‌هایی را در مدیر پلاگین ارائه می‌دهند-.
- ✅ **Component configurations** – Global settings available through Joomla's component options panel.
- ✅ **پیکربندی‌های کامپوننت** – تنظیمات سراسری که از طریق پنل گزینه‌های کامپوننت جوملا در دسترس هستند'.

JCB automatically assembles the appropriate XML, language strings, and PHP integrations for each context so you do not need to duplicate definitions manually.
JCB به‌طور خودکار XML، رشته‌های زبان و یکپارچه‌سازی‌های PHP مناسب هر زمینه را گردآوری می‌کند، بنابراین نیازی نیست تعریف‌ها را دستی تکرار کنید.

---

## What Can a Field Do?
## یک فیلد چه کاری می‌تواند انجام دهد?

A single field record in JCB can instruct the compiler to:
یک رکورد فیلد در JCB می‌تواند به کامپایلر دستور دهد که:

- Generate **database schema** definitions for installer SQL and incremental updates (`int`, `varchar`, `json`, custom types, nullable flags, indexes, etc.).
- تولید **تعریف‌های شِمای دیتابیس** برای SQL نصب‌کننده و به‌روزرسانی‌های افزایشی (`int`، `varchar`، `json`، نوع‌های سفارشی، پرچم‌های تهی‌پذیری، ایندکس‌ها، و غیره.).
- Enforce **permissions** by mapping fields to Joomla ACL groups or access checks.
- با نگاشت فیلدها به گروه‌های ACL جوملا یا بررسی‌های دسترسی **مجوزها** را اعمال کند.
- Adjust **rendering options** with HTML classes, layout overrides, conditional display logic, and JavaScript behaviors.
- تنظیم **گزینه‌های رندر** با کلاس‌های HTML، بازنویسی‌های لایه، منطق نمایش شرطی، و رفتارهای جاوااسکریپت.
- Hook into **model events** to transform data before save, after load, or while preparing the form.
- اتصال به **رویدادهای مدل** برای تبدیل داده‌ها پیش از ذخیره، پس از بارگذاری، یا هنگام آماده‌سازی فرم.
- Reference **field types** that bring advanced behaviors (Model Selects, Subforms, Toggle Switches, Encrypted Fields, and more).
- ارجاع به **نوع‌های فیلد** که رفتارهای پیشرفته‌ای ارائه می‌دهند (انتخاب‌گرهای مدل، زیر‌فرم‌ها، سوئیچ‌های تغییر وضعیت، فیلدهای رمزگذاری‌شده، و موارد بیشتر).

This centralisation makes field management efficient and highly reusable. Planning a component often starts by sketching the fields and their relationships—JCB then scaffolds the rest of the MVC structure around those decisions.
این متمرکزسازی مدیریت فیلدها را کارآمد و بسیار قابل‌استفادهٔ مجدد می‌کند. برنامه‌ریزی یک کامپوننت اغلب با ترسیم فیلدها و روابط آن‌ها آغاز می‌شود—سپس JCB بقیهٔ ساختار MVC را بر اساس این تصمیم‌ها ایجاد می‌کند.

---

## Reuse, Sharing, and Versioning
## استفادهٔ مجدد، اشتراک‌گذاری، و نسخه‌بندی

Fields are standalone entities. Define them once and map them into multiple admin views, modules, or plugins as needed. When you export or share a component, JCB packages every referenced field so collaborators receive the same structure and behavior.
فیلدها موجودیت‌هایی مستقل هستند. آن‌ها را یک‌بار تعریف کنید و در صورت نیاز به چندین ویوی ادمین، ماژول، یا پلاگین نگاشت کنید. هنگام خروجی گرفتن یا اشتراک‌گذاری یک کامپوننت، JCB تمام فیلدهای ارجاع‌شده را بسته‌بندی می‌کند تا همکاران همان ساختار و رفتار را دریافت کنند.

You control updates through JCB's repository-aware workflow:
شما به‌روزرسانی‌ها را از طریق گردش‌کار آگاه از مخزن JCB' کنترل می‌کنید-:

1. Use **Reset** in the JCB UI to sync a field with the canonical definition stored in this documentation repository.
1. برای همگام‌سازی یک فیلد با تعریف اصلی ذخیره‌شده در این مخزن مستندات در رابط کاربری JCB از **Reset** استفاده کنید.
2. **Fork** the repository if you need bespoke behavior, customise the field, and point JCB to your fork.
2. **انشعاب بگیرید** از مخزن، اگر به رفتاری اختصاصی نیاز دارید، فیلد را سفارشی کنید و JCB را به انشعاب خود ارجاع دهید.
3. Publish or import fields via repositories just like snippets and packages, ensuring teams stay aligned without emailing SQL dumps.
3. فیلدها را از طریق مخازن منتشر یا وارد کنید، درست مانند قطعه‌کدها و بسته‌ها تا تیم‌ها بدون ارسال فایل‌های SQL از طریق ایمیل هماهنگ بمانند.

Versioning in Git keeps a full history of how each field evolves, making audits or rollbacks straightforward.
نسخه‌بندی در Git تاریخچه‌ای کامل از چگونگی تکامل هر فیلد نگه می‌دارد، و ممیزی‌ها یا بازگردانی‌ها را ساده می‌کند.

---

## Field Workflow at a Glance
## مروری بر گردش‌کار فیلد

1. **Plan** – Identify the entities your component needs and capture their attributes as fields. Use [General Planning](./General-Planning.md) for guidance on mapping requirements to database tables.
1. **برنامه‌ریزی** – موجودیت‌های موردنیاز کامپوننت خود را مشخص کنید و ویژگی‌های آن‌ها را به‌صورت فیلد ثبت کنید. برای راهنمایی در نگاشت نیازمندی‌ها به جدول‌های دیتابیس از [برنامه‌ریزی عمومی](./General-Planning.md) استفاده کنید.
2. **Create** – Build the field in JCB, selecting the appropriate field type, database settings, validation, and presentation options. Refer to [Basic Fields](./Basic-Fields.md) for a step-by-step walkthrough.
2. **ایجاد** – فیلد را در جوملا کامپوننت بیلدر بسازید، و نوع فیلد مناسب را انتخاب کنید، تنظیمات دیتابیس، اعتبارسنجی، و گزینه‌های نمایش. برای یک راهنمای گام‌به‌گام به [فیلدهای پایه](./Basic-Fields.md) مراجعه کنید--.
3. **Map** – Attach the field to admin views, site views, modules, or plugins. [Admin Views](./Admin-Views.md) and [Adding Site Views](./Adding-Site-Views-to-a-Component.md) explain how these mappings affect generated MVC code.
3. **نگاشت کنید** – فیلد را به ویوهای ادمین، ویوهای سایت، ماژول‌ها، یا پلاگین‌ها وصل کنید. [ویوهای ادمین](./Admin-Views.md) و [افزودن ویوهای سایت](./Adding-Site-Views-to-a-Component.md) توضیح می‌دهند که این نگاشت‌ها چگونه بر کد MVC تولیدشده اثر می‌گذارند.
4. **Compile** – JCB generates Joomla-compliant XML definitions, models, controllers, and installer SQL based on your field configuration. Cross-check behavior using [Field Types](./Field-Types.md) and [Advanced Fields](./Advanced-Fields.md) as references.
4. **کامپایل** – JCB تعاریف XML سازگار با جوملا-، مدل‌ها،، کنترلرها و SQL نصب‌کننده را بر اساس پیکربندی فیلد شما تولید می‌کند. رفتار را با استفاده از ارجاع- به [انواع فیلد](./Field-Types.md) و [فیلدهای پیشرفته](./Advanced-Fields.md) بررسی متقابل کنید.
5. **Maintain** – When upstream improvements land, reset fields from the repository or merge updates from your fork. Recompile to propagate changes safely.
5. **نگهداری** – وقتی بهبودهای بالادستی ارائه شدند، فیلدها را از مخزن بازنشانی کنید یا به‌روزرسانی‌ها را از فورک خود ادغام کنید. برای انتشار ایمن تغییرات دوباره کامپایل کنید.

---

## Extending Field Behavior
## گسترش رفتار فیلد

Because fields sit at the intersection of database design and form rendering, they are the ideal place to centralise advanced logic:
از آنجا که فیلدها در نقطهٔ تلاقی طراحی دیتابیس و نمایش فرم قرار دارند، محل ایده‌آلی برای متمرکزسازی منطق پیشرفته هستند:

- **Custom PHP hooks** let you transform values, generate derived data, or call external services during save and load operations.
- **هوک‌های سفارشی PHP** به شما امکان می‌دهند مقادیر را تبدیل کنید، داده‌های مشتق‌شده تولید کنید یا هنگام عملیات ذخیره‌سازی و بارگذاری، سرویس‌های خارجی را فراخوانی کنید.
- **Styling hooks** inject CSS classes or inline attributes that align your component with site-wide design systems.
- **قلاب‌های استایل‌دهی** کلاس‌های CSS یا ویژگی‌های درون‌خطی را تزریق می‌کنند تا کامپوننت شما را با سیستم‌های طراحی سراسر-سایت. هماهنگ کنند
- **Scripting hooks** attach JavaScript behaviors, enabling progressive enhancement without editing compiled files.
- **هوک‌های اسکریپت‌نویسی** رفتارهای جاوااسکریپت را متصل می‌کنند و به شما امکان می‌دهند بدون ویرایش فایل‌های کامپایل‌شده، بهبود تدریجی را پیاده‌سازی کنید.
- **Dynamic defaults** can look up values from other tables or apply context-sensitive logic during form preparation.
- **مقادیر پیش‌فرض پویا** می‌توانند مقادیر را از جدول‌های دیگر بازیابی کنند یا هنگام آماده‌سازی فرم منطق حساس به-زمینه را اعمال کنند.

Use these capabilities judiciously so fields remain reusable. When you need a variation, create a new field or fork the repository entry rather than overloading a single definition with conditional code.
از این قابلیت‌ها سنجیده استفاده کنید تا فیلدها قابل‌استفادهٔ مجدد باقی بمانند. اگر به گونه‌ای متفاوت نیاز دارید، به‌جای افزودن کد شرطی بیش از حد به یک تعریف فیلد جدیدی ایجاد کنید یا ورودی مخزن را فورک کنید.

---

## Keep Exploring
## به کاوش ادامه دهید

Use this chapter as your orientation point and then dive deeper into specialised topics:
از این فصل به‌عنوان نقطهٔ راهنمای خود استفاده کنید و سپس به سراغ موضوعات تخصصی‌تر بروید:

- [Basic Fields](./Basic-Fields.md) – Create fundamental fields, configure storage, and inspect compiled output.
- [فیلدهای پایه](./Basic-Fields.md) – فیلدهای بنیادی ایجاد کنید، فضای ذخیره‌سازی را پیکربندی کنید، و خروجی کامپایل‌شده را بررسی کنید.
- [Advanced Fields](./Advanced-Fields.md) – Explore dynamic field relationships, repeatable structures, and custom scripting.
- [فیلدهای پیشرفته](./Advanced-Fields.md) – روابط پویای فیلدها، ساختارهای تکرارپذیر، و اسکریپت‌نویسی سفارشی را بررسی کنید.
- [Field Types](./Field-Types.md) – Understand the underlying Joomla field type architecture and repository workflow.
- [انواع فیلد](./Field-Types.md) – معماری زیربنایی انواع فیلد جوملا و گردش‌کار مخزن را درک کنید.
- [JCB Fields Type Extended](./JCB-Fields-Type-Extended.md) – Step through advanced examples of extending or overriding field types.
- [نوع فیلد توسعه‌یافتهٔ JCB](./JCB-Fields-Type-Extended.md) – نمونه‌های پیشرفتهٔ گسترش یا بازنویسی انواع فیلد را گام‌به‌گام دنبال کنید.
- [Default Database Values per Field Type](./Default-Database-Values-can-be-set-per-Field-Type.md) – Automate defaults based on field type definitions.
- [مقادیر پیش‌فرض دیتابیس بر اساس نوع فیلد](./Default-Database-Values-can-be-set-per-Field-Type.md) – تنظیم مقادیر پیش‌فرض را بر اساس تعریف‌های نوع فیلد خودکار کنید.

> **Reminder:** Fields define both structure and behavior — they are where your data comes alive.
> **یادآوری:** فیلدها هم ساختار و هم رفتار را تعریف می‌کنند — آن‌ها جایی هستند که داده‌های شما جان می‌گیرند.

---

## Index of Field Resources
## نمایهٔ منابع فیلد

| Topic | Why it matters | Key chapters |
| --- | --- | --- |
| Planning entities & schema | Translate requirements into tables, relationships, and reusable fields. | [General Planning](./General-Planning.md), [Admin Views](./Admin-Views.md) |
| Selecting field types | Pair fields with the correct rendering and storage behavior. | [Field Types](./Field-Types.md), [Basic Fields](./Basic-Fields.md) |
| Advanced behaviors | Add dynamic relationships, subforms, and interactive controls. | [Advanced Fields](./Advanced-Fields.md), [JCB Fields Type Extended](./JCB-Fields-Type-Extended.md) |
| Validation & automation | Reuse PHP hooks, default values, and ACL rules across views. | [Easy Validation Rules for Fields](./Easy-Validation-Rules-for-Fields-in-JCB.md), [Default Database Values per Field Type](./Default-Database-Values-can-be-set-per-Field-Type.md) |
| Sharing & versioning | Keep teams aligned by syncing reusable field libraries. | [Proposed Collaborative Workflow](./Proposed-Collaborative-Workflow-in-JCB.md), [How to Install JCB Packages](./How-to-install-jcb-packages.md) |
| موضوع | دلیل اهمیت | فصل‌های کلیدی |
| --- | --- | --- |
| برنامه‌ریزی موجودیت‌ها & شِما | نیازمندی‌ها را به جدول‌ها، روابط، و فیلدهای قابل استفادهٔ مجدد تبدیل کنید. | [برنامه‌ریزی عمومی](./General-Planning.md)، [ویوهای ادمین](./Admin-Views.md) |
| انتخاب نوع فیلد | فیلدها را با رفتار صحیح نمایش و ذخیره‌سازی هماهنگ کنید. | [انواع فیلد](./Field-Types.md)، [فیلدهای پایه](./Basic-Fields.md) |
| رفتارهای پیشرفته | روابط پویا، زیر‌فرم‌ها، و کنترل‌های تعاملی اضافه کنید. | [فیلدهای پیشرفته](./Advanced-Fields.md)، [گسترش انواع فیلد JCB](./JCB-Fields-Type-Extended.md) |
| اعتبارسنجی & خودکارسازی | قلاب‌های PHP، مقادیر پیش‌فرض، و قوانین ACL را در ویوها دوباره استفاده کنید. | [قوانین اعتبارسنجی آسان برای فیلدها](./Easy-Validation-Rules-for-Fields-in-JCB.md)، [مقادیر پیش‌فرض دیتابیس بر اساس نوع فیلد](./Default-Database-Values-can-be-set-per-Field-Type.md) |
| اشتراک‌گذاری & نسخه‌بندی | با همگام‌سازی کتابخانه‌های فیلد قابل استفادهٔ مجدد هماهنگی تیم‌ها را حفظ کنید. | [گردش‌کار مشارکتی پیشنهادی](./Proposed-Collaborative-Workflow-in-JCB.md)، [نحوهٔ نصب بسته‌های JCB](./How-to-install-jcb-packages.md) |

Return to this overview whenever you need to explain how fields underpin JCB or when onboarding teammates who are learning the workflow for the first time.
هر زمان که لازم بود توضیح دهید فیلدها چگونه زیربنای JCB را تشکیل می‌دهند یا هنگام آشنا کردن اعضای تیم با گردش‌کاری که برای نخستین‌بار می‌آموزند به این مرور بازگردید.
