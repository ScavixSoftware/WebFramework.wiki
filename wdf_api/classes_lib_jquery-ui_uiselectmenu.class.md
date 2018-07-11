# Classes in file lib\/jquery-ui\/uiselectmenu.class.php

##  class <a id='c23e14433cdb97aa2da8a6f1f959ede2'/>uiSelectMenu
This is a custom select.	
See http://www.filamentgroup.com/lab/jquery_ui_selectmenu_an_aria_accessible_plugin_for_styling_a_html_select/	
this component is only very few tested	
known issue: weird effects in uiDialog

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='0e6a6b9eb32a4d55f277d45eff74250d'/>AddOption
Adds an option to the selectmenu.

Definition: `public function AddOption($name, $value, $icon=false)`

Returns: `void`

Parameters:

 * `string $name` The label

 * `mixed $value` The value

 * `string $icon` An image as icon

### <a id='ed29ac17b6f75bc3e7daa287404a35c9'/>SetSelected
Defines the selected option.

Definition: `public function SetSelected($value)`

Returns: `void`

Parameters:

 * `mixed $value` The selected value

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($options)`

Returns: NOT DOCUMENTED

Parameters:

 * `array $options` See http://www.filamentgroup.com/lab/jquery_ui_selectmenu_an_aria_accessible_plugin_for_styling_a_html_select/