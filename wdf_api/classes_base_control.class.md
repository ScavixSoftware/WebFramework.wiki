# Classes in file base/control.class.php

##  class <a id='a1595abbb4c3a326636dd178757cd6c1'/>Control
Base class for interactive webpage content like AJAX TextInputs.

**Namespace**: [ScavixWDF\Base](namespacetree#wiki-eade4e71dc4bedea01b1cce359c166d0)

**Extends**: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [Anchor](classes_lib_controls_anchor.class#wiki-a34285645af2703a9501db6fc881e5df), [ColGroup](classes_lib_controls_table_colgroup.class#wiki-8a52afac54d5704a4730e32189314fcf), [ContextMenu](classes_lib_controls_contextmenu.class#wiki-765b5c592d27653eb7102ee719640108), [Form](classes_lib_controls_form_form.class#wiki-d359c6df99b25183d81f7d728b71de0e), [FusionChart](classes_lib_fusioncharts_fusionchart.class#wiki-38048f8d20313b5f295c13de2467d16b), [GoogleControl](classes_lib_google_googlecontrol.class#wiki-fb737e17205e2271e777caea0f597892), [HtmlList](classes_lib_controls_htmllist.class#wiki-cb19244647ef7f3a4ed7126fb13976dd), [HtmlListItem](classes_lib_controls_htmllistitem.class#wiki-eea26cdf854c66227292ada8c942673e), [Image](classes_lib_controls_image.class#wiki-be53a0541a6d36f6ecb879fa2c584b08), [ImageButton](classes_lib_controls_imagebutton.class#wiki-093cf7039fabbbd9a9506dc26395c739), [ImageLink](classes_lib_controls_imagelink.class#wiki-c40f926ec9d29fb3e38f11c21602aea6), [Input](classes_lib_controls_form_input.class#wiki-324118a6721dd6b8a9b9f4e327df2bf5), [Label](classes_lib_controls_form_label.class#wiki-b021df6aac4654c454f46c77646e745f), [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff), [SimplyScroll](classes_lib_controls_simplyscroll.class#wiki-e53be9bc166f3e98964efe323006b283), [SuperfishMenu](classes_lib_controls_superfishmenu.class#wiki-bf1666fd6bab3dc5d79c02d4225e8398), [SuperfishMenuItem](classes_lib_controls_superfishmenu.class#wiki-6af246f911fb2235db0552e75b1451ff), [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141), [TBody](classes_lib_controls_table_tbody.class#wiki-c6fe630084a297e2eaea2c1fbcb8dbd7), [Td](classes_lib_controls_table_td.class#wiki-7205636bb6ee2cc464c30ce1cda43caa), [TextArea](classes_lib_controls_form_textarea.class#wiki-24f61a4979dc619f0818897243ddb6c6), [TimeFormatEx](classes_lib_controls_locale_timeformatex.class#wiki-3a7c9195fec04ae1196d007e7cd32560), [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7), [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce), [uiNavigationItem](classes_lib_jquery-ui_uinavigationitem.class#wiki-83a5cb2672e5c6ec7aa8cdc043ffc1c3), [uiTreeNode](classes_lib_jquery-ui_uitreeview.class#wiki-3a2ddc0bb267df0961adc188f7f37e97)

### <a id='f3512d08b89bab5f595e5e29665388a4'/>addClass
Adds a value to the 'class' attribute.	
Note: you may pass multiple classes at once in a tring space separated: 'cls1 cls2'

Definition: `public function addClass($class)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) `$this`

Parameters:

 * `string $class` CSS class(es)

### <a id='a225983979de43f8beec8814ec49a883'/>addDocReady
**SHORTCUT** [Control::script](classes_base_control.class#wiki-3205c0ded576131ea255ad2bd38b0fb2)	


### <a id='9516dfb15f51c7ee19a4d46b8c0dbe1d'/>append
**SHORTCUT** [Control::content](classes_base_control.class#wiki-9a0364b9e99bb480dd25e1f0284c8555)	


### <a id='a55f79ea0fe7caa4604b9c92d9cb6814'/>appendTo
Append this control to another control.

Definition: `public function appendTo($target)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) `$this`

Parameters:

 * `mixed $target` Object of type [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) or [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef)

### <a id='815be97df65d6c4b510cd07189c5347a'/>attr
Attribute handling.	
This method may be used in four different ways:	
1. to get all attributes	
2. to get one attribute	
3. to set one attribute	
4. to set many attributes	
	
To achieve this pass different parameters into like this:	
1. $c->attr() returns all attributes	
2. $c->attr('name') returns the 'name' attributes value	
3. $c->attr('name','mycontrol') sets the 'name' attribute values	
4. $c->attr(array('name'=>'myname','href'=>'my.domain')) sets 'name' and 'href' attribute values	
	
Note: Will return `$this` in cases 3. and 4. (the set cases).

Definition: `public function attr()`

Returns: `mixed` `$this`, an attribute value or an array of attribute values

### <a id='48f59366053b17a00fc4feaf9a0df38b'/>clearContent
Clears all contents.

Definition: `public function clearContent()`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) `$this`

### <a id='4d1d84d9d8d2d946f6b9ab4d1d9b2048'/>CloseTagNeeded
Checks whether this control needs a closing tag (in HTML code).

Definition: `protected function CloseTagNeeded()`

Returns: `bool` true if needed

### <a id='9a0364b9e99bb480dd25e1f0284c8555'/>content
Adds content to the Control.	
Note that this will not return `$this` but the $content.	
This allows for method chaining like this:	
```php	
$this->content( new Control('div') )->css('border','1px solid red')->addClass('mydiv')->content('DIVs content');	
```

Definition: `public function content($content, $replace=false)`

Returns: `mixed` The content added

Parameters:

 * `mixed $content` The content to be added

 * `bool $replace` if true replaces the whole content.

### <a id='c7a628cba22e28eb17b5f5c6ae2a266a'/>css
Adds a CSS property to the control.	
If value is an integer (or numeric string like '12') 'px' will be added.

Definition: `public function css($name, $value)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) `$this`

Parameters:

 * `string $name` Name of the CSS property (like width, background-image,...)

 * `string $value` Value of the CSS property

### <a id='3bc026b815790a05493fa56fc4b8d8bd'/>Extend
Extends this control with additional functionality.

Definition: `public function Extend($extender)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) `$this`

Parameters:

 * `object $extender` Object that shall extend this

### <a id='8b04d5e3775d298e78455efc5ca404d5'/>first
**SHORTCUT** [Control::get](classes_base_control.class#wiki-b5eda0a74558a342cf659187f06f746f)(0);	


### <a id='b5eda0a74558a342cf659187f06f746f'/>get
Gets the content at index $index.

Definition: `public function get($index)`

Returns: `mixed` Content at index $index

Parameters:

 * `int $index` Zerao based index of content to get

### <a id='f38848284c08dcf1d49f1cf0cad930d6'/>IsAllowedAttribute
Checks if the given attribute is valid for a html element like this (depending on tag).

Definition: `protected function IsAllowedAttribute($attr)`

Returns: `bool` true if valid

Parameters:

 * `string $attr` The attribute to check

### <a id='98bd1c45684cf587ac2347a92dd7bb51'/>last
**SHORTCUT** [Control::get](classes_base_control.class#wiki-b5eda0a74558a342cf659187f06f746f)(&ltlast_index;&gt;);	


### <a id='529a05ca6c1263aab080ec4f20754411'/>Make
Static creator method	
This is cabable of creating derivered classes too:	
```php	
Control::Make('div')->content('Doh!');	
TextInput::Make()->css('width','300px');	
```

Definition: `public static function Make($tag=false)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) The created control

Parameters:

 * `string $tag` HTML tag name (like div, span, a, img,...)

### <a id='67e583b1e62d699d84ae6db4aa9aa627'/>prepend
Prepends something to the contents of this control.

Definition: `public function prepend($content)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) `$this`

Parameters:

 * `mixed $content` Content to be prepended

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**INTERNAL** 	
Will be executed on HOOK_PRE_RENDER.	
Adds this controls init code to rendering [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) if root is of that type.

### <a id='cad7720b57614d9a4e3c0c1ff10a9d60'/>removeClass
Removes a value from the 'class' attribute.

Definition: `public function removeClass($class)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) `$this`

Parameters:

 * `string $class` CSS class

### <a id='f1fba75f4b683c82ca210de25fdd8fba'/>removeData
Removes a data-$name attribute.

Definition: `public function removeData($name)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) `$this`

Parameters:

 * `string $name` Data name

### <a id='3205c0ded576131ea255ad2bd38b0fb2'/>script
Adds JavaScript-Code to the control.	
Code will be echoed out with the control.	
You may specify dependencies in the form of JS files that must be loaded to	
make the control work.

Definition: `public function script($scriptCode)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) `$this`

Parameters:

 * `array|string $scriptCode` The JavaScript code

### <a id='8feaa50ca223fd78d6e50b2649d94ddc'/>setData
Set a valud to a data-$name attribute.	
Those can be accessed in JS easily using jQuery.data method

Definition: `public function setData($name, $value)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) `$this`

Parameters:

 * `string $name` Data name

 * `mixed $value` Data value ([system_to_json](functions_system#wiki-d7ba3a6941f9c0899f30117d23628005) will be used for arrays and objects)

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** [Renderable::WdfRender](classes_base_renderable.class#wiki-2c457306ffece3e9320051be76a1b4d5)	


### <a id='15c7cbab98febe16433287cfce8c1f6d'/>WdfRenderAsRoot
**OVERRIDE** [Renderable::WdfRenderAsRoot](classes_base_renderable.class#wiki-15c7cbab98febe16433287cfce8c1f6d)	


### <a id='ccfc59a528a109fa4204e8ea06e8b68b'/>wrap
Wraps this control into another one.	
Not words, just samples:	
```php	
$wrapper = new Control('div');	
$inner = new Control('span');	
$inner->content('INNER');	
$inner->wrap($wrapper)->content("I am below 'INNER'");	
// or	
$inner = new Control('span');	
$inner->content('INNER');	
$inner->wrap('div')->content("I am below 'INNER'");	
// or	
$inner = new Control('span');	
$inner->content('INNER');	
$inner->wrap(new Control('div'))->content("I am below 'INNER'");	
```

Definition: `public function wrap($tag_or_obj)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) The (new) wrapping control

Parameters:

 * `mixed $tag_or_obj` String or [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1), see samples

### <a id='c8e61305c856beb3b5fa11a7216020a2'/>__call
**INTERNAL** Magic method __call. See [Member overloading](http://ch2.php.net/manual/en/language.oop5.overloading.php#language.oop5.overloading.members)	


### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct
The one and only constructor for all subclasses.	
These must not implement a constructor but the __initialize method.

Definition: `public function __construct()`

Returns: NOT DOCUMENTED

### <a id='85416c4a6608262c5210e698a76d7357'/>__get
**INTERNAL** Magic method __get. See [Member overloading](http://ch2.php.net/manual/en/language.oop5.overloading.php#language.oop5.overloading.members)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
Override this method instead of writing a constructor.

Definition: `public function __initialize($tag)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $tag` The HTML Tag of this control. Default ""

### <a id='d16fa18bd50ed09a8926d6d19545c317'/>__isset
**INTERNAL** Magic method __isset. See [Member overloading](http://ch2.php.net/manual/en/language.oop5.overloading.php#language.oop5.overloading.members)	


### <a id='263c8880e511655f1453c40753d2c0d5'/>__method_exists
**INTERNAL** Checks if this class implements a method.	


### <a id='8f81cccca434aa7ae8e147d0fcfb685f'/>__set
**INTERNAL** Magic method __set. See [Member overloading](http://ch2.php.net/manual/en/language.oop5.overloading.php#language.oop5.overloading.members)	
