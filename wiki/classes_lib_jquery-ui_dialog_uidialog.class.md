# Classes in file lib\/jquery-ui\/dialog\/uidialog.class.php

##  class <a id='afe7677de4b2801983c9b4f86648fd1a'/>uiDialog
Wraps a jQueryUI Dialog	
See http://jqueryui.com/dialog/

**Namespace**: [ScavixWDF\JQueryUI\Dialog](namespacetree#wiki-5e51f823587592e9fb5c90a4bcbe462f)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [uiConfirmation](classes_lib_jquery-ui_dialog_uiconfirmation.class#wiki-a02e0b0dde7d80937c36d0957fe18ccb), [uiFormDialog](classes_lib_jquery-ui_dialog_uiformdialog.class#wiki-ed5129175a821bdcc382728f5c7afe1e), [uiMessageBox](classes_lib_jquery-ui_dialog_uimessagebox.class#wiki-2d3a18da87922404ba6d094c4734a90b), [uiTableLayoutDialog](classes_lib_jquery-ui_dialog_uitablelayoutdialog.class#wiki-926c8fbadc1c4337ab790453530f2d3b)

### <a id='05781e4bd802cf6c986208d378bde457'/>AddButton
Adds a button to the dialog.

Definition: `public function AddButton($label, $action, $prepend=false)`

Returns: [uiDialog](classes_lib_jquery-ui_dialog_uidialog.class#wiki-afe7677de4b2801983c9b4f86648fd1a) `$this`

Parameters:

 * `string $label` Button text

 * `string $action` JS code for button click event

 * `string $prepend` If true will prepend the button, else append

### <a id='569e309cef020f7dee130812c4d8d6eb'/>AddCloseButton
Adds a close button.

Definition: `public function AddCloseButton($label, $action=false)`

Returns: [uiDialog](classes_lib_jquery-ui_dialog_uidialog.class#wiki-afe7677de4b2801983c9b4f86648fd1a) `$this`

Parameters:

 * `string $label` Close button text

 * `string $action` Action to be performed on click, defaults to the standard close action

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [uiControl::PreRender](classes_lib_jquery-ui_uicontrol.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='94c4a1050920e676e13299adc8bce529'/>SetButton
**SHORTCUT** [uiDialog::AddButton](classes_lib_jquery-ui_dialog_uidialog.class#wiki-05781e4bd802cf6c986208d378bde457)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($title, $options)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $title` The dialogs title

 * `array $options` See http://api.jqueryui.com/dialog/