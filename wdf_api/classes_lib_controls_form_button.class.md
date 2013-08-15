# Classes in file lib/controls/form/button.class.php

##  class <a id='87b7760f14fbff78d8819291f36ab9a0'/>Button
This is an &lt;input type=button/&gt;.

**Namespace**: [ScavixWDF\Controls\Form](namespacetree#wiki-46f97e6c7b257b559a53d7e662896058)

**Extends**: [Input](classes_lib_controls_form_input.class#wiki-324118a6721dd6b8a9b9f4e327df2bf5) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
Creates a Button.	
Note that you can safely ignore all but the $label argument if your new button	
shall not redirect elsewhere on click.

Definition: `public function __initialize($label, $controller, $event, $data)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $label` Label text

 * `string $controller` Controller for click redirect

 * `string $event` Event for click redirect

 * `mixed $data` Data for click redirect