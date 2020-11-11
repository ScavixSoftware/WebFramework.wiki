# Classes in file lib\/controls\/locale\/datetimeformatselect.class.php

##  class <a id='1f2e427f261322c48aca7e8d93d72026'/>DateTimeFormatSelect
Selector for datetime formats.

**Namespace**: [ScavixWDF\Controls\Locale](namespacetree#wiki-3bd9cedc775de2967a8548bdfa82a187)

**Extends**: [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='760227add06aaf867afefa884768f4ae'/>ListOptions
Returns a list of option elements.	
Called via AJAX to dynamically update the control.

Definition: `public function ListOptions($culture_code)`

Returns: [AjaxResponse::Text](classes_base_ajaxresponse.class#wiki-9dffbf69ffba8bc38bc4e01abf4b1675) Html string with options

Parameters:

 * `string $culture_code` Selected culture code

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($culture_code, $selected_date_format=false, $selected_time_format=false, $timezone=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $culture_code` Culture code (see [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534))

 * `mixed $selected_date_format` The currently selected date format or false

 * `mixed $selected_time_format` The currently selected time format or false

 * `string $timezone` Timezone identifier or false