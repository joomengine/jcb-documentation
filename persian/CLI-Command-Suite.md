# CLI Command Suite
# مجموعه فرمان‌های CLI

> Source discussion: [CLI Command Suite · joomengine · Discussion #1013](https://github.com/orgs/joomengine/discussions/1013)
> بحث منبع: [مجموعه فرمان‌های CLI · joomengine · بحث #1013](https://github.com/orgs/joomengine/discussions/1013)

The Joomla Component Builder (JCB) CLI introduces a complete, production-grade command-line interface that lets you manage, synchronize, compile, install, and distribute JCB assets without using the GUI.
رابط خط فرمان جوملا کامپوننت بیلدر (JCB) قابلیت‌های کامل، در سطح- تولید را معرفی می‌کند که به شما امکان می‌دهد بدون استفاده از رابط گرافیکی دارایی‌های JCB را مدیریت کنید-، همگام‌سازی کنید،، کامپایل کنید، نصب کنید و توزیع کنید.

This CLI layer is not a wrapper or shortcut — it is a first-class interface to JCB’s internal systems and repositories.
این لایه CLI یک wrapper یا میانبر نیست— بلکه یک رابط درجه-یک برای سیستم‌ها و مخازن داخلی JCB’ است.

---

## Design goals of the JCB CLI
## اهداف طراحی CLI جوملا کامپوننت بیلدر

The CLI was designed to:
CLI برای این موارد طراحی شده است:

- Enable full automation of JCB workflows
- خودکارسازی کامل گردش‌کارهای JCB
- Support remote repositories as first-class citizens
- پشتیبانی از مخازن راه‌دور به‌عنوان شهروندان درجه‌-اول
- Allow headless usage (CI/CD, servers, containers)
- امکان استفادهٔ بدون رابط کاربری (CI/CD، سرورها، کانتینرها)
- Provide deterministic, scriptable behavior
- رفتاری قطعی و قابل‌اسکریپت‌نویسی ارائه دهید،
- Mirror (and in some cases extend) GUI functionality
- قابلیت‌های رابط کاربری گرافیکی را بازتاب دهید (و در برخی موارد گسترش دهید)
- Maintain explicit control (nothing happens implicitly)
- حفظ کنترل صریح (هیچ اتفاقی به‌طور ضمنی رخ نمی‌دهد)

---

## How to access the CLI
## نحوهٔ دسترسی به CLI

From your Joomla root directory:
از ریشهٔ جوملای خود:

```bash
php cli/joomla.php
```

This lists all available Joomla CLI commands, including the Component Builder command group.
این دستور همهٔ فرمان‌های CLI موجود جوملا، از جمله گروه فرمان Component Builder را فهرست می‌کند.

To see help for any command:
برای مشاهدهٔ راهنمای هر فرمان:

```bash
php cli/joomla.php <command> -h
```

---

## CLI command naming structure
## ساختار نام‌گذاری فرمان‌های CLI

All JCB CLI commands follow this structure:
همهٔ فرمان‌های CLI جوملا کامپوننت بیلدر از این ساختار پیروی می‌کنند:

```text
componentbuilder:<action>:<area>
```

### Actions
### اقدام‌ها

- `compile`
- `get`
- `init`
- `pull`
- `push`
- `reset`

### Areas
### حوزه‌ها

Areas represent JCB-managed entity types, such as:
ناحیه‌ها نشان‌دهندهٔ نوع موجودیت‌های مدیریت‌شدهٔ JCB-، مانند:

- `joomla_component`
- `joomla_module`
- `joomla_plugin`
- `power`
- `field`
- `fieldtype`
- `layout`
- `template`
- `snippet`
- `library`
- `repository`
- `admin_view`
- `site_view`
- `custom_code`
- `dynamic_get`
- `validation_rule`
- `class_extends`
- `class_method`
- `class_property`
- `placeholder`
- `joomla_power`
- …and others
- …و موارد دیگر

The behavior of an action is consistent across all areas — only the target entity changes.
رفتار یک action در همه بخش‌ها یکسان است — فقط موجودیت هدف تغییر می‌کند.

---

## The action model (how the CLI thinks)
## مدل action (CLI چگونه فکر می‌کند)

The CLI is intentionally action-driven, not state-driven.
CLI عمداً مبتنی بر اقدام- است، نه مبتنی بر وضعیت-.

Each action has a specific meaning.
هر action معنای مشخصی دارد.

---

## `get` – Synchronize existing items
## `get` – همگام‌سازی آیتم‌های موجود

### Purpose
### هدف

Synchronize items that already exist locally with their remote repositories.
همگام‌سازی آیتم‌هایی که از قبل به‌صورت محلی وجود دارند با مخازن راه دورشان.

### Command example
### نمونهٔ دستور

```bash
php cli/joomla.php componentbuilder:get:joomla_component
```

### What `get` does
### `get` چه کاری انجام می‌دهد

- Fetches updates from remote repositories
- به‌روزرسانی‌ها را از مخازن راه دور دریافت می‌کند
- Synchronizes metadata and content
- فراداده و محتوا را همگام‌سازی می‌کند
- Does not force overwrite
- بازنویسی اجباری انجام نمی‌دهد
- Does not initialize missing items
- آیتم‌های ناموجود را مقداردهی اولیه نمی‌کند

### Inputs
### ورودی‌ها

```text
--items / -i       CSV, newline-separated, or JSON list
--items-file       Path to file containing items
```

### Key behavior
### رفتار کلیدی

- Items do not have to be GUIDs
- آیتم‌ها لازم نیست GUID باشند
- Aliases may be resolved internally (when supported)
- ممکن است نام‌های مستعار به‌صورت داخلی حل شوند (در صورت پشتیبانی)
- Designed for safe synchronization
- برای همگام‌سازی ایمن طراحی شده است

### When to use `get`
### چه زمانی از `get` استفاده کنیم

- Updating existing local assets
- به‌روزرسانی دارایی‌های محلی موجود
- Keeping local state in sync
- همگام نگه‌داشتن وضعیت محلی
- Non-destructive refresh
- به‌روزرسانی غیر-مخرب

---

## `init` – Initialize from a remote repository
## `init` – مقداردهی اولیه از یک مخزن راه دور

### Purpose
### هدف

Initialize and synchronize items that do not yet exist locally.
مواردی را مقداردهی اولیه و همگام‌سازی می‌کند که هنوز به‌صورت محلی وجود ندارند.

### Command example
### نمونهٔ دستور

```bash
php cli/joomla.php componentbuilder:init:joomla_component
```

### What `init` does
### `init` چه کاری انجام می‌دهد

- Pulls items from a remote repository
- موارد را از یک مخزن راه دور دریافت می‌کند
- Creates local tracking state
- وضعیت ردیابی محلی ایجاد می‌کند
- Optionally overwrites existing items
- در صورت تمایل موارد موجود را بازنویسی می‌کند
- Can resolve aliases to GUIDs
- می‌تواند نام‌های مستعار را به GUIDها تبدیل کند

### Additional inputs
### ورودی‌های اضافی

```text
--repo / -r        Repository JSON object
--repo-file        Path to repository definition
--force / -f       Force overwrite
--resolve          Resolve non-GUID identifiers
```

### When to use `init`
### چه زمانی از `init` استفاده کنیم

- First-time setup
- نخستین-راه‌اندازی
- Cloning assets from another project
- کلون‌کردن دارایی‌ها از پروژه‌ای دیگر
- Bootstrapping a local environment
- راه‌اندازی یک محیط محلی

---

## `pull` – Force remote state locally
## `pull` – اعمال اجباری وضعیت راه دور به‌صورت محلی

### Purpose
### هدف

Forcefully synchronize local state from remote, overwriting local changes.
وضعیت محلی را با بازنویسی تغییرات محلی، به‌اجبار از راه دور همگام‌سازی می‌کند.

### Key characteristics
### ویژگی‌های کلیدی

- Destructive to local changes
- تغییرات محلی را از بین می‌برد
- Always favors remote source
- همیشه منبع راه دور را ترجیح می‌دهد
- Intended for recovery or enforcement
- برای بازیابی یا اعمال الزامات در نظر گرفته شده است

### When to use `pull`
### چه زمانی از `pull` استفاده کنیم

- Resetting local divergence
- بازنشانی واگرایی محلی
- Enforcing canonical remote state
- اعمال وضعیت مرجع راه دور
- CI environments
- محیط‌های CI

---

## `push` – Publish to a remote repository
## `push` – انتشار در یک مخزن راه دور

### Purpose
### هدف

Push local items and their dependencies to a remote package repository.
ارسال آیتم‌های محلی و وابستگی‌های آن‌ها به یک مخزن بستهٔ راه‌دور.

### Command example
### نمونهٔ دستور

```bash
php cli/joomla.php componentbuilder:push:joomla_component
```

### What `push` does
### `push` چه کاری انجام می‌دهد

- Uploads items to a repository
- آیتم‌ها را در یک مخزن بارگذاری می‌کند
- Automatically resolves dependencies
- وابستگی‌ها را به‌طور خودکار شناسایی می‌کند
- Blocks until operation completes
- تا تکمیل عملیات منتظر می‌ماند
- Requires valid GUIDs
- به GUIDهای معتبر نیاز دارد

### Important notes
### نکات مهم

- Dependencies are detected automatically
- وابستگی‌ها به‌طور خودکار شناسایی می‌شوند
- Partial pushes are not allowed
- ارسال جزئی مجاز نیست
- Intended for publishing and sharing
- برای انتشار و اشتراک‌گذاری در نظر گرفته شده است

---

## `reset` – Reset local tracking state
## `reset` – بازنشانی وضعیت رهگیری محلی

### Purpose
### هدف

Reset JCB’s internal tracking for specific items.
ردیابی داخلی JCB’ را برای موارد خاص بازنشانی کنید.

### What reset means
### معنای بازنشانی

- Clears local sync metadata
- فرادادهٔ همگام‌سازی محلی را پاک می‌کند
- Does not delete the item
- آیتم را حذف نمی‌کند
- Forces re-initialization on next `init`/`pull`
- در اجرای بعدی مقداردهی اولیهٔ مجدد را اجباری می‌کند-`init`/`pull`

### Safety guarantees
### تضمین‌های ایمنی

- Requires explicit item list
- به فهرست صریح آیتم‌ها نیاز دارد
- Will not run with empty input
- با ورودی خالی اجرا نمی‌شود
- Cannot be executed accidentally
- نمی‌توان آن را به‌طور تصادفی اجرا کرد

---

## Compiler command (most powerful command)
## دستور کامپایلر (قدرتمندترین دستور)

### Command
### دستور

```text
componentbuilder:compile:component
```

This command exposes the full JCB compiler through CLI.
این دستور کامپایلر کامل JCB را از طریق CLI در دسترس قرار می‌دهد.

### What the compiler CLI can do
### قابلیت‌های CLI کامپایلر

- Compile one or multiple components
- کامپایل یک یا چند کامپوننت
- Pull missing components automatically
- دریافت خودکار کامپوننت‌های مفقود
- Inject Powers
- تزریق Powerها
- Apply repository rules
- اعمال قوانین مخزن
- Minify output
- کمینه‌سازی خروجی
- Insert placeholders
- درج پلیس هولدرها
- Target multiple Joomla versions
- هدف‌گیری چندین نسخه جوملا
- Auto-install compiled extensions
- نصب خودکار افزونه‌های کامپایل‌شده-
- Integrate with backup and sales servers
- ادغام با سرورهای پشتیبان‌گیری و فروش

---

## Component selection
## انتخاب کامپوننت

At least one component input is required:
حداقل یک ورودی کامپوننت لازم است:

```text
--component / -c
--components
--components-file
```

All formats support:
همه قالب‌ها از موارد زیر پشتیبانی می‌کنند:

- CSV
- Newline-separated values
- مقادیر جداشده با-خط جدید
- JSON arrays
- آرایه‌های JSON
- `@/path/to/file` shorthand
- میان‌بر `@/path/to/file`

---

## Options bundle system
## سامانه بسته تنظیمات

The compiler supports an options bundle:
کامپایلر از یک بسته تنظیمات پشتیبانی می‌کند:

```text
--options / -o
```

This allows:
این امکان را فراهم می‌کند:

- JSON objects
- اشیای JSON
- External files
- فایل‌های خارجی
- Merged configuration
- پیکربندی ادغام‌شده
- CLI flags override file values
- پرچم‌های CLI بر مقادیر فایل اولویت دارند

This makes the compiler ideal for:
این ویژگی کامپایلر را برای موارد زیر ایده‌آل می‌کند:

- CI pipelines
- خطوط لوله CI
- Reproducible builds
- ساخت‌های تکرارپذیر
- Shared configuration
- پیکربندی مشترک

---

## Auto install (`-i`)
## نصب خودکار (`-i`)

```text
-i, --install
```

When enabled:
هنگامی که فعال باشد:

- Compiled extensions are automatically installed
- افزونه‌های کامپایل‌شده به‌طور خودکار نصب می‌شوند
- Works for Components, Modules, and Plugins
- برای کامپوننت‌ها، ماژول‌ها، و پلاگین‌ها کار می‌کند
- Requires a valid Joomla environment
- به یک محیط معتبر جوملا نیاز دارد

---

## Powers integration
## ادغام Powerها

```text
-p, --powers
--powers-repository
```

Controls:
کنترل می‌کند:

- Whether Powers are injected
- این‌که Powerها تزریق شوند یا خیر
- Whether Power repositories are synchronized
- این‌که مخازن Power همگام‌سازی شوند یا خیر
- Whether Power overrides are applied
- این‌که بازنویسی‌های Power اعمال شوند یا خیر

This directly integrates with the Power override system documented separately.
این قابلیت مستقیماً با سامانه بازنویسی Power که جداگانه مستند شده است ادغام می‌شود.

---

## Target Joomla version
## نسخه هدف جوملا

```text
-j, --joomla-version
```

Allowed values:
مقادیر مجاز:

- `3`
- `4`
- `5`
- `6`

This controls:
این موارد را کنترل می‌کند:

- Namespace structure
- ساختار فضای نام
- API compatibility
- سازگاری API
- Output behavior
- رفتار خروجی

---

## Environment variable support
## پشتیبانی از متغیرهای محیطی

Every major option supports environment variable fallbacks, including:
هر گزینه اصلی از مقادیر جایگزین متغیر محیطی پشتیبانی می‌کند، از جمله:

```text
JCB_COMPILE_COMPONENT
JCB_COMPILE_COMPONENTS
JCB_COMPILER_OPTIONS
JCB_COMPILE_INSTALL
JCB_JOOMLA_VERSION
JCB_POWERS
JCB_MINIFY
...
```

This allows:
این امکان را فراهم می‌کند:

- Headless execution
- اجرا بدون رابط کاربری
- Docker usage
- استفاده از Docker
- CI/CD integration
- ادغام CI/CD
- Secrets isolation
- جداسازی اسرار

---

## Verbosity and output control
## کنترل پرگویی و خروجی

```text
-v    Normal output
-vv   Verbose
-vvv  Debug
-q    Quiet
```

Output uses Symfony Console styles and respects ANSI settings.
خروجی از سبک‌های Symfony Console استفاده می‌کند و تنظیمات ANSI را رعایت می‌کند.

---

## How all areas fit together
## نحوه ادغام همه بخش‌ها

Every area (fields, layouts, powers, snippets, etc.) uses:
هر ناحیه (فیلدها، لایه‌ها، توان‌ها، قطعه‌کدها، و غیره.) از:

- The same action logic
- منطق اقدام یکسان
- The same input patterns
- الگوهای ورودی یکسان
- The same repository mechanics
- سازوکارهای مخزن یکسان

Once you understand one area, you understand them all.
وقتی یک بخش را درک کنید، همه آن‌ها را درک می‌کنید.

---

## Mental model summary
## خلاصه مدل ذهنی

Think of the JCB CLI as:
CLI جوملا کامپوننت بیلدر را این‌گونه در نظر بگیرید:

- A repository-aware asset manager
- یک مدیر دارایی آگاه از مخزن-
- A compiler frontend
- یک رابط کاربری فرانت‌اند کامپایلر
- A deployment tool
- یک ابزار استقرار
- A synchronization engine
- یک موتور همگام‌سازی

All driven by explicit commands, never by hidden state.
همه‌چیز با دستورهای صریح هدایت می‌شود، نه با وضعیت پنهان.

---

## Beta status & testing
## وضعیت بتا & آزمون

The CLI is currently Beta.
CLI در حال حاضر در مرحله بتا است.

Known focus areas:
حوزه‌های تمرکز شناخته‌شده:

- Memory usage in large projects
- استفاده از حافظه در پروژه‌های بزرگ
- Long-running compile jobs
- وظایف کامپایل در حال اجرا برای مدت طولانی-
- Edge-case dependency graphs
- گراف‌های وابستگی حالت-مرزی

This is why testing and feedback are essential.
به همین دلیل آزمایش و بازخورد ضروری هستند.

---

## Final notes
## نکات پایانی

This CLI is designed to scale:
این CLI برای مقیاس‌پذیری طراحی شده است:

- From solo developers
- از توسعه‌دهندگان مستقل
- To teams
- برای تیم‌ها
- To automated pipelines
- برای خط لوله‌های خودکار

If you prefer GUIs, you can keep using them.
If you prefer terminals, JCB is now fully at home there too.
اگر رابط‌های گرافیکی را ترجیح می‌دهید، می‌توانید همچنان از آن‌ها استفاده کنید.
اگر ترمینال‌ها را ترجیح می‌دهید، JCB اکنون کاملاً در آن محیط هم جای خودش را دارد.
