# Functions in file modules\/cli.php

## <a id='c4ef79ca6acaa2be7f30036fc82e76eb'/>cli_init
Initializes the CLI module.	
This is a semi-automatic module that provides you with the ability to process	
application logik defined in [Task](classes_tasks_task.class#wiki-eaeb30f9f18e0c50b178676f3eaef45f) subclasses from the commandline.	
You may even delay them to be processed in the background later.	
	
```
// sample:	
php index.php clear-logs	
```
	
See [Task](classes_tasks_task.class#wiki-eaeb30f9f18e0c50b178676f3eaef45f), [WdfTaskModel](classes_tasks_wdftaskmodel.class#wiki-98c9fd5f80f7e61f4293046ae1a7747d), [ClearTask](classes_tasks_cleartask.class#wiki-14d78d7d68506007b79b95ed04179b1d), [DbTask](classes_tasks_dbtask.class#wiki-4c8249d414aaa7948dac662c07046a84)

Definition: `public function cli_init()`

Returns: `void`

## <a id='1d07e1b4595657ad7d99807eb2be7f49'/>cli_run_script
Runs a PHP script with given arguments in CLI.	
Note that WDF generates a temporary php.ini file with the current loaded	
INI settings and uses it for the php commandline (php -c). The script	
will be run in background using `nohup` and stdout/stderr is redirected to current	
error_log. There will be some special arguments generated and passed to the script:	
-D&lt;path_to_datafile&gt; Path to a file containing the serialized $_SERVER vairable	
-C&lt;path_to_configfile&gt; Path to the currently loaded WDF config.php file	
-A&lt;appname&gt; The name of the current WDF application (see [system_init](functions_system#wiki-dcc54ce1364334e3fbb9ae818cfd1fdd)).

Definition: `public function cli_run_script($php_script_path, $args, $extended_data=false, $return_cmdline=false)`

Returns: `void|string`

Parameters:

 * `string $php_script_path` The script path

 * `array $args` All arguments

 * `array $extended_data` Optional additional data to pass to the process

 * `bool $return_cmdline` If true will not execute, but just return the commandline

## <a id='23d6b5e3aed17d674b078b09667b1949'/>cli_list_processes
**INTERNAL** Lists all processes.	


## <a id='fd0c97145f484c5094262a178dc8376a'/>cli_running_as_sudo
**INTERNAL** Detects if script is running as root.	


## <a id='267776993e9b6c0edac67ab0cb545346'/>cli_run_taskprocessor
**INTERNAL** Runs a PHP process for background task processing	


## <a id='e695567f4e118a45ab16dfa1f162028c'/>cli_get_processes
**INTERNAL** Used to check if processes are already active	


## <a id='1d90942ad505e555cc535d92effec6bc'/>cli_execute
**INTERNAL** Processes CLI arguments including doing work on detected Tasks	
