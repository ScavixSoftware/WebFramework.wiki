# Classes in file lib\/controls\/form\/form.class.php

##  class <a id='d359c6df99b25183d81f7d728b71de0e'/>Form
Wraps an HTML &ltform&gt; element.

**Namespace**: [ScavixWDF\Controls\Form](namespacetree#wiki-46f97e6c7b257b559a53d7e662896058)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='0ef9c66b9ac62719c781d2a6faa80d11'/>AddCheckbox
**SHORTCUT** [Form::AddInput](classes_lib_controls_form_form.class#wiki-07622e7dca9f7f3ef2549e33dc4620d8)('checkbox',$name,$value)	


### <a id='e6cc9a4187b8d036772e281b73bae25d'/>AddFile
**SHORTCUT** [Form::AddInput](classes_lib_controls_form_form.class#wiki-07622e7dca9f7f3ef2549e33dc4620d8)('file',$name,$value)	


### <a id='11c734b1868d6ce5ddc7a57eaf969e83'/>AddHidden
**SHORTCUT** [Form::AddInput](classes_lib_controls_form_form.class#wiki-07622e7dca9f7f3ef2549e33dc4620d8)('hidden',$name,$value)	


### <a id='6f6c27bf6a1ebeb5eb9a972a24c4b9bd'/>addHiddenData
Creates a set of hidden inputs from data.

Definition: `public function addHiddenData($data)`

Returns: [Form](classes_lib_controls_form_form.class#wiki-d359c6df99b25183d81f7d728b71de0e) $this

Parameters:

 * `array $data` name-value pairs of data

### <a id='07622e7dca9f7f3ef2549e33dc4620d8'/>AddInput
Creates and adds an input control	
$type may be one of: 'text' 'password' 'hidden' 'file' 'checkbox'	
returns objects of type [TextInput](classes_lib_controls_form_textinput.class#wiki-c852755f85e80bfa21ab754f8dde93dc) [PasswordInput](classes_lib_controls_form_passwordinput.class#wiki-9ddb6c49bc47d6412aed87762fecaf16) [HiddenInput](classes_lib_controls_form_hiddeninput.class#wiki-d4a193db772b38106b87b0887113b9b2) [FileInput](classes_lib_controls_form_fileinput.class#wiki-3a4c1f3462559faed0b00ac313fe02b6) [CheckBox](classes_lib_controls_form_checkbox.class#wiki-7ea0f1332ade5b23b34502a3bfe715a2)

Definition: `public function AddInput($type, $name, $value)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) The created control

Parameters:

 * `string $type` See above for valid values

 * `string $name` name for the element created

 * `string $value` Value to be assigned (may be any valuetype)

### <a id='b95a6771bc916561cadd4301a60a2655'/>AddPassword
**SHORTCUT** [Form::AddInput](classes_lib_controls_form_form.class#wiki-07622e7dca9f7f3ef2549e33dc4620d8)('password',$name,$value)	


### <a id='4f31dd21ecc448d455f08dd1f7f6841a'/>AddSelect
**SHORTCUT** [Form::AddInput](classes_lib_controls_form_form.class#wiki-07622e7dca9f7f3ef2549e33dc4620d8)('file',$name,$value)	


### <a id='4d628d5217c4bcc912733e5e1f979e53'/>AddSubmit
Creates and adds a [SubmitButton](classes_lib_controls_form_submitbutton.class#wiki-103a6245152f9c38b7a8a7129cea7b70).

Definition: `public function AddSubmit($label)`

Returns: [SubmitButton](classes_lib_controls_form_submitbutton.class#wiki-103a6245152f9c38b7a8a7129cea7b70) The created button

Parameters:

 * `string $label` Label of the button

### <a id='d0cc376956b16342c1800d46e3c898f1'/>AddText
**SHORTCUT** [Form::AddInput](classes_lib_controls_form_form.class#wiki-07622e7dca9f7f3ef2549e33dc4620d8)('text',$name,$value)	


### <a id='931fe2f69286572965105bf3397a3462'/>AddTextArea
**SHORTCUT** [Form::AddInput](classes_lib_controls_form_form.class#wiki-07622e7dca9f7f3ef2549e33dc4620d8)('textarea',$name,$value)	


### <a id='73817ea1b43c35d6fb86115db1c8f5c6'/>AjaxSubmitTo
Creates a standard AJAX submit action	
Will create everything needed to post this form via AJAX to a PHP-side handler.

Definition: `public function AjaxSubmitTo($controller, $event)`

Returns: [Form](classes_lib_controls_form_form.class#wiki-d359c6df99b25183d81f7d728b71de0e) `$this`

Parameters:

 * `object $controller` Handler object

 * `string $event` Handler method name

### <a id='3f1bf63277a6ada947a880b51a6454ea'/>setAction
**SHORTCUT** [Control::attr](classes_base_control.class#wiki-815be97df65d6c4b510cd07189c5347a)	
