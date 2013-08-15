# Classes in file lib/jquery-ui/uidatepicker.class.php

##  class <a id='6d37b080f8a224acfbb4314cea184b80'/>uiDatePicker
Wraps a jQueryUI DatePicker	
See http://jqueryui.com/datepicker/

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [uiDateTimePicker](classes_lib_jquery-ui_uidatetimepicker.class#wiki-571f22afdcad7b7e2c48900b22b56311)

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [Control::PreRender](classes_base_control.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='347ee8e45e565571451e00a1da9ae46a'/>SetCulture
Sets the culture.

Definition: `public function SetCulture($cultureInfo)`

Returns: [uiDatePicker](classes_lib_jquery-ui_uidatepicker.class#wiki-6d37b080f8a224acfbb4314cea184b80) `$this`

Parameters:

 * `CultureInfo $cultureInfo` The (new) culture

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($value=false, $inline=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `mixed $value` The default value

 * `bool $inline` If true will be displayed inline