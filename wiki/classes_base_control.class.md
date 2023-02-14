# Classes in file base\/control.class.php

##  class <a id='a1595abbb4c3a326636dd178757cd6c1'/>Control
Base class for interactive webpage content like AJAX TextInputs.

**Namespace**: [ScavixWDF\Base](namespacetree#wiki-eade4e71dc4bedea01b1cce359c166d0)

**Extends**: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [Anchor](classes_lib_controls_anchor.class#wiki-a34285645af2703a9501db6fc881e5df), [CanvasGauge](classes_lib_controls_canvasgauge.class#wiki-9d5505a1dda1013cc593556176e8b8ac), [ChartJS](classes_lib_controls_chartjs.class#wiki-be29b916d2f72262a795269b03b3476d), [ChartJS3](classes_lib_controls_chartjs3.class#wiki-f61ac9e96403dcb4a4fb6eb0db91edf9), [ColGroup](classes_lib_controls_table_colgroup.class#wiki-8a52afac54d5704a4730e32189314fcf), [ContextMenu](classes_lib_controls_contextmenu.class#wiki-765b5c592d27653eb7102ee719640108), [Datamap](classes_lib_controls_datamap.class#wiki-4a8000fe260ebee35587382b33433852), [Form](classes_lib_controls_form_form.class#wiki-d359c6df99b25183d81f7d728b71de0e), [GoogleControl](classes_lib_google_googlecontrol.class#wiki-fb737e17205e2271e777caea0f597892), [HtmlList](classes_lib_controls_htmllist.class#wiki-cb19244647ef7f3a4ed7126fb13976dd), [HtmlListItem](classes_lib_controls_htmllistitem.class#wiki-eea26cdf854c66227292ada8c942673e), [Image](classes_lib_controls_image.class#wiki-be53a0541a6d36f6ecb879fa2c584b08), [ImageButton](classes_lib_controls_imagebutton.class#wiki-093cf7039fabbbd9a9506dc26395c739), [ImageLink](classes_lib_controls_imagelink.class#wiki-c40f926ec9d29fb3e38f11c21602aea6), [Input](classes_lib_controls_form_input.class#wiki-324118a6721dd6b8a9b9f4e327df2bf5), [Label](classes_lib_controls_form_label.class#wiki-b021df6aac4654c454f46c77646e745f), [LeafLet](classes_lib_controls_leaflet.class#wiki-2e28bd90d2723f1554bf19d42895119c), [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff), [SimplyScroll](classes_lib_controls_simplyscroll.class#wiki-e53be9bc166f3e98964efe323006b283), [SuperfishMenu](classes_lib_controls_superfishmenu.class#wiki-bf1666fd6bab3dc5d79c02d4225e8398), [SuperfishMenuItem](classes_lib_controls_superfishmenu.class#wiki-6af246f911fb2235db0552e75b1451ff), [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141), [TBody](classes_lib_controls_table_tbody.class#wiki-c6fe630084a297e2eaea2c1fbcb8dbd7), [Td](classes_lib_controls_table_td.class#wiki-7205636bb6ee2cc464c30ce1cda43caa), [TextArea](classes_lib_controls_form_textarea.class#wiki-24f61a4979dc619f0818897243ddb6c6), [TimeFormatEx](classes_lib_controls_locale_timeformatex.class#wiki-3a7c9195fec04ae1196d007e7cd32560), [Toggle](classes_lib_controls_form_toggle.class#wiki-a8875bbe4272c0bdd786cfaaedf77921), [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7), [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce), [uiNavigationItem](classes_lib_jquery-ui_uinavigationitem.class#wiki-83a5cb2672e5c6ec7aa8cdc043ffc1c3), [uiTreeNode](classes_lib_jquery-ui_uitreeview.class#wiki-3a2ddc0bb267df0961adc188f7f37e97), [WdfListing](classes_lib_controls_listing_wdflisting.class#wiki-b37a553739f081e48b2eedc9daebc344)

### <a id='f3512d08b89bab5f595e5e29665388a4'/>addClass
Adds a value to the 'class' attribute.	
Note: you may pass multiple classes at once in a tring space separated: 'cls1 cls2'

Definition: `public function addClass($class)`

Returns: `static`

Parameters:

 * `string $class` CSS class(es)

### <a id='a225983979de43f8beec8814ec49a883'/>addDocReady
**SHORTCUT** [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1)	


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
4. $c->attr(['name'=>'myname','href'=>'my.domain']) sets 'name' and 'href' attribute values	
	
Note: Will return `$this` in cases 3. and 4. (the set cases).

Definition: `public function attr($args)`

Returns: `static|mixed` `$this`, an attribute value or an array of attribute values

Parameters:

 * `mixed $args` Arguments as described

### <a id='d7ba9bbfda42b9657f14ee37ef76150b'/>capture
Overrides [Renderable::capture](classes_base_renderable.class#wiki-d7ba9bbfda42b9657f14ee37ef76150b) to ensure a valid `id`.

Definition: `public function capture($variable)`

Returns: `static`

Parameters:

 * `static $variable` Variable to assign `$this` to

### <a id='4d1d84d9d8d2d946f6b9ab4d1d9b2048'/>CloseTagNeeded
Checks whether this control needs a closing tag (in HTML code).

Definition: `protected function CloseTagNeeded()`

Returns: `bool` true if needed

### <a id='c7a628cba22e28eb17b5f5c6ae2a266a'/>css
Adds a CSS property to the control.	
If value is an integer (or numeric string like '12') 'px' will be added.

Definition: `public function css($name, $value)`

Returns: `static`

Parameters:

 * `string $name` Name of the CSS property (like width, background-image,...)

 * `string $value` Value of the CSS property

### <a id='8d777f385d3dfec8815d20f7496026dc'/>data
data-* attribute Handling	
This work exaclty like [Control::attr](classes_base_control.class#wiki-815be97df65d6c4b510cd07189c5347a) but with all the data-* attributes.

Definition: `public function data($args)`

Returns: `static|mixed` `$this`, a data-attribute value or an array of data-attributes

Parameters:

 * `mixed $args` Arguments as described

### <a id='f38848284c08dcf1d49f1cf0cad930d6'/>IsAllowedAttribute
Checks if the given attribute is valid for a html element like this (depending on tag).

Definition: `protected function IsAllowedAttribute($attr)`

Returns: `bool` true if valid

Parameters:

 * `string $attr` The attribute to check

### <a id='529a05ca6c1263aab080ec4f20754411'/>Make
Static creator method	
This is cabable of creating derivered classes too:	
```php	
Control::Make('div')->content('Doh!');	
TextInput::Make()->css('width','300px');	
```
Arguments will be passed to constructor.

Definition: `public static function Make($args)`

Returns: `static` The created control

Parameters:

 * `mixed $args` Arguments as described

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**INTERNAL** 	
Will be executed on HOOK_PRE_RENDER.	
Adds this controls init code to rendering [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) if root is of that type.

### <a id='96934270558172bb9f6825a3417a1a6e'/>removeAttr
Removes attribute $name.

Definition: `public function removeAttr($name)`

Returns: `static`

Parameters:

 * `string $name` Attribute name

### <a id='cad7720b57614d9a4e3c0c1ff10a9d60'/>removeClass
Removes a value from the 'class' attribute.

Definition: `public function removeClass($class)`

Returns: `static`

Parameters:

 * `string $class` CSS class

### <a id='f1fba75f4b683c82ca210de25fdd8fba'/>removeData
Removes a data-$name attribute.

Definition: `public function removeData($name)`

Returns: `static`

Parameters:

 * `string $name` Data name

### <a id='8feaa50ca223fd78d6e50b2649d94ddc'/>setData
**DEPRECATED** Use [Control::data](classes_base_control.class#wiki-8d777f385d3dfec8815d20f7496026dc) instead	
Set a value to a data-$name attribute.	
Those can be accessed in JS easily using jQuery.data method

### <a id='51e19f59e833beaf5a38207229f438f7'/>setTitle
Sets the title attribute.

Definition: `public function setTitle($title)`

Returns: `static`

Parameters:

 * `string $title` Value for the title-atribute

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** [Renderable::WdfRender](classes_base_renderable.class#wiki-2c457306ffece3e9320051be76a1b4d5)	


### <a id='15c7cbab98febe16433287cfce8c1f6d'/>WdfRenderAsRoot
**OVERRIDE** [Renderable::WdfRenderAsRoot](classes_base_renderable.class#wiki-15c7cbab98febe16433287cfce8c1f6d)	


### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct
Constructs a Control

Definition: `public function __construct($tag)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $tag` The HTML Tag of this control. Default ""

### <a id='85416c4a6608262c5210e698a76d7357'/>__get
**INTERNAL** Magic method __get. See [Member overloading](http://ch2.php.net/manual/en/language.oop5.overloading.php#language.oop5.overloading.members)	


### <a id='d16fa18bd50ed09a8926d6d19545c317'/>__isset
**INTERNAL** Magic method __isset. See [Member overloading](http://ch2.php.net/manual/en/language.oop5.overloading.php#language.oop5.overloading.members)	


### <a id='263c8880e511655f1453c40753d2c0d5'/>__method_exists
**INTERNAL** Checks if this class implements a method.	


### <a id='8f81cccca434aa7ae8e147d0fcfb685f'/>__set
**INTERNAL** Magic method __set. See [Member overloading](http://ch2.php.net/manual/en/language.oop5.overloading.php#language.oop5.overloading.members)	


### <a id='a80f2647eb0e2ee6bca9c774ae942959'/>__toString
These are HTML tags.
Each (1st dimension) array key represents a tag and the value (array) contains
all attributes that are allowed to use with it.

Definition: `public function __toString()`

Returns: NOT DOCUMENTED