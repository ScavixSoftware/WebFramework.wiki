# Classes in file lib\/controls\/locale\/regionselect.class.php

##  class <a id='24821a092b746a0ecdbf5d259251bf56'/>RegionSelect
Region selector.

**Namespace**: [ScavixWDF\Controls\Locale](namespacetree#wiki-3bd9cedc775de2967a8548bdfa82a187)

**Extends**: [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='7ee2e098a31549eb6f0b9a0a1f591f9a'/>compareCountryNames
**INTERNAL** Compares country names	


### <a id='760227add06aaf867afefa884768f4ae'/>ListOptions
Returns a list of option elements.	
Called via AJAX to dynamically update the control.

Definition: `public function ListOptions($language)`

Returns: [AjaxResponse::Text](classes_base_ajaxresponse.class#wiki-9dffbf69ffba8bc38bc4e01abf4b1675) Html string with options

Parameters:

 * `string $language` Language code

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($current_language_code=false, $current_region_code=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `mixed $current_language_code` Currently selected language

 * `type $current_region_code` Currently selected region