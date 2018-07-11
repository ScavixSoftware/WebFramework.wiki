# Classes in file lib\/jquery-ui\/uitreeview.class.php

##  class <a id='6866d79c9c16f07e6f78610966129cd7'/>uiTreeView
A TreeView control.	
Nodes are represented by [uiTreeNode](classes_lib_jquery-ui_uitreeview.class#wiki-3a2ddc0bb267df0961adc188f7f37e97) objects

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='2883f519a4af4a2339b7ce8230b1d2cd'/>AddRootNode
Adds a root node to the tree	
Returns the node object so you may chain adding subnodes:	
```php	
$sub = uiTreeView::Make()->AddRootNode("Root1")->AddNode("Subnode 1");	
$sub->AddNode("Subnode 2);	
```

Definition: `public function AddRootNode($text, $class)`

Returns: [uiTreeNode](classes_lib_jquery-ui_uitreeview.class#wiki-3a2ddc0bb267df0961adc188f7f37e97) The new node

Parameters:

 * `type $text` Label of the node

 * `type $class` Optional css class

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [uiControl::PreRender](classes_lib_jquery-ui_uicontrol.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($url=false, $nodeSelected=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $url` Optional URL to load data from

 * `string $nodeSelected` JS callback function to call when a node has been selected

##  class <a id='3a2ddc0bb267df0961adc188f7f37e97'/>uiTreeNode
Represents a tree node in a [uiTreeView](classes_lib_jquery-ui_uitreeview.class#wiki-6866d79c9c16f07e6f78610966129cd7).

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='743868f13812c063ca738195c516a65c'/>AddNode
Adds a subnode.	
This creates a new [uiTreeNode](classes_lib_jquery-ui_uitreeview.class#wiki-3a2ddc0bb267df0961adc188f7f37e97) object and returns it for method chaining:	
```php	
$sub = uiTreeView::Make()->AddRootNode("Root1")->AddNode("Subnode 1");	
$sub->AddNode("Subnode 2);	
```

Definition: `public function AddNode($text)`

Returns: [uiTreeNode](classes_lib_jquery-ui_uitreeview.class#wiki-3a2ddc0bb267df0961adc188f7f37e97) The created node

Parameters:

 * `string $text` Subnode label text

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
No need to call this manually, use [uiTreeView::AddRootNode](classes_lib_jquery-ui_uitreeview.class#wiki-2883f519a4af4a2339b7ce8230b1d2cd)() instead.

Definition: `public function __initialize($text)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $text` Node label text