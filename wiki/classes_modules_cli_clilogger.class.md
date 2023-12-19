# Classes in file modules\/cli\/clilogger.class.php

##  class <a id='525c498bf7d7de14e8998904a8f2df6f'/>CliLogger
Logs to stdpout.

**Extends**: [Logger](classes_essentials_logging_logger.class#wiki-959112efd77bcbe18a8c9e70e3274220)

### <a id='efb2a684e4afb7d55e6147fbe5a332ee'/>write
Writes a log entry.

Definition: `public function write($severity=false, $log_trace=false, $args)`

Returns: `void`

Parameters:

 * `string $severity` Severity

 * `bool $log_trace` Ignored, will log traces only for 'FATAL'

 * `array $args` Data to be logged