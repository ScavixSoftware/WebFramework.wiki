# Classes in file lib\/controls\/locale\/timeformatex.class.php

##  class <a id='3a7c9195fec04ae1196d007e7cd32560'/>TimeFormatEx
This is a checkbox allowing to choose if timezone information shall be added to date/time formats.	
Showns an inline sample of how this will look like

**Namespace**: [ScavixWDF\Controls\Locale](namespacetree#wiki-3bd9cedc775de2967a8548bdfa82a187)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='966094e0d4adcdf26426e218047e9c02'/>RefreshSample
**INTERNAL** Will create a new sample based on changed settings.	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($culture_code, $date_format, $time_format, $timezone=false, $append_timezone=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $culture_code` Code of current [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534)

 * `mixed $date_format` Chosen date format

 * `mixed $time_format` Chosen time format

 * `string $timezone` Currently chosen timezone

 * `bool $append_timezone` If true timezome will be appended