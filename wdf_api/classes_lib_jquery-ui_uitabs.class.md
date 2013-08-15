# Classes in file lib/jquery-ui/uitabs.class.php

##  class <a id='822db4d3e2b540d2f72d6a9ac8032520'/>uiTabs
Wraps jQueryUI Tabs	
See http://jqueryui.com/tabs/

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='d2017df0bc7b15857eeea7b1b8d32ef7'/>AddTab
Adds a new tab to the tabcontrol.

Definition: `public function AddTab($label, $content)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) A div container for the tabs content

Parameters:

 * `string $label` Tab-Button label

 * `string $content` Something to add as content

### <a id='b8f7bd6e3cf108a37bf1cf275ab47883'/>AddToTab
Adds contents to a tab.	
This is just a not so nice altervative to method chaining:	
```php	
$tabControl->AddTab('My first tab');	
$tabControl->AddToTab(0,'my content');	
// is equivalent to	
$tabControl->AddTab('My first tab')->content('my content');	
```

Definition: `public function AddToTab($tab_or_index, $content)`

Returns: [uiTabs](classes_lib_jquery-ui_uitabs.class#wiki-822db4d3e2b540d2f72d6a9ac8032520) `$this`

Parameters:

 * `Renderable $tab_or_index` The tab itself or it's zero based index

 * `mixed $content` The conten to be added

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [Control::PreRender](classes_base_control.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='ed29ac17b6f75bc3e7daa287404a35c9'/>SetSelected
Sets the tab to be selected initially.

Definition: `public function SetSelected($tab_or_index)`

Returns: [uiTabs](classes_lib_jquery-ui_uitabs.class#wiki-822db4d3e2b540d2f72d6a9ac8032520) `$this`

Parameters:

 * `Renderable $tab_or_index` The tab itself or it's zero based index

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($options)`

Returns: NOT DOCUMENTED

Parameters:

 * `array $options` See http://api.jqueryui.com/tabs/