# Classes in file essentials\/logging\/tracelogger.class.php

##  class <a id='e77314c1d95bdf526e2c1ae097b13620'/>TraceLogger
Generates a machine readable log.	
Use WdfTracer to read these files.	
https://github.com/ScavixSoftware/WebFramework/tree/master/tools	
In fact writes a JSON encoded object per line that contains full tracing information.

**Extends**: [Logger](classes_essentials_logging_logger.class#wiki-959112efd77bcbe18a8c9e70e3274220)

### <a id='efb2a684e4afb7d55e6147fbe5a332ee'/>write
Writes a log entry.

Definition: `public function write($severity=false, $log_trace=false, $args)`

Returns: `void`

Parameters:

 * `string $severity` Severity

 * `bool $log_trace` Ignored, will log trace always

 * `mixed $args` Data to be logged