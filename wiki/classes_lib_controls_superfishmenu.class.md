# Classes in file lib\/controls\/superfishmenu.class.php

##  class <a id='bf1666fd6bab3dc5d79c02d4225e8398'/>SuperfishMenu
Wraps a superfish menu control	
See http://users.tpg.com.au/j_birch/plugins/superfish/

**Namespace**: [ScavixWDF\Controls](namespacetree#wiki-afbdd231deebc87eb0f6baa6e7bb6d72)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='ccc92040c173cd0b9c6cc558f6646aa2'/>AddExternalItem
Adds a new item to an external URL	
Use this if you want something outide your app to be referenced.

Definition: `public function AddExternalItem($label, $href)`

Returns: [SuperfishMenuItem](classes_lib_controls_superfishmenu.class#wiki-6af246f911fb2235db0552e75b1451ff) The created item

Parameters:

 * `string $label` Item label

 * `string $href` URL to be redirected to

### <a id='55c0010271ffa56800e55196d9acd283'/>AddItem
Adds an item	
New item will be top-level navigation item

Definition: `public function AddItem($label, $controller, $event, $data)`

Returns: [SuperfishMenuItem](classes_lib_controls_superfishmenu.class#wiki-6af246f911fb2235db0552e75b1451ff) The created item

Parameters:

 * `string $label` Item label

 * `mixed $controller` Controller object or id

 * `string $event` Handler method

 * `mixed $data` Array or urlencoded string containing additional data to be passed

### <a id='d4d2134acebcf101c5157395a5c298dd'/>DetectSelected
Tries to figure out the item that must have the focus	
Will then set it active and return

Definition: `public function DetectSelected()`

Returns: `void`

### <a id='0f408f3d113b2072ce2055e1b23995b6'/>GetItems
Gets all top-level items.

Definition: `public function GetItems()`

Returns: `array` List of [SuperfishMenuItem](classes_lib_controls_superfishmenu.class#wiki-6af246f911fb2235db0552e75b1451ff) objects

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** [Control::WdfRender](classes_base_control.class#wiki-2c457306ffece3e9320051be76a1b4d5)	


##  class <a id='6af246f911fb2235db0552e75b1451ff'/>SuperfishMenuItem
Represents a menu item in a [SuperfishMenu](classes_lib_controls_superfishmenu.class#wiki-bf1666fd6bab3dc5d79c02d4225e8398).	
May also be a subitem to another [SuperfishMenuItem](classes_lib_controls_superfishmenu.class#wiki-6af246f911fb2235db0552e75b1451ff)

**Namespace**: [ScavixWDF\Controls](namespacetree#wiki-afbdd231deebc87eb0f6baa6e7bb6d72)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='ccc92040c173cd0b9c6cc558f6646aa2'/>AddExternalItem
Adds a subitem to an external URL	
Use this if you want something outide your app to be referenced.

Definition: `public function AddExternalItem($label, $href)`

Returns: [SuperfishMenuItem](classes_lib_controls_superfishmenu.class#wiki-6af246f911fb2235db0552e75b1451ff) The created item

Parameters:

 * `string $label` Item label

 * `string $href` URL to be redirected to

### <a id='55c0010271ffa56800e55196d9acd283'/>AddItem
Adds a subitem.

Definition: `public function AddItem($label, $controller, $event, $data)`

Returns: [SuperfishMenuItem](classes_lib_controls_superfishmenu.class#wiki-6af246f911fb2235db0552e75b1451ff) The created item

Parameters:

 * `string $label` Item label

 * `mixed $controller` Controller object or id

 * `string $event` Handler method

 * `mixed $data` Array or urlencoded string containing additional data to be passed

### <a id='0f408f3d113b2072ce2055e1b23995b6'/>GetItems
Gets all subitems.

Definition: `public function GetItems()`

Returns: `array` List of [SuperfishMenuItem](classes_lib_controls_superfishmenu.class#wiki-6af246f911fb2235db0552e75b1451ff) objects

### <a id='ed29ac17b6f75bc3e7daa287404a35c9'/>SetSelected
Sets this item selected	
This means that it will be shown as the current one.	
Note that there may be two selected items: one top-level, and one of it's subitems

Definition: `public function SetSelected()`

Returns: `void`

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** [Control::WdfRender](classes_base_control.class#wiki-2c457306ffece3e9320051be76a1b4d5)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($label, $controller, $event, $data)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $label` Item label

 * `mixed $controller` Controller object or id

 * `string $event` Handler method

 * `mixed $data` Array or urlencoded string containing additional data to be passed