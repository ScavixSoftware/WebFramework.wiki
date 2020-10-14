# Classes in file lib\/controls\/form\/select.class.php

##  class <a id='e0626222614bdee31951d84c64e5e9ff'/>Select
Represents a select element.

**Namespace**: [ScavixWDF\Controls\Form](namespacetree#wiki-46f97e6c7b257b559a53d7e662896058)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [CurrencyFormatSelect](classes_lib_controls_locale_currencyformatselect.class#wiki-896b77430c88bb30f6e13243b2ab777e), [CurrencySelect](classes_lib_controls_locale_currencyselect.class#wiki-61082e690caaa824e0a89c2a1e0e7d4d), [DateTimeFormatSelect](classes_lib_controls_locale_datetimeformatselect.class#wiki-1f2e427f261322c48aca7e8d93d72026), [LanguageSelect](classes_lib_controls_locale_languageselect.class#wiki-024efd5411a9a2884209f4046fc29276), [RegionSelect](classes_lib_controls_locale_regionselect.class#wiki-24821a092b746a0ecdbf5d259251bf56), [TimezoneSelect](classes_lib_controls_locale_timezoneselect.class#wiki-26759f91f29a14a03e0041a43a237d4a)

### <a id='8d74cb3cc688c778dcb6bda878aec846'/>AddGroup
Creates an optgroup element.

Definition: `public function AddGroup($label, $disabled=false)`

Returns: [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) `$this`

Parameters:

 * `string $label` The label text

 * `bool $disabled` True if disabled

### <a id='0e6a6b9eb32a4d55f277d45eff74250d'/>AddOption
Creates an option element.

Definition: `public function AddOption($value, $label, $selected=false, $opt_group=false)`

Returns: [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) `$this`

Parameters:

 * `mixed $value` The value

 * `mixed $label` An optional label

 * `bool $selected` True if selected (hint: use [Select::SetCurrentValue](classes_lib_controls_form_select.class#wiki-9876521369855fc342384f7cb1e2e6a7) instead of evaluating selected state for each option)

 * `Control $opt_group` If given the option will be added to this optgroup element. Create one via [Select::CreateGroup](classes_lib_controls_form_select.class#wiki-db27061d418632341d465f9dcb240a2b).

### <a id='686e697538050e4664636337cc3b834f'/>Create
Created and return a [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) control.

Definition: `public static function Create($options, $name=false, $selected=false)`

Returns: [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) The created Select control

Parameters:

 * `array $options` Options

 * `string $name` Optional name attribute

 * `string $selected` Selected value

### <a id='db27061d418632341d465f9dcb240a2b'/>CreateGroup
Creates an optgroup element and returns it.	
Same as [Select::AddGroup](classes_lib_controls_form_select.class#wiki-8d74cb3cc688c778dcb6bda878aec846), but return the OptGroup [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) instead to `$this`.

Definition: `public function CreateGroup($label, $disabled=false)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) OptGroup element

Parameters:

 * `string $label` The label text

 * `bool $disabled` True if disabled

### <a id='7ce58342490f2719632c99a1a5e38d1b'/>CreateLabel
Creates a label element for this select.	
Note that this only ensures that the label is correctly assigned to this select.	
It will not add it somewhere!

Definition: `public function CreateLabel($text)`

Returns: [Label](classes_lib_controls_form_label.class#wiki-b021df6aac4654c454f46c77646e745f) The created label element

Parameters:

 * `string $text` Text for the label

### <a id='3617d3be14c98354ba72c51d1b12d323'/>CreateOption
Creates an option and returns it.

Definition: `public function CreateOption($value, $label, $selected=false, $opt_group=false)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) The created option

Parameters:

 * `mixed $value` The value

 * `mixed $label` An optional label

 * `bool $selected` True if selected (hint: use [Select::SetCurrentValue](classes_lib_controls_form_select.class#wiki-9876521369855fc342384f7cb1e2e6a7) instead of evaluating selected state for each option)

 * `Control $opt_group` If given the option will be added to this optgroup element. Create one via [Select::CreateGroup](classes_lib_controls_form_select.class#wiki-db27061d418632341d465f9dcb240a2b).

### <a id='5f1af27a6013e86407931adc3b4edac7'/>setAutoSubmit
Enables form auto-submission on value change.	
This is done by submitting `$(this).closest('form')`

Definition: `public function setAutoSubmit($on=true)`

Returns: [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) $this

Parameters:

 * `bool $on` if true, activates, else stops

### <a id='9876521369855fc342384f7cb1e2e6a7'/>SetCurrentValue
Sets the current value.

Definition: `public function SetCurrentValue($value)`

Returns: [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) `$this`

Parameters:

 * `mixed $value` The current value

### <a id='de5d7a1c8b618fecc81bd22b79ef798a'/>setName
Sets the name attribute.

Definition: `public function setName($name)`

Returns: [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) `$this`

Parameters:

 * `string $name` The type

### <a id='9b2a20eea4c2ee70e9feed8382965a76'/>_setval
Set the option(s) as selected after the options have been added

Definition: `private function _setval($children, $val)`

Returns: NOT DOCUMENTED

Parameters:

 * `$children` NOT DOCUMENTED

 * `$val` NOT DOCUMENTED

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($name=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $name` The name