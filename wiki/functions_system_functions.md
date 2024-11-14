# Functions in file system_functions.php

## <a id='0224c2774dbce84ac086c7cbcf99fad1'/>detectEnvironment
Autodetect DEV envrironment.	
This is done by searching up the folder tree for a file named `.scavixwdf.dev`.	
If present, [switchToDev](functions_system_functions#wiki-8aa65ccb6afa3cadc251a95f88f9cc96) is called.	
Note: This function is called automatically, so please just dont call it!

Definition: `public function detectEnvironment($directory)`

Returns: `void`

Parameters:

 * `string $directory` Starting point to search for

## <a id='3a8532c417e947aa27c0e52b51b3632a'/>setEnvironment
Sets the environment	
Possible values are ENVIRONMENT_DEV, ENVIRONMENT_BETA, ENVIRONMENT_SANDBOX or ENVIRONMENT_LIVE

Definition: `public function setEnvironment($value)`

Returns: `void`

Parameters:

 * `string $value` The new value

## <a id='8a055dfb757976ee73d382786d6e3964'/>getEnvironment
Returns the currently set environment	
Possible values are ENVIRONMENT_DEV, ENVIRONMENT_BETA, ENVIRONMENT_SANDBOX or ENVIRONMENT_LIVE

Definition: `public function getEnvironment()`

Returns: `string` The current environment

## <a id='8aa65ccb6afa3cadc251a95f88f9cc96'/>switchToDev
Shortcut for [setEnvironment](functions_system_functions#wiki-3a8532c417e947aa27c0e52b51b3632a)(ENVIRONMENT_DEV);	
see there for more details

Definition: `public function switchToDev()`

Returns: `void`

## <a id='77a03d730620461aa4b1da4c98c57851'/>switchToBeta
Shortcut for [setEnvironment](functions_system_functions#wiki-3a8532c417e947aa27c0e52b51b3632a)(ENVIRONMENT_BETA);	
see there for more details

Definition: `public function switchToBeta()`

Returns: `void`

## <a id='c11bff12e10b1b6c5058e80613059907'/>switchToSandbox
Shortcut for setEnvironment(ENVIRONMENT_SANDBOX);	
see there for more details

Definition: `public function switchToSandbox()`

Returns: `void`

## <a id='f8e7e519780de9d0f03c2f1f14d88720'/>switchToLive
Shortcut for setEnvironment(ENVIRONMENT_LIVE);	
see there for more details

Definition: `public function switchToLive()`

Returns: `void`

## <a id='93703f4e5c83076f5762cbc99e252409'/>isDev
Checks current environment	
Checks if current environment is ENVIRONMENT_DEV

Definition: `public function isDev()`

Returns: `bool` true or false

## <a id='56f91fe47d90b5453d4172d857d38d86'/>isBeta
Checks current environment	
Checks if current environment is ENVIRONMENT_BETA

Definition: `public function isBeta()`

Returns: `bool` true or false

## <a id='f323a5d487b822da021dcdc970da4c2e'/>isSandbox
Checks current environment	
Checks if current environment is ENVIRONMENT_SANDBOX

Definition: `public function isSandbox()`

Returns: `bool` true or false

## <a id='46937c7abc5a7c674531998a2bbdfed2'/>isLive
Checks current environment	
Checks if current environment is ENVIRONMENT_LIVE

Definition: `public function isLive()`

Returns: `bool` true or false

## <a id='ecb889c83172f70ddb76527654a268f9'/>isNotLive
Checks current environment	
Checks if current environment is not ENVIRONMENT_LIVE

Definition: `public function isNotLive()`

Returns: `bool` true or false

## <a id='e18e59a0375f0d6fd05dd26930209801'/>isDevOrBeta
Checks current environment	
Checks if current environment is ENVIRONMENT_DEV or ENVIRONMENT_BETA

Definition: `public function isDevOrBeta()`

Returns: `bool` true or false

## <a id='427690182c0c7e6b1c960af62fd1d113'/>cfg_set
Sets a config value.	
uses given arguments for key path like this:	
```php	
cfg_set('system','use_cfg','really',true);	
// will set	
$CONFIG['system']['use_cfg']['really'] = true;	
```
measured performance agains direct assignment: it is about 5 times	
slower on a Windows7 x64 system with 8GB RAM.	
But for 1000 calls it just needs 5ms, so just leave me alone with that.

Definition: `public function cfg_set($args)`

Returns: `void`

Parameters:

 * `mixed $args` Path to setting and value

## <a id='0808b8f9b5bb27e7b2d80554b4fdfe90'/>cfg_setd
Sets a config value only if it has not been set	
See cfg_set() for usage and performance thoughts

Definition: `public function cfg_setd($args)`

Returns: `void`

Parameters:

 * `mixed $args` Path to setting and value

## <a id='6b82fcf13a89c13f371707d784d37880'/>cfg_add
Adds an entry to a config value array	
See cfg_set() for usage and performance thoughts

Definition: `public function cfg_add($args)`

Returns: `void`

Parameters:

 * `mixed $args` Path to setting and value

## <a id='1b9c3b9cba4372722cefce267281eb4e'/>cfg_get
Gets a config value.	
See cfg_set() for usage and performance thoughts

Definition: `public function cfg_get($args)`

Returns: `mixed` Config value

Parameters:

 * `mixed $args` Path to setting

## <a id='d3349b76d24e7fa3ef65fd567e321980'/>cfg_getd
Gets a config value and uses the last argument given as default if it is not set.	
See cfg_set() for usage and performance thoughts

Definition: `public function cfg_getd($args)`

Returns: `mixed` Config value

Parameters:

 * `mixed $args` Path to setting and default value

## <a id='b27cd09ef4d0c16d3f1f09653519b40e'/>cfg_del
Deletes a config value	
See cfg_set() for usage and performance thoughts

Definition: `public function cfg_del($args)`

Returns: `void`

Parameters:

 * `mixed $args` Path to setting

## <a id='efe05d7298e0371550767e30f4630bd1'/>cfg_check
Checks if a config is set and throws an exception if not.	
Last argument will be used as exception message.	
See cfg_set() for usage and performance thoughts

Definition: `public function cfg_check($args)`

Returns: `void`

Parameters:

 * `mixed $args` Path to setting

## <a id='ef6949c3edf59328b4ffebbebd4495d6'/>add_resource_dir
Adds a resource dir

Definition: `public function add_resource_dir($path, $url, $append_nc=true, $ext=false)`

Returns: `void`

Parameters:

 * `string $path` Path in local filesystem

 * `string $url` Relative URL how this can be reached

 * `string $append_nc` Use nocache handling true|false

 * `string $ext` Pipe (|) separated list of filename extensions

## <a id='16ef34e734df183b14a3fb48495f79dd'/>prepend_resource_dir
Prepends a resource dir

Definition: `public function prepend_resource_dir($path, $url, $append_nc=true, $ext=false)`

Returns: `void`

Parameters:

 * `string $path` Path in local filesystem

 * `string $url` Relative URL how this can be reached

 * `string $append_nc` Use nocache handling true|false

 * `string $ext` Pipe (|) separated list of filename extensions

## <a id='ba818134b3430fe106a74db20c5fee30'/>add_wdfresource_dir
Adds a WdfResource controlled resource dir

Definition: `public function add_wdfresource_dir($path, $append_nc=true, $ext=false)`

Returns: `void`

Parameters:

 * `string $path` Path in local filesystem

 * `string $append_nc` Use nocache handling true|false

 * `string $ext` Pipe (|) separated list of filename extensions

## <a id='134fa633533c38ccefb9cd7a50a149ec'/>prepend_wdfresource_dir
Prepends a WdfResource controlled resource dir

Definition: `public function prepend_wdfresource_dir($path, $append_nc=true, $ext=false)`

Returns: `void`

Parameters:

 * `string $path` Path in local filesystem

 * `string $append_nc` Use nocache handling true|false

 * `string $ext` Pipe (|) separated list of filename extensions

## <a id='13a11e6967ef07eee3e1db7077f4e6ed'/>setAppVersion
Sets the application version.	
Use this when you update your app to a new version. It will create a new	
nocache argument too so that all dependent files will be reloaded by your clients.	
Will also affect minify module!

Definition: `public function setAppVersion($major, $minor, $build, $codename, $nc_salt=false)`

Returns: `void`

Parameters:

 * `int $major` Major version

 * `int $minor` Minor version

 * `int $build` Build number

 * `string $codename` Codename (like 'alpha' or 'woohoo-wdf')

 * `string $nc_salt` Optional string to salt the nocache argument

## <a id='dac9a4092ad8d4b7c3aa459ed5243498'/>updateAppNC
Updates the nc part of the global 'APP_VERSION'.

Definition: `public function updateAppNC($nc_salt)`

Returns: `void`

Parameters:

 * `string $nc_salt` Value to salt the NC with

## <a id='b13c5c418c9aae36ad0b4b2a7cb99e87'/>getAppVersion
Gets the application version.	
If key is given, returns that part only.

Definition: `public function getAppVersion($key=false)`

Returns: `mixed` Version array or the requested part of it

Parameters:

 * `string $key` 'major','minor','build' or 'codename'

## <a id='e05d10046b7e8391b055fe658c6865d1'/>isSSL
Check if SSL is in use	
Returns true when the current request is SSL secured, else false

Definition: `public function isSSL()`

Returns: `bool` true or false

## <a id='40a81e6c9ec3ddd61afa67438a4c9ffc'/>urlScheme
Returns current URL scheme	
That is one of http, https, http:// or https://

Definition: `public function urlScheme($append_slashes=false)`

Returns: `string` The current scheme

Parameters:

 * `bool $append_slashes` If true appends '//' to the result

## <a id='8aa4d9f7fb8e8cf1e28b23acd7b90397'/>system_ensure_path_ending
Ensures that the given path ends with a directory separator	
As Windows works fine with '/' and all others use '/' we just use that instead	
of `DIRECTORY_SEPARATOR`. That one actually makes problems in some cases.

Definition: `public function system_ensure_path_ending($path, $make_realpath=false)`

Returns: `void`

Parameters:

 * `string $path` Path to be checked

 * `bool $make_realpath` If true calls realpath() on the `$path`

## <a id='76f7d12d470b32eb5e97964dedb0b407'/>starts_with
Checks if a string starts with another one.	
Shortcut for the lazy ones: `return strpos($string,$start) === 0`	
You may also call this function with more parameters. In that case will check if	
$string starts with any of the given strings: `$hit = starts_with('hello world','wow','rl','hello');`

Definition: `public function starts_with($string, $start)`

Returns: `bool` true or false

Parameters:

 * `string $string` String to check

 * `string $start` The start to be checked

## <a id='a5d2ef5b78c2abe19a5189f91eb9655e'/>starts_iwith
**SHORTCUT** [starts_with](functions_system_functions#wiki-76f7d12d470b32eb5e97964dedb0b407)() but ignoring the case	


## <a id='6ed8b7b43ec4674c0ef761589e1581d4'/>ends_with
Checks if a string ends with another one.	
Shortcut for the lazy ones: `return substr($string,strlen($string)-strlen($end)) == $end`	
You may also call this function with more parameters. In that case will check if	
$string ends with any of the given strings: `$hit = ends_with('hello world','wow','rl','ld');`

Definition: `public function ends_with($string, $end)`

Returns: `bool` true or false

Parameters:

 * `string $string` String to check

 * `string $end` The end to be checked

## <a id='af3793fe474730ba63dd2073bb87ed31'/>ends_iwith
Checks if a string ends with another one.	
Same as [ends_with](functions_system_functions#wiki-6ed8b7b43ec4674c0ef761589e1581d4) but ignores case.

Definition: `public function ends_iwith($string, $end)`

Returns: `bool` true or false

Parameters:

 * `string $string` String to check

 * `string $end` The end to be checked

## <a id='d2664d0431a31b992b8d5aba00a947e3'/>is_in
Tests if the first given argument is one of the others.	
Use like this: `is_in('nice','Hello','nice','World')`	
This is a shortcut for `in_array('nice',array('Hello','nice','World'))`.

Definition: `public function is_in($args)`

Returns: `bool` true or false

Parameters:

 * `mixed $args` Needle and values to compare with

## <a id='857af22f119fefbfa24769ed2ad6d5e7'/>contains
Tests if the first given argument contains one of the others.	
First argument may be an array or a string.	
If array, all entries will be checked for equality with at least one of the other given arguments.	
If string, [contains](functions_system_functions#wiki-857af22f119fefbfa24769ed2ad6d5e7) performs a [stripos](https://www.php.net/manual/en/function.stripos.php) check with each other given argument and returns true if at least one matched.	
Use like this:	
```php	
contains(array('Hello','nice','World'),'some','other','nice','words'); // true	
contains('Hello nice World','some','other','nice','words'); // true	
contains('Hello nice World','some','other','words'); // false	
```

Definition: `public function contains($args)`

Returns: `bool` true or false

Parameters:

 * `mixed $args` Needle and values to compare with

## <a id='b6c75ee151a8f0c233a4a9ae8c6f6e43'/>array_val
Returns array value at key if it exists, else default is returned.	
This is shortcut for `$val = (array_key_exists($key,$array) && $array[$key])?$array[$key]:$default;`

Definition: `public function array_val($array, $key, $default=null)`

Returns: `mixed` Result or `$default`

Parameters:

 * `array $array` The source array

 * `mixed $key` The key to be checked

 * `mixed $default` Default value to return if array does not contain key

## <a id='40be4bcb013a3e42f6f1a45ad5d754c4'/>array_val_is
Checks if an array contains key and if the value is needle	
This is shortcut for	
```php	
if( array_key_exists($key,$array) && $array[$key]==$needle  )	
...;	
```

Definition: `public function array_val_is($array, $key, $needle)`

Returns: `bool` true or false

Parameters:

 * `array $array` The source array

 * `mixed $key` The key to be checked

 * `mixed $needle` The value to check against

## <a id='2683a58c8bf92dac6eb467ca0edfd030'/>system_is_ajax_call
Tests if 'we are' currently handling an ajax request	
This is done by checking the `$_SERVER` variable and the request_id.	
We set the request_id in plain requests in the SESSION and add it to AJAX requests so we can compare those two here.

Definition: `public function system_is_ajax_call()`

Returns: `bool` true or false

## <a id='1045fb010db72b8e71d3d6254698d4f1'/>strip_only
Strips given tags from string	
See http://www.php.net/manual/en/function.strip-tags.php#93567

Definition: `public function strip_only($str, $tags)`

Returns: `string|array` cleaned up string

Parameters:

 * `string $str` String to strip

 * `array $tags` Tags to be stripped

## <a id='8cb5a07b68f402b4c4adb30b17fc8dca'/>uniord
Returns the ordinal number for a char	
Code 'stolen' from php.net ;)	
The following uniord function is simpler and more efficient than any of the ones suggested without	
depending on mbstring or iconv.	
It's also more validating (code points above U+10FFFF are invalid; sequences starting with 0xC0 and 0xC1 are	
invalid overlong encodings of characters below U+0080),	
though not entirely validating, so it still assumes proper input.	
See http://de3.php.net/manual/en/function.ord.php#77905

Definition: `public function uniord($c)`

Returns: `int|bool` The ORD code

Parameters:

 * `string $c` Character to get ORD of

## <a id='fcae6c7df275893374d95713fa7fbf3b'/>unicode_cleanup_rtl
Here's a PHP function which does just that when given a UTF-8 encoded string.	
It's probably not the best way to do it, but it works:	
See http://www.iamcal.com/understanding-bidirectional-text/	
Uncommented PDF correction because it's too weak and kills some currency symbols in CurrencyFormat::Format

Definition: `public function unicode_cleanup_rtl($data)`

Returns: `string` Cleaned up string

Parameters:

 * `string $data` String to be cleaned up

## <a id='d05271ddd0de3b38e2d9fe220bd8e5b0'/>utf8_clean
Cleans an UTF8 string	
See http://stackoverflow.com/a/3742879

Definition: `public function utf8_clean($str)`

Returns: `string` The clean string

Parameters:

 * `string $str` String to clean

## <a id='43e4c2692824fa52bd947ac89f7a0708'/>get_ip_address
Return the client's IP address	
Quite some logic to get that behind load-balancers and some proxies, but	
works fine now ;)

Definition: `public function get_ip_address()`

Returns: `string` IP address

## <a id='6bf7b3c3e3fb22c853643abdeace6bae'/>classpath_add
Add a path to the classpath for autoloading classes	
You can add complete trees with this when letting $recursive be true.

Definition: `public function classpath_add($path, $recursive=true, $part=false)`

Returns: `void`

Parameters:

 * `string $path` folder name

 * `bool $recursive` add subfolders too?

 * `string $part` INTERNAL, let default to false

## <a id='027dbd52a478a18bb3db0433b4d39f51'/>system_glob
Find pathnames matching a pattern.	
glob() cant be used directly in foreach when [open_basedir](http://www.php.net/manual/en/ini.core.php#ini.open-basedir) is set.	
See https://bugs.php.net/bug.php?id=47358 and [glob](https://www.php.net/manual/en/function.glob.php)

Definition: `public function system_glob($pattern, $flags)`

Returns: `array` An array containing the matched files/directories, an empty array if no file matched

Parameters:

 * `string $pattern` The pattern. No tilde expansion or parameter substitution is done.

 * `int $flags` Valid flags: see [glob](https://www.php.net/manual/en/function.glob.php)

## <a id='3296f1e8f9ad18481b6c15dc1df23196'/>system_glob_rec
Lists all files of a directory recursively.	
Note that default pattern in *.* thus only listing files with a dot in the name.	
If you change that to '*' everything will be returned.	
We use *.* a common filter for all files (yes, we know that this is wrong).

Definition: `public function system_glob_rec($directory, $pattern)`

Returns: `array` Listing of all files

Parameters:

 * `string $directory` Directory name

 * `string $pattern` Filename pattern

## <a id='017e19cc169064caee96006a8922409c'/>system_walk_files
Searches files in a given directory and calls a callback function for each file.

Definition: `public function system_walk_files($folder, $pattern, $callback, $recursive=true)`

Returns: `void`

Parameters:

 * `mixed $folder` Folder to search

 * `mixed $pattern` [fnmatch](https://www.php.net/manual/en/function.fnmatch.php) pattern

 * `mixed $callback` Function to call for each file. If callback return false, the search will stop.

 * `mixed $recursive` If true, recursively searches subfolders

## <a id='4a60ad9adb8ede73e087075c2d528037'/>can_rewrite
Checks if WDF_FEATURES_REWRITE is on	
You can set it in .htaccess with `SetEnv WDF_FEATURES_REWRITE on`	
Note that this check is case sensitive, so 'on' really means 'on' and not 'On' or '1'!

Definition: `public function can_rewrite()`

Returns: `bool` true or false

## <a id='933e26e4eeadd2216eff3631e3675dcb'/>can_nocache
Checks if WDF_FEATURES_NOCACHE is on	
You can set it in .htaccess with `SetEnv WDF_FEATURES_NOCACHE on`	
Note that this check is case sensitive, so 'on' really means 'on' and not 'On' or '1'!

Definition: `public function can_nocache()`

Returns: `bool` true or false

## <a id='f40365675e9cc097ffd34376c70be001'/>natksort
Natural sorts an array by it's keys.	
This is a slightly modified version of one found in the PHP documentation.	
See http://www.php.net/manual/en/function.ksort.php#54319

Definition: `public function natksort($array)`

Returns: `void`

Parameters:

 * `array $array` Array to be sorted

## <a id='e4fe95882a3e67e7aca9b21e4588d5d8'/>force_array
Wraps something into an array if needed.	
If fact does this: `return is_array($data)?$data:array($data);`	
Note that for `is_null($data)` force_array will return an empty `[]`

Definition: `public function force_array($data, $empty_for_null=true)`

Returns: `array` The resulting array

Parameters:

 * `mixed $data` Anything you want to be an array if it is not aready

 * `bool $empty_for_null` If true and $data is `null` it will return `[]`, else will return `[null]`

## <a id='2fac7c538e4e94ef2559c2854c70749d'/>castObject
Casts an object to another type.	
There are situations where PHP provides you with stdClasses where you want your own type.	
This function casts any object into another one:	
```php	
class SomeClass { public $someProperty; }	
class SomeOtherClass { }	
$std = json_decode('{"someProperty":"someValue"}');	
$typed = castObject($std,'SomeClass');	
$othertyped = castObject($typed,'SomeOtherClass');	
```
See stackoverflow: [Convert/cast an stdClass object to another class](http://stackoverflow.com/questions/3243900/convert-cast-an-stdclass-object-to-another-class)

Definition: `public function castObject($instance, $className)`

Returns: `object` Typed object

Parameters:

 * `object $instance` Object of any type

 * `string $className` Classname of the type you want

## <a id='89c0de762a82dc1730865fc7905c6c0a'/>get_class_simple
Returns the classname for the given object.	
This function ignores all namespace stuff and only return the good old classname.	
Not sure if we will need it for a longer time, but in fact it IS needed for namespace redesign.

Definition: `public function get_class_simple($object, $lower_case=false)`

Returns: `string` Simplified classname

Parameters:

 * `object|string $object` The object to get the classname from

 * `bool $lower_case` What do you think?

## <a id='25a91ab8d861ffc636b40352d5590c39'/>is_assoc
Checks if an array is associative.	
Stolen from [stackoverflow.com](http://stackoverflow.com/questions/173400/php-arrays-a-good-way-to-check-if-an-array-is-associative-or-sequential/4254008#4254008)

Definition: `public function is_assoc($array)`

Returns: `bool` true if $array contains at least one key that is not numeric

Parameters:

 * `array $array` Input array

## <a id='d630b26d96d94df85186b21e7c619dd9'/>ifnull
Returns the first property of an object that is not null.	
Requires at least two parameters. The first must be an object or array to check.	
All others represent property/key names that shall be checked for existance.	
```php	
$data = array('name'=>'helloworld','display_name'=>'Hello World!');	
$result = ifnull($data,'email','username','display_name','name');	
// $result is now "Hello World!"	
```

Definition: `public function ifnull($args)`

Returns: `mixed` The first non-null value or null of none found

Parameters:

 * `mixed $args` Subject and property names to check for values

## <a id='09bf96e249f57fe6540506b9a029368a'/>sif
**DEPRECATED** Not widely used, modern PHP offers better syntactic sugar	
Shorthand IF function.	
This function is something similar to the ?: syntax for IF control structures.	
Complicated to explain, here's a sample:	
```php	
$a = true ? 1 : true ? 2 : 3;    // -> 2	
$a = true ? 1 : (true ? 2 : 3);  // -> 1	
$b = sif(true,1,sif(true,2,3));  // -> 1	
```
So we use [sif](functions_system_functions#wiki-09bf96e249f57fe6540506b9a029368a) to get readable code in a one-liner.

## <a id='2a63117de6700b21651ea40db979a948'/>avail
Returns true if an object's/array's property/key is set.	
[avail](functions_system_functions#wiki-2a63117de6700b21651ea40db979a948) is a shorthand function to recursively check if an object property or array key is present and set.	
It needs at least two arguments: The object/array to check and a property/key to check. If you want to check	
more deeply just add more arguments.	
In fact using avail is equivalent to using <isset> and `== true`.	
See this sample and you will understand:	
```php	
$o = new stdClass();	
$o->attributes = new stdClass();	
$o->attributes->url = 'http://www.scavix.com';	
$a = [];	
$a['system']['atad'] = 'wrong order';	
if( avail($o,'attributes','url') )	
log_debug("URL",$o->attributes->url);	
if( isset($o) && is_object($o->attributes) && isset($o->attributes->url) && $o->attributes->url )	
log_debug("URL",$o->attributes->url);	
if( avail($a,'system','data') )	
log_debug("SysData",$a['system']['data']);	
if( isset($a) && is_array($a['system']) && isset($a['system']['data']) && $a['system']['data'] )	
log_debug("SysData",$a['system']['data']);	
```

Definition: `public function avail($args)`

Returns: `bool` True if the requested data is available, else false

Parameters:

 * `mixed $args` Subject and path to check

## <a id='1a8686091133e72ae6bfdc7284ac4e74'/>ifavail
Returns the first property of an object that is available.	
See [ifnull](functions_system_functions#wiki-d630b26d96d94df85186b21e7c619dd9) for a detailed description as this works the same way.	
Difference is that this only checks against null but also if a value is set (weak comparison against false).

Definition: `public function ifavail($args)`

Returns: `mixed` The first set value or null of none found

Parameters:

 * `mixed $args` Subject and property names to check for values

## <a id='633cf90ffa77933eef6470f95d3b69bc'/>array_values_rec
**SHORTCUT** [array_values](https://www.php.net/manual/en/function.array-values.php) on a multidimentional array	


## <a id='671195479231d617a0c1dbf7add5ca45'/>idn_to_utf8
**INTERNAL** Use own implementation if missing	


## <a id='d73c23b88a5684a83b4d67b0357213c8'/>array_first
Returns the first element of a given array.

Definition: `public function array_first($array)`

Returns: `mixed` The first element

Parameters:

 * `array $array` The array

## <a id='ed8e9befb452295a003bf4c6f3860748'/>array_last
Returns the last element of a given array.

Definition: `public function array_last($array)`

Returns: `mixed` The last element

Parameters:

 * `array $array` The array

## <a id='570482a2ce1102bf209b23740f2abb14'/>sub_array
Returns part of an array.

Definition: `public function sub_array($array, $keys)`

Returns: `mixed` Array of keys to return values for

Parameters:

 * `array $array` The array

 * `array $keys` Array of keys you want to get

## <a id='8173ec90acce4a4a81a1fde86f76556e'/>get_requested_file
Returns the last requested file from a given URL.	
Can handle "?wdf_route=" requests too, so is used in resource-collecting.

Definition: `public function get_requested_file($url)`

Returns: `string` The file path

Parameters:

 * `string $url` The URL to parse

## <a id='482bb137c6ee3233864e9cf3fb44a28b'/>getallheaders
**INTERNAL** Polyfill for https://www.php.net/manual/de/function.getallheaders.php	


## <a id='e831cfe65358ae17fc730114a297b66f'/>system_app_temp_dir
Returns the app-specific temp folder. Creates it with 777 if it doesn't exist

Definition: `public function system_app_temp_dir($subfolder, $appendnc=true)`

Returns: `string` The full path to the (sub-)folder

Parameters:

 * `string $subfolder` Subfolder under the temp folder

 * `bool $appendnc` Append the current nc to the folder so that data is gone when nc changes

## <a id='bf0c70a9034faad5ba3d8cb9da7a8755'/>system_mime_map
Returns an array of key-value pairs representing MIME types (keys) and file extensions (values).

Definition: `public function system_mime_map()`

Returns: `array`

## <a id='11d673dc74c89150adce64f7b63e3d2d'/>system_mime_to_extension
Return file extension based on mimetype.

Definition: `public function system_mime_to_extension($mime)`

Returns: `string|bool` extendion or false

Parameters:

 * `string $mime` Given mime type

## <a id='08d5a91f262d6d51278e2cfe4e27e3d5'/>system_guess_mime
Guesses a MIME type from a filename based on the file extension.

Definition: `public function system_guess_mime($filename)`

Returns: `string|false` The detected MIME type or false

Parameters:

 * `string $filename` The filename to check

## <a id='cc91574771820569390679ed97f76fc0'/>array_clean_assoc_or_sequence
Checks if an array contains only numeric keys and returns a valid 0-based indexed one if so.	
Samples:	
```
$ar = array_clean_assoc_or_sequence(['a','b','c']); // ['a','b','c']	
$ar = array_clean_assoc_or_sequence([1=>'a',3=>'b',2=>'c']); // ['a','b','c']	
$ar = array_clean_assoc_or_sequence(['1'=>'a',3=>'b','2'=>'c']); // ['a','b','c']	
$ar = array_clean_assoc_or_sequence(['hallo'=>'a',3=>'b','2'=>'c']); // ['hallo'=>'a',3=>'b','2'=>'c']	
```

Definition: `public function array_clean_assoc_or_sequence($array)`

Returns: `array` Cleaned array

Parameters:

 * `mixed $array` Array to clean

## <a id='ee4b066b0896cde3e645a267ce9135b7'/>system_get_caller
Returns information about a function caller.	
Searches the [debug_backtrace](https://www.php.net/manual/en/function.debug-backtrace.php) to detect who called the caller of [system_get_caller](functions_system_functions#wiki-ee4b066b0896cde3e645a267ce9135b7).	
Will skip all Scavix-Wdf related files.

Definition: `public function system_get_caller($skip, $detailed=false)`

Returns: `array|string`

Parameters:

 * `mixed $skip` Optional: Number of entries to skip

 * `mixed $detailed` Optional: Whether to return an array with keys 'location', 'caller' or location only (as string)

## <a id='b48a9ada76fa72c60c177bcd2a590232'/>system_get_caller_by_type
Returns a specific function caller.	
Searches the [debug_backtrace](https://www.php.net/manual/en/function.debug-backtrace.php) for an object of a given type (classname).

Definition: `public function system_get_caller_by_type($classname)`

Returns: `object|null` Object of the given type or null if not found

Parameters:

 * `mixed $classname` The classname to search for

## <a id='57b452eb4474e5a9df75c59e42a3bdeb'/>system_get_cookie_values
Returns all values for a cookie given in a raw cookie string.

Definition: `public function system_get_cookie_values($name, $raw_cookie_string)`

Returns: `array` Array of cookie values

Parameters:

 * `mixed $name` Name of the cookie

 * `mixed $raw_cookie_string` Raw cookie string

## <a id='b5b458b7ace3a846a5718e1292289c6d'/>json_validate
**INTERNAL** Polyfill for PHP < 8.3	


## <a id='afcf506080fd07b5f54dd8c84c0bbd15'/>stream_context_set_options
**INTERNAL** Polyfill for PHP < 8.3	
