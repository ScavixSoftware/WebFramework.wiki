# Classes in file lib\/jquery-ui\/uibuttonset.class.php

##  class <a id='18d517626b83f4dbf0146d1a9ed3d168'/>uiButtonSet
Wraps a button set.	
See http://jqueryui.com/button/#radio

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='05781e4bd802cf6c986208d378bde457'/>AddButton
Adds a button to the set.

Definition: `public function AddButton($label, $click_event=false, $icon=false)`

Returns: [RadioButton](classes_lib_controls_form_radiobutton.class#wiki-ccf0503df958552a245a3593e1063cd8) The created button

Parameters:

 * `string $label` Button text

 * `string $click_event` Click action (JS)

 * `string $icon` A valid [uiControl::Icon](classes_lib_jquery-ui_uicontrol.class#wiki-817434295a673aed431435658b65d9a7)

### <a id='e9715566701c5e575f0ef86b32eb268e'/>AddEventToButton
Assigns an event to a button.

Definition: `public function AddEventToButton($button_id, $event, $function)`

Returns: [uiButtonSet](classes_lib_jquery-ui_uibuttonset.class#wiki-18d517626b83f4dbf0146d1a9ed3d168) `$this`

Parameters:

 * `string $button_id` the target button id

 * `string $event` a jQuery event e.g click

 * `string $function` JS code

### <a id='c0bfe971d8e7d1ec5a6b7e213f43489d'/>ChangeLabel
Change a buttons label.

Definition: `public function ChangeLabel($button_id, $label)`

Returns: [uiButtonSet](classes_lib_jquery-ui_uibuttonset.class#wiki-18d517626b83f4dbf0146d1a9ed3d168) `$this`

Parameters:

 * `string $button_id` the target button id

 * `string $label` the new label

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [uiControl::PreRender](classes_lib_jquery-ui_uicontrol.class#wiki-9f8f53680b26c10da3b993add473b9e0)	
