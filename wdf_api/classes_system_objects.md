# Classes in file system_objects.php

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

**Extends**: [Exception](http://www.php.net/manual/en/class.exception.php)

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

**Extends**: [WdfException](classes_system_objects#wiki-8e2732da78358e2815cafb7dd802ce07) &raquo; [Exception](http://www.php.net/manual/en/class.exception.php)

##  class <a id='5354ab88b2a6ad50e58a6379a25ca1c8'/>WdfDbException
Thrown from all database related system parts	
All code in the model essential (essentials/model.php + essentials/model/*) use this instead of WdfException.	
Just to have everyting nicely wrapped.

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

**Extends**: [WdfException](classes_system_objects#wiki-8e2732da78358e2815cafb7dd802ce07) &raquo; [Exception](http://www.php.net/manual/en/class.exception.php)