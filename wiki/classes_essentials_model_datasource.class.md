# Classes in file essentials\/model\/datasource.class.php

##  class <a id='54deb50017902b27c72b4f5361249106'/>DataSource
Provides access to a database.	
Use this to execute SQL statements directly when you need to do so.

### <a id='fbb5ed502023d1104a639533914752cf'/>Affected_Rows
**SHORTCUT** [DataSource::getAffectedRowsCount](classes_essentials_model_datasource.class#wiki-a0ae8933a2ed085ed0a76070389e0582)	
**DEPRECATED** (2023/09) Use getAffectedRowsCount instead	


### <a id='393edf42190be40607c0ead25c173c0e'/>BuildInConstraint
Helper to create a valid 'column IN(0,1,2)' string.	
If given value is not an array or if it is empty will return '(0=1)' as valid SQL string.

Definition: `public function BuildInConstraint($field, $values)`

Returns: `string` Valid constraint string

Parameters:

 * `string $field` Column name

 * `mixed $values` Values or null or false

### <a id='e4892726a48c97cc3820e4a378d154a6'/>BuildInContraint
**DEPRECATED** (2023/10) Typo in name, use BuildInConstraint instead.	


### <a id='417bbba24ecd7409eff2e945aaf2aa7e'/>BuildNotInConstraint
Helper to create a valid 'column NOT IN(0,1,2)' string.

Definition: `public function BuildNotInConstraint($field, $values)`

Returns: `string` Valid constraint string

Parameters:

 * `string $field` Column name

 * `mixed $values` Values or null or false

### <a id='8a2699461e7886063742610856ec05ac'/>BuildNotInContraint
**DEPRECATED** (2023/10) Typo in name, use BuildNotInConstraint instead.	


### <a id='89e7f9b7714e31867d6d48a8503dd2b6'/>CacheDLookUp
**SHORTCUT** to [DataSource::DLookUp](classes_essentials_model_datasource.class#wiki-a57ec97d28370e36b576f667fe3db23d) but uses cache	
**DEPRECATED** (2023/09) Use CacheExecuteScalar instead	


### <a id='64d64e9e6536ae92abc55f65014e9759'/>CacheExecuteScalar
Same as ExecuteScalar, but uses the cache.

Definition: `public function CacheExecuteScalar($sql, $prms, $lifetime=false)`

Returns: `mixed` The first scalar

Parameters:

 * `string $sql` SQL statement

 * `array $prms` Arguments for $sql

 * `int $lifetime` Lifetime in seconds

### <a id='dd7f8436b113da1395c17f2a4dbbbcbb'/>CacheExecuteSql
Executes a statement and caches the result.	
Of course returns the cached result if called again and cached result is still alive.

Definition: `public function CacheExecuteSql($sql, $prms, $lifetime=false)`

Returns: [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c) The ResultSet

Parameters:

 * `string $sql` SQL statement

 * `array $prms` Arguments for the query

 * `int $lifetime` Optional Lifetime in seconds

### <a id='d3d2e617335f08df83599665eef8a418'/>Close
Closes this datasource.

Definition: `public function Close()`

Returns: `void`

### <a id='e307db07b3975fef922a80d07455ee5e'/>Database
Returns the database name.

Definition: `public function Database()`

Returns: `string` The name

### <a id='a57ec97d28370e36b576f667fe3db23d'/>DLookUp
**SHORTCUT** for [DataSource::ExecuteScalar](classes_essentials_model_datasource.class#wiki-7a955658770c0158c4d80d87ace5d2fb)	
**DEPRECATED** (2023/09) Use ExecuteScalar instead	


### <a id='04fdbd7d6b670d9b63453e316ecd50c7'/>ErrorMsg
Returns the last errormessage, if any.

Definition: `public function ErrorMsg()`

Returns: `string` The last error or false

### <a id='e3f3ddae58e20e46bd8dac16a781f642'/>EscapeArgument
Escapes an argument	
The result will not contain escaping chars, but only perform an 'inner escaping'.	
This is basically `substr($this->Quote,1,-1)`

Definition: `public function EscapeArgument($value)`

Returns: `string` escaped argument

Parameters:

 * `string $value` Argument to be escaped

### <a id='40cd014b7b6251e3a22e6a45a73a64e1'/>Execute
**SHORTCUT** [DataSource::ExecuteSql](classes_essentials_model_datasource.class#wiki-dc489dc71c5d505ceef7ea51b431faa5)	
**DEPRECATED** (2023/09) Use ExecuteSql instead	


### <a id='7a955658770c0158c4d80d87ace5d2fb'/>ExecuteScalar
Executes a query and returns the first column of the first row.

Definition: `public function ExecuteScalar($sql, $prms)`

Returns: `mixed` The first scalar

Parameters:

 * `string $sql` SQL statement

 * `array|mixed $prms` Arguments for $sql

### <a id='dc489dc71c5d505ceef7ea51b431faa5'/>ExecuteSql
Executes an SQL statement.

Definition: `public function ExecuteSql($sql, $parameter)`

Returns: [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c) The query result

Parameters:

 * `string $sql` SQL statement

 * `mixed $parameter` Arguments

### <a id='c55582518cba2c464f29f5bae1c68def'/>Get
Returns a [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) by name.	
You may use this as alternative for [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)::$DefaultDatasource by ignoring the $name parameter;	
```php	
$a = Model::$DefaultDatasource;	
// is the same as	
$b = DataSource::Get();	
```

Definition: `public static function Get($name=false)`

Returns: [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) The requested datasource

Parameters:

 * `string $name` Aliasname for the datasource or (default) false to get the default datasource

### <a id='a0ae8933a2ed085ed0a76070389e0582'/>getAffectedRowsCount
Gets the amount of rows affected by the last query.

Definition: `public function getAffectedRowsCount()`

Returns: `int` Number of affected rows

### <a id='141d28cb1606cb8492d774d02014f771'/>GetDsn
Returns the DSN

Definition: `public function GetDsn()`

Returns: `string` The Dsn

### <a id='878709c3889d33dcb047cb758bb14178'/>getLock
**SHORTCUT** [system_get_lock](functions_system#wiki-e34702ee0d2fb7ae4dbcb483dda83198)	


### <a id='3246c0b37b5227af0faeefbb86ab0073'/>GetOne
**SHORTCUT** [DataSource::ExecuteScalar](classes_essentials_model_datasource.class#wiki-7a955658770c0158c4d80d87ace5d2fb)	
**DEPRECATED** (2023/09) Use ExecuteScalar instead	


### <a id='c2ca16d048ec66e04bca283eab048ec2'/>Host
Returns the database host.

Definition: `public function Host()`

Returns: `string` The host or false (for example sqlite has no host)

### <a id='e56fbba1d674cb75c7832f2d12db6f47'/>LastInsertId
Returns the id of the last inserted row.

Definition: `public function LastInsertId($table=null)`

Returns: `mixed` The last insert id

Parameters:

 * `string $table` The table to get last insert id for

### <a id='dd9a7c109a37be85768387a254e8edd8'/>LogLastStatement
**SHORTCUT** [ResultSet::LogDebug](classes_essentials_model_resultset.class#wiki-214c4405f21e8ee843d5c79c77ae4e7d)	


### <a id='1be90ebc1dd20466f6850b7f3f3f7ec3'/>ModelFromArray
Creates a typed [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) from an array of data values.	
Not nice, but fast.

Definition: `public function ModelFromArray($type, $fields, $as_new=false)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) The created model

Parameters:

 * `string $type` Type of [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) class to create

 * `array $fields` Data for the new model, keys must be columns, values will be assigned

 * `bool $as_new` If true treats created Model as new instead of as if it was loaded from database.

### <a id='1e1cc9bdeb2f29f5480106aec7e9bc48'/>Now
Return now how the database sees it.

Definition: `public function Now($seconds_to_add)`

Returns: `string` String representing now

Parameters:

 * `int $seconds_to_add` Offset to now in seconds, may be negative too.

### <a id='84882067e6b92f96122031b25a6de5a7'/>PageExecute
Executes a pages query.	
This will add LIMIT stuff to the statement.

Definition: `public function PageExecute($sql, $items_per_page, $page, $parameter)`

Returns: [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c) The query result

Parameters:

 * `string $sql` SQL statement

 * `int $items_per_page` Items per page

 * `int $page` Page number (1-based!)

 * `array $parameter` SQL arguments

### <a id='dc647eb65e6711e155375218212b3964'/>Password
Returns the database password.

Definition: `public function Password()`

Returns: `string` The password

### <a id='f8199556cf6a62ca9268aa50c99b34a1'/>Prepare
Prepares a statement

Definition: `public function Prepare($sql)`

Returns: [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c) Prepared statement

Parameters:

 * `string $sql` SQL statement

### <a id='66c1b4c7f3dc385b68a9fa903ccd016d'/>Query
Entry point for anonymous queries.	
If you dont want to write a [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) class for a table you can use this method to create an anonymous query:	
```php	
$entries = $dataSource->Query('my_bog_entries')->youngerThan('created',1,'month');	
```

Definition: `public function Query($tablename)`

Returns: [CommonModel](classes_essentials_model_commonmodel.class#wiki-3542c90e3927dc9b058df8d8543eeea4) The query as CommonModel

Parameters:

 * `string $tablename` Name of table to query

### <a id='7b9168e36a9292450ccea338a16ec967'/>QuoteArgument
Quotes an argument

Definition: `public function QuoteArgument($value)`

Returns: `string` The quoted argument

Parameters:

 * `string $value` The argument to quote

### <a id='4cb9a947a5dcaf1fc47242f4d41358a8'/>QuoteColumnName
Quotes a column name

Definition: `public function QuoteColumnName($column)`

Returns: `string` The quoted column name

Parameters:

 * `string $column` The column name to quote

### <a id='880b8461cba2e295e1828be8d6eedb0a'/>Reconnect
Reconnects to the database.	
Note: This should only be nessesary in long running processes.

Definition: `public function Reconnect()`

Returns: `void`

### <a id='e360ab11b0cb02808c3a0199807072f6'/>RegisterSlowQuery
Registers a query as known to be slow.	
It will be logged only if the runtime exceeds the given expected runtime.

Definition: `public static function RegisterSlowQuery($sql, $expected_runtime_seconds)`

Returns: `void`

Parameters:

 * `mixed $sql` The statement to be registered

 * `mixed $expected_runtime_seconds` Extepcted runtime in seconds

### <a id='770686f7df75412d837a856564feea4f'/>releaseLock
**SHORTCUT** [system_release_lock](functions_system#wiki-a6a02bfca4e5ac88460a9344ca968b86)	


### <a id='34bafac0a152ef37a7f370cf90f1ecc1'/>SetDefault
Sets the default datasource.	
This is nicer alternative to setting [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)::$DefaultDatasource manually.	
```php	
$ds = Datasource::SetDefault('system');	
// or	
$ds = model_datasource('system');	
Datasource::SetDefault($ds);	
// or	
$ds = Model::$DefaultDatasource = model_datasource('system');	
```

Definition: `public static function SetDefault($ds)`

Returns: [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) The newly set default [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) object

Parameters:

 * `mixed $ds` The default datasource or it's aliasname

### <a id='a39b8155c9944a173238abcdb2b0590a'/>TableExists
Checks if a table exists.

Definition: `public function TableExists($name)`

Returns: `bool` true or false

Parameters:

 * `string $name` Name of table to check

### <a id='594f868259d13f56d91702f1ce6c9143'/>TableForType
Returns the table where a [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) is stored.

Definition: `public function TableForType($type)`

Returns: `string` Table name

Parameters:

 * `string $type` Classname of [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) to check

### <a id='f6039d44b29456b20f8f373155ae4973'/>Username
Returns the database username.

Definition: `public function Username()`

Returns: `string` The username