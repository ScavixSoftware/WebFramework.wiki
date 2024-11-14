# Functions in file system_objects.php

## <a id='36ec8dc76bf55896199b1276242944af'/>Raise
Use this to throw exceptions the easy way.	
Can be used from derivered classes too like this:	
```php	
ToDoException::Raise('implement myclass->mymethod()');	
```

Definition: `public static function Raise($args)`

Returns: `void`

Parameters:

 * `mixed $args` Messages to be concatenated

## <a id='68453dbb25345becbe563f556b7387de'/>_prepareArgs


Definition: `protected static function _prepareArgs($args)`

Returns: NOT DOCUMENTED

Parameters:

 * `$args` NOT DOCUMENTED

## <a id='ce0be71e33226e4c1db2bcea5959f16b'/>Log
Use this to easily log an exception the nice way.	
Ensures that all your exceptions are logged the same way, so they are easily readable.	
sample:	
```php	
try{	
some code	
}catch(Exception $ex){ WdfException::Log("Weird:",$ex); }	
```
Note that Raise method will log automatically, so this is mainly useful when silently catching exceptions.

Definition: `public static function Log($args)`

Returns: `void`

Parameters:

 * `mixed $args` Messages to be concatenated

## <a id='340581dc4e3a266827cc207965654439'/>getMessageEx
Returns exception message.	
Check if there's an inner exception and combines this and that messages into one if so.

Definition: `public function getMessageEx()`

Returns: `string` Combined message

## <a id='cdca00dab28d22fd5727e571b3f51bda'/>getFileEx
Calls this or the inner exceptions getFile() method.	
See http://www.php.net/manual/en/exception.getfile.php

Definition: `public function getFileEx()`

Returns: `string` Returns the filename in which the exception was created

## <a id='86f1b51550543322cd1d584eef2b2d90'/>getCodeEx
Calls this or the inner exceptions getCode() method.	
See http://www.php.net/manual/en/exception.getcode.php

Definition: `public function getCodeEx()`

Returns: `string` Returns the exception code as integer

## <a id='064e0136dc638b69eb9f960164ff0479'/>getLineEx
Calls this or the inner exceptions getLine() method.	
See http://www.php.net/manual/en/exception.getline.php

Definition: `public function getLineEx()`

Returns: `string` Returns the line number where the exception was created

## <a id='4b5c39ce3d3f565efc35c3154f18e2e5'/>getTraceEx
Calls this or the inner exceptions getTrace() method.	
See http://www.php.net/manual/en/exception.gettrace.php

Definition: `public function getTraceEx()`

Returns: `array` Returns the Exception stack trace as an array