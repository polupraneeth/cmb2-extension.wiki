Here's the built-in fields you can include in your metabox.

Note that all the id fields should have proper prefixes. It's a good practice to create a unique prefix for your fields so you don't risk using the same id as another theme/plugin.

To see examples for how to define your prefixes, as well as examples of the field-types in use, please review the [example-functions.php](https://github.com/polupraneeth/cmb2-extension/blob/master/example-functions.php) file. There is always a chance that the documentation is not 100% up-to-date, so reviewing this file is recommended.

[![video overview of what you will get with the `example-functions.php` file](images/example-functions-screenshot.jpg)](https://www.youtube.com/watch?v=QP3N8_q75Ik)

## Types:
1. [`content_wrap_style_editor`](#Content Wrap)
1. [`switch_button`](#Switch Button)

#### More Info
* [Create your own field type](https://github.com/CMB2/CMB2/wiki/Adding-your-own-field-types)
* [Common field parameters shared by all fields](/CMB2/CMB2/wiki/Field-Parameters)

\* Not available as a repeatable field  
† Use `file_list` for repeatable
<br>
<br>
<br>

### `content_wrap_style_editor`
____
Custom field for CMB2 to store a content wrap values (padding, margin or border width). Example:
![Screenshot of title CMB field type](images/fields/screenshot_content_wrap_style_editor.jpg)

```php
$cmb_ext_demo->add_field( array(
	'name'          => esc_html__( 'Content Wrap', 'cmb2-ext' ),
	'desc'          => esc_html__( 'Field description (optional)', 'cmb2-ext' ),
	'id'            => 'content_wrap',
	'type'          => 'content_wrap_style_editor',
	// Custom units (units by default are 'px', '%' and 'em'
	'units'     => array(
		'px' => 'px',
		'%' => '%',
	)
) );
```
##### CSS Field Class:
`cmb2-content-wrap`
<br>
<br>
<br>

### `switch_button`
____
Custom Switch Button. Example:
![Screenshot of text CMB field type](images/fields/screenshot_switch_button.jpg)

```php
$cmb_ext_demo->add_field( array(
    'name'             => esc_html__( 'Switch Button', 'cmb2-ext' ),
    'desc'             => esc_html__('Field description (optional)','cmb2-ext'),
    'id'               => 'switch_button',
    'type'	       => 'switch_button',
    'default'          => 'off' //If it's checked by default 
) );
```

##### CSS Field Class:
`cmb2-ext-switch`
<br>
<br>
<br>