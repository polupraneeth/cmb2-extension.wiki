Here's the built-in fields you can include in your metabox.

Note that all the id fields should have proper prefixes. It's a good practice to create a unique prefix for your fields so you don't risk using the same id as another theme/plugin.

To see examples for how to define your prefixes, as well as examples of the field-types in use, please review the [example-functions.php](https://github.com/polupraneeth/cmb2-extension/blob/master/example-functions.php) file. There is always a chance that the documentation is not 100% up-to-date, so reviewing this file is recommended.

[![video overview of what you will get with the `example-functions.php` file](images/example-functions-screenshot.jpg)](https://www.youtube.com/watch?v=QP3N8_q75Ik)

## Types:
1. [`title`](#title) An arbitrary title field *
1. [`text`](#text)

#### More Info
* [Create your own field type](https://github.com/CMB2/CMB2/wiki/Adding-your-own-field-types)
* [Common field parameters shared by all fields](/CMB2/CMB2/wiki/Field-Parameters)

\* Not available as a repeatable field  
† Use `file_list` for repeatable
<br>
<br>
<br>

### `title`
____
A large title (useful for breaking up sections of fields in metabox). Example:
![Screenshot of title CMB field type](images/screenshot_title.jpg)

```php
$cmb->add_field( array(
	'name' => 'Test Title',
	'desc' => 'This is a title description',
	'type' => 'title',
	'id'   => 'wiki_test_title'
) );
```
##### CSS Field Class:
`cmb-type-title`
<br>
<br>
<br>

### `text`
____
Standard text field (large). Example:
![Screenshot of text CMB field type](images/screenshot_text.jpg)

```php
$cmb->add_field( array(
	'name'    => 'Test Text',
	'desc'    => 'field description (optional)',
	'default' => 'standard value (optional)',
	'id'      => 'wiki_test_text',
	'type'    => 'text',
) );
```

##### CSS Field Class:
`cmb-type-text`
<br>
<br>
<br>