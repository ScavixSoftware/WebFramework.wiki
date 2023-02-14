# Classes in file essentials\/resources\/wdfresource.class.php

##  class <a id='9bf47540f44ad4d0a9606152573e3329'/>WdfResource
This is a wrapper/router for system (ScavixWDF) resources.	
It tries to map *WdfResource* urls to the file in the local filessystem and writes it out using readfile().	
This is to let users place the ScavixWDF folder outside the doc root while still beeing able to access resources in there	
without having to create a domain for that. Natually doing that would be better because faster!

**Namespace**: [ScavixWDF](namespacetree#wiki-a485e7f70fe92ce26805c2fdae381231)

**Implements**: [ICallable](classes_system_objects#wiki-a59c0e8d365935597ef13eb1938e05e6)

### <a id='d6cd47e7ca6f8707e94fd35ae4209a8c'/>CompileLess
**INTERNAL** Compiles a LESS file to CSS and delivers that to the browser	


### <a id='32981a13284db7a021131df49e6cd203'/>js
**INTERNAL** Returns a JS resource	


### <a id='9b207167e5381c47682c6b4f58a623fb'/>res
**INTERNAL** Returns a resource	


### <a id='37c24a3158dc6f1aab7f6398e8cf5f70'/>skin
**INTERNAL** Returns a CSS resource	


### <a id='8957b8a4d2d2d8f7e4c5f7a4c365255f'/>Texts
**INTERNAL** Returns a JS file containing all for JS-usage registered texts	


### <a id='f8dc8fe7691f860ceaf522cd6ca25de7'/>ValidatedCacheResponse
Writes out correct cache headers.	
Writes best matching and of course correct caching headers to the browser	
for a given file (full path).

Definition: `public static function ValidatedCacheResponse($file)`

Returns: `void`

Parameters:

 * `string $file` Full path and filename