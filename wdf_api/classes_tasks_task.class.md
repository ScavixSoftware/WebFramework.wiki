# Classes in file tasks\/task.class.php

## abstract class <a id='eaeb30f9f18e0c50b178676f3eaef45f'/>Task
Represents some work to be done.	
Processes defined in Task class can be run from different SAPI.	
You may create and run the directly:	
`MyTask::Make()->DoMyWork()`	
You may delay them using [WdfTaskModel](classes_tasks_wdftaskmodel.class#wiki-98c9fd5f80f7e61f4293046ae1a7747d) and the WDF cli backend:	
`MyTask::Async('DoMyWork')->Go()`	
You may execute them from command line:	
`php index.php mytask-domywork`

**Namespace**: [ScavixWDF\Tasks](namespacetree#wiki-967d955779ce51d51c6a8845713605db)

**Subclasses**: [CheckTask](classes_tasks_checktask.class#wiki-335a4910470724f22ce78b607eb3def6), [ClearTask](classes_tasks_cleartask.class#wiki-14d78d7d68506007b79b95ed04179b1d), [DbTask](classes_tasks_dbtask.class#wiki-4c8249d414aaa7948dac662c07046a84), [WebRequest](classes_modules_curlwrapper_webrequest.class#wiki-34e0aa17801748720591aab9d3cb05ad)

### <a id='24aa4117da86c41684ad25742832dfa6'/>Async
Creates a WdfTaskModel for async processing.

Definition: `public static function Async($method)`

Returns: `\ScavixWDF\Tasks\WdfTaskModel`

Parameters:

 * `string $method` Optional method name to be started.

### <a id='174e5d40bc74f24ea03fec044f71cd32'/>AsyncOnce
Creates a WdfTaskModel for async processing if it not already exists.

Definition: `public static function AsyncOnce($method, $return_original=false)`

Returns: `\ScavixWDF\Tasks\WdfTaskModel` The new task or a dummy if already present or the one already present

Parameters:

 * `string $method` Optional method name to be started.

 * `bool $return_original` If true and there's already another task present, return that one, else return a dummy if there's another one

### <a id='8f3d10eb21bd36347c258679eba9e92b'/>Finished
Called once the Task finished processing.

Definition: `public function Finished($method, $runtime, $exectime)`

Returns: `void`

Parameters:

 * `string $method` The method processed

 * `int $runtime` The total time from creation/start till not in ms

 * `int $exectime` The time in ms needed for actual execution (Run method)

### <a id='36c81967df3424f919e89b09ed34c90d'/>Fork
Runs this task in another (CLI) process.

Definition: `public function Fork($args, $method, $return_cmdline=false)`

Returns: `void|string`

Parameters:

 * `array $args` Arguments

 * `string $method` Optional method name

 * `bool $return_cmdline` If true, process will not be started, but it's commandline is returned.

### <a id='529a05ca6c1263aab080ec4f20754411'/>Make
Generic static construction method that can be called on subclasses.	
Sample: `MyTask::Make()->DoWork();`

Definition: `public static function Make()`

Returns: `\ScavixWDF\Tasks\Task`

### <a id='c5301693c4e792bcd5a479ef38fb8f8d'/>Run
Central processing method. Subclasses must implement this.

Definition: `public abstract function Run($args)`

Returns: `void`

Parameters:

 * `array $args` Array with arguments