# Functions in file essentials\/logging.php

## <a id='1197b68f17dd2e361bc045f88f752424'/>logging_init
Initializes the logging mechanism.	
Will use the ini_get('error_log') setting to ensure working logger	
functionality by default.	
You may configure multiple loggers of different classes, default is 'Logger'.	
Specify configuration in CONFIG variable as follows:	
$CONFIG['system']['logging'][&lt;alias&gt;] = array(&lt;key&gt; => &lt;value&gt;);	
&lt;alias&gt; is a meanful name for the logger (in fact it can be used to log to only	
one logger instead of logging to all).	
Rest is an array of key-value pairs.	
Following keys are supported:	
'path' := absolute path in filesystem where to log	
'filename_pattern' := pattern of filename. see logging_extend_logger for details	
'log_severity' := true|false defines if severity shall we written to logs	
'max_filesize' := maximum filesize of logs in bytes (will start rotation if hit)	
'keep_for_days' := when rotated (max_filesize is set) specifies how many days rotated logs will be kept	
'min_severity' := minimum severity. see Logger class for constants, but define as string like so: "WARNING"	
'max_trace_depth' := maximum depth of stacktraces	
'class' := Class to be used as logger (when other that 'Logger', see TraceLogger as example)

Definition: `public function logging_init()`

Returns: `void`

## <a id='6c21c06a08bfbde30cf052b52e5f432a'/>logging_add_logger
Add a logger.

Definition: `public function logging_add_logger($alias, $conf)`

Returns: `void`

Parameters:

 * `string $alias` Name for the logger

 * `array $conf` Configuration as described in <loggin_init>

## <a id='856ef43e1f2581f98c81f887b2beef16'/>logging_remove_logger
Remove a logger.

Definition: `public function logging_remove_logger($alias)`

Returns: `void`

Parameters:

 * `string $alias` Name for the logger

## <a id='725a144990a6cfe2b71693bdfe1e0a59'/>logging_get_logger
Returns a logger.

Definition: `public function logging_get_logger($alias)`

Returns: [Logger](classes_essentials_logging_logger.class#wiki-959112efd77bcbe18a8c9e70e3274220)

Parameters:

 * `string $alias` Name of the logger to get

## <a id='41ae25f197bbb94c3ac556ede9986923'/>register_request_logger
Registers a class to act as request logger.

Definition: `public function register_request_logger($classname)`

Returns: `void`

Parameters:

 * `string $classname` Classname of the handler, must be subclass of [RequestLogEntry](classes_essentials_logging_requestlogentry.class#wiki-d7c18a95478187fe07ed502f952ae9e2)

## <a id='569116819fae5e7c6cc2d615ef12099e'/>logging_mem_ok
Checks if there's enough memory.

Definition: `public function logging_mem_ok()`

Returns: `bool` true if ok, else false

## <a id='fdfdfb42848b63404acbc98cdebfd99f'/>global_error_handler
**INTERNAL** Global error handler. See [set_error_handler](https://www.php.net/manual/en/function.set-error-handler.php)	


## <a id='fb3dced548c13a33749ac33553acf7bd'/>global_exception_handler
**INTERNAL** Global exception handler. See [set_exception_handler](https://www.php.net/manual/en/function.set-exception-handler.php)	


## <a id='cc9998ead1a691a3b1f79073acbb1ad6'/>global_fatal_handler
**INTERNAL** Global shutdown handler. See <register-shutdown-function>	


## <a id='a6ad01e149b664a0669687c2d19cc026'/>logging_extend_logger
Extends a logger with a named variable.	
You may use this to recreate the logfile name.	
Variables used here will match placeholders in the logfile name (see filename_pattern config key).	
Currently all classes derivered from Logger know about the SERVER variable, so	
all keys in there will work without the need to call logging_extend_logger.	
	
Samples:	
'error{REMOTE_ADDR}.log' will become 'error_192.168.1.123.log'	
'error{REMOTE_ADDR}{username}.log' will become 'error_192.168.1.123.log' until you call	
logging_extend_logger(&lt;alias&gt;,'username','daniels') and the be 'error_192.168.1.123_daniels.log'.	
	
Note that setting extensions is only supported on a per logger basis, so you'll need	
a valid alias as set in initial configuration.

Definition: `public function logging_extend_logger($alias, $key, $value)`

Returns: `void`

Parameters:

 * `string $alias` The loggers alias name

 * `string $key` Key to use

 * `string $value` Value to use

## <a id='94056a7c868ffd4f03ecb999a56930d4'/>logging_add_category
Adds a category to all loggers.

Definition: `public function logging_add_category($name)`

Returns: `void`

Parameters:

 * `string $name` Category to add

## <a id='6e6f4e9deeab27382bca1ffddc96a6b5'/>logging_remove_category
Removes a category from all loggers.

Definition: `public function logging_remove_category($name)`

Returns: `void`

Parameters:

 * `string $name` Category to remove

## <a id='449c3de112a5b3bd69eeaf0c442202d0'/>logging_set_level
Sets the minimum severity to log.

Definition: `public function logging_set_level($min_severity)`

Returns: `bool`

Parameters:

 * `string $min_severity` A valid severity string

## <a id='c1556ff77ccbd30fc181a638efdb48ed'/>logging_set_user
Tries to set up a category for a logged in user.	
Checks the object store for an object with id $object_storage_id	
that contains a field $fieldname. Then adds content of that field as category to all loggers.	
	
Note: This will NOT extend the logger with information as logging_extend_logger does!

Definition: `public function logging_set_user($object_storage_id, $fieldname)`

Returns: `void`

Parameters:

 * `string $object_storage_id` Storage ID of the object to check for

 * `string $fieldname` Name of field/property to use as category ('name' will use $obj->name as category)

## <a id='d3ab8d3e4586d41578f6454130af808e'/>log_write
**SHORTCUT** Logs to specified severity	


## <a id='d7c2d06ed2d9bfcf381156a461260e97'/>log_trace
**SHORTCUT** Logs to severity TRACE	


## <a id='e78d28de4839c1b40e75b7843af89bc5'/>log_debug
**SHORTCUT** Logs to severity DEBUG	


## <a id='dc84b5222c41bc108a2cf0dba5f20aab'/>log_info
**SHORTCUT** Logs to severity INFO	


## <a id='ea3d558e653d0eb190a9925dc489696c'/>log_warn
**SHORTCUT** Logs to severity WARN	


## <a id='3853c3a16ac550463df569323079e5af'/>log_error
**SHORTCUT** Logs to severity ERROR	


## <a id='56a330a66359267c6dfdccd8f593ec0d'/>log_fatal
**SHORTCUT** Logs to severity FATAL	


## <a id='8af9fc019309f21f644ad7632074bcdd'/>log_return
Logs the $label and $value arguments and then returns the $value argument.	
Use case:	
```php	
function x($a){ return log_return("this is a",$a); }	
```

Definition: `public function log_return($label, $value)`

Returns: `mixed` $value

Parameters:

 * `string $label` Label to log

 * `mixed $value` Value to log

## <a id='9616009bd8fcc699ad013fe29771caed'/>log_if
Calls log_debug if the condition is TRUE and then returns the condition.	
Use case:	
```php	
log_if( !isset($some_var), "Missing data");	
```

Definition: `public function log_if($condition, $a1=null, $a2=null, $a3=null, $a4=null, $a5=null, $a6=null, $a7=null, $a8=null, $a9=null, $a10=null)`

Returns: `bool` Returns the $condition itself (true|false)

Parameters:

 * `bool $condition` true or false

 * `mixed $a1` Values to be logged

 * `mixed $a2` Values to be logged

 * `mixed $a3` Values to be logged

 * `mixed $a4` Values to be logged

 * `mixed $a5` Values to be logged

 * `mixed $a6` Values to be logged

 * `mixed $a7` Values to be logged

 * `mixed $a8` Values to be logged

 * `mixed $a9` Values to be logged

 * `mixed $a10` Values to be logged

## <a id='450e0fb1f7f0479a040cd97524045e93'/>log_if_not
Calls log_debug if the condition is FALSE and then returns the condition.	
Use case:	
```php	
if( log_if_not( isset($some_var), "Missing data") )	
{	
do_something_with($some_var);	
}	
```

Definition: `public function log_if_not($condition, $a1=null, $a2=null, $a3=null, $a4=null, $a5=null, $a6=null, $a7=null, $a8=null, $a9=null, $a10=null)`

Returns: `bool`

Parameters:

 * `bool $condition` true or false

 * `mixed $a1` Values to be logged

 * `mixed $a2` Values to be logged

 * `mixed $a3` Values to be logged

 * `mixed $a4` Values to be logged

 * `mixed $a5` Values to be logged

 * `mixed $a6` Values to be logged

 * `mixed $a7` Values to be logged

 * `mixed $a8` Values to be logged

 * `mixed $a9` Values to be logged

 * `mixed $a10` Values to be logged

## <a id='6d911062c88457fcbded181a7c376132'/>log_start_report
Starts a report named $name	
Returns an object of type [LogReport](classes_essentials_logging_logreport.class#wiki-f8562026fc97b7195f05dd2ce07284c3), see doc there.	
Use log_report to finally write the report to logs.

Definition: `public function log_start_report($name)`

Returns: [LogReport](classes_essentials_logging_logreport.class#wiki-f8562026fc97b7195f05dd2ce07284c3) The new report

Parameters:

 * `string $name` Report name

## <a id='6ce2bb339a69602f3f9ed20b3abb94b7'/>log_report
Writes a log-report to the logs.	
Use [log_start_report](functions_essentials_logging#wiki-6d911062c88457fcbded181a7c376132) to generate a report.

Definition: `public function log_report(LogReport $report, $severity)`

Returns: `void`

Parameters:

 * `LogReport $report` The report to log

 * `string $severity` Severity to log to

## <a id='3a6f2dd17832f2ad79d7707b2f892481'/>logging_render_var
Renders a variable into a string representation.	
Feel free to use alias function [render_var](functions_essentials_logging#wiki-06ab0557fdf5c90d13f3ba924b4fdf19) instead as it is shorter

Definition: `public function logging_render_var($content, $stack, $indent)`

Returns: `string` The content rendered as string

Parameters:

 * `mixed $content` Content to be rendered

 * `array $stack` IGNORE (just to detect circular references)

 * `string $indent` IGNORE (just to have nice readable output)

## <a id='06ab0557fdf5c90d13f3ba924b4fdf19'/>render_var
**SHORTCUT** [logging_render_var](functions_essentials_logging#wiki-3a6f2dd17832f2ad79d7707b2f892481)	


## <a id='b246d8d42d7bee30f75f89d4fc34a252'/>start_timer
Starts a named timer.

Definition: `public function start_timer($name)`

Returns: `string` Timer-Identifier

Parameters:

 * `string $name` Name of the timer

## <a id='7bbe2d4f78861cde2d3184069e42c520'/>hit_timer
Set a marker in a named timer.

Definition: `public function hit_timer($id, $label)`

Returns: `void`

Parameters:

 * `string $id` Timer-Identifier

 * `string $label` Label to be written

## <a id='e24d39518877f71376a79db5bf5d71c7'/>finish_timer
Finishes a timer and writes it to log.

Definition: `public function finish_timer($id, $min_ms=false)`

Returns: `void`

Parameters:

 * `string $id` Timer-Identifier

 * `int $min_ms` Minimum milliseconds that must be reached for the timer to be written to log