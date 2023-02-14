# Classes in file lib\/jquery-ui\/dialog\/uimessagebox.class.php

##  class <a id='2d3a18da87922404ba6d094c4734a90b'/>uiMessageBox
Displays a uiDialog with an OK button.

**Namespace**: [ScavixWDF\JQueryUI\Dialog](namespacetree#wiki-5e51f823587592e9fb5c90a4bcbe462f)

**Extends**: [uiDialog](classes_lib_jquery-ui_dialog_uidialog.class#wiki-afe7677de4b2801983c9b4f86648fd1a) &raquo; [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='902b0d55fddef6f8d651fe1035b7d4bd'/>Error
Creates a new uiMessageBox as error.

Definition: `public static function Error($message)`

Returns: `static` A new uiMessagebox

Parameters:

 * `string $message` Error text

### <a id='d11c7e9c409c6ca80008c5dd01d44d1e'/>Hint
Creates a new uiMessageBox as hint.

Definition: `public static function Hint($message)`

Returns: `static` A new uiMessagebox

Parameters:

 * `string $message` Hint text

### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct


Definition: `public function __construct($message_text, $type, $title)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $message_text` Message text

 * `string $type` Defines the css class, so you may use this to style different kinds of messages

 * `string $title` A title