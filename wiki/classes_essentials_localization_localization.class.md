# Classes in file essentials\/localization\/localization.class.php

##  class <a id='369686331c93d55e587441143ccdf427'/>Localization
Helper class to wrap some tool functions.

### <a id='c22fbf9b8225467a723f9e93c3b83454'/>convert_countrycode
Converts 2-letter to 3-letter country codes and vice-versa.

Definition: `public static function convert_countrycode($country_code)`

Returns: `bool|string` Returns 2-letter if 3-letter was given, or vice-versa, or false if invalid

Parameters:

 * `string $country_code` country code.

### <a id='f17c2d125db6ccba633f9c527533de00'/>detectCulture
Tries to detect the culture for the remote user.

Definition: `public static function detectCulture($detectionOrder=false)`

Returns: [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) The detected culture or $CONFIG['localization']['default_culture']

Parameters:

 * `array $detectionOrder` Array specifying the detection order like this: array(Localization::USE_BROWSER,Localization::USE_IP)

### <a id='01f7f8dd3a5561feb521a2bda0bd82f0'/>ensureCulture
Ensures a culture to a given code.	
Calls [Localization::getCultureInfo](classes_essentials_localization_localization.class#wiki-65bbcc1fe145c03cc4ff051a37958e47) and if that fails [Localization::detectCulture](classes_essentials_localization_localization.class#wiki-f17c2d125db6ccba633f9c527533de00) to ensure	
there's a return value.

Definition: `public static function ensureCulture($code, $detectionOrder=false)`

Returns: [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) The best match culture for $code

Parameters:

 * `string $code` Culture code

 * `array $detectionOrder` See [Localization::detectCulture](classes_essentials_localization_localization.class#wiki-f17c2d125db6ccba633f9c527533de00)

### <a id='609603d885772d7208638ebc33cf9d8b'/>getAllTimeZones
Returns a list of all defined Timezones.	
Wraps [DateTimeZone::listIdentifiers](https://www.php.net/manual/en/datetimezone.listidentifiers.php)

Definition: `public static function getAllTimeZones()`

Returns: `array` All Timezone IDs

### <a id='5303c6b83f2202107bae9ce97e2bd8ba'/>getBrowserCulture
Detects the browsers culture settings.	
$_SERVER['HTTP_FORCE_LANGUAGE'] = forced by request (like api calls from client, portal, ...)	
An override can be given by setting GET['culture'] or COOKIE['culture'], it will be	
checked only when $checkoverride is true.

Definition: `public static function getBrowserCulture($checkoverride=true)`

Returns: `CultureInfo|bool` The detected culture

Parameters:

 * `bool $checkoverride` Whether to check for given culture

### <a id='65bbcc1fe145c03cc4ff051a37958e47'/>getCultureInfo
Retuns a CultureInfo object.

Definition: `public static function getCultureInfo($code)`

Returns: [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) CultureInfo object representing the culture or false on error

Parameters:

 * `string $code` Country code, Language code or culture code

### <a id='7b60dcb46752852e320aa8cc3831c76d'/>getIPCulture
Tries to match the remote IP to a culture.

Definition: `public static function getIPCulture()`

Returns: `CultureInfo|bool` The detected culture or false

### <a id='e56d3b44dbc2537635b10f5c44b8b5cf'/>getLanguageCulture
Gets a [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) object representing a language.

Definition: `public static function getLanguageCulture($language_code)`

Returns: [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) The object or false on error

Parameters:

 * `string $language_code` Lanugage code (DE, EN, ...)

### <a id='3d380502feff9f26a70c24d0db232191'/>getTimeZone
Returns the timezone by IP.	
Will fall back to the $CONFIG['localization']['default_timezone'] setting

Definition: `public static function getTimeZone($ip=false)`

Returns: `string` Timezone ID

Parameters:

 * `string $ip` IP to get the timezone for

### <a id='593dbb32f108811426f4b3bf7a81e2a9'/>get_all_regions
Returns all defined regions.

Definition: `public static function get_all_regions($only_codes=false)`

Returns: `array` Array of depending on $only_codes only that or complete [RegionInfo](classes_essentials_localization_regioninfo.class#wiki-38a9a4294bbcafd6f7fe1dc36372170c) objects

Parameters:

 * `bool $only_codes` If true only the codes are returned

### <a id='62c7c9afea13d32267840dc6592611a9'/>get_countrycodeA2ISOfromA3
Returns the A2 ISO3166 country code from a given A3 ISO3166 country code.

Definition: `public static function get_countrycodeA2ISOfromA3($country_code)`

Returns: `string` The A2 ISO3166 or false on error

Parameters:

 * `string $country_code` The country code as A3

### <a id='079c189e5383a8ff8e41b9538daba533'/>get_country_culture
Gets the default culture for a country.

Definition: `public static function get_country_culture($country_code)`

Returns: `CultureInfo|bool` The default culture or false on error

Parameters:

 * `string $country_code` Country code

### <a id='9c35f5ccaf8ccf150b806e016466d6ca'/>get_country_names
Gets a list of country names.

Definition: `public static function get_country_names($culture_filter=false)`

Returns: `array` Associative array of countrycode=>countryname pairs

Parameters:

 * `mixed $culture_filter` [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) or code specifying a culture that must be present in a country

### <a id='48586ee32911ef37c1f6914981b0dffa'/>get_country_region
Gets the [RegionInfo](classes_essentials_localization_regioninfo.class#wiki-38a9a4294bbcafd6f7fe1dc36372170c) for a country.

Definition: `public static function get_country_region($country_code)`

Returns: `RegionInfo|bool` The region info or false on error

Parameters:

 * `string $country_code` Country code

### <a id='24412eb373a6cf49c50ae531d6b4b5b1'/>get_country_states
Returns an array of states for a country (USA only ATM).

Definition: `public static function get_country_states($country_code)`

Returns: `array` Associative array of code=>name pairs

Parameters:

 * `string $country_code` The country code to list states of

### <a id='ce226d995589083bfd24156750f6a8d5'/>get_currency
Returns the currently selected currency.

Definition: `public static function get_currency($cultureCode=false, $use_code=false)`

Returns: `string` Currency code|symbol

Parameters:

 * `string $cultureCode` The culture code for which we need the currency. defaults to current culture

 * `bool $use_code` true: return currency ISO code, false: return currency symbol

### <a id='ef4f6a535155671196eac66bcc7939ee'/>get_currency_codes
Returns a list of all supported currency codes.

Definition: `public static function get_currency_codes()`

Returns: `array` List of currency codes

### <a id='1cd9eb7c413457594c34fe0c14c53614'/>get_currency_culture
Gets a [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) from a currency code.

Definition: `public static function get_currency_culture($currency_code)`

Returns: [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) The detected culture or false on error

Parameters:

 * `string $currency_code` Valid currency code(see <get_currency_codes>)

### <a id='279c826b40429e1af44d5c4877a478be'/>get_currency_culture_codes
Returns a list of cultures the given currency is used in.

Definition: `public static function get_currency_culture_codes($currency_code)`

Returns: `array` string[] of currency codes

Parameters:

 * `string $currency_code` The currency to check

### <a id='a9f7ca8c88c2d06e79d34ddb3857a60b'/>get_language_names
Returns a list of all languages.	
Note that this method returns the english names of the languages (German, French, ...).

Definition: `public static function get_language_names()`

Returns: `array` Associative array of lang_code=>lang_name pairs

### <a id='dc17f26f4b5b6a5d7b8ab95fc4554cf8'/>localization_default_culture
Returns the default Culture	
That is set in `$CONFIG['localization']['default_culture']`

Definition: `public static function localization_default_culture()`

Returns: `string` Default culture code