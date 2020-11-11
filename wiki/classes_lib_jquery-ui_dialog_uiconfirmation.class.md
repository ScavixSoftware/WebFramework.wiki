# Classes in file lib\/jquery-ui\/dialog\/uiconfirmation.class.php

##  class <a id='a02e0b0dde7d80937c36d0957fe18ccb'/>uiConfirmation
Displays a confirmation dialog.	
This is basically a normal modal [uiDialog](classes_lib_jquery-ui_dialog_uidialog.class#wiki-afe7677de4b2801983c9b4f86648fd1a) with a predefined set of buttons.

**Namespace**: [ScavixWDF\JQueryUI\Dialog](namespacetree#wiki-5e51f823587592e9fb5c90a4bcbe462f)

**Extends**: [uiDialog](classes_lib_jquery-ui_dialog_uidialog.class#wiki-afe7677de4b2801983c9b4f86648fd1a) &raquo; [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='20d5cf00e1f972aa69ac512d168e2be6'/>SetOkCallback
Set the callback for the positive button.

Definition: `public function SetOkCallback($action)`

Returns: [uiConfirmation](classes_lib_jquery-ui_dialog_uiconfirmation.class#wiki-a02e0b0dde7d80937c36d0957fe18ccb) `$this`

Parameters:

 * `string $action` JS code to be executed when the positive button is clicked (OK, YES)

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
Creates a new uiConfirmation object.	
The $text_base argument in fact defines two texts in one (and assumes you are using translations!):	
It will be prefixed with 'TXT_' and 'TITLE_' and that two constants will be used.	
Sample: 'CONFIRMATION' will become 'TXT_CONFIRMATION' and 'TITLE_CONFIRMATION'.

Definition: `public function __initialize($text_base, $ok_callback=false, $button_mode=self)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $text_base` base of confirmation text.

 * `string $ok_callback` JS code to be executed when the positive button is clicked (OK, YES)

 * `int $button_mode` uiConfirmation::OK_CANCEL or uiConfirmation::YES_NO