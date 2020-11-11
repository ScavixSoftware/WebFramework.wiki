# Classes in file lib\/jquery-ui\/dialog\/uimessagebox.class.php

##  class <a id='2d3a18da87922404ba6d094c4734a90b'/>uiMessageBox
Displays a uiDialog with an OK button.

**Namespace**: [ScavixWDF\JQueryUI\Dialog](namespacetree#wiki-5e51f823587592e9fb5c90a4bcbe462f)

**Extends**: [uiDialog](classes_lib_jquery-ui_dialog_uidialog.class#wiki-afe7677de4b2801983c9b4f86648fd1a) &raquo; [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='902b0d55fddef6f8d651fe1035b7d4bd'/>Error
Creates a new uiMessageBox as error.

Definition: `public static function Error($message)`

Returns: [uiMessageBox](classes_lib_jquery-ui_dialog_uimessagebox.class#wiki-2d3a18da87922404ba6d094c4734a90b) A new uiMessagebox

Parameters:

 * `string $message` Error text

### <a id='d11c7e9c409c6ca80008c5dd01d44d1e'/>Hint
Creates a new uiMessageBox as hint.

Definition: `public static function Hint($message)`

Returns: `uiMessagebox` A new uiMessagebox

Parameters:

 * `string $message` Hint text

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($message_text, $type, $title)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $message_text` Message text

 * `string $type` Defines the css class, so you may use this to style different kinds of messages

 * `string $title` A title