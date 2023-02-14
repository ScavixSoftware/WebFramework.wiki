# Functions in file modules\/ip2location.php

## <a id='0b05504c691fec5ae07172382ed6ea52'/>ip2location_init
Module to localize ip-addresses.	
Uses [IP2Location](https://lite.ip2location.com/ip2location-lite)	
Needs 'composer require ip2location/ip2location-php'

Definition: `public function ip2location_init()`

Returns: `void`

## <a id='95be3967900bb87f1bca2c8849738ab1'/>get_geo_location_by_ip
Resolves an IP address to a location.

Definition: `public function get_geo_location_by_ip($ip=false)`

Returns: `stdClass|false` Object containing location information

Parameters:

 * `string $ip` IP address to check (defaults to [get_ip_address](functions_system_functions#wiki-43e4c2692824fa52bd947ac89f7a0708))

## <a id='109980487e459bc9bb08a24fab77a145'/>get_geo_region
Returns the region name for the current IP address	
See [get_ip_address](functions_system_functions#wiki-43e4c2692824fa52bd947ac89f7a0708)

Definition: `public function get_geo_region($ip=false)`

Returns: `string|false` Location name or empty string if unknown

Parameters:

 * `string $ip` IP address to resolve (defaults to [get_ip_address](functions_system_functions#wiki-43e4c2692824fa52bd947ac89f7a0708))

## <a id='3dfae228121c07c690a6d88606fa6cf0'/>get_coordinates_by_ip
Resolves an IP address to geo coordinates.

Definition: `public function get_coordinates_by_ip($ip=false)`

Returns: `array|false` Associative array with keys 'latitude' and 'longitude'

Parameters:

 * `string $ip` IP address to resolve (defaults to [get_ip_address](functions_system_functions#wiki-43e4c2692824fa52bd947ac89f7a0708))

## <a id='b30631eb54d12c15e5590c77c736ebab'/>get_countrycode_by_ip
Resolves an IP address to a country code

Definition: `public function get_countrycode_by_ip($ip=false)`

Returns: `array|false` Country code or empty string if not found

Parameters:

 * `string $ip` IP address to resolve (defaults to [get_ip_address](functions_system_functions#wiki-43e4c2692824fa52bd947ac89f7a0708))

## <a id='64df3c5ec742149f69e3dbcee6b7e466'/>get_countryname_by_ip
Returns the country name from the current IP

Definition: `public function get_countryname_by_ip($ip=false)`

Returns: `string|false` Country name or empty string if unknown

Parameters:

 * `string $ip` IP address to resolve (defaults to [get_ip_address](functions_system_functions#wiki-43e4c2692824fa52bd947ac89f7a0708))

## <a id='e8f284168ff2a00c593ee680f420a737'/>get_timezone_by_ip
Returns the timezone for an IP address.

Definition: `public function get_timezone_by_ip($ip=false)`

Returns: `string` Timezone identifier or false on error

Parameters:

 * `string $ip` IP address to check (defaults to [get_ip_address](functions_system_functions#wiki-43e4c2692824fa52bd947ac89f7a0708))