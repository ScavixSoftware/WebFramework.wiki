# Classes in file reflection\/wdfreflectionmethod.class.php

##  class <a id='e774e750a52cc541605f2aec50ead477'/>WdfReflectionMethod
Wraps ReflectionMethod class and overrides invokeArgs method to allow control extender pattern to work.

**Namespace**: [ScavixWDF\Reflection](namespacetree#wiki-0cc74f45eaaba24870476bffe5696082)

**Extends**: [ReflectionMethod](https://www.php.net/manual/en/class.reflectionmethod.php)

### <a id='013b24df7cf59be25d5d26c18bd29214'/>invokeArgs
Overrides default invokeArgs method	
See [ReflectionMethod::invokeArgs](https://www.php.net/manual/en/reflectionmethod.invokeargs.php)	
Will additionally check all defined extenders and call the method there if present.

Definition: `public function invokeArgs($object, $argsarray)`

Returns: `mixed` Returns the method result.

Parameters:

 * `object $object` The object to invoke the method on. In case of static methods, you can pass null to this parameter

 * `array $argsarray` The parameters to be passed to the function, as an array