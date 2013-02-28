# Classes in file reflection/system_reflector.class.php

##  class <a id='b02a7948c620cd30a9c8a6b1634ac939'/>System_Reflector
Wraps ReflectionClass and provides additional functionality regarding Attributes and DocComments	
This is central class as it ensures correct DocComment parsing even if a bytecode cache (like APC) is active and removing them.	
There's also intensive caching active to improve speed.

Extends: [ReflectionClass](http://www.php.net/manual/en/class.reflectionclass.php)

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

Returns: `array` An array of objects derivered from [System_Attribute](classes_reflection_system_attribute.class#wiki-b9881ade1432a5fe4156fc29faa253ae).

Parameters:

 * `array|string $filter` Return only Attributes tha match the given filter. May be string for a single attribute or array of string for multiple attributes.

 * `bool $allowAttrInheritance` If true, filter not only matches directly, but also all classes derivered from a valid filter

### <a id='ae9dfb9f35d7858a63cefcafa962ff0f'/>getCommentObject
Returns the DocComment for a method(or the class) as object	
This is the modern version of [System_Reflector::getCommentString](classes_reflection_system_reflector.class#wiki-600a670e6bacada7365a9936a24ad33a)().

Definition: `public function getCommentObject($method_name=false)`

Returns: [PhpDocComment](classes_reflection_phpdoccomment.class#wiki-06804e334eb25ba1e0d3ff0a6ca1df0d) The DocComment wrapped as PhpDocComment

Parameters:

 * `string $method_name` Name of method or false if you want the class comment

### <a id='600a670e6bacada7365a9936a24ad33a'/>getCommentString
Returns the DocComment for a method	
Perhaps use [System_Reflector::getCommentObject](classes_reflection_system_reflector.class#wiki-ae9dfb9f35d7858a63cefcafa962ff0f)() instead as that one returns a [PhpDocComment](classes_reflection_phpdoccomment.class#wiki-06804e334eb25ba1e0d3ff0a6ca1df0d) object.

Definition: `public function getCommentString($method_name=false)`

Returns: `string` The DocComment

Parameters:

 * `string $method_name` Name of method

### <a id='96fe979de73dd8541dbdcf6721c2fc56'/>GetInstance
Create a System_Reflector instance	
Return a reflector for the given classname or object.

Definition: `public static function GetInstance($classname)`

Returns: [System_Reflector](classes_reflection_system_reflector.class#wiki-b02a7948c620cd30a9c8a6b1634ac939) A new instance of type System_Reflector

Parameters:

 * `object|string $classname` Classname or object to be reflected

### <a id='db37f91f128a82062af0f39f649ea122'/>getMethod
Overrides [ReflectionClass::getMethod](http://www.php.net/manual/en/reflectionclass.getmethod.php) to enable [System_ReflectionMethod](classes_reflection_system_reflectionmethod.class#wiki-bfe2e3c736466d8c38e8047a11d25275) handling.

Definition: `public function getMethod($name)`

Returns: [System_ReflectionMethod](classes_reflection_system_reflectionmethod.class#wiki-bfe2e3c736466d8c38e8047a11d25275) A System_ReflectionMethod instance or false on error

Parameters:

 * `string $name` Name of the method to get

### <a id='ca2304d2039d783c8934aca9dda76214'/>GetMethodAttributes
Returns method attributes.	
For a detailed description see [System_Reflector::GetClassAttributes](classes_reflection_system_reflector.class#wiki-813acbbf331f7ddf4907ce89e1133482)

Definition: `public function GetMethodAttributes($method_name, $filter, $allowAttrInheritance=true)`

Returns: `array` An array of objects derivered from [System_Attribute](classes_reflection_system_attribute.class#wiki-b9881ade1432a5fe4156fc29faa253ae).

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