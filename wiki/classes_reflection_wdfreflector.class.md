# Classes in file reflection\/wdfreflector.class.php

##  class <a id='8de27681613d9e686d769041a1a73184'/>WdfReflector
Wraps ReflectionClass and provides additional functionality regarding Attributes and DocComments	
This is central class as it ensures correct DocComment parsing even if a bytecode cache (like APC) is active and removing them.	
There's also intensive caching active to improve speed.

**Namespace**: [ScavixWDF\Reflection](namespacetree#wiki-0cc74f45eaaba24870476bffe5696082)

**Extends**: [ReflectionClass](https://www.php.net/manual/en/class.reflectionclass.php)

### <a id='d5d8806d52fc3409d16d807ef56e7aec'/>CreateObject
Creates a new object of the reflected type	
Will call the constructor for the reflected type like this:	
```php	
return $this->newInstanceArgs($args);	
```

Definition: `public function CreateObject($args)`

Returns: `object` The new instance

Parameters:

 * `array $args` Constructor arguments

### <a id='813acbbf331f7ddf4907ce89e1133482'/>GetClassAttributes
Returns class attributes.	
Class attributes are DocComment parts following the syntax @attribute[&lt;Attribute&gt;].	
@ := The @ sign.	
&lt;Attribute&gt; :=	Construction string of the attribute. May miss the part 'Attribute' at the end	
and empty brackets.	
Exapmples:	
```
@attribute[Right]	
@attribute[RightAttribute]	
@attribute[Right()]	
@attribute[RightAttribute()]	
@attribute[Right('false')]	
@attribute[RightAttribute('true || false')]	
```

Definition: `public function GetClassAttributes($filter, $allowAttrInheritance=true)`

Returns: `array` An array of objects derivered from [WdfAttribute](classes_reflection_wdfattribute.class#wiki-050fd79d90004f09bc5ad9caaf0a93da).

Parameters:

 * `array|string $filter` Return only Attributes tha match the given filter. May be string for a single attribute or array of string for multiple attributes.

 * `bool $allowAttrInheritance` If true, filter not only matches directly, but also all classes derivered from a valid filter

### <a id='ae9dfb9f35d7858a63cefcafa962ff0f'/>getCommentObject
Returns the DocComment for a method(or the class) as object	
This is the modern version of [WdfReflector::getCommentString](classes_reflection_wdfreflector.class#wiki-600a670e6bacada7365a9936a24ad33a)().

Definition: `public function getCommentObject($method_name=false)`

Returns: [PhpDocComment](classes_reflection_phpdoccomment.class#wiki-06804e334eb25ba1e0d3ff0a6ca1df0d) The DocComment wrapped as PhpDocComment

Parameters:

 * `string $method_name` Name of method or false if you want the class comment

### <a id='600a670e6bacada7365a9936a24ad33a'/>getCommentString
Returns the DocComment for a method	
Perhaps use [WdfReflector::getCommentObject](classes_reflection_wdfreflector.class#wiki-ae9dfb9f35d7858a63cefcafa962ff0f)() instead as that one returns a [PhpDocComment](classes_reflection_phpdoccomment.class#wiki-06804e334eb25ba1e0d3ff0a6ca1df0d) object.

Definition: `public function getCommentString($method_name=false)`

Returns: `string` The DocComment

Parameters:

 * `string $method_name` Name of method

### <a id='96fe979de73dd8541dbdcf6721c2fc56'/>GetInstance
Create a WdfReflector instance	
Return a reflector for the given classname or object.

Definition: `public static function GetInstance($classname)`

Returns: [WdfReflector](classes_reflection_wdfreflector.class#wiki-8de27681613d9e686d769041a1a73184) A new instance of type WdfReflector

Parameters:

 * `object|string $classname` Classname or object to be reflected

### <a id='db37f91f128a82062af0f39f649ea122'/>getMethod
Overrides [ReflectionClass::getMethod](https://www.php.net/manual/en/reflectionclass.getmethod.php) to enable [WdfReflectionMethod](classes_reflection_wdfreflectionmethod.class#wiki-e774e750a52cc541605f2aec50ead477) handling.

Definition: `public function getMethod($name)`

Returns: [WdfReflectionMethod](classes_reflection_wdfreflectionmethod.class#wiki-e774e750a52cc541605f2aec50ead477) A WdfReflectionMethod instance or false on error

Parameters:

 * `string $name` Name of the method to get

### <a id='ca2304d2039d783c8934aca9dda76214'/>GetMethodAttributes
Returns method attributes.	
For a detailed description see [WdfReflector::GetClassAttributes](classes_reflection_wdfreflector.class#wiki-813acbbf331f7ddf4907ce89e1133482)

Definition: `public function GetMethodAttributes($method_name, $filter, $allowAttrInheritance=true)`

Returns: `array` An array of objects derivered from [WdfAttribute](classes_reflection_wdfattribute.class#wiki-050fd79d90004f09bc5ad9caaf0a93da).

Parameters:

 * `string $method_name` The name of the method.

 * `array|string $filter` Return only Attributes tha match the given filter. May be string for a single attribute or array of string for multiple attributes.

 * `bool $allowAttrInheritance` If true, filter not only matches directly, but also all classes derivered from a valid filter

### <a id='238ce12304162a2bb52496eaa3c777ac'/>GetPropertyNames
Returns a list of property names	
May also step down inheritance graph and include properties from there

Definition: `public function GetPropertyNames($include_derivered=true)`

Returns: `array` An array of property names

Parameters:

 * `bool $include_derivered` If true steps down inheritance graph