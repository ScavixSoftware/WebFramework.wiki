# Classes in file base/template.class.php

##  class <a id='278c491bdd8a53618c149c4ac790da34'/>Template
Building blocks of web pages.	
Each template consist of a logic part and a layout part. The logic part is optional and can be handled	
by this (base) class (see [Template::Make](classes_base_template.class#wiki-529a05ca6c1263aab080ec4f20754411)).

**Namespace**: [ScavixWDF\Base](namespacetree#wiki-eade4e71dc4bedea01b1cce359c166d0)

**Extends**: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [GoogleAnalytics](classes_lib_widgets_googleanalytics.class#wiki-49c1f6ba43ca57e6df16f92e17e5052c), [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef), [SocialBookmarks](classes_lib_widgets_socialbookmarks.class#wiki-36eb590bf4a8fe6abf999cb5bf3bb315)

### <a id='0c9a39ec72ea85bbc8d757028c3a8d97'/>add2var
Adds a value to an already defined var.	
If $name is not already an array it will be converted to one.	
```php	
$tpl->set('a','one');	
$tpl->add2var('a','two');	
// $a is now array('one','two')	
$tpl->set('a','three');	
// $a is now 'three'	
$tpl->add2var('b','four');	
// $b is now array('four')	
```

Definition: `public function add2var($name, $value)`

Returns: [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34) `$this`

Parameters:

 * `string $name` Variable name

 * `mixed $value` Value to add

### <a id='b5eda0a74558a342cf659187f06f746f'/>get
Gets a variables value.

Definition: `public function get($name)`

Returns: `mixed` Value of var

Parameters:

 * `string $name` Var name

### <a id='1bfcf3c0d40b1bf5ea36bd53b85511b5'/>get_vars
Gets all variables.

Definition: `public function get_vars()`

Returns: `array` All variables

### <a id='529a05ca6c1263aab080ec4f20754411'/>Make
Creates a template with layout only.	
Sometimes you just want to separate parts of your layout without giving them some special logic.	
You may just store them as *.tpl.php files and create a template from them like this:	
```php	
// assuming template file is 'templates/my.tpl.php'	
$tpl = Template::Make('my');	
$tpl->set('myvar','I am just layout');	
```

Definition: `public static function Make($template_basename)`

Returns: [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34) The created template

Parameters:

 * `string $template_basename` Name of the template

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**INTERNAL** 	
Will be executed on HOOK_PRE_RENDER.	
Prepares the template for output.

### <a id='3205c0ded576131ea255ad2bd38b0fb2'/>script
Adds JavaScript-Code to the template.

Definition: `public function script($scriptCode)`

Returns: [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34) `$this`

Parameters:

 * `string $scriptCode` JS code to be added

### <a id='cdaeeeba9b4a4c5ebf042c0215a7bb0e'/>set
Set a variable for use in template file.

Definition: `public function set($name, $value)`

Returns: [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34) `$this`

Parameters:

 * `string $name` Var can be use in template under this name

 * `mixed $value` The value

### <a id='e23b31fa8fc852030e5fa799c1543cda'/>set_vars
Sets all template variables.

Definition: `public function set_vars($vars, $clear=false)`

Returns: [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34) `$this`

Parameters:

 * `array $vars` Key=>Value pairs of variables

 * `bool $clear` Overwrite the whole vars (defaults to false)

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** [Renderable::WdfRender](classes_base_renderable.class#wiki-2c457306ffece3e9320051be76a1b4d5)	


### <a id='15c7cbab98febe16433287cfce8c1f6d'/>WdfRenderAsRoot
**OVERRIDE** [Renderable::WdfRenderAsRoot](classes_base_renderable.class#wiki-15c7cbab98febe16433287cfce8c1f6d)	


### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct
The one and only constructor for all subclasses.	
These must not implement a constructor but the __initialize method.

Definition: `public function __construct()`

Returns: NOT DOCUMENTED

### <a id='85416c4a6608262c5210e698a76d7357'/>__get
**INTERNAL** Magic method __get. See [Member overloading](http://ch2.php.net/manual/en/language.oop5.overloading.php#language.oop5.overloading.members)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
Override this method instead of writing a constructor.

Definition: `public function __initialize($file)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $file` Template file for this class. Usually '' (empty string)