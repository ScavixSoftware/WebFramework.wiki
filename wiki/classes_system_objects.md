# Classes in file system_objects.php

##  class <a id='4fb6c8561dffb353a80dc3c11930c7e1'/>Wdf
WDF internal replacement for $GLOBALS usage.

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

### <a id='5f28e6725dbf9c9cbdb6ce7e842ad644'/>GetBuffer
Creates a buffer that can be used instead of $GLOBALS variable.
Optionally, buffers can be mapped to a SESSION variable.

Definition: `public static function GetBuffer($name, $initial_data)`

Returns: `\ScavixWDF\WdfBuffer`

Parameters:

 * `string $name` Buffer identifier

 * `array|callable $initial_data` Array with initial data or callback returning this initial data

### <a id='3ff27bbfc724c2ddc155c4668c910806'/>GetLock
Sets up a LOCK for a given name.	
On Linux system uses the /run/lock folder to create a lock file. If this	
succeeds returns true. If not and a timeout is given will try for that amount	
of seconds. If still fails trhows an exception if $exceptiononfailure is true or returns false.	
In all other OS see [system_get_lock](functions_system#wiki-e34702ee0d2fb7ae4dbcb483dda83198)().

Definition: `public static function GetLock($name, $timeout, $exceptiononfailure=true)`

Returns: `bool` True on success, else false

Parameters:

 * `string $name` Lock name

 * `int $timeout` Seconds to wait/retry (default 10)

 * `bool $exceptiononfailure` If true will throw an exception if lock cannot be created (default: true)

### <a id='8b7f3fc0814ff37e6fb9434bd95b1af7'/>HasBuffer
Checks if there's a buffer present.

Definition: `public static function HasBuffer($name)`

Returns: `bool` True if present, else false

Parameters:

 * `string $name` Buffer identifier

### <a id='e1a9dc9f23534e63de9df0d540ac1611'/>Once
Helper to easily check if something was already done.

Definition: `public static function Once($id)`

Returns: `bool` True, if has already been called with $id, else false

Parameters:

 * `mixed $id` An ID value

### <a id='0380d0b26862c7d7f5d726307b2ba16e'/>ReleaseLock
Releases a LOCK.

Definition: `public static function ReleaseLock($name)`

Returns: `bool` True if successful, else false

Parameters:

 * `array|string $name` The LOCK name as single string or array of lock names to release

##  class <a id='eb3b02d56cd8f668958c8860f6e9386a'/>WdfBuffer
Implements buffering methods.

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

**Implements**: <>

### <a id='01bc6f8efa4202821e95f4fdf6298b30'/>clear
Removes all data from the buffer.

Definition: `public function clear()`

Returns: `void`

### <a id='43b5c9175984c071f30b873fdce0a000'/>current
**IMPLEMENTS** [Iterator::current](https://www.php.net/manual/en/iterator.current.php)	


### <a id='d2bcc286168bf8e040885c5cb7b6df13'/>del
Removes data from the buffer.

Definition: `public function del($name)`

Returns: `mixed` The removed value if present, else null

Parameters:

 * `string $name` The key for the data

### <a id='b9ef165b255673dde47bff07f4390fb1'/>dump
Returns all data as assiciative array.

Definition: `public function dump()`

Returns: `array`

### <a id='b5eda0a74558a342cf659187f06f746f'/>get
Returns data from the buffer.

Definition: `public function get($name, $default=null)`

Returns: `mixed` The removed value if present, else null

Parameters:

 * `string $name` The key for the data

 * `mixed $default` A default value, can be a callable too that will get the name and must return the value;

### <a id='3309a7a7941818e131b4dfb9a6349914'/>has
Returns true, if there's data stored with the given name.

Definition: `public function has($name)`

Returns: `bool`

Parameters:

 * `string $name` The key for the data

### <a id='21cab31ed1c00ef7c2c7fb43f381ddfb'/>hasChanged
Returns true if some data has been changed.	
This is true, if [WdfBuffer::set](classes_system_objects#wiki-cdaeeeba9b4a4c5ebf042c0215a7bb0e) or [WdfBuffer::set](classes_system_objects#wiki-cdaeeeba9b4a4c5ebf042c0215a7bb0e) have been used	
and if they effectively did something.

Definition: `public function hasChanged()`

Returns: `bool`

### <a id='0fca5899e83d21ce7af7b697220d4e15'/>jsonSerialize
**INTERNAL** see [JsonSerializable](https://www.php.net/manual/en/class.jsonserializable.php)	


### <a id='3c6e0b8a9c15224a8228b9a98ca1531d'/>key
**IMPLEMENTS** [Iterator::key](https://www.php.net/manual/en/iterator.key.php)	


### <a id='14f802e1fba977727845e8872c1743a7'/>keys
Returns an array of data keys.

Definition: `public function keys()`

Returns: `array`

### <a id='66a792e6e5e7a567fefe248ebf7bde7c'/>mapToSession
Maps this buffer to a $_SESSION variable.	
Mapping to the session means that from now on all data will be stored	
into $_SESSION[$name] and that getting data will transparently use that variable too.

Definition: `public function mapToSession($name=false)`

Returns: `\ScavixWDF\WdfBuffer`

Parameters:

 * `string $name` Name of session variable

### <a id='d0cab90d8d20d57e2f2b9be52f7dd25d'/>next
**IMPLEMENTS** [Iterator::next](https://www.php.net/manual/en/iterator.next.php)	


### <a id='1015307c21fadb78521ae845ea7074f7'/>rewind
**IMPLEMENTS** [Iterator::rewind](https://www.php.net/manual/en/iterator.rewind.php)	


### <a id='cdaeeeba9b4a4c5ebf042c0215a7bb0e'/>set
Stores data in the buffer.

Definition: `public function set($name, $value)`

Returns: `mixed` The value given

Parameters:

 * `string $name` The key for the data

 * `mixed $value` The data to store

### <a id='9f7d0ee82b6a6ca7ddeae841f3253059'/>valid
**IMPLEMENTS** [Iterator::valid](https://www.php.net/manual/en/iterator.valid.php)	


##  interface <a id='a59c0e8d365935597ef13eb1938e05e6'/>ICallable
We use this to test access to controllers.
All controllers must implement this interface

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

##  interface <a id='615d9b679952aede227a5e7787fe4bd0'/>ILogWritable
Defines an objects that handles log-string creation itself.

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

##  class <a id='8e2732da78358e2815cafb7dd802ce07'/>WdfException
Transparently wraps Exceptions thus providing a way to catch them easily while still having the original
Exception information.	
Using static [WdfException](classes_system_objects#wiki-8e2732da78358e2815cafb7dd802ce07)() method you can pass in multiple arguments. ScavixWDF will try to detect	
if there's an exception object given and use it (the first one detected) as inner exception object.	
```php	
WdfException::Raise('My simple test');	
WdfException::Raise('My simple test2',$obj_to_debug_1,'and',$obj_to_debug_2);	
try{ $i=42/0; }catch(Exception $ex){ WdfException::Raise('That was stupid!',$ex); }	
```

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

**Extends**: [Exception](https://www.php.net/manual/en/class.exception.php)

**Subclasses**: [ToDoException](classes_system_objects#wiki-74a9769eab2d7ac9e892bc7df6529d2e), [WdfDbException](classes_system_objects#wiki-5354ab88b2a6ad50e58a6379a25ca1c8)

##  class <a id='74a9769eab2d7ac9e892bc7df6529d2e'/>ToDoException
Thrown when something still needs investigation	
We use this like this: `ToDoException::Raise('Not yet implemented')`

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

**Extends**: [WdfException](classes_system_objects#wiki-8e2732da78358e2815cafb7dd802ce07) &raquo; [Exception](https://www.php.net/manual/en/class.exception.php)

##  class <a id='5354ab88b2a6ad50e58a6379a25ca1c8'/>WdfDbException
Thrown from all database related system parts	
All code in the model essential (essentials/model.php + essentials/model/*) use this instead of WdfException.	
Just to have everyting nicely wrapped.

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

**Extends**: [WdfException](classes_system_objects#wiki-8e2732da78358e2815cafb7dd802ce07) &raquo; [Exception](https://www.php.net/manual/en/class.exception.php)

### <a id='55f4a41444827a7505e42832e8d45659'/>getArguments
Returns the arguments used

Definition: `public function getArguments()`

Returns: `array` The arguments

### <a id='bbae20ba2cb988bd362cf5e9ed396a77'/>getErrorInfo
Returns an array with error information

Definition: `public function getErrorInfo()`

Returns: `array`

### <a id='e569e022ea2edd6aaa80532beb939979'/>getMergedSql
Returns a string merged from the SQL statement and the arguments

Definition: `public function getMergedSql()`

Returns: `string` Merged SQL statement

### <a id='3123fd1539f08fa570ab9f5d92be0f11'/>getSql
Returns the SQL string used

Definition: `public function getSql()`

Returns: `string` SQL

### <a id='13f2dbba9acb9deabeccd466b8ea78c2'/>isDuplicateKeyException
**INTERNAL** Helper method to detect if this represents an Exception indicating a duplicate key	


### <a id='bb69b25a47ab9920de21b53917f1b00f'/>isTableNotExistException
**INTERNAL** Helper method to detect if this represents an Exception indicating a missing table.	


### <a id='9240be08bdb63aded9481861e3c3cadc'/>RaisePdoEx
**INTERNAL** Wraps a \PDOException, optionally with the triggering statement	


### <a id='a5dee92b516bcba368533147544ec474'/>RaiseStatement
**INTERNAL** Raises an Exception for a failed DB Statement.	


##  class <a id='6f2638ad451912d84b6fd0683745fe1f'/>TerminationException
Thrown when some process reached a state where graceful but immidiate termination is required.	
We use this like this: `TerminationException::WithCode('HTTP_500','Server responded with 500, cannot do that now')`

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

### <a id='67fefbff37bc2e968e1d77d8a70258f9'/>getReason
Returns the reason string.

Definition: `public function getReason()`

Returns: `string` The reason this exception was thrown of.

### <a id='1e3332b2cd20d2d3db407a20f6913d0d'/>Silent
Raises a silent TerminationException.

Definition: `public static function Silent(string $reason, $args)`

Returns: `void`

Parameters:

 * `string $reason` The reason for the Exception

 * `array $args` Additional arguments to be logged.

### <a id='d4a9fa383ab700c5bdd6f31cf7df0faf'/>Verbose
Raises a verbose TerminationException.

Definition: `public static function Verbose(string $reason, $args)`

Returns: `void`

Parameters:

 * `string $reason` The reason for the Exception

 * `array $args` Additional arguments to be logged.

### <a id='1120faac6333732ed9cea3e64512e37d'/>writeLog
Writes the exception to the log if it is verbose.

Definition: `public function writeLog()`

Returns: `void`