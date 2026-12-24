Here are some 'tips' when using custom code. For a narrative overview of how manual placeholders and hash automation work together, read [JCB Custom Codes Overview](./JCB-Custom-Codes.md) before diving into the syntax tables below.
در اینجا چند 'نکته' برای استفاده از کد سفارشی آمده است. برای مروری روایی بر نحوهٔ همکاری پلیس هولدرهای دستی و خودکارسازی هش با یکدیگر، پیش از بررسی جدول‌های نحوی زیر [JCB Custom Codes Overview](./JCB-Custom-Codes.md را بخوانید).

# The custom PHP script placeholders
# پلیس هولدرهای اسکریپت PHP سفارشی

|USAGE|PHP START|PHP END
|کاربرد|شروع PHP|پایان PHP
|---|---|---|
|New<br/>Insert Code|`/***[INSERT<>$$$$]***/`|`/***[/INSERT<>$$$$]***/`|
|New<br/>Replace Code|`/***[REPLACE<>$$$$]***/`|`/***[/REPLACE<>$$$$]***/`|
||**WHEN JCB ADDS IT BACK AGAIN**|
|Existing<br/>Inserted Code|`/***[INSERTED$$$$]***//*23*/`|`/***[/INSERTED$$$$]***/`|
|Existing<br/>Replaced Code|`/***[REPLACED$$$$]***//*25*/`|`/***[/REPLACED$$$$]***/`|
||**CHANGING EXISTING CUSTOM CODE**|
|Update<br/>Inserted Code|`/***[INSERTED<>$$$$]***//*23*/`|`/***[/INSERTED<>$$$$]***/`|
|Update<br/>Replaced Code|`/***[REPLACED<>$$$$]***//*25*/`|`/***[/REPLACED<>$$$$]***/`|
|جدید<br/>درج کد|`/***[INSERT<>$$$$]***/`|`/***[/INSERT<>$$$$]***/`|
|جدید<br/>جایگزینی کد|`/***[REPLACE<>$$$$]***/`|`/***[/REPLACE<>$$$$]***/`|
||**وقتی JCB دوباره آن را اضافه می‌کند**|
|موجود<br/>کد درج‌شده|`/***[INSERTED$$$$]***//*23*/`|`/***[/INSERTED$$$$]***/`|
|موجود<br/>کد جایگزین‌شده|`/***[REPLACED$$$$]***//*25*/`|`/***[/REPLACED$$$$]***/`|
||**تغییر کد سفارشی موجود**|
|به‌روزرسانی<br/>کد درج‌شده|`/***[INSERTED<>$$$$]***//*23*/`|`/***[/INSERTED<>$$$$]***/`|
|به‌روزرسانی<br/>کد جایگزین‌شده|`/***[REPLACED<>$$$$]***//*25*/`|`/***[/REPLACED<>$$$$]***/`|

> "`/*23*/`" and "`/*25*/`" (or similar id numbers) are the ID of the code in the system don't change it!!!!
> "`/*23*/`" و "`/*25*/`" (یا شماره‌های شناسهٔ مشابه) شناسهٔ کد در سامانه هستند آن را تغییر ندهید'!!!!

# The custom HTML script placeholders
# پلیس هولدرهای اسکریپت HTML سفارشی

|USAGE|HTML START|HTML END
|کاربرد|شروع HTML|پایان HTML
|---|---|---|
|New<br/>Insert Code|`<!--[INSERT<>$$$$]-->`|`<!--[/INSERT<>$$$$]-->`|
|New<br/>Replace Code|`<!--[REPLACE<>$$$$]-->`|`<!--[/REPLACE<>$$$$]-->`|
||**WHEN JCB ADDS IT BACK AGAIN**|
|Existing<br/>Inserted Code|`<!--[INSERTED$$$$]--><!--23-->`|`<!--[/INSERTED$$$$]-->`|
|Existing<br/>Replaced Code|`<!--[REPLACED$$$$]--><!--25-->`|`<!--[/REPLACED$$$$]-->`|
||**CHANGING EXISTING CUSTOM CODE**|
|Update<br/>Inserted Code|`<!--[INSERTED<>$$$$]--><!--23-->`|`<!--[/INSERTED<>$$$$]-->`|
|Update<br/>Replaced Code|`<!--[REPLACED<>$$$$]--><!--25-->`|`<!--[/REPLACED<>$$$$]-->`|
||**وقتی JCB دوباره آن را اضافه می‌کند**|
|موجود<br/>کد درج‌شده|`<!--[INSERTED$$$$]--><!--23-->`|`<!--[/INSERTED$$$$]-->`|
|موجود<br/>کد جایگزین‌شده|`<!--[REPLACED$$$$]--><!--25-->`|`<!--[/REPLACED$$$$]-->`|
||**تغییر کد سفارشی موجود**|
|به‌روزرسانی<br/>کد درج‌شده|`<!--[INSERTED<>$$$$]--><!--23-->`|`<!--[/INSERTED<>$$$$]-->`|
|به‌روزرسانی<br/>کد جایگزین‌شده|`<!--[REPLACED<>$$$$]--><!--25-->`|`<!--[/REPLACED<>$$$$]-->`|

> "`<!--23-->`" and "`<!--25-->`" (or similar id numbers) are the ID of the code in the system don't change it!!!!

# Insert Examples (PHP)
# مثال‌های درج (PHP)

> placeholder must be on its own line!
> پلیس هولدر باید در خطی جداگانه باشد!

### New PHP Insert Code
### کد درج PHP جدید
```php {.line-numbers}
$bar = 'easy';
$foo = 'some code';
/***[INSERT<>$$$$]***/
$var = 4;
/***[/INSERT<>$$$$]***/
$more = 'more some code';
```

### Existing PHP Insert Code
### کد درج PHP موجود
```php {.line-numbers}
$bar = 'easy';
$foo = 'some code';
/***[INSERTED$$$$]***///*23*/
$var = 4;
/***[/INSERTED$$$$]***/
$more = 'more some code';
```

### Update PHP Insert Code
### کد درج PHP به‌روزرسانی‌شده
```php {.line-numbers}
$bar = 'easy';
$foo = 'some code';
/***[INSERTED<>$$$$]***///*23*/
$var = 4;
/***[/INSERTED<>$$$$]***/
$more = 'more some code';
```

# Replace Examples (PHP)
# مثال‌های جایگزینی (PHP)

> placeholder must be on its own line!
> پلیس هولدر باید در خطی جداگانه باشد!

### New PHP Replace Code
### کد جایگزینی PHP جدید
```php {.line-numbers}
$bar = 'easy';
/***[REPLACE<>$$$$]***/
$foo = 'some code changed';
/***[/REPLACE<>$$$$]***/
$more = 'more some code';
```

### Existing PHP Replace Code
### کد جایگزینی PHP موجود
```php {.line-numbers}
$bar = 'easy';
/***[REPLACED$$$$]***//*25*/
$foo = 'some code changed';
/***[/REPLACED$$$$]***/
$more = 'more some code';
```

### Update PHP Replace Code
### کد جایگزینی PHP به‌روزرسانی‌شده
```php {.line-numbers}
$bar = 'easy';
/***[REPLACED<>$$$$]***//*25*/
$foo = 'some code changed';
/***[/REPLACED<>$$$$]***/
$more = 'more some code';
```

# Insert Examples (HTML)
# مثال‌های درج (HTML)

> placeholder must be on its own line!
> پلیس هولدر باید در خطی جداگانه باشد!

### New HTML Insert Code
### کد درج HTML جدید
```html {.line-numbers}
<div class="easy">
<?php echo '<a href="'.$item->url.'" title="url" >'; ?>
<!--[INSERT<>$$$$]--><!--23-->
<?php echo '<a href="'.$item->new_url.'" title="new url" >'; ?>
<!--[/INSERT<>$$$$]-->
</div>
```

### Existing HTML Insert Code
### کد درج HTML موجود
```html {.line-numbers}
<div class="easy">
<?php echo '<a href="'.$item->url.'" title="url" >'; ?>
<!--[INSERTED$$$$]--><!--23-->
<?php echo '<a href="'.$item->new_url.'" title="new url" >'; ?>
<!--[/INSERTED$$$$]-->
</div>
```

### Update HTML Insert Code
### کد درج HTML به‌روزرسانی‌شده
```html {.line-numbers}
<div class="easy">
<?php echo '<a href="'.$item->url.'" title="url" >'; ?>
<!--[INSERTED<>$$$$]--><!--23-->
<?php echo '<a href="'.$item->new_url.'" title="new url" >'; ?>
<!--[/INSERTED<>$$$$]-->
</div>
```

# Replace Examples (HTML)
# مثال‌های جایگزینی (HTML)

> placeholder must be on its own line!
> پلیس هولدر باید در خطی جداگانه باشد!

### New HTML Replace Code
### کد جایگزینی HTML جدید
```html {.line-numbers}
<div class="easy">
<!--[REPLACE<>$$$$]-->
<?php echo '<a href="'.$item->url.'" title="updated url" >'; ?>
<!--[/REPLACE<>$$$$]-->
</div>
```

### Existing HTML Replaced Code
### کد جایگزین‌شده HTML موجود
```html {.line-numbers}
<div class="easy">
<!--[REPLACED$$$$]--><!--25-->
<?php echo '<a href="'.$item->url.'" title="updated url" >'; ?>
<!--[/REPLACED$$$$]-->
</div>
```

### Update HTML Replaced Code
### کد جایگزین‌شده HTML به‌روزرسانی‌شده
```html {.line-numbers}
<div class="easy">
<!--[REPLACED<>$$$$]--><!--25-->
<?php echo '<a href="'.$item->url.'" title="updated url" >'; ?>
<!--[/REPLACED<>$$$$]-->
</div>
```