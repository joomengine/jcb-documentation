# **Adding Templates and Layouts to a Site View**
# **افزودن قالب‌ها و لایه‌ها به یک ویوی سایت**

### Understanding the Relationship Between Templates and Layouts
### درک رابطه بین قالب‌ها و لایه‌ها

[00:00:00](https://www.youtube.com/watch?v=6VBbi3Rl2eY&list=PLQRGFI8XZ_wtGvPQZWBfDzzlERLQgpMRE&t=00h00m00s)
(*Click the timestamp to open the video in YouTube.*)
(*برای باز کردن ویدئو در YouTube روی زمان‌نما کلیک کنید.*)

After adding a **Dynamic Get** to a Site View, it's essential to understand how **templates** and **layouts** integrate with these views. Templates act as the high-level wrappers that orchestrate HTML, PHP, reusable layouts, and any custom code placeholders or frontend libraries you attach to the view. This section shows you where each piece of code resides, how Joomla loads it, and how JCB structures them during component compilation.
پس از افزودن یک **Dynamic Get** به ویوی سایت، درک این موضوع' ضروری است که **قالب‌ها** و **لایه‌ها** چگونه با این ویوها. یکپارچه می‌شوند قالب‌ها به‌عنوان پوشش‌های سطح-بالا عمل می‌کنند که HTML،، PHP، لایه‌های قابل‌استفادهٔ مجدد و هر پلیس هولدر کد سفارشی یا کتابخانهٔ فرانت‌اندی را که به ویو متصل می‌کنید هماهنگ می‌کنند. این بخش نشان می‌دهد هر بخش از کد کجا قرار دارد،، جوملا چگونه آن را بارگذاری می‌کند و JCB هنگام کامپایل کامپوننت چگونه آن‌ها را ساختاربندی می‌کند.

> **New to JCB Templates?** Think of them as modular view structures that can include other templates, call layouts, and even be synced from shared repositories. Mastering how they wrap your view logic will make the rest of this tutorial much easier to follow.
> **تازه با قالب‌های JCB آشنا شده‌اید?** آن‌ها را به‌عنوان ساختارهای ویوی ماژولاری در نظر بگیرید که می‌توانند قالب‌های دیگری را شامل شوند، لایه‌ها را فراخوانی کنند، و حتی از مخازن اشتراکی همگام‌سازی شوند. تسلط بر نحوهٔ پوشش‌دهی منطق ویوی شما توسط آن‌ها دنبال کردن بقیهٔ این آموزش را بسیار آسان‌تر می‌کند.

---

## **1. Exploring Templates in a Site View**
## **1. بررسی قالب‌ها در یک ویوی سایت**

### Example: *Preacher View*
### مثال: *ویوی واعظ*

[00:00:33](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h00m33s)

In the **Sermon Distributor** example (`/components/com_sermondistributor/views/preacher/tmpl/`), you will find multiple PHP files, such as:
در مثال **توزیع‌کنندهٔ موعظه** (`/components/com_sermondistributor/views/preacher/tmpl/`)، چندین فایل PHP پیدا می‌کنید، مانند:

```
default.php
default_preacherbox.php
default_preacherpanel.php
default_preachersmall.php
```

[00:00:58](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h00m58s)

Each of these is a **template**, and they are recognized as such because of how they are included within the default file.
هرکدام از این‌ها یک **قالب** هستند و به‌دلیل نحوهٔ گنجانده‌شدن در فایل پیش‌فرض، به‌عنوان قالب شناخته می‌شوند.

---

### **The Default File - The Site View Core**
### **فایل پیش‌فرض - هستهٔ ویوی سایت**

[00:01:18](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h01m18s)

The `default.php` file is the main file for the site view - essentially **the view's entry point**.
Inside this file, templates are loaded and rendered.
When you open the **Site View editor in JCB**, the code shown there corresponds directly to the contents of this default file.
فایل `default.php` فایل اصلی ویوی سایت است - در واقع **نقطهٔ ورود ویو' است**.
در این فایل، قالب‌ها بارگذاری و رندر می‌شوند.
وقتی **ویرایشگر ویوی سایت را در JCB باز می‌کنید**، کدی که در آنجا نمایش داده می‌شود مستقیماً با محتوای این فایل پیش‌فرض مطابقت دارد.

---

### **Locating Template Snippets in JCB**
### **یافتن قطعه‌کدهای قالب در JCB**

[00:01:50](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h01m50s)

At the bottom of a Site View in JCB, you'll find the **template snippet calls**, such as:
در پایین یک ویوی سایت در JCB، شما' فراخوانی‌های قطعه‌کد قالب** را پیدا می‌کنید**، مانند:

```php
$this->loadTemplate('preacherpanel');
```

[00:02:19](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h02m19s)

You may see template options like:
ممکن است گزینه‌های قالبی مانند این‌ها را ببینید:

```
preacher, grid, list, table, panel, box, small
```

These snippets reference the associated template files that JCB compiles into your component.
این قطعه‌کدها به فایل‌های قالب مرتبطی اشاره می‌کنند که JCB در کامپوننت شما کامپایل می‌کند.

---

### **Switching Between PHP and HTML in Templates**
### **جابجایی بین PHP و HTML در قالب‌ها**

[00:02:37](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h02m37s)

Templates can mix PHP and HTML. For example:
قالب‌ها می‌توانند PHP و HTML را با هم ترکیب کنند. برای مثال:

```php
<?php if ($this->preacher) : ?>
    <div class="uk-card uk-card-default">
        <?php echo $this->preacher->name; ?>
    </div>
<?php endif; ?>
```

[00:03:04](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h03m04s)

This structure allows you to alternate between PHP and HTML blocks as needed for clean UI design and logic separation.
این ساختار به شما امکان می‌دهد برای طراحی رابط کاربری تمیز و جداسازی منطق در صورت نیاز میان بلوک‌های PHP و HTML جابه‌جا شوید.

---

## **2. How JCB Integrates Templates into Site Views**
## **2. نحوهٔ ادغام قالب‌ها در ویوهای سایت توسط JCB**

[00:03:31](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h03m31s)

Inside the compiled component, open `default.php` to confirm template inclusion.
You'll notice the same PHP-to-HTML transitions reflected in the generated code.
در کامپوننت کامپایل‌شده، باز کنید `default.php` را تا گنجاندن قالب تأیید شود.
متوجه' خواهید شد که همان گذارهای PHP-به-HTML در کد تولیدشده منعکس شده‌اند.

[00:04:22](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h04m22s)

Templates have access to all **global fields and class methods** available in the default view.
For instance, both can access:
قالب‌ها به همهٔ **فیلدهای سراسری و متدهای کلاس** موجود در ویوی پیش‌فرض دسترسی دارند.
برای نمونه، هر دو می‌توانند به این موارد دسترسی داشته باشند:

```php
$this->preacher;
$this->params;
```

[00:05:07](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h05m07s)

When you place a snippet like `$this->loadTemplate('preacherpanel');` into the Site View code, JCB automatically links it to the corresponding template file under `tmpl/`.
That's how **templates become part of the Site View** during compilation.
وقتی قطعه‌کدی مانند `$this->loadTemplate('preacherpanel');` را در کد ویوی سایت قرار می‌دهید، JCB به‌طور خودکار آن را به فایل قالب متناظر در `tmpl/` پیوند می‌دهد.
به این ترتیب' **قالب‌ها هنگام کامپایل بخشی از ویوی سایت می‌شوند**.

---

## **3. Working With Layouts**
## **3. کار با لایه‌ها**

### **Quick Layout Example**
### **نمونهٔ سریع لایه**

[00:05:52](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h05m52s)

Layouts are used differently from templates. While templates structure a single view's display, **layouts** are reusable display parts that can be shared across multiple templates or views.
لایه‌ها متفاوت از قالب‌ها استفاده می‌شوند. درحالی‌که قالب‌ها ساختار نمایش یک ویو را مشخص می‌کنند'، **لایه‌ها** بخش‌های نمایشی قابل‌استفادهٔ مجددی هستند که می‌توان آن‌ها را در چندین قالب یا ویو به اشتراک گذاشت.

[00:06:53](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h06m53s)

In Joomla conventions:
در قراردادهای جوملا:

* **Templates** can include other **templates**,
* **قالب‌ها** می‌توانند **قالب‌های** دیگری را شامل شوند،
* **Layouts** can include other **layouts**,
* **لایه‌ها** می‌توانند شامل **لایه‌های** دیگر باشند،
* But templates cannot include layouts directly.
* اما قالب‌ها نمی‌توانند مستقیماً لایه‌ها را شامل شوند.

[00:07:44](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h07m44s)

These rules stem from how Joomla implements rendering, not limitations in JCB.
این قواعد از نحوهٔ پیاده‌سازی رندر در جوملا ناشی می‌شوند، نه از محدودیت‌های JCB.

> 📚 **Need the repository workflow?** Read the [JCB Layouts guide](./JCB-Layouts.md) to see how Init, Reset, Push, and Fork options keep these reusable files aligned with shared layout repositories.
> 📚 **به روند کار مخزن نیاز دارید?** راهنمای [JCB Layouts](./JCB-Layouts.md) را بخوانید تا ببینید گزینه‌های Init، Reset، Push، و Fork چگونه این فایل‌های قابل‌استفادهٔ مجدد را با مخازن لایهٔ مشترک هماهنگ نگه می‌دارند.

---

### **Passing Data into Layouts**
### **ارسال داده به لایه‌ها**

[00:08:02](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h08m02s)

Layouts do not automatically have access to the same `$this` scope as templates.
You must **pass variables manually** when rendering them:
لایه‌ها به‌طور خودکار به همان محدودهٔ `$this` قالب‌ها دسترسی ندارند.
هنگام رندرکردن آن‌ها باید **متغیرها را به‌صورت دستی ارسال کنید**:

```php
echo JLayoutHelper::render('my_layout', ['items' => $this->items]);
```

This allows precise control over what data each layout receives.
این کار امکان کنترل دقیق داده‌هایی را فراهم می‌کند که هر لایه دریافت می‌کند.

[00:08:53](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h08m53s)

Within JCB, when creating a layout, you can choose which **Dynamic Get dataset** is available. However, the layout itself won't affect the Site View's data model-it's purely for display.
در JCB، هنگام ایجاد یک لایه، می‌توانید انتخاب کنید که کدام مجموعه‌دادهٔ **Dynamic Get** در دسترس باشد. بااین‌حال، خود لایه بر مدل دادهٔ ویوی سایت' تأثیری نمی‌گذارد'- صرفاً برای نمایش است'.

---

### **Adding Layouts to the Component**
### **افزودن لایه‌ها به کامپوننت**

[00:09:51](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h09m51s)

When you include a layout snippet (for example, in the default Site View), JCB ensures the corresponding layout file is created in your component's `/layouts/` directory.
This allows that layout to be reused in other templates and views as needed.
وقتی یک قطعه‌کد لایه را( برای مثال، در ویوی پیش‌فرض سایت)، قرار می‌دهید JCB اطمینان حاصل می‌کند که فایل لایهٔ متناظر در پوشهٔ کامپوننت'تان `/layouts/` ایجاد شود.
این کار امکان استفادهٔ مجدد از آن لایه را در قالب‌ها و ویوهای دیگر در صورت نیاز فراهم می‌کند.

[00:10:19](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h10m19s)

> **Tip:** Layouts and templates function identically in **Custom Admin Views** within JCB.
> Both rely on snippets to include and render content modularly.
> **نکته:** لایه‌ها و قالب‌ها در **ویوهای ادمین سفارشی** در JCB عملکرد یکسانی دارند.
> هر دو برای گنجاندن و رندرکردن محتوا به‌صورت ماژولار به قطعه‌کدها متکی هستند.

---

## **4. Summary of Template and Layout Integration**
## **4. خلاصهٔ ادغام قالب و لایه**

[00:11:10](https://www.youtube.com/watch?v=6VBbi3Rl2eY&t=00h11m10s)

By combining templates and layouts effectively:
با ترکیب مؤثر قالب‌ها و لایه‌ها:

* You keep code modular and maintainable.
* کد را ماژولار و نگه‌داری آن را آسان می‌کنید.
* You can reuse common structures across multiple views.
* می‌توانید ساختارهای مشترک را در چندین ویو دوباره به‌کار ببرید.
* Component Builder automates their linking via snippets during compilation.
* کامپوننت بیلدر پیونددهی آن‌ها را از طریق قطعه‌کدها هنگام کامپایل خودکار می‌کند.

**Templates** form the visual skeleton of each view.
**Layouts** let you organize smaller code blocks for repeated use across your component.
**قالب‌ها** اسکلت بصری هر ویو را تشکیل می‌دهند.
**لایه‌ها** به شما امکان می‌دهند بلوک‌های کد کوچک‌تری را برای استفادهٔ مکرر در کامپوننت خود سازمان‌دهی کنید.

---

### **Key Takeaways**
### **نکات کلیدی**

* Templates reside in the `tmpl/` folder of each view and are added using `$this->loadTemplate('name');`.
* قالب‌ها در پوشهٔ `tmpl/` هر ویو قرار دارند و با استفاده از `$this->loadTemplate('name');` افزوده می‌شوند.
* Layouts are shared code pieces stored in `/layouts/`, added using `JLayoutHelper::render()`.
* لایه‌ها بخش‌های کد مشترکی هستند که در `/layouts/` ذخیره می‌شوند، و با استفاده از `JLayoutHelper::render()` افزوده می‌شوند.
* Templates have access to `$this` and all global view properties.
* قالب‌ها به `$this` و همهٔ ویژگی‌های سراسری ویو دسترسی دارند.
* Layouts require explicit variable passing.
* لایه‌ها به انتقال صریح متغیرها نیاز دارند.
* Joomla's conventions govern how templates and layouts can be nested.
* قراردادهای جوملا' نحوهٔ تودرتو شدن قالب‌ها و لایه‌ها را تعیین می‌کنند.
* The **Templates** tab in JCB lets you import, reset, or push these wrappers from template repositories so teams stay in sync.
* زبانهٔ **Templates** در JCB به شما امکان می‌دهد این پوشش‌ها را از مخازن قالب وارد کنید، بازنشانی کنید، یا ارسال کنید تا تیم‌ها هماهنگ بمانند.

When a shared Site View evolves, select it in JCB and choose **Reset** to sync the template, layout, and library references with the maintained version before recompiling. If your team needs a divergent long-term experience, fork the template repository, point JCB to your fork, and keep your custom code placeholders version-controlled alongside your layouts.
با تغییر یک ویوی سایت مشترک، آن را در JCB انتخاب کنید و برای همگام‌سازی قالب**Reset** را انتخاب کنید تا ارجاع‌های لایه، و کتابخانه با نسخهٔ نگهداری‌شده همگام شوند سپس دوباره کامپایل کنید،. اگر تیم شما به تجربه‌ای متفاوت در بلند-مدت نیاز دارد، مخزن قالب را فورک کنید، JCB را به فورک خود ارجاع دهید، و پلیس هولدرهای کد سفارشی خود را در کنار لایه‌ها تحت- کنترل نسخه نگه دارید.

---
