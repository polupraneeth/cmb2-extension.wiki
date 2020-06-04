Here's the built-in fields you can include in your metabox.

Note that all the id fields should have proper prefixes. It's a good practice to create a unique prefix for your fields so you don't risk using the same id as another theme/plugin.

To see examples for how to define your prefixes, as well as examples of the field-types in use, please review the [example-functions.php](https://github.com/polupraneeth/cmb2-extension/blob/master/example-functions.php) file. There is always a chance that the documentation is not 100% up-to-date, so reviewing this file is recommended.

[![video overview of what you will get with the `example-functions.php` file](images/example-functions-screenshot.jpg)](https://www.youtube.com/watch?v=QP3N8_q75Ik)

## Types:
1. [`content_wrap_style_editor`](#content_wrap)
1. [`switch_button`](#switch_button)
1. [`ajax_search`](#ajax_search)
1. [`image_select`](#image_select)
1. [`icon_select`](#icon_select)
1. [`animation`](#animation)
1. [`button_set`](#button_set)
1. [`slider`](#slider)
1. [`order`](#order)
1. [`unit`](#unit)
1. [`font`](#font)
1. [`map`](#map)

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
`cmb-ext-content-wrap`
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
`cmb-ext-switch`
<br>
<br>
<br>

### `ajax_search`
____
CMB2 Extension field type to attach posts, users or terms. Example:
![Screenshot of text CMB field type](images/fields/screenshot_ajax_search.jpg)

```php
    //Ajax Search single
	$cmb_ext_demo->add_field( array(
		'name'          => esc_html__( 'Example Single', 'cmb2-ext' ),
		'desc'          => esc_html__( '(Start typing post title)', 'cmb2-ext' ),
		'id'            => 'search_post',
		'type'          => 'ajax_search',
		'tab'  			=> 'search',
		'search'		=> 'post',
		'query_args'	=> array(
			'post_type'			=> array( 'post' ),
			'posts_per_page'	=> -1
		)
	) );


	//Ajax Search Multiple
	$cmb_ext_demo->add_field( array(
		'name'          => esc_html__( 'Example Multiple', 'cmb2-ext' ),
		'desc'          => esc_html__( '(Start typing post title)', 'cmb2-ext'),
		'id'            => 'multiple_search_posts',
		'type'          => 'ajax_search',
		'tab'  			=> 'search',
		'multiple'      => true,
		'limit'      	=> 10,
		'sortable' 	 	=> true, 	// Allow selected items to be sortable (default false)
		'search'		=> 'post',
		'query_args'	=> array(
			'post_type'			=> array( 'post', 'page' ),
			'post_status'		=> array( 'publish', 'pending' )
		)
	) );

	//Ajax Search user single
	$cmb_ext_demo->add_field( array(
		'name'          => esc_html__( 'Example User Single', 'cmb2-ext'  ),
		'desc'          => esc_html__( '(Start typing user)', 'cmb2-ext'  ),
		'id'            => 'search_user',
		'type'          => 'ajax_search',
		'tab'  			=> 'search',
		'search'		=> 'user',
		'query_args'	=> array(
			'role'				=> array( 'Administrator' ),
			'search_columns' 	=> array( 'user_login', 'user_email' )
		)
	) );

	//Ajax Search user multiple
	$cmb_ext_demo->add_field( array(
		'name'          => esc_html__( 'Example user multiple', 'cmb2-ext' ),
		'desc'          => esc_html__( '(Start typing user)', 'cmb2-ext' ),
		'id'            => 'multiple_search_users',
		'type'          => 'ajax_search',
		'tab'  			=> 'search',
		'multiple'      => true,
		'limit'      	=> 5,
		'search'		=> 'user',
		'query_args'	=> array(
			'role__not_in'		=> array('Editor' ),
		)
	) );

	//Ajax Search single term
	$cmb_ext_demo->add_field( array(
		'name'          => esc_html__( 'Example term', 'cmb2-ext'  ),
		'desc'          => esc_html__( '(Start typing term)', 'cmb2-ext' ),
		'id'            => 'search_term',
		'type'          => 'ajax_search',
		'tab'  			=> 'search',
		'search'		=> 'term',
		'query_args'	=> array(
			'taxonomy'			=> 'category',
			'childless'			=> true
		)
	) );

	//Ajax Search Multiple terms
	$cmb_ext_demo->add_field( array(
		'name'          => esc_html__( 'Example Multiple term', 'cmb2-ext'  ),
		'desc'          => esc_html__( '(Start typing term)', 'cmb2-ext' ),
		'id'            => 'multiple_search_terms',
		'type'          => 'ajax_search',
		'tab'  			=> 'search',
		'multiple'      => true,
		'limit'      	=> -1,
		'search'		=> 'term',
		'query_args'	=> array(
			'taxonomy'			=> 'post_tag',
			'hide_empty'		=> false
		)
	) );
```

##### CSS Field Class:
`cmb-ext-ajax-search`
<br>
<br>
<br>

### `image_select`
____
Image Select field for better visual of radio buttons. Example:
![Screenshot of title CMB field type](images/fields/screenshot_image_select.jpg)

```php
    $cmb_ext_demo->add_field( array(    
	    'name' => esc_html__('Image Select', 'cmb2-ext'),
	    'desc' => esc_html__('page layout using image select', 'cmb2-ext'),
	    'id'   => 'image_select',
	    'type' => 'image_select',
	    'tab'  => 'general',
	    //'default' => 'sidebar-left',
	    'options' => array(
	    	'disabled' => array('title' => 'Full Width', 'alt' => 'Full Width', 'src' =>  ("/assets/images/image-select/layout-fluid.png")),
	    	'sidebar-left' => array('title' => 'Sidebar Left', 'alt' => 'Sidebar Left', 'src' => ("/assets/images/image-select/layout-sidebar-left.png")),
	    	'sidebar-right' => array('title' => 'Sidebar Right', 'alt' => 'Sidebar Right', 'src' => ("/assets/images/image-select/layout-sidebar-right.png")),
	    )
	));
```
##### CSS Field Class:
`cmb-image-select`
<br>
<br>
<br>

### `icon_select`
____
Font Awesome (Font Awesome Icon Selector). Example:
![Screenshot of title CMB field type](images/fields/screenshot_icon_select.jpg)

```php
    $cmb_ext_demo->add_field( array(
	    'name' => esc_html__( 'Icon Select', 'cmb2-ext' ),
	    'desc' => esc_html__( 'Select Font Awesome icon', 'cmb2-ext' ),
	    'id'   => 'font_icon_select',
	    'type' => 'icon_select',
	    'tab'  => 'general',
	    'options' => array(
	        'fab fa-facebook' => 'fa fa-facebook',
	        'fab fa-500px'  	 => 'fa fa-500px',
	        'fab fa-twitter'	 => 'fa fa-twitter',
	        'fas fa-address-book' => 'fas fa-address-book'
	    ),
	    'attributes' => array(
	        'faver' => 5
	    )
	));
```
##### CSS Field Class:
`cmb-ext-iconselect`
<br>
<br>
<br>

### `animation`
____
Custom field for CMB2 to store Animate.css animations. Example:
![Screenshot of title CMB field type](images/fields/screenshot_animation.jpg)

```php
    $cmb_ext_demo->add_field( array(
		'name'          => esc_html__( 'Test Animation', 'cmb2-ext' ),
		'desc'          => esc_html__( 'Field description (optional)', 'cmb2-ext' ),
		'id'            => 'animation',
		'type'          => 'animation',
		'tab'           => 'general',
		// 'groups'        => array( 'entrances', 'exits' ), // By default all groups are enabled
		'preview'       => true, // "Preview" text where animations are applied on click the play button
		'custom_groups' => array( 
            // Format: '{group}' => '{group_label}'
            'custom_group' => __( 'Custom Group', 'cmb2-ext' ),
        ),
		'custom_animations' => array( 
		    // Format: '{group}' => array( '{animation}' => '{animation_label}' )
            'entrances' => array(
                'custom_entrance' => __( 'Custom Entrance', 'cmb2-ext' ),
            ), 
            'custom_group'  => array(
                'custom_animation' => __( 'Custom Animation on a custom group', 'cmb2-ext' ),
            ) 
		),
	) );
```
##### CSS Field Class:
`cmb-ext-animation`
<br>
<br>
<br>

### `button_set`
____
Custom field for CMB2 ButtonSet. Example:
![Screenshot of title CMB field type](images/fields/screenshot_button_set.jpg)

```php
    $cmb_ext_demo->add_field( array(
	  'name'    => esc_html__( 'ButtonSet', 'cmb2-ext' ),
	  'desc'    => esc_html__( 'Field description (optional)', 'cmb2-ext' ),
	  'id'      => 'button_set',
	  'type'    => 'button_set',
	  'tab'  => 'general',
	  'default' => 'left',
	  'options' => array(
	       "" => __("Default", 'cmb2-ext'),
	       "left" => __("Left", 'cmb2-ext'),
	       "center" => __("Center", 'cmb2-ext'),
	       "right" => __("Right", 'cmb2-ext')           
	  ),
	) );
```
##### CSS Field Class:
`cmb2-ext-buttonset`
<br>
<br>
<br>

### `slider`
____
Custom field for CMB2 to store slider. Example:
![Screenshot of title CMB field type](images/fields/screenshot_slider.jpg)

```php
    $cmb_ext_demo->add_field(array(
        'name'        => esc_html__('Slide', 'cmb2-ext'),
        'desc'        => esc_html__('Field description (optional)', 'cmb2-ext'),
        'id'          => 'slide',
        'tab'         => 'general',
        'type'        => 'slider',
        'min'         => '0',
        'max'         => '200',
        'step'        => '5',
        'default'     => '0',
        'value_label' => 'Value:',
    ));
```

### `order`
____
Custom field for CMB2 to store custom order of options. Example:
![Screenshot of title CMB field type](images/fields/screenshot_order.jpg)

```php
    $cmb_ext_demo->add_field( array(
		'name'          => esc_html__( 'Order', 'cmb2-ext' ),
		'desc'          => esc_html__( 'field description (optional)', 'cmb2-ext'),
		'id'            => 'order',
		'type'          => 'order',
		'tab'  			=> 'general',
		// 'inline'        => true,
		'options'       => array(
			'option-1'  => esc_html__('Option 1', 'cmb2-ext'),
			'option-2'  => esc_html__('Option 2', 'cmb2-ext'),
			'option-3'  => esc_html__('Option 3', 'cmb2-ext'),
			'option-4'  => esc_html__('Option 4', 'cmb2-ext'),
		),
	) );
```
##### CSS Field Class:
`cmb-ext-order`
<br>
<br>
<br>

### `unit`
____
CMB2 field type to setup unit values (font size, line height, etc). Example:
![Screenshot of title CMB field type](images/fields/screenshot_unit.jpg)

```php
    $cmb_ext_demo->add_field( array(
		'name'          => esc_html__( 'Unit',  'cmb2-ext'),
		'desc'          => esc_html__( 'Field description (optional)',  'cmb2-ext'),
		'id'            => 'unit',
		'type'          => 'unit',
		'tab'  			=> 'general',
		// Custom units (units by default are 'px', 'em' and 'rem'
		'units'     => array(
			'px' => 'px',
			'em' => 'em',
		)
	) );
```
##### CSS Field Class:
`cmb-ext-unit`
<br>
<br>
<br>

### `font`
____
CMB2 field type to allow pick a Google font. Example:
![Screenshot of title CMB field type](images/fields/screenshot_font.jpg)

```php
    $cmb_ext_demo->add_field( array(
		'name'          => esc_html__( 'Font', 'cmb2-ext'),
		'desc'          => esc_html__( 'Field description (optional)', 'cmb2-ext'),
		'id'            => 'font',
		'type'          => 'font',
		'tab'  			=> 'general',
		'attributes'    => array(
		    'data-placeholder' => esc_html__( 'Choose a font', 'cmb2-ext'),
		)
	) );
```

##### Retrieve the field value:
```php
    $font = get_post_meta( get_the_ID(), 'your_field_id', false );
    
    echo '<style>
        @import url("https://fonts.googleapis.com/css?family=' . str_replace( ' ', '+', $font ) . '");
        body {
            font-family: "' . $font . '";
        }
    </style>'
```

##### CSS Field Class:
`cmb-ext-font`
<br>
<br>
<br>

### `map`
____
CMB2 field to allow select a Google Map type. Example:
![Screenshot of title CMB field type](images/fields/screenshot_map.png)

```php
    $cmb_ext_demo->add_field( array(
        'name'  => esc_html__('Location', 'cmb2-ext'),
        'desc'  => esc_html__('Drag the marker to set the exact location', 'cmb2-ext'),
        'id'    => 'location',
        'tab'   => 'general',
        'type'  => 'map',
        // 'split_values' => true, // Save latitude and longitude as two separate fields
    ) );
```

##### Google API Key: Define the key in your wp-config.php file.
```php
    /** Google API key. */
    define('CMB_GOOGLE_API_KEY', 'KEY');
```

##### CSS Field Class:
`cmb-ext-map`
<br>
<br>
<br>
