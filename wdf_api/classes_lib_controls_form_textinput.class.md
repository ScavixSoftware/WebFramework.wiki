# Classes in file lib\/controls\/form\/textinput.class.php

##  class <a id='c852755f85e80bfa21ab754f8dde93dc'/>TextInput
This is a &lt;input type='text'/&gt;.

**Namespace**: [ScavixWDF\Controls\Form](namespacetree#wiki-46f97e6c7b257b559a53d7e662896058)

**Extends**: [Input](classes_lib_controls_form_input.class#wiki-324118a6721dd6b8a9b9f4e327df2bf5) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='5f1af27a6013e86407931adc3b4edac7'/>setAutoSubmit
Enables form auto-submission on value change.	
This is done by submitting `$(this).closest('form')`

Definition: `public function setAutoSubmit($delay)`

Returns: [TextInput](classes_lib_controls_form_textinput.class#wiki-c852755f85e80bfa21ab754f8dde93dc) $this

Parameters:

 * `int $delay` Delay in milliseconds

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($value=false, $name=false, $class=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $value` A value

 * `string $name` An optional name

 * `string $class` An optional CSS class