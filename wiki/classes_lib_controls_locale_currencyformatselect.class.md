# Classes in file lib\/controls\/locale\/currencyformatselect.class.php

##  class <a id='896b77430c88bb30f6e13243b2ab777e'/>CurrencyFormatSelect
Selector for currency formats.

**Namespace**: [ScavixWDF\Controls\Locale](namespacetree#wiki-3bd9cedc775de2967a8548bdfa82a187)

**Extends**: [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='760227add06aaf867afefa884768f4ae'/>ListOptions
Returns a list of option elements.	
Called via AJAX to dynamically update the control.

Definition: `public function ListOptions($currency)`

Returns: [AjaxResponse::Text](classes_base_ajaxresponse.class#wiki-9dffbf69ffba8bc38bc4e01abf4b1675) Html string with options

Parameters:

 * `string $currency` Valid currency string

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($currency_code, $selected_format=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $currency_code` A valid currency code

 * `mixed $selected_format` The currently selected format