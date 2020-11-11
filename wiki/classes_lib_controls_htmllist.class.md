# Classes in file lib\/controls\/htmllist.class.php

##  class <a id='cb19244647ef7f3a4ed7126fb13976dd'/>HtmlList
Represents an (un-)ordered list in HTML (ul/ol)	
Usefule if you want to bind AJAX to navigation which is often created as list.

**Namespace**: [ScavixWDF\Controls](namespacetree#wiki-afbdd231deebc87eb0f6baa6e7bb6d72)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='55c0010271ffa56800e55196d9acd283'/>AddItem
Adds an item to the list.

Definition: `public function AddItem($content, $id)`

Returns: [HtmlListItem](classes_lib_controls_htmllistitem.class#wiki-eea26cdf854c66227292ada8c942673e) Created item or null if `is_empty($content)`

Parameters:

 * `mixed $content` Content to be added

 * `string $id` Optional id for the created item

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($id, $listType)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $id` Id to be set

 * `string $listType` Type of list (ol|ul)