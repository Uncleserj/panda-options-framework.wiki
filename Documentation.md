Setup
U Themes Options avaliable in two versions: Plugin and Developer

Plugin version:

Upload the plugin folder to your WordPress plugin directory ( /wp-content/plugins/ ). Activate plugin via your WordPress admin panel and start working.

Create file fields.php in your current actived theme directory and fill it with your fields.

Developer version:

If you want Developer version ( for integration into your theme or plugin ), just copy folder options to your theme or plugin directory and paste following code ( for example in functions.php if theme used ).

You should define YOUR_PREFIX constant if use framework for plugin development!

/**
 * Init Panda Options Framework
 */

/* Uncomment in plugin development */

// define( 'YOUR_PREFIX', 'your_project_name' );

include_once( 'options/options.php' );

add_action( 'init', 'pof_init_yourprefix_1234' );

function pof_init_yourprefix_1234() {
				
	$fields = include_once( 'options/fields.php' );
	
	$ops = new Panda_Options( $fields );
	
	/* Uncomment in plugin development */
	
	// $ops = new Panda_Options( $fields, YOUR_PREFIX ); 

}

/**
 * End Panda Options Framework
 */
This code will add Theme Options menu item under Appearance menu.

There are few methods that you can use to customize your options panel. All of those should be placed inside init function after options object initialization! In Plugin version you can uncomment those in Wordpress Editor.

Customize Menu Item

Customize menu item of your options panel: Menu Name, Menu Title, Menu Icon (Wordpress Dashicons or URL to icon), Top Level Menu flag ( default: false )

$ops->menu( 'Menu name', 'Menu title', 'dashicons-star-filled', true );
Set Logo

Setting custom logo of your panel: Logo Url, Logo Alignment (left, right or center by default), Logo Width (integer), Logo Height (integer)

$ops->set_logo( $currentBaseUrl . 'logo.png', 'center', 200, 140 );
Content Maximum Width

Max Width of options page (CSS value used).

$ops->content_max_width( '100%' );
Fields Maximum Width

Max Width of options fields (CSS value used).

$ops->fields_max_width( '680px' );
Title Field Width

Width of fields titles (CSS value used, '20%' by default).

$ops->title_width( '140px' );
Content Alignment

Content alignment of all fields, sections and buttons: left, right or center.

$ops->content_align( 'left' );
Hide first section

Hide first section if only ona section appears (True by default).

$ops->first_section_hidden( false );	
Hide admin status bar

Hide admin status bar that prints messages from ajax on top (False by default).

$ops->status_bar_hidden( true );
Create fields:

After setup you must create your fields array.

In our example we have file fields.php.

This is the minimum configuration of fields (fields.php):

// File fields.php

$fields_custom = array();

$fields_custom[] =
  array (
    'type' => 'section',
    'title' => 'Main',
  );
  
return $fields_custom;
File fields.php must contains minimum one array of field with type section, by default first section title is Main. It can be renamed. All fields arrays after this section and before another one are children of current section.

// File fields.php

$fields_custom = array();

$fields_custom[] =
  array (
    'type' => 'section',
    'title' => 'First section',
  );
$fields_custom[] =
  array (
    'type' => 'title',
    'title' => 'Title in first section,
  );
$fields_custom[] =
  array (
    'type' => 'section',
    'title' => 'Second section',
  );
$fields_custom[] =
  array (
    'type' => 'title',
    'title' => 'Title in second section',
  );

return $fields_custom;
?>
In this example we have two sections and in each section we have one title.

In developer version you can edit fields.php directly.

If you use plugin version, edit field.php in Wordpress Plugin Editor.

In options folder you can find fields_demo.php file - demo fields! Just include those in init function.

Fields
There are a lot of fields with array options. All of them require you to set type key of field array!

Simple types:

title
Simple title with optional subtitle and alignment settings

$fields_custom[] = array(
  'type' => 'title',
  'title' => 'Your Title', // required
  'sub' => 'Your SubTitle', // (optional)
  'align' => 'center' // or left, right (optional)
);
divider
Simple divider

$fields_custom[] = array(
  'type' => 'divider'
);
html
HTML block with allowed tags

$fields_custom[] = array(
  'type' => 'html',
  'html' => 'Your HTML content' // with tags
);
infobox
InfoBox with title and HTML content

$fields_custom[] = array(
  'type' => 'infobox',
  'title' => 'Your Title', // required
  'align' => 'center', // or left, right (optional)
  'html' => 'Your HTML content'
);
image
Image from custom url with alignment settings

$fields_custom[] = array(
  'type' => 'image',
  'align' => 'center', // or left, right (optional)
  'url' => '#' // required
);
iframe
iFrame block

$fields_custom[] = array(
  'type' => 'iframe',
  'url' => 'http://some-url.com/' // required
  'width' => '100%' // iFrame width (100% by default)
  'height' => '400px' // iFrame height (400px by default)
);
General types:

text
TextField with placeholder and description

$fields_custom[] = array(
  'type' => 'text',
  'name' => 'unique_name', // required
  'title' => 'TextField Title', // required
  'desc' => 'Description', // (optional)
  'placeholder' => 'Placeholder', // (optional)
  'std' => 'Default Value' // (optional)
);
textarea
TextArea with placeholder and description

$fields_custom[] = array(
  'type' => 'textarea',
  'name' => 'unique_name', // required
  'title' => 'TextArea Title', // required
  'desc' => 'Description', // (optional)
  'placeholder' => 'Placeholder', // (optional)
  'std' => 'Default Value' // (optional)
);
checkbox
Simple checkbox with custom description

$fields_custom[] = array(
  'type' => 'checkbox',
  'name' => 'unique_name', // required
  'title' => 'CheckBox Title', // required
  'desc' => 'Value of CheckBox', // (optional)
  'std' => '1' // 1 or 0 (optional)
);
checkboxes
Group of checkboxes

$fields_custom[] = array(
  'type' => 'checkboxes',
  'name' => 'unique_name', // required
  'title' => 'CheckBoxes Title', // required
  'values' => array( // required
    '0' => 'Value 1',
    '1' => 'Value 2',
    '2' => 'Value 3'
  ),
  'std' => array( '0' => 1, '2' => 1, ) // Values Keys (optional)
);
radio
Radio buttons

$fields_custom[] = array(
  'type' => 'radio',
  'name' => 'unique_name', // required
  'title' => 'Radio Title', // required
  'values' => array( // required
    '0' => 'Value 1',
    '1' => 'Value 2',
    '2' => 'Value 3'
  ),
  'std' => '0' // Values Key (optional)
);
tabs
Tabs like radio buttons

$fields_custom[] = array(
  'type' => 'tabs',
  'name' => 'unique_name', // required
  'title' => 'Tabs Title', // required
  'values' => array( // required
    '0' => 'Value 1',
    '1' => 'Value 2',
    '2' => 'Value 3'
  ),
  'std' => '0' // Values Key (optional) (optional)
);
stars
Stars with custom quantity of elements

$fields_custom[] = array(
  'type' => 'stars',
  'name' => 'unique_name', // required
  'title' => 'Stars Title', // required
  'stars' => 5, // required (quantity)
  'desc' => 'Stars system', // (optional)
  'std' => '0' // 0 to count(stars)-1 (optional)
);
imageradio
Images like radio buttons

$fields_custom[] = array(
  'type' => 'imageradio',
  'name' => 'unique_name', // required
  'title' => 'Image Radio Title', // required
  'urlvalues' => array( // required
    '0' => '#',
    '1' => '#',
    '2' => '#'
  ),
  'desc' => 'Description', // (optional)
  'std' => '0' // Urlvalues Key (optional) (optional)
);
switch
Simple switch with description

$fields_custom[] = array(
  'type' => 'switch',
  'name' => 'unique_name', // required
  'title' => 'Switch Title', // required
  'desc' => 'Value of Switch', // (optional)
  'std' => '1' // 0 or 1 (optional)
);
Selectable types:

select
Basic select field with custom values

$fields_custom[] = array(
  'type' => 'select',
  'name' => 'unique_name', // required
  'title' => 'Select Title', // required
  'values' => array( // required
    '0' => 'Value 1',
    '1' => 'Value 2',
    '2' => 'Value 3'
  ),
  'desc' => 'Description of Select', // (optional)
  'std' => '0' // Values Key (optional)
);
categories
Wordpress Categories select field that returns id of selected category

$fields_custom[] = array(
  'type' => 'categories',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Categories Title', // required
  'desc' => 'Description of Categories', // (optional)
  'std' => '1' // ID (optional)
);
tags
Wordpress Tags select field that returns id of selected tag

$fields_custom[] = array(
  'type' => 'tags',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Tags Title', // required
  'desc' => 'Description of Tags', // (optional)
  'std' => '1' // ID (optional)
);
taxonomy
Wordpress Custom Taxonomy select field that returns id of selected taxonomy (Category by default)

$fields_custom[] = array(
  'type' => 'taxonomy',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Categories Title', // required
  'tax' => 'taxonomy_name', // (optional) (Category by default)
  'desc' => 'Description of Categories', // (optional)
  'std' => '1' // ID (optional)
);
posts
Wordpress Posts select field that returns id of selected post of custom post type (Post by default)

$fields_custom[] = array(
  'type' => 'posts',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Posts Title', // required
  'posttype' => 'post_type', // (optional) (Post by default)
  'desc' => 'Description of Posts', // (optional)
  'std' => '1' // ID (optional)
);
pages
Wordpress Pages select field that returns id of selected page

$fields_custom[] = array(
  'type' => 'pages',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Pages Title', // required
  'desc' => 'Description of Pages', // (optional)
  'std' => '1' // ID (optional)
);
googlefont
GoogleFont fields with color, family, weight and size options

$fields_custom[] = array(
  'type' => 'googlefont',
  'name' => 'unique_name', // required and used for css (creates css class .unique_name)
  'title' => 'Wordpress Pages Title', // required
  'desc' => 'Description of Pages' // (optional)
);
Advanced fields:

colorpicker
Wordpress ColorPicker for choosing colors

$fields_custom[] = array(
  'type' => 'colorpicker',
  'name' => 'unique_name', // required
  'title' => 'ColorPicker Title', // required
  'desc' => 'Description of ColorPicker', // (optional)
  'std' => '#ff0000' // Default HEX Color Value (optional)
);
slider
Slider field with custom minimum, maximum, step and sign values

$fields_custom[] = array(
  'type' => 'slider',
  'name' => 'unique_name', // required
  'title' => 'Slider Title', // required
  'desc' => 'Description of Slider', // (optional)
  'min' => '0', // Number (optional)
  'max' => '100', // Number (optional)
  'step' => '1', // Number (optional)
  'sign' => '%', // String (optional)
  'std' => '10' // Default value (optional)
);
knob
Knob field with custom minimum, maximum, step and sign values

$fields_custom[] = array(
  'type' => 'knob',
  'name' => 'unique_name', // required
  'title' => 'Knob Title', // required
  'desc' => 'Description of Knob', // (optional)
  'min' => '0', // Number (optional)
  'max' => '100', // Number (optional)
  'step' => '1', // Number (optional)
  'sign' => '%', // String (optional)
  'std' => '10' // Default value (optional)
);
uploader
Wordpress uploader field that returns url of uploaded image

$fields_custom[] = array(
  'type' => 'uploader',
  'name' => 'unique_name', // required
  'title' => 'Uploader Title', // required
  'desc' => 'Description of Uploader' // (optional)
);
editor
Wordpress Editor

$fields_custom[] = array(
  'type' => 'editor',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Editor Title', // required
  'atts ' => array(  'media_buttons ' => true ), // Wp Editor Settings (optional)
  'desc' => 'Description of Editor', // (optional)
  'std' => 'Default Value' // (optional)
);
Backup options:

backup
Backup functionality that allow to create backups, restore backups, insert encoded options

$fields_custom[] = array(
  'type' => 'backup',
  'title' => 'Wordpress Backup Title', // required
  'desc' => 'Description of Backup' // (optional)
);
Usage
To get option value just use function get_ops():

get_ops( 'option_name', YOUR_PREFIX );
To print option value use function the_ops():

the_ops( 'option_name', YOUR_PREFIX );
Those functions provided in options.php.

Panda Options Framework provides shortcode [ops] to print option value in wordpress content.

Usage (in theme development): [ops option_name]

Usage (in plugin development): [ops option_name options_prefix]

Demo
Check out this demo : http://stdance.ru/

Login: demo

Password: demo