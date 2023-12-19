# Classes in file essentials\/localization\/cultureinfo.class.php

##  class <a id='b2020762724d7d4d7bb3dae9f7319534'/>CultureInfo
Represents culture information.	
See http://msdn.microsoft.com/en-us/library/system.globalization.cultureinfo%28v=vs.71%29.aspx	
for some theory

**Subclasses**: [ExcelCulture](classes_lib_controls_table_excelculture.class#wiki-d02c91a5f0dca5ed53c103c41ee9cabc)

### <a id='a28ab681a2b25cddb7c94338767aa3c2'/>DefaultRegion
Gets the default region.	
If set, will return the current Region.

Definition: `public function DefaultRegion()`

Returns: [RegionInfo](classes_essentials_localization_regioninfo.class#wiki-38a9a4294bbcafd6f7fe1dc36372170c) The default region

### <a id='3756365eee30b7835cbba1f58fd36876'/>EnsureRegion
Ensures that the Region is set.	
That may be the current one or the default one.

Definition: `public function EnsureRegion()`

Returns: [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) A culture with a region set

### <a id='7dc33c7acab101369297e477e8cfd57a'/>FormatCurrency
**SHORTCUT** [CurrencyFormat::Format](classes_essentials_localization_currencyformat.class#wiki-520d0db389f362bf79ef56ca0af3dcab)($amount, $use_plain, $only_value, $escape_group_separator)	


### <a id='68961eb77a6c18905c76b38a6d30d076'/>FormatDate
**SHORTCUT** [DateTimeFormat::Format](classes_essentials_localization_datetimeformat.class#wiki-520d0db389f362bf79ef56ca0af3dcab)	


### <a id='c248c34f8d287a6a2f05c377b9f06428'/>FormatDateTime
**SHORTCUT** [DateTimeFormat::Format](classes_essentials_localization_datetimeformat.class#wiki-520d0db389f362bf79ef56ca0af3dcab)	


### <a id='666f4509a92fd841a0621ed307f51a48'/>FormatDuration
Formats a duration given in seconds as string.	
Format is like this:	
```php	
$ci = Localozation::getBrowserCulture();	
$with_days = $ci->FormatDuration(86500);      // "1 d 00:01:40"	
$no_days   = $ci->FormatDuration(86500,true); // "24:01:40"	
```
	
This is not very nicely globalozed, but it works for now.

Definition: `public function FormatDuration($durationInSeconds, $days_as_hours=false)`

Returns: `string` Formatted duration string

Parameters:

 * `int $durationInSeconds` Duration to be formatted

 * `bool $days_as_hours` If true, no days will be printed, but hours may extend the 23 mark

### <a id='ef2ffa20222bf75697984445d6e45dde'/>FormatInt
**SHORTCUT** <NumberFormat::Format($number, 0)	


### <a id='7d1742cece37080e9d0dad2322062097'/>FormatNumber
**SHORTCUT** [NumberFormat::Format](classes_essentials_localization_numberformat.class#wiki-520d0db389f362bf79ef56ca0af3dcab)($number, $decimals, $use_plain)	


### <a id='d39687beb038bf339f4cd7ea2e2cdcc4'/>FormatPercent
**SHORTCUT** <PercentFormat::Format($number, $decimals)	


### <a id='5c5aa3b4c6ce2108e0ad4495577e93db'/>FormatTime
**SHORTCUT** [DateTimeFormat::Format](classes_essentials_localization_datetimeformat.class#wiki-520d0db389f362bf79ef56ca0af3dcab)	


### <a id='bc3dc16d9b1b24ba4b61e7edf52e818c'/>GetRegions
Returns all regions.

Definition: `public function GetRegions($only_codes=false)`

Returns: `mixed` [RegionInfo](classes_essentials_localization_regioninfo.class#wiki-38a9a4294bbcafd6f7fe1dc36372170c) or string array for regions

Parameters:

 * `bool $only_codes` If true will only return their codes

### <a id='aba70edf1829164aaeda6c6528be15a9'/>GetServerDate
Returns the given date/time converted to server's timezone.

Definition: `public function GetServerDate($date)`

Returns: `int` Converted time

Parameters:

 * `mixed $date` Date as string, integer or [DateTime](https://www.php.net/manual/en/class.datetime.php)

### <a id='02bfcaea031dda8e5a7b9bf106623e5f'/>GetTimezoneDate
Converts a datetime value to this objects timezone

Definition: `public function GetTimezoneDate($date)`

Returns: `int` Converted time

Parameters:

 * `mixed $date` Date as string, integer or [DateTime](https://www.php.net/manual/en/class.datetime.php)

### <a id='21530f73c517076112a9a5eec9fee641'/>IsChildOf
Checks if this is representation of a language.	
Sample: 'en-US' is child of 'en'

Definition: `public function IsChildOf($parent)`

Returns: `bool` true or false

Parameters:

 * `mixed $parent` Culture code or [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) object

### <a id='639aee4b0ea21eae4f5dcfdc900367ad'/>IsNeutral
Checks if this object is region neutral.	
That means it represents a language.

Definition: `public function IsNeutral()`

Returns: `bool` true or false

### <a id='7e76d6b883ea23fb016d433bc0f8b5cf'/>IsParentOf
Checks if this represents the language of another culture.	
Sample: 'en' is parent of 'en-US'

Definition: `public function IsParentOf($child)`

Returns: `bool` true or false

Parameters:

 * `mixed $child` Culture code or [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) object

### <a id='b1ed65656dbaa84a540f486125b216d1'/>OtherRegion
Returns a [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) object for another region

Definition: `public function OtherRegion($region_code)`

Returns: `CultureInfo|bool` The resultung culture or false on error

Parameters:

 * `mixed $region_code` Region code or [RegionInfo](classes_essentials_localization_regioninfo.class#wiki-38a9a4294bbcafd6f7fe1dc36372170c) object

### <a id='7d21b4900aef2876767aaa22af3f1b50'/>ResolveToLanguage
Resolves to a region neutral culture

Definition: `public function ResolveToLanguage()`

Returns: [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) The culture representing the language

### <a id='80b3178a44c13444f8639c3662d469d5'/>SetCurrency
Sets the currency

Definition: `public function SetCurrency($code)`

Returns: `void`

Parameters:

 * `string $code` Currency code

### <a id='548359450a4a59b91bb5a8725263afef'/>SetTimezone
Sets the timezone.

Definition: `public function SetTimezone($timezone, $alwaysConvertTimesToTimezone=false)`

Returns: `void`

Parameters:

 * `string $timezone` Timezone identifier

 * `bool $alwaysConvertTimesToTimezone` If true format methods will convert values to this timezone

### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct


Definition: `public function __construct($code, $parent, $iso, $english, $native, $rtl)`

Returns: NOT DOCUMENTED

Parameters:

 * `$code` NOT DOCUMENTED

 * `$parent` NOT DOCUMENTED

 * `$iso` NOT DOCUMENTED

 * `$english` NOT DOCUMENTED

 * `$native` NOT DOCUMENTED

 * `$rtl` NOT DOCUMENTED