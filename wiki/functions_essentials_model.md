# Functions in file essentials\/model.php

## <a id='1651127fe84fdc6e765ffa3b3eab45a0'/>model_init
Initializes the model essential.

Definition: `public function model_init()`

Returns: `void`

## <a id='4cf9857cc8af4e1e900e2afc9564828e'/>model_init_db
Initializes a database connection.

Definition: `public function model_init_db($name, $constr, $dstype)`

Returns: `void`

Parameters:

 * `string $name` Alias name (like system, internal, data, mydb,...)

 * `string $constr` Connection string

 * `string $dstype` Datasource type

## <a id='f08939fffeb6f3554aa519de2640b1b8'/>model_store
**INTERNAL** Stores all connections states	


## <a id='e8e93e7b3748e2b795ecccac10801221'/>model_datasource
Get a database connection.

Definition: `public function model_datasource($name)`

Returns: [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) The database connection

Parameters:

 * `string $name` The datasource alias.

## <a id='9ede339ac41731cc86905a23a8261286'/>model_datasource_name
Get the name/alias of a given DataSource.

Definition: `public function model_datasource_name($ds)`

Returns: `string` the name/alias

Parameters:

 * `DataSource $ds` The datasource

## <a id='2d07914b20cb8cf263b716e1895dd48f'/>model_build_connection_string
Creates a valid connection string.

Definition: `public function model_build_connection_string($type, $server, $username, $password, $database)`

Returns: `string` A valid connection string

Parameters:

 * `string $type` Shouls be 'DataSource'

 * `string $server` The Db server

 * `string $username` The DB username

 * `string $password` The DB password

 * `string $database` The database name

## <a id='79c12b6a4cf68be77776c46f9987b6aa'/>model_update_db
Updates the given datasource to a given version.	
To use the DB versioning you must:	
1. Create a folder containing SQL scripts '<dbversion>.sql', <dbversion> must be 0-padded to a length of 4 chars ('0001.sql')	
2. Call this function like this model_update_db('system',1,'/path/to/sql/scripts');	
	
SQL scripts are executed using [model_run_script](functions_essentials_model#wiki-b40ed577299a0d3ad7736baf1a4b81f2), please see documentation there for features.	
	
Update will stop on error which will be written to the wdf_versions table. You'll then have	
to correct the script and remove the versions dataset from wdf_versions to let it run again.

Definition: `public function model_update_db($datasource, $version, $script_folder, $after_sql_callback=null)`

Returns: `array` Array of results

Parameters:

 * `mixed $datasource` The datasource to be used

 * `int|string $version` Target version

 * `string $script_folder` Folder with the SQL update scripts

 * `callable $after_sql_callback` Optional callback that get hit after every version step and receives this version as only argument

## <a id='b40ed577299a0d3ad7736baf1a4b81f2'/>model_run_script
Run an SQL script from a file.	
SQL scripts can contain line-comments, that may start with '#' or '--' but must not contain leading white-spaces.	
Script files will be executed directly, so each statement must be terminated with semi-colon (;).	
Scripts my inlcude other files (like view create/update statements) like this:

Definition: `public function model_run_script($file, $datasource=false, $verbose=false)`

Returns: `void`

Parameters:

 * `string $file` Script filename

 * `mixed $datasource` The datasource to be used

 * `bool $verbose` If true writes some information to the log.