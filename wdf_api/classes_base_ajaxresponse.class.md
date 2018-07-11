# Classes in file base\/ajaxresponse.class.php

##  class <a id='c68b74b93436d41649e5ba0b88fa3b3e'/>AjaxResponse
Helper class to easily create standard AJAX responses.

**Namespace**: [ScavixWDF\Base](namespacetree#wiki-eade4e71dc4bedea01b1cce359c166d0)

### <a id='9306457580783c46e93b20fa39c4c2ce'/>AddScript
Allows addition of scripts to responses.	
Sometimes it is useful to add JS codes for immediate execution. In plain HTML request this	
would be done with for example [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1)() which adds the script to the parent pages init method,	
but for AJAX requests we need to go this way.

Definition: `public function AddScript($script)`

Returns: `void`

Parameters:

 * `array|string $script` script code or array of script codes to be added.

### <a id='902b0d55fddef6f8d651fe1035b7d4bd'/>Error
Return an error.	
If $abort_handling is true the clietside error handling will not be polled

Definition: `public static function Error($message, $abort_handling=false)`

Returns: [AjaxResponse](classes_base_ajaxresponse.class#wiki-c68b74b93436d41649e5ba0b88fa3b3e) The created response

Parameters:

 * `string $message` The error message

 * `bool $abort_handling` Abort clientside success/error handling

### <a id='f0324f8c0232f44a9532a89219192219'/>Js
Return just script code to be executed clientside immetiately.	
If $abort_handling is true the clientside success/error handling will not be polled

Definition: `public static function Js($script=false, $abort_handling=false)`

Returns: [AjaxResponse](classes_base_ajaxresponse.class#wiki-c68b74b93436d41649e5ba0b88fa3b3e) The created response

Parameters:

 * `mixed $script` JS code as string or array

 * `bool $abort_handling` Abort clientside success/error handling

### <a id='eed8d85b888a6c015834240885ee6333'/>Json
Return data JSON formatted ($data can be anything!).

Definition: `public static function Json($data=null)`

Returns: [AjaxResponse](classes_base_ajaxresponse.class#wiki-c68b74b93436d41649e5ba0b88fa3b3e) The created response

Parameters:

 * `mixed $data` Data to be passed out

### <a id='6adf97f83acf6453d4a6a4b1070f3754'/>None
This is a valid Noop return.

Definition: `public static function None($abort_handling=false)`

Returns: [AjaxResponse](classes_base_ajaxresponse.class#wiki-c68b74b93436d41649e5ba0b88fa3b3e) The created response

Parameters:

 * `bool $abort_handling` Abort clientside success/error handling

### <a id='4202ef115ebede37eb22297113f5fb32'/>Redirect
Let the client redirect.

Definition: `public static function Redirect($controller, $event, $data)`

Returns: [AjaxResponse](classes_base_ajaxresponse.class#wiki-c68b74b93436d41649e5ba0b88fa3b3e) The created response

Parameters:

 * `mixed $controller` The controller to be loaded (can be [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) or string)

 * `string $event` The event to be executed

 * `mixed $data` Optional data to be passed (string or array)

### <a id='4d1c8263ba1036754f8db14a98f9f006'/>Reload
Let the client reload the current page.

Definition: `public static function Reload()`

Returns: [AjaxResponse](classes_base_ajaxresponse.class#wiki-c68b74b93436d41649e5ba0b88fa3b3e) The created response

### <a id='5e520da5341f2fec6d3bbfe7ef357922'/>Render
**INTERNAL** Renders the response for output.	


### <a id='f77c38be501be6af485917f8d6525bde'/>Renderable
Return a Controller (with full init-code).

Definition: `public static function Renderable(Renderable $content, $force_dependency_loading=null)`

Returns: [AjaxResponse](classes_base_ajaxresponse.class#wiki-c68b74b93436d41649e5ba0b88fa3b3e) The created response

Parameters:

 * `Renderable $content` Content to be passed out

 * `bool $force_dependency_loading` If false, stops automatic JS/CSS dependency search and delivery

### <a id='9dffbf69ffba8bc38bc4e01abf4b1675'/>Text
Return a plain text.

Definition: `public static function Text($text=false)`

Returns: [AjaxResponse](classes_base_ajaxresponse.class#wiki-c68b74b93436d41649e5ba0b88fa3b3e) The created response

Parameters:

 * `string $text` Text to be passed out