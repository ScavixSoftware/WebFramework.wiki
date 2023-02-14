# Classes in file lib\/controls\/form\/select2.class.php

##  class <a id='b07d35fe7bfcd47ab069247c6fd0f900'/>Select2
See https://select2.org/

**Namespace**: [ScavixWDF\Controls\Form](namespacetree#wiki-46f97e6c7b257b559a53d7e662896058)

**Extends**: [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='4d29ea5f748c4cfda37434ce76a5e788'/>opt
Sets or gets an option	
if you specify a $value will set it and retunr `$this`. else will return the option value

Definition: `public function opt($name, $value=null)`

Returns: `static|mixed` If setting an option returns `$this`, else returns the option value

Parameters:

 * `string $name` option name

 * `mixed $value` option value or null

### <a id='2952eb1c3229207ebae7581b3d3dd767'/>setAjax
Sets up AJAX loading of values.

Definition: `public function setAjax($url)`

Returns: `static`

Parameters:

 * `string $url` The data URL

### <a id='4f8ffd3f1b07186fcf9a9b21cb4c3a69'/>setMultiple
De-/Activates the multi-select feature.

Definition: `public function setMultiple($on=true, $sort_selection=true)`

Returns: `static`

Parameters:

 * `bool $on` True=on, false=off

 * `bool $sort_selection` If true embedded sorting is on, else it will be deactivated

### <a id='d8d86578aa4d5afff64c0b98a9a7bb8f'/>setValue
Sets the current value.

Definition: `public function setValue($value)`

Returns: `static`

Parameters:

 * `mixed $value` The value