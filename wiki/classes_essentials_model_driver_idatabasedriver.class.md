# Classes in file essentials\/model\/driver\/idatabasedriver.class.php

##  interface <a id='83dc15b791033247d2ca63dda2028449'/>IDatabaseDriver
Interface for database drivers.	
Although ScavixWDF uses [PDO](https://www.php.net/manual/en/class.pdo.php) each database has it's specialities so we need a driver interface.	
The actual database drivers must imeplement this to be compatible with ScavixWDF.

**Namespace**: [ScavixWDF\Model\Driver](namespacetree#wiki-433a37cdee7ffdafc25c5e1ab6963b7e)

### <a id='6b463f2cc2f409da62a14ee5fe4b816a'/>createTable
Create a table from an objects schema.	
We are not sure if we will ever implement this side as we prefer to create our tables in the database.

Definition: `public function createTable($objSchema)`

Returns: `void`

Parameters:

 * `\ScavixWDF\Model\TableSchema $objSchema` Tableschema as specified by the Model

### <a id='0f17c40442ba8ad62ee0851bfdfcf692'/>getDeleteStatement
Creates a valid statement to delete the given model from the database.

Definition: `public function getDeleteStatement($model, $args)`

Returns: `bool|\ScavixWDF\Model\ResultSet` SQL statement with argument placeholders to identify $model (see $args)

Parameters:

 * `\ScavixWDF\Model\Model $model` Model to delete

 * `array $args` <b>OUT:</b>The values extracted from $model to uniquely identify it (the primary key values)

### <a id='ec0e482cd85d3fddadeb6e47ccfe8bdb'/>getPagedStatement
Create a pages statement from an unpaged one.

Definition: `public function getPagedStatement($sql, $page, $items_per_page)`

Returns: `\ScavixWDF\Model\ResultSet` Paged SQL statement

Parameters:

 * `string $sql` The original statement

 * `int $page` The one-based page index

 * `int $items_per_page` Items per page

### <a id='6b0692190b89efd7054a5e94487fddc0'/>getPagingInfo
Returns paging informaton about a query.

Definition: `public function getPagingInfo($sql, $input_arguments=null)`

Returns: `array` An array containing: rows_per_page, current_page, total_pages, total_rows, offset

Parameters:

 * `string $sql` SQL statement to get information for

 * `array $input_arguments` Input parameters for the SQL statement

### <a id='d82703cad4dbaac43ff442d1131f7765'/>getSaveStatement
Creates a valid save statement to store an object into the database.

Definition: `public function getSaveStatement($model, $args, $columns_to_update=false)`

Returns: `string` SQL statement with argument placeholders for all change columns (see $args)

Parameters:

 * `\ScavixWDF\Model\Model $model` The model to store

 * `array $args` <b>OUT:</b>The values extracted from $model that have changed wince last save (or all if new object)

 * `array $columns_to_update` If given only these fields will be updated. If not Model tries to detect changed columns automatically.

### <a id='600affe7cad0fb2fa17b1052467488de'/>getTableSchema
Returns the schema of a table.

Definition: `public function getTableSchema($tablename)`

Returns: `\ScavixWDF\Model\TableSchema` The tables schema

Parameters:

 * `string $tablename` The tables name

### <a id='2162c917d918adf96c3f14d55dc0fd45'/>initDriver
Initializes the driver.

Definition: `public function initDriver($datasource, $pdo)`

Returns: `void`

Parameters:

 * `\ScavixWDF\Model\DataSource $datasource` The datasource object using this driver (it is called $this over there)

 * `\ScavixWDF\Model\PdoLayer $pdo` The PDO database connection

### <a id='601eb54e0822f33cf67b885855a34e19'/>listColumns
Returns a list of all column names in a table.

Definition: `public function listColumns($tablename)`

Returns: `array` Array of column names

Parameters:

 * `string $tablename` Name of table to query

### <a id='6e5e67336e2b83bc31b0785136cb7035'/>listTables
Returns a list of all tables.

Definition: `public function listTables()`

Returns: `array` List of tables

### <a id='1e1cc9bdeb2f29f5480106aec7e9bc48'/>Now
Returns an SQL query to get the current datetime.

Definition: `public function Now($seconds_to_add)`

Returns: `string` Query to get now from the Db

Parameters:

 * `int $seconds_to_add` Offset to now in seconds (can also be negative)

### <a id='ab2b87ec2b1b2790dfb6d549d62362ed'/>PreprocessSql
Preprocesses an SQL statement.	
Some drivers need to perform some extra parameter specifier processing or stuff.	
Can be implemented here as this will be called with every query.

Definition: `public function PreprocessSql($sql)`

Returns: `string` Statement valid for this drivers database

Parameters:

 * `string $sql` RAW SQL statement

### <a id='b1abde77253063418d09369998600451'/>tableExists
Checks if a table exists.

Definition: `public function tableExists($tablename)`

Returns: `bool` true or false

Parameters:

 * `string $tablename` name of table to check for