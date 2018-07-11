# Classes in file lib\/controls\/form\/input.class.php

##  class <a id='324118a6721dd6b8a9b9f4e327df2bf5'/>Input
This is a basic &lt;input/&gt;.	
Used as base class for all kind of inputs.

**Namespace**: [ScavixWDF\Controls\Form](namespacetree#wiki-46f97e6c7b257b559a53d7e662896058)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [Button](classes_lib_controls_form_button.class#wiki-87b7760f14fbff78d8819291f36ab9a0), [CheckBox](classes_lib_controls_form_checkbox.class#wiki-7ea0f1332ade5b23b34502a3bfe715a2), [FileInput](classes_lib_controls_form_fileinput.class#wiki-3a4c1f3462559faed0b00ac313fe02b6), [HiddenInput](classes_lib_controls_form_hiddeninput.class#wiki-d4a193db772b38106b87b0887113b9b2), [PasswordInput](classes_lib_controls_form_passwordinput.class#wiki-9ddb6c49bc47d6412aed87762fecaf16), [RadioButton](classes_lib_controls_form_radiobutton.class#wiki-ccf0503df958552a245a3593e1063cd8), [SubmitButton](classes_lib_controls_form_submitbutton.class#wiki-103a6245152f9c38b7a8a7129cea7b70), [TextInput](classes_lib_controls_form_textinput.class#wiki-c852755f85e80bfa21ab754f8dde93dc)

### <a id='7ce58342490f2719632c99a1a5e38d1b'/>CreateLabel
Creates a label element for this input.	
Note that this only ensures that the label is correctly assigned to this input.	
It will not add it somewhere!

Definition: `public function CreateLabel($text)`

Returns: [Label](classes_lib_controls_form_label.class#wiki-b021df6aac4654c454f46c77646e745f) The created label element

Parameters:

 * `string $text` Text for the label

### <a id='de5d7a1c8b618fecc81bd22b79ef798a'/>setName
Sets the name attribute.

Definition: `public function setName($name)`

Returns: [Input](classes_lib_controls_form_input.class#wiki-324118a6721dd6b8a9b9f4e327df2bf5) `$this`

Parameters:

 * `string $name` The type

### <a id='f51810adfc3473acf04e9ce443c01880'/>setType
Sets the type attribute.

Definition: `public function setType($type)`

Returns: [Input](classes_lib_controls_form_input.class#wiki-324118a6721dd6b8a9b9f4e327df2bf5) `$this`

Parameters:

 * `string $type` The type

### <a id='d8d86578aa4d5afff64c0b98a9a7bb8f'/>setValue
Sets the value attribute.

Definition: `public function setValue($value)`

Returns: [Input](classes_lib_controls_form_input.class#wiki-324118a6721dd6b8a9b9f4e327df2bf5) `$this`

Parameters:

 * `string $value` The value