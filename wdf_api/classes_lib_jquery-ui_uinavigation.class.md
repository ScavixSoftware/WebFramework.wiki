# Classes in file lib\/jquery-ui\/uinavigation.class.php

##  class <a id='4c07ec3f37605cba60bb88fd88f3fb85'/>uiNavigation
This is a MenuBar like control.	
Note: This is work in progress

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='55c0010271ffa56800e55196d9acd283'/>AddItem
Adds an item to the menu.

Definition: `public function AddItem($label, $href=false)`

Returns: [uiNavigationItem](classes_lib_jquery-ui_uinavigationitem.class#wiki-83a5cb2672e5c6ec7aa8cdc043ffc1c3) The created item

Parameters:

 * `string $label` Item label

 * `string $href` Link to open if clicked

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($is_sub_navigation=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `bool $is_sub_navigation` If true acts as submenu