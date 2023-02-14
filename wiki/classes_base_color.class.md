# Classes in file base\/color.class.php

##  class <a id='cb5feb1b7314637725a2e73bdc9f7295'/>Color
Helper class to deal with HTML colors.

**Namespace**: [ScavixWDF\Base](namespacetree#wiki-eade4e71dc4bedea01b1cce359c166d0)

### <a id='b8d1b43eae73587ba56baef574709ecb'/>hex
Composes a Color object from a valid HTML color string.

Definition: `public static function hex($hex_string)`

Returns: [Color](classes_base_color.class#wiki-cb5feb1b7314637725a2e73bdc9f7295)

Parameters:

 * `string $hex_string` Valid HTML color string

### <a id='219c63072cae2481ac97d1314a4b86e2'/>matchingFont
Returns 'white' or 'black', which ever will be better readable if the given color is a background.

Definition: `public static function matchingFont(Color $c, $swapvalue)`

Returns: [Color](classes_base_color.class#wiki-cb5feb1b7314637725a2e73bdc9f7295) Black or White

Parameters:

 * `Color $c` The background color

 * `int $swapvalue` Value when the default 'black' is replaced by 'white' (default: 100)

### <a id='7ddf32e17a6ac5ce04a8ecbf782ca509'/>random
Composes a random [Color](classes_base_color.class#wiki-cb5feb1b7314637725a2e73bdc9f7295).

Definition: `public static function random($min=false, $max=false)`

Returns: `\ScavixWDF\Base\Color`

Parameters:

 * `mixed $min` Optional string or [Color](classes_base_color.class#wiki-cb5feb1b7314637725a2e73bdc9f7295) defining the minimum

 * `mixed $max` Optional string or [Color](classes_base_color.class#wiki-cb5feb1b7314637725a2e73bdc9f7295) defining the maximum

### <a id='37b19816109a32106d109e83bbb3c97d'/>range
Composes a [ColorRange](classes_base_color.class#wiki-c1373e6c3abababd7635ddd76be0db2c) object.

Definition: `public static function range($from, $to)`

Returns: `\ScavixWDF\Base\Color\ColorRange`

Parameters:

 * `mixed $from` Optional string or [Color](classes_base_color.class#wiki-cb5feb1b7314637725a2e73bdc9f7295) defining the start

 * `mixed $to` Optional string or [Color](classes_base_color.class#wiki-cb5feb1b7314637725a2e73bdc9f7295) defining the end

### <a id='7082a31b8759c9d59795876351ec63aa'/>rgba
Composes a [Color](classes_base_color.class#wiki-cb5feb1b7314637725a2e73bdc9f7295) object from RGBA values.

Definition: `public static function rgba($r, $g, $b, $a)`

Returns: `\ScavixWDF\Base\Color`

Parameters:

 * `int $r` Red component (0-255)

 * `int $g` Green component (0-255)

 * `int $b` Blue component (0-255)

 * `float $a` Alpha (0-1)

### <a id='e28c2b5776b8532ca7450afc5171f915'/>setAlpha
Sets the alpha value of the color.

Definition: `public function setAlpha($a)`

Returns: `static`

Parameters:

 * `float|string $a` Alpha value as float (0..1) or string (00..FF)

##  class <a id='c1373e6c3abababd7635ddd76be0db2c'/>ColorRange
Represents a color range.	
Never construct a ColorRange directly, but use [Color::range](classes_base_color.class#wiki-37b19816109a32106d109e83bbb3c97d),	
otherwise the classloader may fail.

**Namespace**: [ScavixWDF\Base\Color](namespacetree#wiki-973b564ae6822cace0010397a858ee75)

### <a id='ffc941d2cd1c98608edc294286b60b24'/>fromPercent
Return the color corresponding to percent in the range.

Definition: `public function fromPercent($percent)`

Returns: `\ScavixWDF\Base\Color`

Parameters:

 * `float|int $percent` The percent (0-100) to get the color for

### <a id='22490c230377f88d78d2fc0894594c0e'/>fromValue
Return the color corresponding to a value in the range.

Definition: `public function fromValue($value)`

Returns: `\ScavixWDF\Base\Color`

Parameters:

 * `float|int $value` The value (between min and max) to get the color for

### <a id='03b424a924dc95ee6c39a531a72313a6'/>setMinMax
Sets values that act as min and max when querying data.

Definition: `public function setMinMax($min, $max)`

Returns: [ColorRange](classes_base_color.class#wiki-c1373e6c3abababd7635ddd76be0db2c) $this

Parameters:

 * `float|int $min` Minimum value

 * `float|int $max` Maximum value