# Classes in file lib\/jquery-ui\/dialog\/uitablelayoutdialog.class.php

##  class <a id='926c8fbadc1c4337ab790453530f2d3b'/>uiTableLayoutDialog
Dialog that displayd data in two columns.	
This is handy for option dialogs with label-input pairs.

**Namespace**: [ScavixWDF\JQueryUI\Dialog](namespacetree#wiki-5e51f823587592e9fb5c90a4bcbe462f)

**Extends**: [uiDialog](classes_lib_jquery-ui_dialog_uidialog.class#wiki-afe7677de4b2801983c9b4f86648fd1a) &raquo; [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='aeef9c6b49d5fe0f6feab2c43fa1a7fb'/>AddLine
Adds a line to the diaklog.

Definition: `public function AddLine($label, $control=false)`

Returns: [uiTableLayoutDialog](classes_lib_jquery-ui_dialog_uitablelayoutdialog.class#wiki-926c8fbadc1c4337ab790453530f2d3b) `$this`

Parameters:

 * `mixed $label` Label for the first column

 * `mixed $control` Control for the second column

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($title, $options)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $title` Dialog title

 * `array $options` Options as in [uiDialog](classes_lib_jquery-ui_dialog_uidialog.class#wiki-afe7677de4b2801983c9b4f86648fd1a)