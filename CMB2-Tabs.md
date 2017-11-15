This is for the CMB2 Tabs wiki example page and guide.

Note that all the id fields should have proper prefixes. It's a good practice to create a unique prefix for your fields so you don't risk using the same id as another theme/plugin.
## Types:
1. [`Setup`](#setup)
1. [`Field`](#field)

### `setup`
____
![Screenshot of title CMB tabs](https://github.com/stackadroit/cmb2-extensions/raw/master/cmb2-tabs/screenshots/metabox-horizontal.PNG)
##### tab_style 
There are 2 type of tab style vertical and horizontal (similar to what WooCommerce does)
`"tab_style"   => "default"`
`"tab_style"   => "classic"`

##### Label
Navigation label of tab.
`"label"  => "Contact"` 

##### icon 
The CMB2 Tabs supports all the icons from Dashicons (the default icon font for WordPress admin area) and can also add images as an Icon
`"icon"  => "dashicons-share"`

##### show_on_cb
It also support 'show_on_cb' cmb2 callback filter for conditional purpose.  
`"show_on_cb"  => "yourprefix_show_if_front_page"`

```php
// Classic CMB2 declaration
$cmb = new_cmb2_box( array(
	'id'           => 'prefix-metabox-id',
	'title'        => __( 'Post Info' ),
	'object_types' => array( 'post', ), // Post type
	'tabs'      => array(
		'contact' => array(
			'label' => __( 'Contact', 'cmb2' ),
			//'show_on_cb' => 'yourprefix_show_if_front_page',
		),
		'social'  => array(
			'label' => __( 'Social Media', 'cmb2' ),
			'icon'  => 'dashicons-share', // Dashicon
		),
	),
	'tab_style'   => 'default',
) );

```
### `field`
##### Add fields to tabs
have to add 'tab' and 'render_row_cb' to add the field into tab
```php
// Add new field
$cmb_demo->add_field( array(
	'name' => esc_html__( 'Test Text Medium', 'cmb2' ),
	'desc' => esc_html__( 'field description (optional)', 'cmb2' ),
	'id'   => $prefix . 'textmedium',
	'type' => 'text_medium',
	'tab'  => 'contact',
	'render_row_cb' => array( 'CMB2_Tabs', 'tabs_render_row_cb' ),
) );
```

##### Add Group Fields in tabs
```php
// Add new field
$cmb_demo->add_field( array(
        'id'          => 'wiki_test_repeat_group',
        'type'        => 'group',
        'description' => __( 'Generates reusable form entries', 'cmb2_tabs' ),
        'tab'  => 'note',
        'render_row_cb' => array('CMB2_Tabs', 'tabs_render_group_row_cb'),
        'options'     => array(
            'group_title'   => __( 'Entry {#}', 'cmb2_tabs' ), 
            'add_button'    => __( 'Add Another Entry', 'cmb2_tabs' ),
            'remove_button' => __( 'Remove Entry', 'cmb2_tabs' ),
            'sortable'      => true, 
        ),
) );
```