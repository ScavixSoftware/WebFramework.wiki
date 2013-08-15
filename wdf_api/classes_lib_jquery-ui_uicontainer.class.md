# Classes in file lib/jquery-ui/uicontainer.class.php

##  class <a id='6ac97d2f6ea159e00070ecb6d3dd5800'/>uiContainer
This is a container for UI elements.	
May be deprecated, we used it in the past for widget based UI designs.	
It's kind of a dialog, but not exactly and contain clickable icons in the header.

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='05781e4bd802cf6c986208d378bde457'/>AddButton
Adds a button to the header section.

Definition: `public function AddButton($icon, $function)`

Returns: [uiContainer](classes_lib_jquery-ui_uicontainer.class#wiki-6ac97d2f6ea159e00070ecb6d3dd5800) `$this`

Parameters:

 * `string $icon` A valid [uiControl::Icon](classes_lib_jquery-ui_uicontrol.class#wiki-817434295a673aed431435658b65d9a7)

 * `string $function` JS code to be executed on click

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [Control::PreRender](classes_base_control.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($title, $options)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $title` Title for header section

 * `options $options` 