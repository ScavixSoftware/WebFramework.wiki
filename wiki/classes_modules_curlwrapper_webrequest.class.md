# Classes in file modules\/curlwrapper\/webrequest.class.php

##  class <a id='34e0aa17801748720591aab9d3cb05ad'/>WebRequest
Task to perform webrequests.

**Namespace**: [ScavixWDF\Tasks](namespacetree#wiki-967d955779ce51d51c6a8845713605db)

**Extends**: [Task](classes_tasks_task.class#wiki-eaeb30f9f18e0c50b178676f3eaef45f)

### <a id='c55582518cba2c464f29f5bae1c68def'/>Get
Perform a GET request.

Definition: `public static function Get($url, $header)`

Returns: `string` The response as text

Parameters:

 * `string $url` URL to get from

 * `array $header` Headers to send

### <a id='03d947a2158373c3b9d74325850cb8b9'/>Post
Perform a POST request.

Definition: `public static function Post($url, $data, $header)`

Returns: `string` The response as text

Parameters:

 * `string $url` URL to get from

 * `array $data` Data to send

 * `array $header` Headers to send

### <a id='c5301693c4e792bcd5a479ef38fb8f8d'/>Run
**OVERRIDE** [Task::Run](classes_tasks_task.class#wiki-c5301693c4e792bcd5a479ef38fb8f8d)	


### <a id='f698f67f5666aff10729d8a1cb1c14d2'/>Trigger
Triggers a web request to be run async.

Definition: `public static function Trigger($url, $data=false, $header)`

Returns: `void`

Parameters:

 * `string $url` URL to get from

 * `array $data` Data to send

 * `array $header` Headers to send