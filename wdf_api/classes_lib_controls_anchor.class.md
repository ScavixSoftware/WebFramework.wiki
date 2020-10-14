# Classes in file lib\/controls\/anchor.class.php

##  class <a id='a34285645af2703a9501db6fc881e5df'/>Anchor
HTML anchor element	
Wraped as control to allow to inherit from this class and add code for AJAX handling in that derivered classes.

**Namespace**: [ScavixWDF\Controls](namespacetree#wiki-afbdd231deebc87eb0f6baa6e7bb6d72)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='81ceb48a978444906d80119200aa358d'/>Void
Creates an [Anchor](classes_lib_controls_anchor.class#wiki-a34285645af2703a9501db6fc881e5df) with 'href="javascript:void(0)"'.

Definition: `public static function Void($label)`

Returns: [Anchor](classes_lib_controls_anchor.class#wiki-a34285645af2703a9501db6fc881e5df)

Parameters:

 * `mixed $label` Initial content

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** Ensures that there's a valid href attribute, if not adds "#" to it.	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
Create a new HTML anchor element.

Definition: `public function __initialize($href, $label, $class, $target)`

Returns: `void`

Parameters:

 * `string $href` The href attribute

 * `string $label` The anchor text

 * `string $class` The CSS class

 * `string $target` The target attribute