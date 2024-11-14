# Classes in file essentials\/logging\/logger.class.php

##  class <a id='959112efd77bcbe18a8c9e70e3274220'/>Logger
Base class for logging.	
Do not use this directly but the functions in logging.php instead.	
Will ensure that logging information is writte to specified files.	
Will also take care of rotating the logs and cleaning up old logfiles.

**Subclasses**: [CliLogger](classes_modules_cli_clilogger.class#wiki-525c498bf7d7de14e8998904a8f2df6f), [TraceLogger](classes_essentials_logging_tracelogger.class#wiki-e77314c1d95bdf526e2c1ae097b13620)

### <a id='3aea34a0cc77bcae22b69f2e35012688'/>addCategory
Adds a category

Definition: `public function addCategory($name)`

Returns: `void`

Parameters:

 * `string $name` Category to add

### <a id='ad42f6697b035b7580e4fef93be20b4d'/>debug
**SHORTCUT** Logs to severity DEBUG	


### <a id='cb5e100e5a9a3e7f6d1fd97512215282'/>error
**SHORTCUT** Logs to severity ERROR	


### <a id='e0a91e6db6ff1103171559559f2d9698'/>extend
Extends the log filename.

Definition: `public function extend($key, $value)`

Returns: `void`

Parameters:

 * `string $key` Key to use

 * `string $value` Value to use

### <a id='df6402fd9ecc60f5a2159fdf45711cd4'/>fatal
**SHORTCUT** Logs to severity FATAL	


### <a id='c55582518cba2c464f29f5bae1c68def'/>Get
Instanciates and return a [Logger](classes_essentials_logging_logger.class#wiki-959112efd77bcbe18a8c9e70e3274220) from a given config.

Definition: `public static function Get($config)`

Returns: `mixed` The logger, may be of type [Logger](classes_essentials_logging_logger.class#wiki-959112efd77bcbe18a8c9e70e3274220) or whatever is specified in `$config['class']`

Parameters:

 * `array $config` Logger configuration data

### <a id='567a171b11d95d204fdb909df00d0f5a'/>hasCategory
Checks for a category

Definition: `public function hasCategory($name)`

Returns: `bool` Whether the category is set or not

Parameters:

 * `string $name` Category to check for

### <a id='caf9b6b99962bf5c2264824231d7a40c'/>info
**SHORTCUT** Logs to severity INFO	


### <a id='fddf41137ca460140bfa854bb45964dc'/>removeCategory
Removes a category

Definition: `public function removeCategory($name)`

Returns: `void`

Parameters:

 * `string $name` Category to remove

### <a id='e98d2f001da5678b39482efbdf5770dc'/>report
Writes a [LogReport](classes_essentials_logging_logreport.class#wiki-f8562026fc97b7195f05dd2ce07284c3) to the log.	
See [LogReport](classes_essentials_logging_logreport.class#wiki-f8562026fc97b7195f05dd2ce07284c3) class and [log_start_report](functions_essentials_logging#wiki-6d911062c88457fcbded181a7c376132)/[log_report](functions_essentials_logging#wiki-6ce2bb339a69602f3f9ed20b3abb94b7) for details.

Definition: `public function report(LogReport $report, $severity, $log_trace=true)`

Returns: `void`

Parameters:

 * `LogReport $report` The report

 * `string $severity` Severity to use

 * `bool $log_trace` Append a trace (see [debug_backtrace](https://www.php.net/manual/en/function.debug-backtrace.php))

### <a id='f00c094c4cd631131b76f5f884377baa'/>RotateNow
Forces log rotation.

Definition: `public function RotateNow()`

Returns: `void`

### <a id='04a75036e9d520bb983c5ed03b8d0182'/>trace
**SHORTCUT** Logs to severity TRACE	


### <a id='1ea4c3ab05ee0c6d4de30740443769cb'/>warn
**SHORTCUT** Logs to severity WARN	


### <a id='efb2a684e4afb7d55e6147fbe5a332ee'/>write
Writes a log entry.

Definition: `public function write($severity=false, $log_trace=false, $args)`

Returns: `void`

Parameters:

 * `string $severity` Severity

 * `bool $log_trace` If true appends a trace (see [debug_backtrace](https://www.php.net/manual/en/function.debug-backtrace.php)).

 * `mixed $args` Data to be logged

### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct


Definition: `protected function __construct($config)`

Returns: NOT DOCUMENTED

Parameters:

 * `$config` NOT DOCUMENTED