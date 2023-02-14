# Classes in file essentials\/localization\/numberformat.class.php

##  class <a id='62d4b3db70594c739410d8c9f7c19565'/>NumberFormat
Helper class to deal with numbers.

**Namespace**: [ScavixWDF\Localization](namespacetree#wiki-2da43aac709b522066461eda0199dab0)

### <a id='520d0db389f362bf79ef56ca0af3dcab'/>Format
Formats a number to string.

Definition: `public function Format($number, $decimals=false, $use_plain=false)`

Returns: `string` The formatted string

Parameters:

 * `float $number` The value

 * `int $decimals` Number of decimals, defaults to this objects DecimalDigits property

 * `bool $use_plain` If true skips formatting

### <a id='6d71da105a32b54dd34f52355dc4d60c'/>StrToNumber
Converts a number matching this objects formatting back to a float.

Definition: `public function StrToNumber($str)`

Returns: `float|bool` The number or false on error

Parameters:

 * `string $str` String containing the formattedc number