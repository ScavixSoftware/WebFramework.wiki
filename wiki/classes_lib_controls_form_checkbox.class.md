# Classes in file lib\/controls\/form\/checkbox.class.php

##  class <a id='7ea0f1332ade5b23b34502a3bfe715a2'/>CheckBox
Represents a checkbox.

**Namespace**: [ScavixWDF\Controls\Form](namespacetree#wiki-46f97e6c7b257b559a53d7e662896058)

**Extends**: [Input](classes_lib_controls_form_input.class#wiki-324118a6721dd6b8a9b9f4e327df2bf5) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='5f1af27a6013e86407931adc3b4edac7'/>setAutoSubmit
Enables form auto-submission on value change.	
This is done by submitting `$(this).closest('form')`

Definition: `public function setAutoSubmit($on=true)`

Returns: `static`

Parameters:

 * `bool $on` if true, activates, else stops

### <a id='6cae9cc52b5db860568d4fcdc6c8d26a'/>setChecked
Sets if checked or not.

Definition: `public function setChecked($on)`

Returns: `static`

Parameters:

 * `bool $on` true for checked, false for unchecked

### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct


Definition: `public function __construct($name=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $name` The name