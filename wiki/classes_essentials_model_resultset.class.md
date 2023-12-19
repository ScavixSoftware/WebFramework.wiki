# Classes in file essentials\/model\/resultset.class.php

##  class <a id='753634afefcc71d8909e469be3d9661c'/>ResultSet
This is our own Statement class	
There are some difficulties with PHPs PDOStatement class as it will not allow us to override all methods (Traversable hides Iterator).	
So we cannot simply inherit from there, but must wrap it.

**Implements**: [Iterator](https://www.php.net/manual/en/class.iterator.php) [ArrayAccess](https://www.php.net/manual/en/class.arrayaccess.php)

### <a id='558b85e80332fbf11c050345f0bb9f8e'/>bindValue
Overrides parent to capture arguments	
We want to know which arguments are used, so we need to capture theme here	
before passing control to parents method.	
See [PDOStatement::bindvalue](https://www.php.net/manual/en/pdostatement.bindvalue.php)

Definition: `public function bindValue($parameter, $value, $data_type=null)`

Returns: `bool` true or false

Parameters:

 * `string $parameter` Parameter identifier. For a prepared statement using named placeholders, this will be a parameter name of the form :name. For a prepared statement using question mark placeholders, this will be the 1-indexed position of the parameter

 * `mixed $value` The value to bind to the parameter.

 * `int $data_type` Explicit data type for the parameter using the PDO::PARAM_* constants

### <a id='6e51814c2de74a5a27b33dca31d37740'/>closeCursor
**INTERNAL** Closes the inner statements cursor if present	


### <a id='e93f994f01c537c4e2f7d8528c3eb5e9'/>Count
Returns the number of affected rows.

Definition: `public function Count()`

Returns: `int` Number of affected rows

### <a id='43b5c9175984c071f30b873fdce0a000'/>current
**IMPLEMENTS** [Iterator::current](https://www.php.net/manual/en/iterator.current.php)	


### <a id='81999728593fbd0249e73b02f3d7ad74'/>Enumerate
Returns all values for a specified column	
Will build an array with all values for the specified column in this result sets rows.	
```php	
$ids = $dataSource->ExecuteSql("SELECT * FROM my_table WHERE id<1000")->Enumerate("id");	
$tables = $dataSource->ExecuteSql("SHOW TABLES")->Enumerate(0);	
```

Definition: `public function Enumerate($column_name, $distinct=true, $key_column_name=false)`

Returns: `array`

Parameters:

 * `int|string $column_name` Column to enumerate values for. If an integer is given will see that as zero-based index.

 * `bool $distinct` True to array_unique, false to keep duplicates

 * `string $key_column_name` If given uses this column as key for an associative resulting array

### <a id='2bb39bc9f94c5b287e2bce60d7f43dbc'/>ErrorInfo
Returns the error info

Definition: `public function ErrorInfo()`

Returns: `array` ErrorInfo

### <a id='31ac4771589c2531cbdfab03499cf975'/>ErrorOutput
Returns the last statement and the error info	
Will combine that into a string for easy output

Definition: `public function ErrorOutput()`

Returns: `string` SQL[newline]ErrorInfo

### <a id='ec0cd3cb91fe82b9501f62a528eb07a9'/>execute
Overrides parent to capture query and arguments	
We want to know which query and arguments are used, so we need to capture theme here	
before passing control to parents method.	
See [PDOStatement::execute](https://www.php.net/manual/en/pdostatement.execute.php)

Definition: `public function execute($input_parameters=null)`

Returns: `bool` true or false

Parameters:

 * `array $input_parameters` An array of values with as many elements as there are bound parameters in the SQL statement being executed

### <a id='11f48ef7080aae2b226b991fb88523a6'/>ExecuteWithArguments
Executes the query representes by this [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c).	
Will autodetect if the query references named (:arg1, :arg2) or numerical (?) arguments	
and bind the values from $arguments accordingly.

Definition: `public function ExecuteWithArguments($arguments)`

Returns: `mixed` The query result

Parameters:

 * `array $arguments` Array of arguments, matching the SQL query given.

### <a id='5374034a40c8d6800cb4f449c2ea00a0'/>fetch
Overrides parent for buffering	
See [PDOStatement::fetch](https://www.php.net/manual/en/pdostatement.fetch.php)

Definition: `public function fetch(int $mode=null, int $cursorOrientation=null, int $cursorOffset=null)`

Returns: `mixed` See php.net docs

Parameters:

 * `int $mode` See php.net docs

 * `int $cursorOrientation` See php.net docs

 * `int $cursorOffset` See php.net docs

### <a id='b52e4f8aa7bf7a6b27166b881c34d9ad'/>fetchAll
Overrides parent for buffering	
See [PDOStatement::fetchall](https://www.php.net/manual/en/pdostatement.fetchall.php)

Definition: `public function fetchAll($fetch_style=null, $column_index=null, $ctor_args=null)`

Returns: `mixed` See php.net docs

Parameters:

 * `int $fetch_style` See php.net docs

 * `int $column_index` See php.net docs

 * `mixed $ctor_args` See php.net docs

### <a id='256b85f5c0bf688e8a0290c75948bc10'/>fetchRow
Returns a row	
Will return the first result row as array.	
Useful when for example querying for min/max values like this:	
```php	
list($min,$max) = $ds->ExecuteSql("SELECT min(a), max(a) FROM some_table")->fetchRow(false);	
```

Definition: `public function fetchRow($assoc=true)`

Returns: `array|false` The next rows values or false on error

Parameters:

 * `bool $assoc` If true returns an associative array, else only array values are returned

### <a id='d9645d767b4eb4645ee07f8aa9c518f0'/>fetchScalar
Returns a scalar value	
Will return the first result rows $column.

Definition: `public function fetchScalar($column)`

Returns: `mixed` The value or false on error

Parameters:

 * `int $column` Column index

### <a id='4bd7403fbb594503b228e3049e2d4803'/>GetArgs
Gets the arguments

Definition: `public function GetArgs()`

Returns: `array` SQL arguments

### <a id='5c9893782078be40aa7936ffce81afb1'/>GetMergedSql
Gets the merged query used (inline arguments)

Definition: `public function GetMergedSql()`

Returns: `string` SQL query

### <a id='0efd3ba0a296976dada139114dd1fa80'/>GetPagingInfo
Returns information about paging	
Result will be an array with these keys: 'rows_per_page', 'current_page', 'total_pages', 'total_rows', 'offset'

Definition: `public function GetPagingInfo($key=false)`

Returns: `array` Paging info

Parameters:

 * `mixed $key` If given returns one of the keys value only

### <a id='5ad82c7a9e636d2f66ac4fd6d3037b59'/>GetSql
Gets the query used

Definition: `public function GetSql()`

Returns: `string` SQL query

### <a id='b121bae7e3eee1b2e3bae538a6b50475'/>HadError
Returns if there was an error

Definition: `public function HadError()`

Returns: `bool` true if there was an error

### <a id='3c6e0b8a9c15224a8228b9a98ca1531d'/>key
**IMPLEMENTS** [Iterator::key](https://www.php.net/manual/en/iterator.key.php)	


### <a id='214c4405f21e8ee843d5c79c77ae4e7d'/>LogDebug
Logs this statement	
Sometimes you will need to debug specific statements. This method will create a logentry with the SQL query, the arguments used	
and try to combine it for easy copy+paste from log to your sql tool (for retry).

Definition: `public function LogDebug($label)`

Returns: `void`

Parameters:

 * `string $label` Optional label to use as prefix for the log entry

### <a id='a867c1a0d3db388d7c0f547895c65380'/>MergeSql
Merges arguments into an SQL statement.	
Note that this is meant for debug output only!

Definition: `public static function MergeSql($ds, $sql, $arguments)`

Returns: `string` Merged statement

Parameters:

 * `DataSource $ds` [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) used to escape the arguments ([DataSource::EscapeArgument](classes_essentials_model_datasource.class#wiki-e3f3ddae58e20e46bd8dac16a781f642))

 * `string $sql` SQL statement

 * `array $arguments` Array of arguments

### <a id='d0cab90d8d20d57e2f2b9be52f7dd25d'/>next
**IMPLEMENTS** [Iterator::next](https://www.php.net/manual/en/iterator.next.php)	


### <a id='f35e4ea2b27bed80c675b685f609bd49'/>offsetExists
**IMPLEMENTS** [ArrayAccess::offsetExists](https://www.php.net/manual/en/arrayaccess.offsetexists.php)	


### <a id='8be5df56c5973c592537c8cbad88dbd1'/>offsetGet
**IMPLEMENTS** [ArrayAccess::offsetGet](https://www.php.net/manual/en/arrayaccess.offsetget.php)	


### <a id='375852330937ef864eb9094b035cc38d'/>offsetSet
**IMPLEMENTS** [ArrayAccess::offsetSet](https://www.php.net/manual/en/arrayaccess.offsetset.php)	


### <a id='953a5899650dbe1ec17e60caea723dd8'/>offsetUnset
**IMPLEMENTS** [ArrayAccess::offsetUnset](https://www.php.net/manual/en/arrayaccess.offsetunset.php)	


### <a id='b6ec7abeb6ae29cc35a4b47475e12afe'/>Process
Calls a callback function for each result dataset.	
Callback function will receive each row as array and must return the (eventually changed) array.	
Note that this method will not clone the result, but return the object itself!

Definition: `public function Process($callback)`

Returns: [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c) Returns `$this`

Parameters:

 * `mixed $callback` Anonymous callback function

### <a id='bb2ac0b8da1f64a3498af147ba43fc10'/>restore
Creates a ResultSet from a serialized data string	
This is mainly needed for query caching

Definition: `public static function restore($data)`

Returns: [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c) Restored ResultSet object

Parameters:

 * `string $data` serialized data string

### <a id='53e61336bb49ec978968786b07dea50b'/>results
**SHORTCUT** [ResultSet::fetchAll](classes_essentials_model_resultset.class#wiki-b52e4f8aa7bf7a6b27166b881c34d9ad).	


### <a id='1015307c21fadb78521ae845ea7074f7'/>rewind
**IMPLEMENTS** [Iterator::rewind](https://www.php.net/manual/en/iterator.rewind.php)	


### <a id='2262f69c6a73b803935283ad598f5007'/>rowCount
**OVERRIDE** Make sure that SqLite returns something on SELECT statements too	


### <a id='235cdd01b87af1e1de37f4746a88d82c'/>serialize
Savely serializes this object	
This is mainly needed for query caching

Definition: `public function serialize()`

Returns: `string` serialized data string

### <a id='2602547f25b5c13d62f010230d917481'/>unserialize
Savely unserializes this object	
This is mainly needed for query caching.

Definition: `public function unserialize($data)`

Returns: `void`

Parameters:

 * `string $data` Serialized data, see result of [ResultSet::serialize](classes_essentials_model_resultset.class#wiki-235cdd01b87af1e1de37f4746a88d82c)

### <a id='9f7d0ee82b6a6ca7ddeae841f3253059'/>valid
**IMPLEMENTS** [Iterator::valid](https://www.php.net/manual/en/iterator.valid.php)	


##  class <a id='0cc94d8bea5461afa3dd837ce14c6626'/>WdfPdoStatement
**INTERNAL** Extends PDOStatement so that we can easily capture calling [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106)	


**Extends**: [PDOStatement](https://www.php.net/manual/en/class.pdostatement.php)