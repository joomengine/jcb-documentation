# Setup Local Development Environment with OctoJoom
# راه‌اندازی محیط توسعه محلی با OctoJoom

> **Video Reference:** [OctoJoom walk-through](https://www.youtube.com/watch?v=owpxKie0I7s)
> **Project Documentation:** [git.vdm.dev/octoleo/octojoom](https://git.vdm.dev/octoleo/octojoom)
> **مرجع ویدئویی:** [راهنمای گام‌به‌گام OctoJoom-](https://www.youtube.com/watch?v=owpxKie0I7s)
> **مستندات پروژه:** [git.vdm.dev/octoleo/octojoom](https://git.vdm.dev/octoleo/octojoom)

OctoJoom is a shell script that provisions Joomla! using the official Docker images, Traefik as the reverse proxy, and Docker Compose files that are generated for you. It replaces the legacy Bitnami-based approach with a repeatable, scalable workflow that mirrors how we build projects today. OctoJoom keeps every local site isolated while still letting you run many Joomla installations at once—perfect for working on multiple JCB projects.
OctoJoom یک اسکریپت شل است که جوملا! را با استفاده از ایمیج‌های رسمی Docker فراهم می‌کند،، Traefik را به‌عنوان پراکسی معکوس به کار می‌گیرد و فایل‌های Docker Compose را برای شما تولید می‌کند. این ابزار رویکرد قدیمی مبتنی بر Bitnami- را با یک گردش‌کار تکرارپذیر، و مقیاس‌پذیر جایگزین می‌کند که بازتاب‌دهندهٔ شیوهٔ امروزی ساخت پروژه‌های ماست. OctoJoom هر سایت محلی را ایزوله نگه می‌دارد و در عین حال به شما امکان می‌دهد چندین نصب جوملا را هم‌زمان اجرا کنید— برای کار روی چندین پروژهٔ JCB ایده‌آل است.

---

## 1. Why OctoJoom?
## ۱. چرا OctoJoom?

OctoJoom automates the routine chores of bootstrapping and maintaining your development stack:
OctoJoom کارهای معمول راه‌اندازی اولیه و نگهداری پشته توسعه‌تان را خودکار می‌کند:

* **Official Joomla containers** – each project runs on the images maintained by the Joomla team.
* **کانتینرهای رسمی جوملا** – هر پروژه با ایمیج‌هایی اجرا می‌شود که تیم جوملا نگهداری می‌کند.
* **Traefik-powered routing** – human-friendly domain names are mapped automatically to the right containers.
* **مسیریابی مبتنی بر -Traefik** – نام دامنه‌های خوانا برای انسان- به‌طور خودکار به کانتینرهای مناسب نگاشت می‌شوند.
* **Reusable environment variables** – OctoJoom writes `.env` files for Docker Compose and Traefik, prompting you only when values are missing.
* **متغیرهای محیطی قابل استفادهٔ مجدد** – OctoJoom فایل‌های `.env` را برای Docker Compose و Traefik می‌نویسد، و فقط در صورت نبود مقادیر از شما درخواست می‌کند.
* **Task-driven workflow** – commands such as `setup`, `enable`, `disable`, or `update` keep day-to-day operations simple.
* **گردش‌کار مبتنی بر وظیفه-** – دستورهایی مانند `setup`، `enable`، `disable`، یا `update` عملیات روزمره را ساده نگه می‌دارند--.
* **Multi-site friendly** – spin up and manage any number of Joomla projects on the same workstation without port conflicts.
* **چند-سایتی** – هر تعداد پروژه جوملا را روی یک ایستگاه کاری بدون تداخل پورت راه‌اندازی و مدیریت کنید.
* **Cross-platform** – works on Linux distributions and macOS. Windows users can run it in an Ubuntu (or similar) virtual machine.
* **چندسکویی-** – روی توزیع‌های Linux و macOS کار می‌کند. کاربران Windows می‌توانند آن را در یک ماشین مجازی Ubuntu (یا موارد مشابه) اجرا کنند.

> **Tip:** OctoJoom is linted with ShellCheck and designed for terminal use. If you omit CLI options, the script interactively gathers the required details.
> **نکته:** OctoJoom با ShellCheck بررسی می‌شود و برای استفاده در ترمینال طراحی شده است. اگر گزینه‌های CLI را وارد نکنید، اسکریپت جزئیات لازم را به‌صورت تعاملی دریافت می‌کند.

---

## 2. Prerequisites
## ۲. پیش‌نیازها

Make sure the following are available on your workstation before installing OctoJoom:
پیش از نصب OctoJoom مطمئن شوید موارد زیر در ایستگاه کاری‌تان در دسترس هستند:

1. **Operating system** – Ubuntu/Debian or macOS. (Use a Linux VM when developing from Windows.)
1. **سیستم‌عامل** – Ubuntu/Debian یا macOS. (اگر از ویندوز توسعه می‌دهید از یک ماشین مجازی لینوکس استفاده کنید.)
2. **Docker Engine and Docker Compose plugin** – install from your OS package manager or Docker's official instructions.
2. **Docker Engine و افزونه Docker Compose** – آن را از مدیر بسته سیستم‌عامل خود یا دستورالعمل‌های رسمی Docker' نصب کنید.
3. **Traefik requirements** – OctoJoom configures Traefik for you, but ensure port 80 (HTTP) is free. If another web server is running locally, stop it before you start OctoJoom-managed sites.
3. **پیش‌نیازهای Traefik** – OctoJoom، Traefik را برای شما پیکربندی می‌کند اما مطمئن شوید پورت 80 (HTTP) آزاد است. اگر سرور وب دیگری به‌صورت محلی در حال اجرا است، پیش از راه‌اندازی سایت‌های مدیریت‌شده با OctoJoom- آن را متوقف کنید.
4. **Hostname resolution** – add project domains to `/etc/hosts` (e.g., `127.0.0.1 jcb.test`) if you are not using a local DNS solution.
4. **تعیین نام میزبان** – دامنه‌های پروژه را به `/etc/hosts` (e.g.، `127.0.0.1 jcb.test`) اضافه کنید اگر از راهکار DNS محلی استفاده نمی‌کنید.

---

## 3. Install OctoJoom
## ۳. نصب OctoJoom

Install the script globally so you can run `octojoom` from any terminal:
اسکریپت را به‌صورت سراسری نصب کنید تا بتوانید `octojoom` را از هر ترمینالی اجرا کنید:

```bash
sudo curl -L "https://raw.githubusercontent.com/octoleo/octojoom/refs/heads/master/src/octojoom" -o /usr/local/bin/octojoom
sudo chmod +x /usr/local/bin/octojoom
```

Update later with:
برای به‌روزرسانی در آینده از این دستور استفاده کنید:

```bash
octojoom --update --access-token <your_git_vdm_access_token>
```

You can uninstall at any time:
می‌توانید در هر زمانی آن را حذف نصب کنید:

```bash
octojoom --uninstall
```

---

## 4. Explore the Help Menu
## ۴. مرور منوی راهنما

Run the help command to review all switches:
برای مرور همهٔ گزینه‌ها فرمان راهنما را اجرا کنید:

```bash
octojoom --help
```

Key options you will use frequently:
گزینه‌های کلیدی که مرتباً استفاده خواهید کرد:

* `--type` – specify what you are working with (`joomla` or `openssh`).
* `--type` – مشخص کنید روی چه چیزی کار می‌کنید (`joomla` یا `openssh`).
* `--task` – choose the action (`setup`, `enable`, `disable`, `update`, etc.).
* `--task` – کنش را انتخاب کنید (`setup`، `enable`، `disable`، `update`، و غیره.).
* `--domain` / `--sub-domain` – define the hostnames Traefik will route.
* `--domain` / `--sub-domain` – نام‌های میزبانی را تعیین کنید که Traefik مسیریابی خواهد کرد.
* `--key` – label used for Docker Compose project names.
* `--key` – برچسبی که برای نام‌های پروژهٔ Docker Compose استفاده می‌شود.
* `--env-key` – uppercase prefix used when OctoJoom writes environment variables.
* `--env-key` – پیشوندی با حروف بزرگ که هنگام نوشتن متغیرهای محیطی توسط OctoJoom استفاده می‌شود.
* `--joomla-version` – pick the Joomla tag to pull (defaults to the latest stable version if omitted).
* `--joomla-version` – برچسب جوملایی را که باید دریافت شود انتخاب کنید (اگر مشخص نشود آخرین نسخهٔ پایدار به‌طور پیش‌فرض انتخاب می‌شود).

If you skip a flag, OctoJoom asks for the value interactively and stores it in the relevant `.env` file so that future commands reuse it.
اگر پرچمی را نادیده بگیرید، OctoJoom مقدار را به‌صورت تعاملی از شما می‌پرسد و آن را در فایل `.env` مربوط ذخیره می‌کند تا فرمان‌های بعدی دوباره از آن استفاده کنند.

---

## 5. Create Your First Joomla Site
## ۵. نخستین سایت جوملای خود را ایجاد کنید

OctoJoom creates everything you need—Docker networks, Traefik configuration, environment files, and the Joomla container. Start with the `setup` task:
OctoJoom هرآنچه نیاز دارید ایجاد می‌کند— شبکه‌های Docker، پیکربندی Traefik، فایل‌های محیطی، و کانتینر جوملا. با وظیفه `setup` شروع کنید:

```bash
# Basic interactive setup
octojoom --type joomla --task setup
```

During the setup, provide the domain, sub-domain, key, and Joomla version. OctoJoom saves these details in `.env` files inside its project directory.
در طول راه‌اندازی، دامنه را ارائه کنید، زیردامنه- دامنه، کلید، و نسخه جوملا. OctoJoom این جزئیات را در فایل‌های `.env` داخل پوشه پروژه خود ذخیره می‌کند.

You can also supply the values in one command to avoid prompts:
همچنین می‌توانید مقادیر را در یک فرمان وارد کنید تا از نمایش پرسش‌ها جلوگیری شود:

```bash
octojoom --type joomla --task setup \
  --key "mysite" \
  --env-key "MYSITE" \
  --domain "example.local" \
  --sub-domain "jcb" \
  --joomla-version "5.1"
```

What happens next:
در ادامه چه رخ می‌دهد:

1. Docker Compose files are generated for Traefik and your Joomla container.
1. فایل‌های Docker Compose برای Traefik و کانتینر جوملای شما تولید می‌شوند.
2. OctoJoom ensures the Traefik proxy is running.
2. OctoJoom اطمینان حاصل می‌کند که پراکسی Traefik در حال اجراست.
3. A Joomla container is created with bind mounts for persistent storage.
3. یک کانتینر جوملا با اتصال‌های پوشه‌ای برای ذخیره‌سازی پایدار ایجاد می‌شود.
4. `.env` files are written (or updated) with the settings you supplied.
4. فایل‌های `.env` با تنظیماتی که وارد کرده‌اید نوشته (یا به‌روزرسانی) می‌شوند.

When the command finishes, open your browser to the chosen domain (for example, `http://jcb.example.local`). Complete Joomla's web installer if prompted, then log in to the administrator interface.
وقتی فرمان پایان یافت، مرورگرتان را به دامنه انتخاب‌شده باز کنید (برای مثال، `http://jcb.example.local`). نصب‌کننده وب جوملا را کامل کنید' اگر درخواست شد، سپس به رابط مدیریت وارد شوید.

---

## 6. Manage Multiple Sites
## ۶. مدیریت چندین سایت

Every site you create gets its own directory under the OctoJoom workspace. Traefik handles the routing, so each domain can be active simultaneously without clashing on ports. Useful commands include:
هر سایتی که ایجاد می‌کنید دایرکتوری مخصوص به خود را در فضای کاری OctoJoom دارد. Traefik مسیریابی را مدیریت می‌کند، بنابراین هر دامنه می‌تواند هم‌زمان فعال باشد بدون آنکه پورت‌ها با هم تداخل کنند. از جمله فرمان‌های مفید:

* **Enable a site**
* **فعال‌سازی یک سایت**
  ```bash
  octojoom --type joomla --task enable --container "jcb.example.local"
  ```
* **Disable a site**
* **غیرفعال‌سازی یک سایت**
  ```bash
  octojoom --type joomla --task disable --container "jcb.example.local"
  ```
* **Reconfigure a site** – rerun `--task setup` to adjust domain names or change Joomla versions. OctoJoom reuses existing data volumes unless you explicitly remove them.
* **پیکربندی مجدد یک سایت** – برای تنظیم نام‌های دامنه یا تغییر نسخه‌های جوملا `--task setup` را دوباره اجرا کنید. OctoJoom از حجم‌های دادهٔ موجود دوباره استفاده می‌کند مگر اینکه صریحاً آن‌ها را حذف کنید.

To check which containers are running, use Docker commands such as `docker ps` or read OctoJoom's status output after each task.
برای بررسی اینکه کدام کانتینرها در حال اجرا هستند، از فرمان‌های Docker مانند `docker ps` استفاده کنید یا خروجی وضعیت OctoJoom' را پس از هر وظیفه بخوانید.

---

## 7. Environment Files and Customisation
## ۷. فایل‌های محیط و سفارشی‌سازی

OctoJoom maintains several `.env` files (for example, one for Traefik and one per site). The script tells you where each file lives when it updates a value. You can open them in your editor to tweak advanced settings such as:
OctoJoom چندین فایل `.env` را نگه‌داری می‌کند (برای مثال، یکی برای Traefik و یکی برای هر سایت). هنگام به‌روزرسانی یک مقدار اسکریپت محل قرارگیری هر فایل را به شما اعلام می‌کند. می‌توانید آن‌ها را در ویرایشگر خود باز کنید تا تنظیمات پیشرفته‌ای مانند موارد زیر را تغییر دهید:

* Extra Traefik labels or middlewares.
* برچسب‌ها یا میان‌افزارهای اضافی Traefik.
* Custom Joomla admin email/password values.
* مقادیر سفارشی ایمیل/گذرواژهٔ ادمین جوملا.
* Additional Docker volumes for development tooling.
* حجم‌های Docker اضافی برای ابزارهای توسعه.

Because these files feed Docker Compose, any edits take effect the next time you enable the site.
ازآنجاکه این فایل‌ها ورودی Docker Compose هستند، هر تغییری در آن‌ها دفعهٔ بعد که سایت را فعال کنید اعمال می‌شود.

---

## 8. Install Joomla Component Builder (JCB)
## ۸. نصب جوملا کامپوننت بیلدر (JCB)

Once the Joomla container is online:
پس از آنلاین شدن کانتینر جوملا:

1. Visit the administrator area (e.g., `http://jcb.example.local/administrator`).
1. به بخش مدیریت مراجعه کنید (e.g.، `http://jcb.example.local/administrator`).
2. Navigate to **System → Install → Extensions**.
2. به **سیستم → نصب → افزونه‌ها** بروید.
3. Install Joomla Component Builder from your local package or the Joomla Extension Directory.
3. جوملا کامپوننت بیلدر را از بستهٔ محلی خود یا دایرکتوری افزونه‌های جوملا نصب کنید.
4. Import demo packages if needed and continue with your usual JCB workflow.
4. در صورت نیاز بسته‌های نمایشی را درون‌ریزی کنید و روند کاری معمول JCB خود را ادامه دهید.

All Joomla data lives inside the container's persistent volumes, so you can rebuild or upgrade the container without losing your work.
همه داده‌های جوملا در حجم‌های پایدار کانتینر' ذخیره می‌شوند، بنابراین می‌توانید کانتینر را بازسازی یا ارتقا دهید بی‌آنکه کارتان را از دست بدهید.

---

## 9. Updating and Maintaining Your Stack
## ۹. به‌روزرسانی و نگه‌داری پشتهٔ شما

* **Update OctoJoom itself:** `octojoom --update --access-token <token>`
* **به‌روزرسانی خود OctoJoom:** `octojoom --update --access-token <token>`
* **Pull newer Joomla images:** rerun `octojoom --type joomla --task setup --joomla-version <tag>` and OctoJoom will fetch the specified image.
* **دریافت ایمیج‌های جدیدتر جوملا:** `octojoom --type joomla --task setup --joomla-version <tag>` را دوباره اجرا کنید تا OctoJoom ایمیج مشخص‌شده را دریافت کند.
* **Remove a site:** disable it first, then delete the project's directory and associated Docker volumes if you no longer need the data.
* **حذف یک سایت:** ابتدا آن را غیرفعال کنید، سپس اگر دیگر به داده‌ها نیاز ندارید پوشه پروژه' و حجم‌های Docker مرتبط را حذف کنید.
* **Log files:** check the container logs with `docker compose logs` inside the site's directory when troubleshooting.
* **فایل‌های گزارش:** هنگام عیب‌یابی گزارش‌های کانتینر را با `docker compose logs` درون پوشه سایت' بررسی کنید.

---

## 10. Summary
## ۱۰. خلاصه

OctoJoom gives you a consistent, containerised workflow for local Joomla and JCB development:
OctoJoom، گردش‌کاری کانتینری یکپارچه برای توسعه محلی جوملا و JCB در اختیارتان می‌گذارد:

* Install the script once.
* اسکریپت را یک‌بار نصب کنید.
* Use `setup` to launch new projects in minutes.
* برای راه‌اندازی پروژه‌های جدید در چند دقیقه از `setup` استفاده کنید.
* Manage many sites simultaneously without conflicts.
* چندین سایت را هم‌زمان و بدون تداخل مدیریت کنید.
* Leverage Traefik for tidy, memorable domain names.
* از Traefik برای نام‌های دامنه مرتب، و به‌یادماندنی بهره بگیرید.

Switching from Bitnami to OctoJoom keeps your local environment aligned with modern Docker practices and the tooling we use internally.
انتقال از Bitnami به OctoJoom محیط محلی شما را با شیوه‌های مدرن Docker و ابزارهایی که در داخل استفاده می‌کنیم همسو نگه می‌دارد.
