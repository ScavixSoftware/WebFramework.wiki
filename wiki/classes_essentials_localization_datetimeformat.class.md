# Classes in file essentials\/localization\/datetimeformat.class.php

##  class <a id='24e21e29541fd2a7d5455b7bc444f6df'/>DateTimeFormat
Helper class to deal with datetime values.

**Namespace**: [ScavixWDF\Localization](namespacetree#wiki-2da43aac709b522066461eda0199dab0)

### <a id='520d0db389f362bf79ef56ca0af3dcab'/>Format
Formats a detetime value to a string.

Definition: `public function Format($date, $format_id)`

Returns: `string` Formatted string

Parameters:

 * `\DateTime|array|int $date` Time value (see [time](https://www.php.net/manual/en/function.time.php))

 * `int $format_id` Format identifier (one of the DateTimeFormta::DT_* constants)

### <a id='93cf1ff46de6909b0fad21f4c6c7a47d'/>KnownDateTimePatterns
Returns all known DateTime patterns.	
These are the basic ones referred to by the DF_* constants plus the following	
combinations (separated by space):	
- DF_SHORTDATE DF_SHORTTIME	
- DF_LONGDATE DF_SHORTTIME	
- DF_SHORTDATE DF_LONGTIME	
- DF_LONGDATE DF_LONGTIME

Definition: `public function KnownDateTimePatterns()`

Returns: `array` Array of format strings

### <a id='fe4b60c96aea4bf0c8fdd485d7ee3292'/>StringToTime
Converts a string to a unix timestamp.	
Tries all KnownDateTimePatterns() and uses the best match.	
Known Bugs:	
- Culture cs-CZ Format dd MMMM	
- Culture mt-MT Format dddd, d' ta\' 'MMMM yyyy	
- Culture mt-MT Format dddd, d' ta\' 'MMMM yyyy HH:mm:ss	
- Culture vi-VN Format dd MMMM

Definition: `public function StringToTime($str)`

Returns: `int|false` The timestamp or FALSE on error

Parameters:

 * `string $str` Input string in one of the KnownDateTimePatterns()