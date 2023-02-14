# Classes in file essentials\/localization\/currencyformat.class.php

##  class <a id='4db0b453d80c8fe4b4f0b3ff914bd718'/>CurrencyFormat
Helper class for currency formatting.

**Namespace**: [ScavixWDF\Localization](namespacetree#wiki-2da43aac709b522066461eda0199dab0)

### <a id='520d0db389f362bf79ef56ca0af3dcab'/>Format
Formats a currency value to string.

Definition: `public function Format($amount, $use_plain=false, $only_value=false)`

Returns: `string` Formatted currency string

Parameters:

 * `float $amount` Value to format

 * `bool $use_plain` If true will use curreny code instead of symbol

 * `bool $only_value` If true totally skips currency code or symbol

### <a id='15dd3850a8c76abd70f195e7af718051'/>StrToCurrencyValue
Converts a string formatted as supposed in this currency back to float.

Definition: `public function StrToCurrencyValue($str)`

Returns: `float|false` The value or false on error

Parameters:

 * `string $str` String containing currency