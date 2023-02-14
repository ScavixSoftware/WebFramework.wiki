# Classes in file lib\/jquery-ui\/uidatepicker.class.php

##  class <a id='6d37b080f8a224acfbb4314cea184b80'/>uiDatePicker
Wraps a jQueryUI DatePicker	
See http://jqueryui.com/datepicker/

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [uiDateTimePicker](classes_lib_jquery-ui_uidatetimepicker.class#wiki-571f22afdcad7b7e2c48900b22b56311)

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [uiControl::PreRender](classes_lib_jquery-ui_uicontrol.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='8464a6ff4e216fb3bb106bb45c3445ba'/>PromoteDefaults
Add default uiDatepicker settings to the given [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef)s JavaScript code.

Definition: `public static function PromoteDefaults(HtmlPage $page, $cultureInfo, $options)`

Returns: `void`

Parameters:

 * `\ScavixWDF\Base\HtmlPage $page` The HtmlPage

 * `CultureInfo $cultureInfo` The [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) to be default

 * `array $options` Default options

### <a id='347ee8e45e565571451e00a1da9ae46a'/>SetCulture
Sets the culture.

Definition: `public function SetCulture($cultureInfo)`

Returns: `static`

Parameters:

 * `CultureInfo $cultureInfo` The (new) culture

### <a id='d8d86578aa4d5afff64c0b98a9a7bb8f'/>setValue
Sets the date value.

Definition: `public function setValue($value)`

Returns: `void`

Parameters:

 * `string $value` Valid date string representation

### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct


Definition: `public function __construct($value=false, $inline=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `mixed $value` The default value

 * `bool $inline` If true will be displayed inline