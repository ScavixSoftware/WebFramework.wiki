# Classes in file lib\/jquery-ui\/uibutton.class.php

##  class <a id='5e904064988fda78cbf907dbf1dc9293'/>uiButton
Wrapper around jQueryUI Butto	
See http://jqueryui.com/button/

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='982f4b0f3e972d5bbc10de722b9f2d4a'/>LinkTo
Creates javascript code to redirect elsewhere on button click.

Definition: `public function LinkTo($controller, $method, $data)`

Returns: `static`

Parameters:

 * `mixed $controller` The controller to be loaded (can be [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) or string)

 * `string $method` The method to be executed

 * `array|string $data` Optional data to be passed

### <a id='529a05ca6c1263aab080ec4f20754411'/>Make
**DEPRECATED** Use [uiButton::Textual](classes_lib_jquery-ui_uibutton.class#wiki-a2fb9a703d274288448da0270a1eeb1a) instead	
Overrides [Control::Make](classes_base_control.class#wiki-529a05ca6c1263aab080ec4f20754411) with own logic.

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [uiControl::PreRender](classes_lib_jquery-ui_uicontrol.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='012a899bcaa9b064b824ff0ba35eaed6'/>setIcon
Sets the [uiButton](classes_lib_jquery-ui_uibutton.class#wiki-5e904064988fda78cbf907dbf1dc9293)s icon.

Definition: `public function setIcon($icon)`

Returns: `static`

Parameters:

 * `string $icon` Valid [uiControl::Icon](classes_lib_jquery-ui_uicontrol.class#wiki-817434295a673aed431435658b65d9a7)

### <a id='a2fb9a703d274288448da0270a1eeb1a'/>Textual
Button creation shortcut

Definition: `public static function Textual($label, $onclick=false)`

Returns: [uiButton](classes_lib_jquery-ui_uibutton.class#wiki-5e904064988fda78cbf907dbf1dc9293) The new button

Parameters:

 * `string $label` Label

 * `string $onclick` OnClick JS code

### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct


Definition: `public function __construct($text, $icon=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $text` Label

 * `string $icon` Valid [uiControl::Icon](classes_lib_jquery-ui_uicontrol.class#wiki-817434295a673aed431435658b65d9a7)