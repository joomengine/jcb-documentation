# Power-Based Class Overriding & Source Injection in JCB
# بازنویسی کلاس مبتنی بر Power- تزریق سورس & در JCB

## Overview
## مرور

Joomla Component Builder (JCB) now allows **Powers** to place PHP classes directly into generated extension `src/` trees for:
جوملا کامپوننت بیلدر (JCB) اکنون به **Power**ها اجازه می‌دهد کلاس‌های PHP را مستقیماً در درخت‌های `src/` افزونه تولیدشده قرار دهند تا برای موارد زیر استفاده شوند:

- Components
- کامپوننت‌ها
- Modules
- ماژول‌ها
- Plugins
- پلاگین‌ها

This behaviour is deterministic and namespace-driven. JCB decides both the target path and whether the class should **override** an existing generated class or **inject** a new file based on the Power namespace you define.
این رفتار قطعی و مبتنی بر فضای نام- است. JCB هم مسیر مقصد را تعیین می‌کند و هم مشخص می‌کند که کلاس باید **بازنویسی** یک کلاس تولیدشده موجود باشد یا بر اساس فضای نام Power که تعریف می‌کنید **تزریق** یک فایل جدید انجام دهد.

---

## Core rule: namespace maps to destination
## قانون اصلی: فضای نام به مقصد نگاشت می‌شود

JCB resolves the Power namespace and uses it to determine:
JCB فضای نام Power را تشخیص می‌دهد و از آن برای تعیین موارد زیر استفاده می‌کند:

1. **Extension type + area** (Component/Module/Plugin and Administrator/Site)
1. **نوع افزونه + ناحیه** (کامپوننت/ماژول/پلاگین و ادمین/سایت)
2. **Path and class name** using dot notation
2. **مسیر و نام کلاس** با استفاده از نمادگذاری نقطه‌ای

If the resolved namespace + class name matches a generated class, the Power overrides that file. If it does not match an existing generated class, JCB adds a new file.
اگر فضای نام تشخیص‌داده‌شده + با نام کلاس یک کلاس تولیدشده مطابقت داشته باشد، Power آن فایل را بازنویسی می‌کند. اگر با هیچ کلاس تولیدشده موجودی مطابقت نداشته باشد، JCB فایل جدیدی اضافه می‌کند.

---

## Dynamic placeholders for reusable Powers
## پلیس‌هولدرهای پویا برای Powerهای قابل‌استفادهٔ مجدد

To make Powers reusable across projects, JCB supports placeholders in namespaces.
برای قابل‌استفادهٔ مجدد کردن Powerها در پروژه‌های مختلف، JCB از پلیس‌هولدرها در فضاهای نام پشتیبانی می‌کند.

### Available placeholders
### پلیس‌هولدرهای موجود

- `[[[NamespacePrefix]]]` -> the project's namespace prefix
- `[[[NamespacePrefix]]]` -> پیشوند فضای نام پروژه'
- `[[[ComponentNamespace]]]` -> the project's component namespace
- `[[[ComponentNamespace]]]` -> فضای نام کامپوننت پروژه'
- `[[[Componment]]]` -> the project's component name
- `[[[Componment]]]` -> نام کامپوننت پروژه'

> Keep the placeholder spelling exactly as shown above when using this feature.
> هنگام استفاده از این قابلیت املای پلیس‌هولدر را دقیقاً همان‌طور که در بالا آمده است حفظ کنید.

---

## Component examples
## نمونه‌های کامپوننت

### Override an existing generated component class
### بازنویسی یک کلاس کامپوننت تولیدشدهٔ موجود

Target generated class:
کلاس تولیدشدهٔ مقصد:

```text
src/Extension/ComponentbuilderComponent.php
```

Power namespace:
فضای نام Power:

```text
[[[NamespacePrefix]]]\Component\[[[ComponentNamespace]]]\Administrator\Extension.[[[Componment]]]Component
```

Result:
نتیجه:

- Placeholders are resolved.
- پلیس‌هولدرها جایگزین می‌شوند.
- Namespace maps to the generated class.
- فضای نام به کلاس تولیدشده نگاشت می‌شود.
- `ComponentbuilderComponent.php` is replaced by your Power class.
- `ComponentbuilderComponent.php` با کلاس Power شما جایگزین می‌شود.

### Inject a new class into administrator `src/`
### تزریق یک کلاس جدید به `src/` ادمین

Power namespace:
فضای نام Power:

```text
[[[NamespacePrefix]]]\Component\[[[ComponentNamespace]]]\Administrator\MyFolder.MyOwnClass
```

Resulting path:
مسیر نهایی:

```text
src/MyFolder/MyOwnClass.php
```

### Inject a new class into site `src/`
### تزریق یک کلاس جدید به `src/` سایت

Power namespace:
فضای نام Power:

```text
[[[NamespacePrefix]]]\Component\[[[ComponentNamespace]]]\Site\MyFolder.MyOwnClass
```

Resulting path:
مسیر نهایی:

```text
site/src/MyFolder/MyOwnClass.php
```

---

## Module examples
## نمونه‌های ماژول

### Override module dispatcher
### بازنویسی دیسپچر ماژول

Target generated class:
کلاس تولیدشدهٔ مقصد:

```text
src/Dispatcher/Dispatcher.php
```

Power namespace:
فضای نام Power:

```text
[[[NamespacePrefix]]]\Module\CPanelRedirect\Administrator\Dispatcher.Dispatcher
```

Result:
نتیجه:

- Generated module dispatcher is replaced.
- دیسپچر ماژول تولیدشده جایگزین می‌شود.
- Power class becomes the active dispatcher.
- کلاس Power به دیسپچر فعال تبدیل می‌شود.

### Inject a new class into module administrator `src/`
### تزریق یک کلاس جدید به `src/` ادمین ماژول

```text
[[[NamespacePrefix]]]\Module\CPanelRedirect\Administrator\MyFolder.MyOwnClass
```

-> `src/MyFolder/MyOwnClass.php`

### Inject a new class into module site `src/`
### تزریق یک کلاس جدید به `src/` سایت ماژول

```text
[[[NamespacePrefix]]]\Module\CPanelRedirect\Site\MyFolder.MyOwnClass
```

-> `site/src/MyFolder/MyOwnClass.php`

---

## Plugin examples
## نمونه‌های پلاگین

### Override an existing plugin class
### بازنویسی یک کلاس پلاگین موجود

Target generated class:
کلاس تولیدشدهٔ مقصد:

```text
src/Extension/ComponentbuilderPowersAutoloaderCompiler.php
```

Power namespace:
فضای نام Power:

```text
[[[NamespacePrefix]]]\Plugin\Extension\ComponentbuilderPowersAutoloaderCompiler\Extension.ComponentbuilderPowersAutoloaderCompiler
```

Result:
نتیجه:

- Generated plugin extension class is replaced.
- کلاس افزونهٔ پلاگین تولیدشده جایگزین می‌شود.
- Power class becomes the compiled class.
- کلاس Power به کلاس کامپایل‌شده تبدیل می‌شود.

### Inject a new class into plugin `src/`
### تزریق یک کلاس جدید به `src/` پلاگین

```text
[[[NamespacePrefix]]]\Plugin\Extension\ComponentbuilderPowersAutoloaderCompiler\MyFolder.MyOwnClass
```

-> `src/MyFolder/MyOwnClass.php`

---

## Dot notation mapping
## نگاشت نمادگذاری نقطه‌ای

Inside the final namespace segment, dot notation controls folders and class names.
در بخش پایانی فضای نام، نمادگذاری نقطه‌ای پوشه‌ها و نام کلاس‌ها را کنترل می‌کند.

Example:
نمونه:

```text
MyFolder.SubFolder.MyClass
```

Maps to:
نگاشت می‌شود به:

```text
MyFolder/SubFolder/MyClass.php
```

Rule:
قانون:

- Everything before the last dot becomes folders.
- هر چیزی پیش از آخرین نقطه به پوشه‌ها تبدیل می‌شود.
- Everything after the last dot becomes the class name.
- هر چیزی پس از آخرین نقطه به نام کلاس تبدیل می‌شود.

---

## Using injected/overridden classes in your project
## استفاده از کلاس‌های تزریق‌شده/بازنویسی‌شده در پروژه‌تان

Once JCB places the Power class in the correct `src/` location, you can use it as a normal extension class and reference it through your existing JPK/custom code workflows.
پس از آن‌که JCB کلاس Power را در مکان `src/` درست قرار داد، می‌توانید از آن مانند یک کلاس افزونه معمولی استفاده کنید و از طریق گردش‌کارهای JPK/کد سفارشی موجودتان به آن ارجاع دهید.

---

## Important trade-off
## موازنه مهم-

This is a deliberate advanced-control feature:
این یک قابلیت پیشرفته کنترل-عمدی است:

- If you override a generated class, you own that class implementation.
- اگر کلاسی تولیدشده را بازنویسی کنید، مسئولیت پیاده‌سازی آن کلاس با شماست.
- JCB will not regenerate that class unless the Power override is removed.
- JCB آن کلاس را دوباره تولید نمی‌کند مگر آن‌که بازنویسی Power حذف شود.

Use this when you need explicit architectural control and long-term, source-level customisation.
وقتی به کنترل معماری صریح و سفارشی‌سازی بلندمدت در سطح منبع نیاز دارید از این استفاده کنید-،-.

---

## Why this matters for Superpower Areas
## اهمیت این قابلیت برای بخش‌های Superpower

This capability turns JCB Superpower usage into a reliable source-injection system:
این قابلیت استفاده از JCB Superpower را به یک سامانه تزریق-منبع قابل‌اعتماد تبدیل می‌کند:

- deterministic class placement
- جای‌گذاری قطعی کلاس
- explicit override behaviour
- رفتار بازنویسی صریح
- portable namespace patterns using placeholders
- الگوهای فضای نام قابل‌انتقال با استفاده از پلیس هولدرها
- reusable advanced logic across multiple projects
- منطق پیشرفته قابل‌استفادهٔ مجدد در چندین پروژه

---

## Source discussion
## بحث منبع

This document was created from the feature discussion:
این سند بر اساس بحث قابلیت زیر تهیه شده است:

- <https://github.com/orgs/joomengine/discussions/1012>
