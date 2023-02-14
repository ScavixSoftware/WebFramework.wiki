# Classes in file essentials\/logging\/logreport.class.php

##  class <a id='f8562026fc97b7195f05dd2ce07284c3'/>LogReport
Wrapper class to generate a report in the logs.	
Use log_start_report function to generate a report.	
Then add information and finally write it with log_report function.	
	
Sample:	
```php	
$r = log_start_report('test-report');	
$r->add("some var",$v);	
$r->add("$c);	
if( $user ) $r->add("User",$user);	
log_report($r);	
```

**Namespace**: [ScavixWDF\Logging](namespacetree#wiki-b897984c0d896174d161daf5d576ebde)

### <a id='34ec78fcc91ffb1e54cd85e4a0924332'/>add
Adds information to the report.

Definition: `public function add($a1=null, $a2=null, $a3=null, $a4=null, $a5=null, $a6=null, $a7=null, $a8=null, $a9=null, $a10=null)`

Returns: `void`

Parameters:

 * `mixed $a1` Data to be logged

 * `mixed $a2` Data to be logged

 * `mixed $a3` Data to be logged

 * `mixed $a4` Data to be logged

 * `mixed $a5` Data to be logged

 * `mixed $a6` Data to be logged

 * `mixed $a7` Data to be logged

 * `mixed $a8` Data to be logged

 * `mixed $a9` Data to be logged

 * `mixed $a10` Data to be logged

### <a id='9e5f0bb330344d580b9e30d338d6ab6d'/>render
Renders a report to a logfile.	
Do not call directly but use a combination of [log_start_report](functions_essentials_logging#wiki-6d911062c88457fcbded181a7c376132) and [log_report](functions_essentials_logging#wiki-6ce2bb339a69602f3f9ed20b3abb94b7) instead.

Definition: `public function render()`

Returns: `string`