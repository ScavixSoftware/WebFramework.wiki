# Classes in file reflection/system_reflectionmethod.class.php

##  class <a id='bfe2e3c736466d8c38e8047a11d25275'/>System_ReflectionMethod
Wraps ReflectionMethod class and overrides invokeArgs method to allow control extender pattern to work.

Extends: [ReflectionMethod](http://www.php.net/manual/en/class.reflectionmethod.php)

### <a id='013b24df7cf59be25d5d26c18bd29214'/>invokeArgs
Overrides default invokeArgs method	
See [ReflectionMethod::invokeArgs](http://www.php.net/manual/en/reflectionmethod.invokeargs.php)	
Will additionally check all defined extenders and call the method there if present.

Definition: `public function invokeArgs($object, $argsarray)`

Returns: `mixed` Returns the method result.

Parameters:

 * `object $object` The object to invoke the method on. In case of static methods, you can pass null to this parameter

 * `array $argsarray` The parameters to be passed to the function, as an array