# Classes in file tasks\/wdfcrontask.class.php

## abstract class <a id='db5657f7773a96263cbca68b6b1bfb2d'/>WdfCronTask
Entrypoint for a central cron handler.	
To use this implement your own 'cron' class extenting from [WdfCronTask](classes_tasks_wdfcrontask.class#wiki-db5657f7773a96263cbca68b6b1bfb2d) and	
implement the 'Process' method. It receives the interval in minutes	
that triggered the current run.	
Then `crontab -e` and add a minutley call to the task like this:	
```
cd /your/docroot && php index.php yourcronclassname	
```
Note that in (difference to cron) this will not run each fill X minutes, but each X minutes.	
Next run will be scheduled after current run is over, so running a long task hourly will result	
in more and more shifting away from the complete hour.

**Extends**: [Task](classes_tasks_task.class#wiki-eaeb30f9f18e0c50b178676f3eaef45f)

### <a id='b6ec7abeb6ae29cc35a4b47475e12afe'/>Process
Subclass must implement: Main-Loop

Definition: `public abstract function Process($interval)`

Returns: `void`

Parameters:

 * `int $interval` Interval this loop is called for (1,5,10,15,30,45,60 minutes)

### <a id='c5301693c4e792bcd5a479ef38fb8f8d'/>Run
**INTERNAL** WdfCronTask main loop, creates sub-tasks	


### <a id='48cac2449edc4e81fb5f0bbd2c035183'/>RunInternal
**INTERNAL** WdfCronTask sub-tasks main loop	


### <a id='ec53a8c4f07baed5d8825072c89799be'/>Status
Prints status about cron tasks.

Definition: `public function Status($args)`

Returns: `void`

Parameters:

 * `mixed $args` Unused

### <a id='f698f67f5666aff10729d8a1cb1c14d2'/>Trigger
Manually triggers cron intervals.	
```
// Syntax: wdfcron-trigger (1|5|10|15|30|45|60)	
```

Definition: `public function Trigger($args)`

Returns: `void`

Parameters:

 * `mixed $args` CLI args