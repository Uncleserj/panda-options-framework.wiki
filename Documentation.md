<p align="center">
  <img src="https://cloud.githubusercontent.com/assets/8569893/23181530/5b554f2a-f886-11e6-816d-12c2d0fb2998.png"/>
</p>

# Setup

Upload the plugin folder to your WordPress plugin directory ( <code>/wp-content/plugins/</code> ). Activate plugin via WordPress admin panel and start working.

This plugin adds **Theme Options** menu item under Appearance menu.

There are few methods that you can use to customize your options panel. All of those should be placed inside init function after options object initialization! In Plugin version you can uncomment those in Wordpress Editor.

## Customize Menu Item

Customize menu item of your options panel: **Menu Name**, **Menu Title**, **Menu Icon** (Wordpress Dashicons or URL to icon), **Top Level Menu** flag ( default: false )

<code>$ops->menu( 'Menu name', 'Menu title', 'dashicons-star-filled', true );</code>

### Set Logo

Setting custom logo of your panel: **Logo Url**, **Logo Alignment** (left, right or center by default), **Logo Width** (integer), **Logo Height** (integer)

<pre>
// logo.png must be located in active theme folder in this example

$ops->set_logo( get_template_directory_uri() . '/logo.png', 'center', 200, 140 );
</pre>

### Content Maximum Width

**Max Width** of options page (CSS value used).

<code>$ops->content_max_width( '100%' );</code>

### Fields Maximum Width

**Max Width** of options fields (CSS value used).

<code>$ops->fields_max_width( '680px' );</code>

### Title Field Width

**Width** of fields titles (CSS value used, '20%' by default).

<code>$ops->title_width( '140px' );</code>

### Hide first section

**Hide first section** if only one section appears (True by default).

<code>$ops->first_section_hidden( false );</code>

### Hide admin status bar

**Hide admin status bar** that prints messages from ajax on top (False by default).

<code>$ops->status_bar_hidden( true );</code>

# Create fields:

After setup you must create your fields array.

In our example we have file <code>fields.php</code>.

This is the minimum configuration of fields:

<pre>
// File fields.php

$fields_custom = array();

$fields_custom[] =
  array (
    'type' => 'section',
    'title' => 'Main',
);
  
return $fields_custom;
</pre>

File <code>fields.php</code> must contains minimum one array of field with type section, by default first section title is Main. It can be renamed. All fields arrays after this section and before another one are children of current section.

<pre>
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
</pre>

In this example we have two sections and in each section we have one title.

If you use plugin version, edit <code>field.php</code> in Wordpress Plugin Editor.

# Fields

There are a lot of fields with array options. All of them require you to set type key of field array!

## Simple types:

### logo
Another way to set default logo
<pre>
$fields_custom[] = array(
  'type' => 'logo',
  'url' => get_template_directory_uri() . '/path_to_img_in_theme_folder', // required, based on active theme folder uri
  'align' => 'center' // or left, right (optional)
);
</pre>
### title
Simple title with optional subtitle and alignment settings
<pre>
$fields_custom[] = array(
  'type' => 'title',
  'title' => 'Your Title', // required
  'sub' => 'Your SubTitle', // (optional)
  'align' => 'center' // or left, right (optional)
  'width' => '100%' // Logo width (optional)
  'height' => 'auto' // Logo height (optional)
);
</pre>
### divider
Simple divider
<pre>
$fields_custom[] = array(
  'type' => 'divider'
);
</pre>
### html
HTML block with allowed tags
<pre>
$fields_custom[] = array(
  'type' => 'html',
  'html' => 'Your HTML content' // with tags
);
</pre>
### infobox
InfoBox with title and HTML content
<pre>
$fields_custom[] = array(
  'type' => 'infobox',
  'title' => 'Your Title', // required
  'align' => 'center', // or left, right (optional)
  'html' => 'Your HTML content'
);
</pre>
### image
Image from custom url with alignment settings
<pre>
$fields_custom[] = array(
  'type' => 'image',
  'align' => 'center', // or left, right (optional)
  'url' => '#' // required
);
</pre>
### iframe
iFrame block
<pre>
$fields_custom[] = array(
  'type' => 'iframe',
  'url' => 'http://some-url.com/' // required
  'width' => '100%' // iFrame width (100% by default)
  'height' => '400px' // iFrame height (400px by default)
);
</pre>

## General types:

### text
TextField with placeholder and description
<pre>
$fields_custom[] = array(
  'type' => 'text',
  'name' => 'unique_name', // required
  'title' => 'TextField Title', // required
  'desc' => 'Description', // (optional)
  'placeholder' => 'Placeholder', // (optional)
  'std' => 'Default Value' // (optional)
);
</pre>
### textarea
TextArea with placeholder and description
<pre>
$fields_custom[] = array(
  'type' => 'textarea',
  'name' => 'unique_name', // required
  'title' => 'TextArea Title', // required
  'desc' => 'Description', // (optional)
  'placeholder' => 'Placeholder', // (optional)
  'std' => 'Default Value' // (optional)
);
</pre>
### checkbox
Simple checkbox with custom description
<pre>
$fields_custom[] = array(
  'type' => 'checkbox',
  'name' => 'unique_name', // required
  'title' => 'CheckBox Title', // required
  'desc' => 'Value of CheckBox', // (optional)
  'std' => '1' // 1 or 0 (optional)
);
</pre>
### checkboxes
Group of checkboxes
<pre>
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
</pre>
### radio
Radio buttons
<pre>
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
</pre>
### tabs
Tabs like radio buttons
<pre>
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
</pre>
### stars
Stars with custom quantity of elements
<pre>
$fields_custom[] = array(
  'type' => 'stars',
  'name' => 'unique_name', // required
  'title' => 'Stars Title', // required
  'stars' => 5, // required (quantity)
  'desc' => 'Stars system', // (optional)
  'std' => '0' // 0 to count(stars)-1 (optional)
);
</pre>
### imageradio
Images like radio buttons
<pre>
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
</pre>
### switch
Simple switch with description
<pre>
$fields_custom[] = array(
  'type' => 'switch',
  'name' => 'unique_name', // required
  'title' => 'Switch Title', // required
  'desc' => 'Value of Switch', // (optional)
  'std' => '1' // 0 or 1 (optional)
);
</pre>
## Selectable types:

### select
Basic select field with custom values
<pre>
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
</pre>
### categories
Wordpress Categories select field that returns id of selected category
<pre>
$fields_custom[] = array(
  'type' => 'categories',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Categories Title', // required
  'desc' => 'Description of Categories', // (optional)
  'std' => '1' // ID (optional)
);
</pre>
### tags
Wordpress Tags select field that returns id of selected tag
<pre>
$fields_custom[] = array(
  'type' => 'tags',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Tags Title', // required
  'desc' => 'Description of Tags', // (optional)
  'std' => '1' // ID (optional)
);
</pre>
### taxonomy
Wordpress Custom Taxonomy select field that returns id of selected taxonomy (Category by default)
<pre>
$fields_custom[] = array(
  'type' => 'taxonomy',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Taxonomy Title', // required
  'tax' => 'taxonomy_name', // (optional) (Category by default)
  'desc' => 'Description of Taxonomy', // (optional)
  'std' => '1' // ID (optional)
);
</pre>
### posts
Wordpress Posts select field that returns id of selected post of custom post type (Post by default)
<pre>
$fields_custom[] = array(
  'type' => 'posts',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Posts Title', // required
  'posttype' => 'post_type', // (optional) (Post by default)
  'desc' => 'Description of Posts', // (optional)
  'std' => '1' // ID (optional)
);
</pre>
### pages
Wordpress Pages select field that returns id of selected page
<pre>
$fields_custom[] = array(
  'type' => 'pages',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Pages Title', // required
  'desc' => 'Description of Pages', // (optional)
  'std' => '1' // ID (optional)
);
</pre>
### googlefont
GoogleFont fields with color, family, weight and size options
<pre>
$fields_custom[] = array(
  'type' => 'googlefont',
  'name' => 'unique_name', // required and used for css (creates css class .unique_name)
  'title' => 'Wordpress GoogleFont Title', // required
  'desc' => 'Description of GoogleFont' // (optional)
);
</pre>
## Advanced fields:

### colorpicker
Wordpress ColorPicker for choosing colors
<pre>
$fields_custom[] = array(
  'type' => 'colorpicker',
  'name' => 'unique_name', // required
  'title' => 'ColorPicker Title', // required
  'desc' => 'Description of ColorPicker', // (optional)
  'std' => '#ff0000' // Default HEX Color Value (optional)
);
</pre>
### slider
Slider field with custom minimum, maximum, step and sign values
<pre>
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
</pre>
### knob
Knob field with custom minimum, maximum, step and sign values
<pre>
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
</pre>
### uploader
Wordpress uploader field that returns url of uploaded image
<pre>
$fields_custom[] = array(
  'type' => 'uploader',
  'name' => 'unique_name', // required
  'title' => 'Uploader Title', // required
  'desc' => 'Description of Uploader' // (optional)
);
</pre>
### editor
Wordpress Editor
<pre>
$fields_custom[] = array(
  'type' => 'editor',
  'name' => 'unique_name', // required
  'title' => 'Wordpress Editor Title', // required
  'atts ' => array(  'media_buttons ' => true ), // Wp Editor Settings (optional)
  'desc' => 'Description of Editor', // (optional)
  'std' => 'Default Value' // (optional)
);
</pre>
## Backup options:

### backup
Backup functionality that allow to create backups, restore backups, insert encoded options
<pre>
$fields_custom[] = array(
  'type' => 'backup',
  'title' => 'Wordpress Backup Title', // required
  'desc' => 'Description of Backup' // (optional)
);
</pre>
# Usage
To get option value just use function <code>get_ops()</code>:
<pre>
get_ops( 'option_name' );
</pre>
To print option value use function <code>the_ops()</code>:
<pre>
the_ops( 'option_name' );
</pre>

Panda Options Framework provides shortcode <code>[ops]</code> to print option value in wordpress content.

Usage: <code>[ops option_name]</code>


# Demo
Check out this demo : http://stdance.ru/