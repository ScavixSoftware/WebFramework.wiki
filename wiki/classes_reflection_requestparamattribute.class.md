# Classes in file reflection\/requestparamattribute.class.php

##  class <a id='3b979a957f9e8a5e775eab3d032c3a5d'/>RequestParamAttribute
Allows to automatically pass REQUEST parameters to methods arguments.	
@attribute[RequestParam('joe','string',false)]	
in the doccomment will make the following usable:	
function SomeMethod($joe){ log_debug($joe); }

**Namespace**: [ScavixWDF\Reflection](namespacetree#wiki-0cc74f45eaaba24870476bffe5696082)

**Extends**: [WdfAttribute](classes_reflection_wdfattribute.class#wiki-050fd79d90004f09bc5ad9caaf0a93da)

### <a id='f1d399379743b616975d6c72a1a649dd'/>IsOptional
Checks if the argument is optional	
This is done by checking if there's a default value specified.

Definition: `public function IsOptional()`

Returns: `bool` true or false

### <a id='3713e31e59373724bdf89db06c95173a'/>UpdateArgs
Checks a given array for data for this and updates another array accordingly	
This is kind of internal, so will not be documented further. Only that it ensures typed data in the $args argument	
from the $data argument. We will most likely clean this procedure up in the future.

Definition: `public function UpdateArgs($data, $args, $is_last=false)`

Returns: `boolean|string` true if everything went fine, an error string if not

Parameters:

 * `array $data` Combined request data

 * `array $args` resulting typed values

 * `bool $is_last` TRUE if this is the last arguement (used for nameless argument passing)