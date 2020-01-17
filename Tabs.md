This is for the CMB2 Tabs wiki example page and guide.

Note that all the id fields should have proper prefixes. It's a good practice to create a unique prefix for your fields so you don't risk using the same id as another theme/plugin.
## Types:
1. [`Setup`](#setup)
1. [`Example`](#example)
1. [`Field`](#field)

### `setup`
____
![Screenshot of title CMB tabs](images/tab/banne.png)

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

##### tab_buffer
Set it true if things are not working as expected (Note: It may slow your application and in some case crash ).  
`"tab_buffer"   => false`

### `example`

##### Default Style. 
Example:
![Screenshot of title CMB tabs](images/tab/screenshot-tab-1.PNG)
```php
    // CMB2 Tab
    $cmb_ext_demo = new_cmb2_box(array(
        'id' => 'metabox',
        'title' => esc_html__('Tab Default Metabox', 'cmb2-ext'),
        'object_types' => array('page'), // Post type
        'tab_style' => 'default',
        'tabs' => array(
            'contact' => array(
                'label' => __('Contact', 'cmb2-ext'),
                //'show_on_cb' => 'yourprefix_show_if_front_page',
            ),
            'social' => array(
                'label' => __('Social Media', 'cmb2-ext'),
                'icon' => 'dashicons-share', // Dashicon
            ),
        ),
    ));     

```
<br>
<br>
<br>

##### Classic Style. 
Example:
![Screenshot of title CMB tabs](images/tab/screenshot-tab-3.PNG)
```php
    // CMB2 Tab Classic
    $cmb_ext_demo = new_cmb2_box(array(
        'id' => 'metabox',
        'title' => esc_html__('Tab Classic Metabox', 'cmb2-ext'),
        'object_types' => array('page'), // Post type
        'tab_style' => 'classic',
        'tabs' => array(
            'contact' => array(
                'label' => __('Contact', 'cmb2-ext'),
                //'show_on_cb' => 'yourprefix_show_if_front_page',
            ),
            'social' => array(
                'label' => __('Social Media', 'cmb2-ext'),
                'icon' => 'dashicons-share', // Dashicon
            ),
        ),
    ));     

```
<br>
<br>
<br>

### `field`

##### Add fields to tabs

Example:
```php
    // Add new field
    $cmb_ext_demo->add_field(array(
        'name' => esc_html__('Test Text Medium', 'cmb2-ext'),
        'desc' => esc_html__('field description (optional)', 'cmb2-ext'),
        'id' => $prefix . 'textmedium',
        'type' => 'text_medium',
        'tab' => 'contact',
    ));
```
<br>
<br>
<br>

##### Add Group Fields in tabs

Example:
```php
    // Add new group field
    $cmb_ext_demo->add_field(array(
        'id' => 'wiki_test_repeat_group',
        'type' => 'group',
        'description' => __('Generates reusable form entries', 'cmb2-ext'),
        'tab' => 'note',
        'options' => array(
            'group_title' => __('Entry {#}', 'cmb2-ext'),
            'add_button' => __('Add Another Entry', 'cmb2-ext'),
            'remove_button' => __('Remove Entry', 'cmb2-ext'),
            'sortable' => true,
        ),
    ));
```

<br>
<br>
<br>