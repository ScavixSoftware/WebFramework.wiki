# Classes in file modules\/cli\/devserver.class.php

##  class <a id='99e9b6147ca1a81c8c443c05fafb7e94'/>DevServer
Starts a local PHP Webserver

**Extends**: [Task](classes_tasks_task.class#wiki-eaeb30f9f18e0c50b178676f3eaef45f)

### <a id='c5301693c4e792bcd5a479ef38fb8f8d'/>Run
Starts a PHP develompent server.	
This is in fact `php -S` with a custom router script.

Definition: `public function Run($args)`

Returns: `void`

Parameters:

 * `mixed $args` Optional endpoint, defaults to 127.0.0.1:80