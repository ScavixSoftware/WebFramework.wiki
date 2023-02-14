# Classes in file tasks\/taskpool.class.php

##  class <a id='1edd7ff0e169f624c7b426747f7349b2'/>TaskPool
Collect large number of same tasks into a pool and let it manage the processing
without overloading the system.	
To add Tasks to a pool simply Depend them on it:	
```php	
$pool = TaskPool::Async()->SetArg('processors',10);	
for($i=0; $i<10000; $i++)	
MyTask::Async()->SetArg('tasknum',$i)->DependsOn($pool);	
$pool->Go();	
```
Note that 'processors' must be a numeric value between 1 and 100, default is 5.

**Namespace**: [ScavixWDF\Tasks](namespacetree#wiki-967d955779ce51d51c6a8845713605db)

**Extends**: [Task](classes_tasks_task.class#wiki-eaeb30f9f18e0c50b178676f3eaef45f)

### <a id='24aa4117da86c41684ad25742832dfa6'/>Async
**INTERNAL** Overwrites parent to fix 'run' method set up things.	


### <a id='174e5d40bc74f24ea03fec044f71cd32'/>AsyncOnce
**INTERNAL** Overwrites parent to fix 'run' method set up things.	


### <a id='c5301693c4e792bcd5a479ef38fb8f8d'/>Run
**INTERNAL** TaskPool loop	
