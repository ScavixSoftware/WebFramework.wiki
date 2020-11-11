# Classes in file essentials\/logging\/tracelogger.class.php

##  class <a id='e77314c1d95bdf526e2c1ae097b13620'/>TraceLogger
Generates a machine readable log.	
Use WdfTracer to read these files.	
https://github.com/ScavixSoftware/WebFramework/tree/master/tools	
In fact writes a JSON encoded object per line that contains full tracing information.

**Namespace**: [ScavixWDF\Logging](namespacetree#wiki-b897984c0d896174d161daf5d576ebde)

**Extends**: [Logger](classes_essentials_logging_logger.class#wiki-959112efd77bcbe18a8c9e70e3274220)

### <a id='efb2a684e4afb7d55e6147fbe5a332ee'/>write
Writes a log entry.

Definition: `public function write($severity=false, $log_trace=false, $a1=null, $a2=null, $a3=null, $a4=null, $a5=null, $a6=null, $a7=null, $a8=null, $a9=null, $a10=null)`

Returns: `void`

Parameters:

 * `string $severity` Severity

 * `bool $log_trace` Ignored, will log trace always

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