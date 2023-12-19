# Classes in file essentials\/model\/tableschema.class.php

##  class <a id='454811dd62c658e0dcdbf9c3f65d94e5'/>TableSchema
Schema of a database table.

### <a id='ec11e42824cc051da701605af843cd20'/>ColumnNames
Returns a list of column names.

Definition: `public function ColumnNames()`

Returns: `array` All column names

### <a id='47030fef8387b2925b7b5d663af9cd1a'/>GetColumn
Returns the [ColumnSchema](classes_essentials_model_columnschema.class#wiki-7c26ea75dadefe80bd3e32016891bd62) object for the given column name.

Definition: `public function GetColumn($column_name)`

Returns: `ColumnSchema|false` The column or false if not found

Parameters:

 * `string $column_name` Column name

### <a id='8c8a967d48820852e5baf0bfe77ebf12'/>HasColumn
Checks if the given column exists.

Definition: `public function HasColumn($column_name)`

Returns: `bool` true or false

Parameters:

 * `string $column_name` Column to check

### <a id='903071dcd41c52b7d4db53035fa08d03'/>PrimaryColumnNames
Returns all columns that belong to the primary key.

Definition: `public function PrimaryColumnNames()`

Returns: `array` All PK columns

### <a id='9af6de1e20c0aee5176e05aeb9d84cc2'/>TypeOf
Gets the type of a column.

Definition: `public function TypeOf($column_name)`

Returns: `string` Type identifier

Parameters:

 * `string $column_name` Column name to get type for