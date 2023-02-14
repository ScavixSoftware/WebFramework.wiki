# Classes in file lib\/controls\/anchor.class.php

##  class <a id='a34285645af2703a9501db6fc881e5df'/>Anchor
HTML anchor element	
Wraped as control to allow to inherit from this class and add code for AJAX handling in that derivered classes.

**Namespace**: [ScavixWDF\Controls](namespacetree#wiki-afbdd231deebc87eb0f6baa6e7bb6d72)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='97e7c9a7d06eac006a28bf05467fcc8b'/>Link
Shortcut to create textbased links.

Definition: `public static function Link($label, $controller, $event, $data)`

Returns: `static`

Parameters:

 * `string $label` Link text

 * `string $controller` Target controller

 * `string $event` optional Target event

 * `array|string $data` optional URL parameters

### <a id='81ceb48a978444906d80119200aa358d'/>Void
Creates an [Anchor](classes_lib_controls_anchor.class#wiki-a34285645af2703a9501db6fc881e5df) with 'href="javascript:void(0)"'.

Definition: `public static function Void($label)`

Returns: `static`

Parameters:

 * `mixed $label` Initial content

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** Ensures that there's a valid href attribute, if not adds "#" to it.	


### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct
Create a new HTML anchor element.

Definition: `public function __construct($href, $label, $class, $target)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $href` The href attribute

 * `string $label` The anchor text

 * `string $class` The CSS class

 * `string $target` The target attribute