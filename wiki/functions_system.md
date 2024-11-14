# Functions in file system.php

## <a id='48e345b986ae9584f9686dac64ea2c6a'/>system_config
Loads a config file.	
Should not be used if a config file is present in root path.

Definition: `public function system_config($filename, $reset_to_defaults=true)`

Returns: `void`

Parameters:

 * `string $filename` Full path to the config file

 * `bool $reset_to_defaults` If true resets the complete config to the one to read

## <a id='10330c0d22f7e8e413a186773eb45283'/>system_config_default
Resets the global $CONFIG variable to defauls values.	
Just sets some useful default values. This is also a good reference of the basic system variables.

Definition: `public function system_config_default($reset=true)`

Returns: `void`

Parameters:

 * `bool $reset` If true resets the config completely to default, extends/overwrites only if false

## <a id='193c92d134db86dc39a593e916e8b5d4'/>system_load_module
Loads a module.	
Use this to manually load a module. You can also add it to the config so that	
system_init() loads it automatically.

Definition: `public function system_load_module($path_to_module)`

Returns: `void`

Parameters:

 * `string $path_to_module` Complete path to module file

## <a id='484787b6bc01d10e350ba132bc9ce3d7'/>system_is_module_loaded
Checks if a module is already loaded.	
Looks into `Wdf::$Modules` if there's a key named `$mod`.

Definition: `public function system_is_module_loaded($mod)`

Returns: `bool` true or false

Parameters:

 * `string $mod` The name of the module (not the path!)

## <a id='dcc54ce1364334e3fbb9ae818cfd1fdd'/>system_init
Initializes the Scavix ScavixWDF.	
This is one of two essential functions you must know about.	
Initializes the complete ScavixWDF, loads all essentials and defined modules and initializes them,	
prepares the session and writes out some headers (from config too).

Definition: `public function system_init($application_name, $skip_header=false, $logging_category=false)`

Returns: `void`

Parameters:

 * `string $application_name` Application name. This will become your session cookie name!

 * `bool $skip_header` Optional. If true, will not send headers.

 * `bool $logging_category` An initial category for logging. Very optional!

## <a id='114a6bf6a7598e4d6d42f9649246eee2'/>system_parse_request_path
Parses the request and returns a controller/event pair (if present).	
Note that your .htaccess files must contain these lines:	
```
SetEnv WDF_FEATURES_REWRITE on	
RewriteCond %{REQUEST_FILENAME} !-f	
RewriteCond %{REQUEST_FILENAME} !-d	
RewriteCond %{REQUEST_URI} !index.php	
RewriteRule (.*) index.php?wdf_route=$1 [L,QSA]	
```

Definition: `public function system_parse_request_path()`

Returns: `array`

## <a id='6baa36d0635c020d03dc9ebbfd8cb6ea'/>system_instanciate_controller
Instanciates the previously chosen controller	
Checks what is requested: and object from the object-store, a controller via classname and loads/instaciates it.	
Will also die in AJAX requests when something weird is called or throw an exception if in normal mode.

Definition: `public function system_instanciate_controller($controller_id)`

Returns: [ICallable](classes_system_objects#wiki-a59c0e8d365935597ef13eb1938e05e6) Fresh Instance of whatever is needed

Parameters:

 * `mixed $controller_id` Whatever system_parse_request_path() returned

## <a id='5d4c6455b2da0684810f81f147fcdf46'/>system_execute
Executes the current request.	
This is the second of two essential functions.	
It runs the actual execution. If fact it is the only place where you will	
find an `echo` in the ScavixWDF code.

Definition: `public function system_execute()`

Returns: `void`

## <a id='e3ab7e8991e1904a86e9edcd493a5555'/>system_invoke_request
Executes the given request.	
Will parse the target class/method for required parameters	
and prepare the data given in the $_REQUEST variable to match them.

Definition: `public function system_invoke_request($target_class, $target_event, $pre_execute_hook_type)`

Returns: `mixed` The result of the target-methods

Parameters:

 * `string $target_class` Name of the class

 * `string $target_event` Name of the method

 * `int $pre_execute_hook_type` Type of Hook to be executed pre call

## <a id='7797267736885abcb91d4f6bf46f5946'/>system_exit
Terminats the current run and presents a result to the browser.

Definition: `public function system_exit($result=null, $die=true)`

Returns: `void`

Parameters:

 * `mixed $result` The result that shall be passed to the browser

 * `bool $die` If true uses <die>() for output, else uses <echo>()

## <a id='1ca5ac7ae66ce286b72a98084029e58d'/>system_die
Terminats the current run.	
Will be called from exception and error handlers. You may, call this directly, but we	
recommend to throw an exception instead. See the WdfException class and it's Raise() method	
for more about this.	
Note: This function will call `system_exit()`!

Definition: `public function system_die($reason, $details_internal, $log_error=true)`

Returns: `void`

Parameters:

 * `string $reason` The reason as human readable and hopefully understandable text

 * `string $details_internal` More details to be logged

 * `bool $log_error` If true logs error to files, else just die

## <a id='3b724cb29cedfc9920f93aee48bb73f5'/>system_die_http
Terminates script execution and delivers valid HTTP header information.

Definition: `public function system_die_http($code)`

Returns: `void`

Parameters:

 * `mixed $code` The HTTP status code to be delivered,

## <a id='33a10212c6522cbe2d22badf899a535b'/>register_hook_function
Registers a function to be executed on a system hook.	
Note that this registers a function! If you want an objects method to be executed, see `register_hook()`.

Definition: `public function register_hook_function($type, $handler_method, $prepend=false)`

Returns: `void`

Parameters:

 * `int $type` Valid hook type (see the HOOK_* constants)

 * `\Closure|string $handler_method` name of function to call

 * `bool $prepend` If true will prepend, else will append

## <a id='e9e807d6e9719de22b556a94b56d954c'/>register_hook
Registers a method to be executed on a system hook.	
Note that this registers an objects method! If you want function to be executed, see `register_hook_function()`.

Definition: `public function register_hook($type, $handler_obj, $handler_method, $prepend=false)`

Returns: `void`

Parameters:

 * `int $type` Valid hook type (see the HOOK_* constants)

 * `object $handler_obj` The object containig the handler method

 * `string $handler_method` name of method to call

 * `bool $prepend` If true will prepend, else will append

## <a id='f8edc36e339f3b1e4905c42e8b2f8182'/>release_hooks
Removes previously registered hook handler from all hook types.	
This is automatically called when content is removed from [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) objects to avoid performing actions on objects that are not part	
of the DOM anymore.

Definition: `public function release_hooks($handler_obj)`

Returns: `void`

Parameters:

 * `object $handler_obj` The object taht shall be removed from the hanlder stack

## <a id='885ec1e4e7847b7fc05ad16fffb03165'/>execute_hooks
Executes a system hook (calls all registered handlers).	
This is very internal, but no magic: just loops all registered handlers and calls them.	
Arguments given vary from hook_type to hook_type.

Definition: `public function execute_hooks($type, $arguments)`

Returns: `void`

Parameters:

 * `int $type` Valid hook type (see the HOOK_* constants)

 * `array $arguments` to be passed to the handler functions/methods

## <a id='b02e800815adca2b46d11edc2677be6e'/>is_valid_hook_type
Checks if a given int is a valid hook type.	
Checks a given integer if it represents a valid hook_type.

Definition: `public function is_valid_hook_type($type)`

Returns: `bool` true if valid

Parameters:

 * `int $type` Value to be checked against valid hook type (see the HOOK_* constants)

## <a id='bbaf0cb1357defde3e36c46b57e9317c'/>hook_type_to_string
Returns the string representation of an int hook type.	
In fact just returns the constant name as a string, so	
```php	
echo (hook_type_to_string(HOOK_POST_INIT) == 'HOOK_POST_INIT')?'true':'false';	
// output: true	
```

Definition: `public function hook_type_to_string($type)`

Returns: `string` Type as string or 'HOOK_UNDEFINED' if $type is not a valid hook type

Parameters:

 * `int $type` Hook type

## <a id='72c1523f6b3fe72315a956f8e6fa6942'/>hook_already_fired
Checks if the hook of the given type is already fired	
Sometimes you'll need to know the step of the current execution. You may use this function	
to check which hooks have already been fired.

Definition: `public function hook_already_fired($type)`

Returns: `bool` true|bool

Parameters:

 * `int $type` Hook Type

## <a id='3cbe4653f318acec11f4e5e6640ab061'/>hook_bound
Checks if there is a handler bound to a HOOK	
Checks if there's at least one handler registered for the hook

Definition: `public function hook_bound($type)`

Returns: `bool` true|bool

Parameters:

 * `int $type` Hook Type

## <a id='d99ffc2b1c5ddac302b0c559863e4986'/>system_stacktrace_to_string
Returns a string representation of the given stacktrace	
This is kind of internal, but may be of use. We shift the stacktrace a bit to have more information	
in each line that belong together.

Definition: `public function system_stacktrace_to_string($stacktrace)`

Returns: `string` The stacktrace-string

Parameters:

 * `array $stacktrace` Use debug_backtrace() to get this

## <a id='9fd127309e5379b352aee3f954290483'/>__priorize_classpath
Sets a specific key of the classpath array to be searched first.

Definition: `public function __priorize_classpath($key_to_priorize)`

Returns: `array` The classpath array before reordering

Parameters:

 * `string $key_to_priorize` the key to be priorized

## <a id='9f00479f2088f09eac3aa9bfd2661eb2'/>__set_classpath_order
Sets the classpath search order.

Definition: `public function __set_classpath_order($class_path_order)`

Returns: NOT DOCUMENTED

Parameters:

 * `$class_path_order` NOT DOCUMENTED

## <a id='d488e79bb071987199376c7bed1c6b25'/>system_spl_autoload
Called whenever a class shall be instanciated but there's no definition found	
See http://www.php.net/manual/de/function.spl-autoload-register.php

Definition: `public function system_spl_autoload($class_name)`

Returns: `void`

Parameters:

 * `string $class_name` Name of the class to load

## <a id='b0c7829644ec3fdc294a5c2d0611b320'/>__autoload__template
Tries to load the template for the calling class

Definition: `public function __autoload__template($controller, $template_name)`

Returns: `bool|string` Returns the filename if found, else false

Parameters:

 * `object|string $controller` Object or class to load template for

 * `string $template_name` Pass '' (empty string) for this.

## <a id='f2a8303302ca69ddc4e17f485abe551b'/>__search_file_for_class
searches the $CLASS_PATH for the file that defines the class

Definition: `public function __search_file_for_class($class_name, $extension, $classpath_limit=false)`

Returns: `mixed`

Parameters:

 * `string $class_name` 

 * `string $extension` 

 * `mixed $classpath_limit` 

## <a id='af8e5160e49ee81364ef38c153ff2846'/>buildQuery
Builds a request.	
This is quite basic and used very often. It will return an URL to the given controller.	
It checks if the routing features are enabled and ensures the the URLs are working!

Definition: `public function buildQuery($controller, $event, $data, $url_root=false)`

Returns: `string` A complete Request (for use as HREF)

Parameters:

 * `mixed $controller` The page to be loaded (can be [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) or string)

 * `string $event` The event to be executed

 * `array|string $data` Optional data to be passed

 * `string $url_root` Optional root, will use system-wide detected/set one if not given

## <a id='3cfb694eeb3d712b37697c5d376dda65'/>samePage
Builds a query for the current page.	
Calls buildQuery internally to build an URL to the current route.

Definition: `public function samePage($data)`

Returns: `string` A complete Request (for use as HREF)

Parameters:

 * `array|string $data` Additional data

## <a id='f17ca2c829680ada2fec9fc87bc5f606'/>redirect
Executed a header redirect to another page.	
Calls buildQuery internally to build an URL to the current route, but will also work	
if `$controller` already is an URL.	
Note: Will terminate the current processing silently and sent a "Location" header!

Definition: `public function redirect($controller, $event, $data, $url_root=false)`

Returns: `void`

Parameters:

 * `string $controller` The page to be called

 * `string $event` The event to be executed

 * `array|string $data` Optional data to be passed

 * `string $url_root` Optional root, will use system-wide detected/set one if not given

## <a id='6cfbfa9339b58c6c7b53e8477cfb114f'/>generatePW
Generates random string in the given length.	
Can be used as password, sessionid, ticket....

Definition: `public function generatePW($len, $case_sensitive=true, $chars)`

Returns: `string` The generated string sequence

Parameters:

 * `int $len` The length of the return string

 * `int $case_sensitive` If FALSE, only upper case chars are used. Applies only if $chars is not given

 * `int $chars` Chars to generate password from

## <a id='ad36d55ffabdccdfe761fc3283c9585f'/>appendVersion
Appends a version parameter to a link.	
This is useful to avoid browser-side CSS and JS caching.

Definition: `public function appendVersion($href)`

Returns: `string` A new URL appended the nocache string

Parameters:

 * `string $href` The URL

## <a id='6d6c48880e666162eae0cbce56186d0b'/>detectUTF8
Checks a string and returns true if it is UTF-8 encoded	
This performs some dirty checks and tries to detect if the given string is UTF8 encoded

Definition: `public function detectUTF8($string)`

Returns: `bool` True if UTF-8

Parameters:

 * `string $string` String to check

## <a id='cea75f8cd36a4f8567d5068b7e7e05e8'/>referrer
Returns an array containing the parameters of the referrer string.	
If $part is given (and set in data) will only return this value.

Definition: `public function referrer($part)`

Returns: `string|array` Value of URL parameter $part if given, else array of all URL parameters

Parameters:

 * `string $part` Name of URL parameter to get

## <a id='c5481d19211b398778a134b71fedcc55'/>is_host
Checks wether the calling IP address matches the given host od IP.	
May be useful to detect known IP addresses/hosts easily

Definition: `public function is_host($host_or_ip)`

Returns: `bool` true or false

Parameters:

 * `string $host_or_ip` Hostname or IP to be checked

## <a id='f1f5a7de86e24d129b7888c77ed7f0bd'/>cache_get
Returns a value from the wdf cache.	
There are multiple caches: SESSION and global.	
Global cache required additional globalcache module to be loaded.	
Will only consult globalcache if `$use_global_cache` is true and `$use_session_cache` is false or	
the object is not found in the SESSION cache

Definition: `public function cache_get($key, $default=false, $use_global_cache=true, $use_session_cache=true)`

Returns: `mixed` The value if found, else the default value

Parameters:

 * `string $key` Identifies what you want

 * `mixed $default` The default value you want if key is not present in the cache

 * `bool $use_global_cache` If true checks the global cache too (see globalcache module)

 * `bool $use_session_cache` If true checks the SESSION cache (that one is before the global cache)

## <a id='2a8b2f4eb132ca7f301650ffd487097e'/>cache_set
Stores a string value into the internal cache.	
Noting to say. Just stores where you want.

Definition: `public function cache_set($key, $value, $ttl=false, $use_global_cache=true, $use_session_cache=true)`

Returns: `void`

Parameters:

 * `string $key` a key for the value

 * `mixed $value` the value to store

 * `int $ttl` Time to life in seconds. -1 if it shall live forever

 * `bool $use_global_cache` If true stores in the global cache (see globalcache module)

 * `bool $use_session_cache` If true stores in the SESSION cache

## <a id='3f1776d14bc9003f462150ae485b5f5e'/>cache_del
Removes an entry from the cache	
Will simply do nothing if there's nothing stored for the key.

Definition: `public function cache_del($key)`

Returns: `void`

Parameters:

 * `string $key` The key identifiying the entry

## <a id='347a09deb04c4b37da1fe1d952e20b2b'/>cache_clear
Clears the cache	
Note that calling this will NOT clear the complete `$_SESSION` variale, but only	
`$_SESSION["system_internal_cache"]`.

Definition: `public function cache_clear($global_cache=true, $session_cache=true)`

Returns: `void`

Parameters:

 * `bool $global_cache` If true clears the global cache (see globalcache module)

 * `bool $session_cache` If true clears the SESSION cache

## <a id='880d0eef7edbdfb4488da6b87fe5c4e9'/>cache_list_keys
Returns a list of all keys in the cache	
Note that the returned array contains all key that are in one of the requested stores.	
Means that there may be keys that are only in SESSION, but not in globalcache.

Definition: `public function cache_list_keys($global_cache=true, $session_cache=true)`

Returns: `array` All defined keys

Parameters:

 * `bool $global_cache` If true checks the global cache (see globalcache module)

 * `bool $session_cache` If true checks the SESSION cache

## <a id='d03d769197edcfa5e256f3b0828b21b2'/>current_controller
Returns the current chosen controller	
Note that if you request a controller object (`$as_string==false`) that may still be a string, if it has not been	
instaciated yet!

Definition: `public function current_controller($as_string=true)`

Returns: `mixed` Depending on $as_string: Classname/Id or controller object

Parameters:

 * `bool $as_string` If true will return the classname (or id if it is from object store)

## <a id='e8307f0b7e291291e81369e11673468b'/>current_event
Returns the current chosen event	
This can return an empty string if there's no current event or if that has not yet been parsed or if it simply IS an empty string.

Definition: `public function current_event()`

Returns: `string` The current event

## <a id='097ccb7369c6fb0b111d18f5674f85f9'/>current_url
Returns the current url

Definition: `public function current_url()`

Returns: `string` The current url

## <a id='439224c5fe691cc4c51690bff6f7d763'/>system_current_request
Returns information about the current request.	
If the current request is an AJAX request, it returns info about the last 'normal' call.

Definition: `public function system_current_request($as_url=false)`

Returns: `array|string` Array with (string)controller,(string)method,(array)get and (array)post

Parameters:

 * `bool $as_url` If true will return a string URL containing all the GET parametes

## <a id='d35de90916f0b503672b0f46b6807a2d'/>constant_from_name
Returns the value of a given class constant.	
Will check against name match and will use endswith to try to find	
names without prefix.	
Check is case insensitive!

Definition: `public function constant_from_name($class_name_or_object, $constant_name)`

Returns: `mixed` value of the found constant or NULL

Parameters:

 * `string $class_name_or_object` name of the class or object containing the constant

 * `string $constant_name` name of the constant to get

## <a id='43a0d237a0dff6786c591ccf7c03f74a'/>name_from_constant
Returns the name of a given class constant.	
Will check all constant values and return the first match.

Definition: `public function name_from_constant($class_name, $constant_value, $prefix=false)`

Returns: `string` name of the found constant or NULL

Parameters:

 * `string $class_name` name of the class containing the constant

 * `mixed $constant_value` value of the constant to get

 * `string $prefix` Checked constants need to start with this prefix (useful if there are different constants with the same value)

## <a id='d7ba3a6941f9c0899f30117d23628005'/>system_to_json
Wrapper for json_encode that ensures JS functions are not quoted.	
Will detect code that starts with '[jscode]' or 'function('	
Example:	
```php	
array(	
'test1'=>"function(){alert('1');}",   // <- works	
'test2'=>"[jscode]SomeFunctionName",  // <- SomeFunctionName must be defined in code	
'test3'=>"[jscode]alert('1')"         // <- wont work because it is a call!	
)	
```
will generate	
```javascript	
{"test1":function(){alert('1');}, "test2":SomeFunctionName, "test3": alert('1')} // <- syntax error due to test3	
```
Note: Make sure your 'embedded' JS code does NOT end with a semicolon (;)!

Definition: `public function system_to_json($value)`

Returns: `string` JSON encoded value

Parameters:

 * `mixed $value` Value to be encoded as JSON

## <a id='7672ca700ae8e7466f027e0b18231ab4'/>system_call_user_func_array_byref
Calls an objects method with given arguments	
[call_user_func_array](https://www.php.net/manual/en/function.call-user-func-array.php) does not allow byref arguments since 5.3 anymore	
so we wrap this in our own funtion. This is even faster then [call_user_func_array](https://www.php.net/manual/en/function.call-user-func-array.php).

Definition: `public function system_call_user_func_array_byref($object, $funcname, $args)`

Returns: `mixed` The result of the called method

Parameters:

 * `object $object` Object to call methos in

 * `string $funcname` Name of method to call

 * `array $args` Arguments to pass to the method

## <a id='00c29f888d86ab3ae10b01caf4bfa5fb'/>system_method_exists
Checks if a method exists in a class.	
This performs cached searches, so it is faster than native method_exists function when called	
multiple times.

Definition: `public function system_method_exists($object_or_classname, $method_name)`

Returns: `bool` true or false

Parameters:

 * `mixed $object_or_classname` Object or classname to check

 * `string $method_name` Name of method to check for

## <a id='4abc86fc4461a9e51a862cfe2d3e78b2'/>shuffle_assoc
Shuffle an array and preserve key=>value binding	
http://www.php.net/manual/en/function.shuffle.php#94697

Definition: `public function shuffle_assoc($array)`

Returns: `void`

Parameters:

 * `array $array` Array to be shuffled

## <a id='e030f309a3052fb86368121101e886b4'/>system_render_object_tree
Renders a complete object tree.	
This means that the tree is checked for Renderable objects, arrays and so on	
and all the needed actions are triggered recursively.

Definition: `public function system_render_object_tree($array_of_objects)`

Returns: `mixed` An array containing the rendered strings

Parameters:

 * `array $array_of_objects` Array of objects

## <a id='4983a51e6259bd2ffb5a6db9b872c75a'/>system_encode_for_output
Encodes a string for output to the browser.	
This function basically uses htmlentities to savely encode output thus avoiding XSS attacks.	
If recursively walks given arrays/objects and is able to encode [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) objects properties only.	
It also avoid double encoding $values.	
	
Note that [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) objects that are assigned to [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1)s or [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34)s are automatically encoded by the WDF.

Definition: `public function system_encode_for_output($value, $encode_models_only=false)`

Returns: `mixed` The encoded value(s)

Parameters:

 * `mixed $value` Value or array/object of values to be encoded

 * `bool $encode_models_only` If true only properties of [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) objects are encoded

## <a id='71d253de5b9f6c4991f45630f90f7358'/>create_class_alias
**INTERNAL** Called from the autoloader and used for backwards compatibility: This is needed for projects that do not yet use WDF with namespaces).	


## <a id='1676e9a7246ad851469b152f80cd573a'/>fq_class_name
**INTERNAL** Maps a classname given as string to a full qualified class identifier.	


## <a id='1f5d459517a87d8d97595992aa50f869'/>system_process_running
Checks if a process it still running.	
Note that this depends on [shell_exec](https://www.php.net/manual/en/function.shell-exec.php)(), so make sure it not  disabled in `php.ini`.

Definition: `public function system_process_running($pid)`

Returns: `bool` true if running, else false

Parameters:

 * `int $pid` Process id to check

## <a id='e34702ee0d2fb7ae4dbcb483dda83198'/>system_get_lock
Creates a named lock.	
This is useful in some special cases where different PHP processes are creating for example datasets that must be	
unique. So use it like this:	
```php	
system_get_lock('creating_something');	
// do critical things	
system_release_lock('creating_something');	
```
Note that [system_get_lock](functions_system#wiki-e34702ee0d2fb7ae4dbcb483dda83198) will check all existent locks if the processes that created them are still running	
by using [system_process_running](functions_system#wiki-1f5d459517a87d8d97595992aa50f869)(). That one depends on [shell_exec](https://www.php.net/manual/en/function.shell-exec.php)() so make sure it is not disabled.	
Another note to the datasource argument: This defaults to 'internal' and the 'internal' datasource defaults to 'sqlite:memory'.	
So if you dont change this the locks will have no effect beyond process bounds!

Definition: `public function system_get_lock($name, $datasource, $timeout)`

Returns: `void|bool` Returns true|false only if $timeout is <=0. Else will return nothing or throw an exception

Parameters:

 * `string $name` A name for the lock.

 * `mixed $datasource` Name of datasource to use or [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) object itself.

 * `int $timeout` Timeout in seconds (an Exception will be thrown on timeout). If <=0 will return immediately true|false

## <a id='a6a02bfca4e5ac88460a9344ca968b86'/>system_release_lock
Releases a named lock.	
See [system_get_lock](functions_system#wiki-e34702ee0d2fb7ae4dbcb483dda83198)() for details about this.

Definition: `public function system_release_lock($name, $datasource)`

Returns: `bool` Returns true if the lock was released, else false.

Parameters:

 * `string $name` Name of the lock to release

 * `mixed $datasource` Name of datasource to use or [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) object itself.