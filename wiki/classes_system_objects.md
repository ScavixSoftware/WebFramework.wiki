# Classes in file system_objects.php

##  class <a id='4fb6c8561dffb353a80dc3c11930c7e1'/>Wdf
WDF internal replacement for $GLOBALS usage.

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

### <a id='5f28e6725dbf9c9cbdb6ce7e842ad644'/>GetBuffer
Creates a buffer that can be used instead of $GLOBALS variable.
Optionally, buffers can be mapped to a SESSION variable.

Definition: `public static function GetBuffer($name, $initial_data)`

Returns: `ScavixWDF\WdfBuffer`

Parameters:

 * `string $name` Buffer identifier

 * `array|callable $initial_data` Array with initial data or callback returning this initial data

### <a id='8b7f3fc0814ff37e6fb9434bd95b1af7'/>HasBuffer
Checks if there's a buffer present.

Definition: `public static function HasBuffer($name)`

Returns: `bool` True if present, else false

Parameters:

 * `string $name` Buffer identifier

##  class <a id='eb3b02d56cd8f668958c8860f6e9386a'/>WdfBuffer
Implements buffering methods.

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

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

### <a id='14f802e1fba977727845e8872c1743a7'/>keys
Returns an array of data keys.

Definition: `public function keys()`

Returns: `array`

### <a id='66a792e6e5e7a567fefe248ebf7bde7c'/>mapToSession
Maps this buffer to a $_SESSION variable.	
Mapping to the session means that from now on all data will be stored	
into $_SESSION[$name] and that getting data will transparently use that variable too.

Definition: `public function mapToSession($name=false)`

Returns: `ScavixWDF\WdfBuffer`

Parameters:

 * `string $name` Name of session variable

### <a id='cdaeeeba9b4a4c5ebf042c0215a7bb0e'/>set
Stores data in the buffer.

Definition: `public function set($name, $value)`

Returns: `mixed` The value given

Parameters:

 * `string $name` The key for the data

 * `mixed $value` The data to store

##  interface <a id='a59c0e8d365935597ef13eb1938e05e6'/>ICallable
We use this to test access to controllers.
All controllers must implement this interface

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

##  class <a id='8e2732da78358e2815cafb7dd802ce07'/>WdfException
Transparently wraps Exceptions thus providing a way to catch them easily while still having the original
Exception information.	
Using static [WdfException::Raise](classes_system_objects#wiki-36ec8dc76bf55896199b1276242944af)() method you can pass in multiple arguments. ScavixWDF will try to detect	
if there's an exception object given and use it (the first one detected) as inner exception object.	
```php	
WdfException::Raise('My simple test');	
WdfException::Raise('My simple test2',$obj_to_debug_1,'and',$obj_to_debug_2);	
try{ $i=42/0; }catch(Exception $ex){ WdfException::Raise('That was stupid!',$ex); }	
```

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

**Extends**: [Exception](https://www.php.net/manual/en/class.exception.php)

**Subclasses**: [ToDoException](classes_system_objects#wiki-74a9769eab2d7ac9e892bc7df6529d2e), [WdfDbException](classes_system_objects#wiki-5354ab88b2a6ad50e58a6379a25ca1c8)

### <a id='86f1b51550543322cd1d584eef2b2d90'/>getCodeEx
Calls this or the inner exceptions getCode() method.	
See http://www.php.net/manual/en/exception.getcode.php

Definition: `public function getCodeEx()`

Returns: `string` Returns the exception code as integer

### <a id='cdca00dab28d22fd5727e571b3f51bda'/>getFileEx
Calls this or the inner exceptions getFile() method.	
See http://www.php.net/manual/en/exception.getfile.php

Definition: `public function getFileEx()`

Returns: `string` Returns the filename in which the exception was created

### <a id='064e0136dc638b69eb9f960164ff0479'/>getLineEx
Calls this or the inner exceptions getLine() method.	
See http://www.php.net/manual/en/exception.getline.php

Definition: `public function getLineEx()`

Returns: `string` Returns the line number where the exception was created

### <a id='340581dc4e3a266827cc207965654439'/>getMessageEx
Returns exception message.	
Check if there's an inner exception and combines this and that messages into one if so.

Definition: `public function getMessageEx()`

Returns: `string` Combined message

### <a id='4b5c39ce3d3f565efc35c3154f18e2e5'/>getTraceEx
Calls this or the inner exceptions getTrace() method.	
See http://www.php.net/manual/en/exception.gettrace.php

Definition: `public function getTraceEx()`

Returns: `string` Returns the Exception stack trace as an array

### <a id='ce0be71e33226e4c1db2bcea5959f16b'/>Log
Use this to easily log an exception the nice way.	
Ensures that all your exceptions are logged the same way, so they are easily readable.	
sample:	
```php	
try{	
some code	
}catch(Exception $ex){ WdfException::Log("Weird:",$ex); }	
```
Note that Raise method will log automatically, so this is mainly useful when silently catching exceptions.

Definition: `public static function Log()`

Returns: `void`

### <a id='36ec8dc76bf55896199b1276242944af'/>Raise
Use this to throw exceptions the easy way.	
Can be used from derivered classes too like this:	
```php	
ToDoException::Raise('implement myclass->mymethod()');	
```

Definition: `public static function Raise()`

Returns: `void`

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
Returns a string merged from the SQL statement and the arguments

Definition: `public function getErrorInfo()`

Returns: `string` Merged SQL statement

### <a id='e569e022ea2edd6aaa80532beb939979'/>getMergedSql
Returns a string merged from the SQL statement and the arguments

Definition: `public function getMergedSql()`

Returns: `string` Merged SQL statement

### <a id='3123fd1539f08fa570ab9f5d92be0f11'/>getSql
Returns the SQL string used

Definition: `public function getSql()`

Returns: `string` SQL

### <a id='a5dee92b516bcba368533147544ec474'/>RaiseStatement
**INTERNAL** Raises an Exception for a failed DB Statement.	
