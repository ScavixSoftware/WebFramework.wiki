# Classes in file lib\/controls\/datamap.class.php

##  class <a id='4a8000fe260ebee35587382b33433852'/>Datamap
Datamap wrapper for https://github.com/markmarkoh/datamaps

**Namespace**: [ScavixWDF\Controls](namespacetree#wiki-afbdd231deebc87eb0f6baa6e7bb6d72)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='3a8e4c06e471595f6eb262bb9b5582d9'/>conf
Get/Set configuration.

Definition: `public function conf($name, $value=null)`

Returns: `mixed` If value is given, return $this, else returns the data for 'key'

Parameters:

 * `string $name` config key

 * `mixed $value` Optional value

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [Control::PreRender](classes_base_control.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='61203f9fc7fe78f17db9506585684373'/>setColor
Sets the color for a country.

Definition: `public function setColor($country_code, $color, $tooltip=false)`

Returns: `static`

Parameters:

 * `string $country_code` Country code (US, DE,...)

 * `string $color` HTML color

 * `string $tooltip` Optional tooltip

### <a id='897a61a038755467536318f3c55af740'/>setColorRange
Sets a color range for the datamap.

Definition: `public function setColorRange(ColorRange $range)`

Returns: `static`

Parameters:

 * `\ScavixWDF\Base\Color\ColorRange $range` The [ColorRange](classes_base_color.class#wiki-c1373e6c3abababd7635ddd76be0db2c)

### <a id='d8d86578aa4d5afff64c0b98a9a7bb8f'/>setValue
Sets the value for a country.	
Note: This can only be used if a color range has been set with [Datamap::setColorRange](classes_lib_controls_datamap.class#wiki-897a61a038755467536318f3c55af740)

Definition: `public function setValue($country_code, $value, $tooltip=false)`

Returns: `static`

Parameters:

 * `string $country_code` Country Code

 * `float|int $value` The value, see [ColorRange::fromValue](classes_base_color.class#wiki-22490c230377f88d78d2fc0894594c0e)

 * `string $tooltip` Optional tooltip