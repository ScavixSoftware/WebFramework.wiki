# Classes in file lib/controls/form/checkbox.class.php

##  class <a id='7ea0f1332ade5b23b34502a3bfe715a2'/>CheckBox
Represents a checkbox.

**Namespace**: [ScavixWDF\Controls\Form](namespacetree#wiki-46f97e6c7b257b559a53d7e662896058)

**Extends**: [Input](classes_lib_controls_form_input.class#wiki-324118a6721dd6b8a9b9f4e327df2bf5) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='7ce58342490f2719632c99a1a5e38d1b'/>CreateLabel
Creates a label element for this checkbox.	
Note that this only ensures that the label is correctly assigne to this checkbox.	
It will not add it somewhere!

Definition: `public function CreateLabel($text)`

Returns: [Label](classes_lib_controls_form_label.class#wiki-b021df6aac4654c454f46c77646e745f) The created label element

Parameters:

 * `string $text` Text for the label

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($name=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $name` The name