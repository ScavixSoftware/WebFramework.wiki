# Classes in file reflection\/resourceattribute.class.php

##  class <a id='dd7bc5b5307b8c55cf6110310bc47628'/>ResourceAttribute
Specifies that a resource file is needed.	
Note this above a class to force the resouce to be automatically searched and added the resulting output.	
```
@attribute[Resource('myownscript.js')]	
@attribute[Resource('ineed/thisstyle.css')]	
```

**Namespace**: [ScavixWDF\Reflection](namespacetree#wiki-0cc74f45eaaba24870476bffe5696082)

**Extends**: [WdfAttribute](classes_reflection_wdfattribute.class#wiki-050fd79d90004f09bc5ad9caaf0a93da)

**Subclasses**: [ExternalResourceAttribute](classes_reflection_externalresourceattribute.class#wiki-9c68ca134c75696770a5746136b31e98)

### <a id='e7ca851922b13f555127b04b70435ca9'/>Collect
Will collect all Resource attributes from a given classname	
Will also step down the inheritance graph to collect Resources from there.

Definition: `public static function Collect($classname)`

Returns: `array` Array of resource attributes

Parameters:

 * `object|string $classname` Classname or object to collect resources for

### <a id='05d26e7d7c53744b903ae1f6f8a8c7ed'/>Resolve
Resolves this resource to a URL	
Will call [resFile](functions_essentials_resources#wiki-25aefc4ba6a55c229631b15209094dd9)() to do so, so result will be callable from the current location.

Definition: `public function Resolve()`

Returns: `string` URL to resource

### <a id='4b6abed884c7f4f6ebf4a84eabe57ed5'/>ResolveAll
Resolves an array of ResourceAttributes	
Calls [ResourceAttribute::Resolve](classes_reflection_resourceattribute.class#wiki-05d26e7d7c53744b903ae1f6f8a8c7ed)() for each and returns an array of resolved URLs

Definition: `public static function ResolveAll($array_of_res_attr)`

Returns: `array` An array of URLs to the resources

Parameters:

 * `array $array_of_res_attr` Resources to be resolved