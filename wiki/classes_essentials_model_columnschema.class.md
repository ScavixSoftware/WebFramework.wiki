# Classes in file essentials\/model\/columnschema.class.php

##  class <a id='7c26ea75dadefe80bd3e32016891bd62'/>ColumnSchema
Schema of a database column	
Will be created from the DB and used to automatically detect columns and their types.

### <a id='b6ec859cd7fe0367fc4488481b3e8854'/>HasDefault
Checks if this column has a default value.

Definition: `public function HasDefault()`

Returns: `bool`

### <a id='c97e3c962736752ff43408f8040c1291'/>IsNullAllowed
Checks if NULL is allowed for this column.

Definition: `public function IsNullAllowed()`

Returns: `bool`

### <a id='82783f2fdb333acb10c7b3bab215fec5'/>IsPrimary
Checks if this column belongs to the primary key	
In fact just `return $this->Key == "PRIMARY";`

Definition: `public function IsPrimary()`

Returns: `bool` true or false