# Classes in file base\/ratelimit.class.php

##  class <a id='5b70480fbb8adb69a265c5edad77341b'/>RateLimit
Tool class to help stop flooding systems.	
You may define a RateLimit on the fly directly where it is needed:	
```php	
if( !RateLimit::Define('mycontroller1')->PerSeconds(10,100)->Reserve(5) )	
WdfException::Raise("429 Too Many Requests");	
```
Or you may inhertit your own class with some predefined limits:	
```php	
class MyLimits extends RateLimit	
{	
static function Dashboard()	
{	
return RateLimit::Define(__METHOD__)->PerSeconds(5,5)->PerDays(1,1000)->Reserve(3);	
}	
static function Login()	
{	
if( !RateLimit::Define(__METHOD__)->PerSeconds(5,5)->PerDays(1,1000)->Reserve(3) )	
WdfException::Raise("429 Too Many Requests");	
}	
}	
// and later	
if( !MyLimits::Dashboard() )	
WdfException::Raise("429 Too Many Requests");	
// or even	
MyLimits::Login();	
```

### <a id='9312cc2f02f42764c70c3713f80fe219'/>Define
Entry point for method chaining a new rate limit.

Definition: `public static function Define($name)`

Returns: `static`

Parameters:

 * `string $name` Name of the limit.

### <a id='f2a6c498fb90ee345d997f888fce3b18'/>Delete
**INTERNAL** RateLimits are never removed like this	


### <a id='75123a1cfa4419846e9ee39334411ab9'/>GetTableName
**IMPLEMENTS** <Model::GetTableName()>	


### <a id='80ea4a99d4a5a68bdb5194e5cb8129c3'/>PerDays
Limit to $limit calls per $days days

Definition: `public function PerDays($days, $limit)`

Returns: `static`

Parameters:

 * `int $days` Days

 * `int $limit` Max calls per interval

### <a id='fe9fda7ad79d6a46b46519d34191a91c'/>PerHours
Limit to $limit calls per $hours hours

Definition: `public function PerHours($hours, $limit)`

Returns: `static`

Parameters:

 * `int $hours` Hours

 * `int $limit` Max calls per interval

### <a id='df00ab12530006eae843da3fc161755c'/>PerMinutes
Limit to $limit calls per $minute minutes

Definition: `public function PerMinutes($minutes, $limit)`

Returns: `static`

Parameters:

 * `int $minutes` Minutes

 * `int $limit` Max calls per interval

### <a id='1dc5ad03779e3e024739069fbef3b67b'/>PerMonths
Limit to $limit calls per $months months

Definition: `public function PerMonths($months, $limit)`

Returns: `static`

Parameters:

 * `int $months` Months

 * `int $limit` Max calls per interval

### <a id='12fa2218855706ab8e8003b7f27ee6ba'/>PerSeconds
Limit to $limit calls per $seconds seconds

Definition: `public function PerSeconds($seconds, $limit)`

Returns: `static`

Parameters:

 * `int $seconds` Seconds

 * `int $limit` Max calls per interval

### <a id='c691092426acbfdcc27ae73ee1086954'/>PerYears
Limit to $limit calls per $years years

Definition: `public function PerYears($years, $limit)`

Returns: `static`

Parameters:

 * `int $years` Years

 * `int $limit` Max calls per interval

### <a id='66f9c6c5b672ee16deeef6e4503cb4bc'/>Reserve
End point for method chaining.	
Tries to reseve a 'slot' for this limit if possible for $timeout_seconds seconds.

Definition: `public function Reserve($timeout_seconds, $verbose=true)`

Returns: `bool` True if reserved successfully, else false

Parameters:

 * `int $timeout_seconds` Maximum secods to try for

 * `bool $verbose` If true will [log_debug](functions_essentials_logging#wiki-e78d28de4839c1b40e75b7843af89bc5) if Reserve fails

### <a id='c9cc8cce247e49bae79f15173ce97354'/>Save
**INTERNAL** RateLimits are never saved like this	
