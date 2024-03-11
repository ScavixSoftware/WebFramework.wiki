# Classes in file essentials\/model\/model.class.php

## abstract class <a id='a559b87068921eec05086ce5485e9784'/>Model
This is base class for data objects.	
It provides all the stuff to handle DB access really simple following the	
ActiveRecord paradigm.	
Implements Iterator, Countable and ArrayAccess for ease of use in for and foreach loops.	
Also has methods like all(), like() and so on to access your data the really easy way:	
```
$some_does = MyModelClass::Make()->orAll()->like('firstname','%john%')->equal('lastname','doe');	
foreach( $some_does as $sd ) echo $sd;	
```

**Implements**: [Iterator](https://www.php.net/manual/en/class.iterator.php) [Countable](https://www.php.net/manual/en/class.countable.php) [ArrayAccess](https://www.php.net/manual/en/class.arrayaccess.php)

**Subclasses**: [CommonModel](classes_essentials_model_commonmodel.class#wiki-3542c90e3927dc9b058df8d8543eeea4), [OAuthStorageModel](classes_modules_oauth_oauthstoragemodel.class#wiki-b4a5d5614044bb6c90dc91064a1469c4), [RequestLogEntry](classes_essentials_logging_requestlogentry.class#wiki-d7c18a95478187fe07ed502f952ae9e2), [WdfTaskModel](classes_tasks_wdftaskmodel.class#wiki-98c9fd5f80f7e61f4293046ae1a7747d)

### <a id='a181a603769c1f98ad927e7367c7aa51'/>all
Ensures a valid select query.	
Similar to [Model::noop](classes_essentials_model_model.class#wiki-5483bf26dec486ec0175e2a3ca816a0a) but will not add the `1=1` condition.

Definition: `public function all()`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

### <a id='dcfd11b8e114f6f57f8d5a5f152854a5'/>andAll
Marks that from now on all following conditions will be `AND` combined.	
Note that this is default behaviour!	
```php	
$q1 = MyModel::Make()->andAll()->eq('id',1)->gt('sort',2);	
// as andAll() is default that is the same like this	
$q2 = MyModel::Make()->eq('id',1)->gt('sort',2);	
```

Definition: `public function andAll()`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

### <a id='5ecdf34297e4dd59b7162da58a328ac8'/>andX
Marks that the next X conditions will be `AND` combined.	
```php	
$q1 = MyModel::Make()->orAll()->eq('id',1)->andX(2)->gt('sort',2)->lt('sort',10);	
// SELECT FROM my_model WHERE id=1 OR (sort>2 AND sort<10)	
```

Definition: `public function andX($count)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `int $count` How many following calls shall be AND-combined

### <a id='0abc211e46751e82535948065ff90b57'/>AsArray
Returns all field values a array.

Definition: `public function AsArray($filter)`

Returns: `array` Associative array of fieldname=>value pairs

Parameters:

 * `mixed $filter` List of column names to return (each: if value present)

### <a id='cfc2a485e9945860e704077e4d99ec1f'/>AsDbArgs
Returns an array that may be used in other DB statements.	
The returned array will be associative, the column names as keys will be prepended with ':'.	
Sample usage:	
```php	
$model = new SomeModel();	
$sql = "SELECT * FROM some_table WHERE id=:id";	
DataSource::Get()->ExecuteSql($sql,$model->AsDbArgs('id'));	
```

Definition: `public function AsDbArgs($names)`

Returns: `array` Associative array of fieldname=>value pairs

Parameters:

 * `mixed $names` List of column names to return (each: if value present)

### <a id='3cfc31c067ef679c8601b47fd48428fb'/>AsJson
Returns a JSON representation of this object.	
If fact it is just a shortcut to ```json_encode($this->AsArray($filter))```.

Definition: `public function AsJson($filter)`

Returns: `string`

Parameters:

 * `mixed $filter` List of column names to return (each: if value present)

### <a id='9d7183f16acce70658f686ae7f1a4d20'/>binary
Check if a fields value is binary equal to another value.

Definition: `public function binary($property, $value)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check against

### <a id='6aaeb9dc0b395521e067aa3443fd90b0'/>CastFrom
Typecasts a [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) (sub-)class to another type.	
```php	
$entry = $ds->Query('my_table')->eq('id',1)->current(); // $entry is instance of CommonModel	
$entry = MyTableModel::CastFrom($entry);                // now it is type of MyTableModel	
```

Definition: `public static function CastFrom($model, $allFields=false, $className=false)`

Returns: `static` The typed object

Parameters:

 * `Model $model` Object of (sub-)type [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)

 * `bool $allFields` If true, all data is taken to the result, not only that one that are present in the columns of the type

 * `bool|string $className` Optional classname to allow anonymous calls like [Model::MakeFromData](classes_essentials_model_model.class#wiki-5bc03fd3f9f178853fb4efc8013d5d1e)

### <a id='857af22f119fefbfa24769ed2ad6d5e7'/>contains
**SHORTCUT** [Model::like](classes_essentials_model_model.class#wiki-be1ab1632e4285edc3733b142935c60b)($property,"%$value%")	


### <a id='e2942a04780e223b215eb8b663cf5353'/>count
Returns the amount of results in the current query.

Definition: `public function count()`

Returns: `int` Amount of results

### <a id='1fa24322658be6593b45830a90090633'/>CreateTable
Derivered classes can override this to create their table.

Definition: `protected function CreateTable()`

Returns: `void`

### <a id='43b5c9175984c071f30b873fdce0a000'/>current
**IMPLEMENTS** [Iterator::current](https://www.php.net/manual/en/iterator.current.php)	


### <a id='c969dccc1cbdb1ebc000398977e492aa'/>DataSourceName
**INTERNAL** Returns the name of the assigned [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) (the alias)	


### <a id='f2a6c498fb90ee345d997f888fce3b18'/>Delete
Deletes this model from the database.

Definition: `public function Delete()`

Returns: `bool` true or false

### <a id='7f021a1415b86f2d013b2618fb31ae53'/>end
Ends a condition sub-tree.

Definition: `public function end()`

Returns: `static`

### <a id='268fffc7bcd54e391539edd666525543'/>endsWith
**SHORTCUT** [Model::like](classes_essentials_model_model.class#wiki-be1ab1632e4285edc3733b142935c60b)($property,"%$value")	


### <a id='96af1d8312bdb0df42d7bd716f3854a1'/>EnsureDateTime
Static tool method to ensure $value is of type [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d).

Definition: `public static function EnsureDateTime($value, $convert_now_to_value=false)`

Returns: `mixed` [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d) value or 'now()' if $convert_now_to_value is fale and value is 'now()'

Parameters:

 * `mixed $value` Some value representing a datetime

 * `bool $convert_now_to_value` if true will check if `$value=='now()'` and if so return `new DateTimeEx` instead of `'now()'`

### <a id='2a45a91d039693c9fb96a16030a13c5e'/>enumerate
Enumerates all values from a column of the current result.	
```php	
$emails = MyModel::Make()->lt('id',1000)->enumerate('email',true);	
```

Definition: `public function enumerate($property_or_fieldname, $distinct=true, $key_column_name=false)`

Returns: `array` Array of values

Parameters:

 * `string $property_or_fieldname` Property-/Fieldname

 * `bool $distinct` If true will [array_unique](https://www.php.net/manual/en/function.array-unique.php) the results.

 * `string $key_column_name` If given uses this column as key for an associative resulting array

### <a id='df22f17124884fc51f1ac69d610096ac'/>eq
**SHORTCUT** [Model::equal](classes_essentials_model_model.class#wiki-465289687a70db7aa7217cc240c29f0f)($property,$value,$value_is_sql)	


### <a id='465289687a70db7aa7217cc240c29f0f'/>equal
Check if a field has a value.

Definition: `public function equal($property, $value, $value_is_sql=false)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check for

 * `bool $value_is_sql` if true, $value is treaded as SQL keyword/function/... and will remain unescaped (sample: now())

### <a id='4eccbfd47cd6e7d85be49f3d3c88c22b'/>FieldValues
Returns column values.

Definition: `public function FieldValues($args)`

Returns: `array` plain array of values

Parameters:

 * `mixed $args` Column names

### <a id='4cfa6c981549e990fe2344e4c805405e'/>Find
Selects Models from the database with a partial SQL statement.

Definition: `public function Find($where, $prms)`

Returns: `array` Array of [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) datasets

Parameters:

 * `string $where` WHERE-part of the SQL statement.

 * `array $prms` Arguments used in $where

### <a id='62ca7aeebeaa16f96bf749173a8195d7'/>FullQualifiedFieldName
Creates a full qualified fieldname.	
That is ```tablename`.field_name``

Definition: `public function FullQualifiedFieldName($name)`

Returns: `string` FQ fieldname

Parameters:

 * `string $name` Name to FQ

### <a id='ea066d858befb34c704f33ca29ce1f8e'/>GetChanges
Returns an array of changes.	
The result is an array with column names as keys and each element	
an array of the old an the new value.

Definition: `public function GetChanges()`

Returns: `array` Array containing all changes

### <a id='3a97b6e8cfae9d3e9eea1a2893f9094a'/>GetColumnNames
Returns a list of column names.	
If $changed_only is true will only return names of fields which values have been changed compared to the saved values.	 *

Definition: `public function GetColumnNames($changed_only=false)`

Returns: `array` A list of column names

Parameters:

 * `bool $changed_only` Return only changed columns names

### <a id='0efd3ba0a296976dada139114dd1fa80'/>GetPagingInfo
**SHORTCUT** [ResultSet::GetPagingInfo](classes_essentials_model_resultset.class#wiki-0efd3ba0a296976dada139114dd1fa80)	


### <a id='a13b928fd8f3a25d637b7dc361e463a8'/>GetPrimaryColumns
Returns the names of all primary columns.

Definition: `public function GetPrimaryColumns()`

Returns: `array` List of all columns that belong to the primary key

### <a id='75123a1cfa4419846e9ee39334411ab9'/>GetTableName
Derivered classes must implement this and return the table name they are stored in.

Definition: `public abstract function GetTableName()`

Returns: `string` Table name

### <a id='f36d77b8d2913c3de131c63447ca7c96'/>GetTableSchema
Returns the [TableSchema](classes_essentials_model_tableschema.class#wiki-454811dd62c658e0dcdbf9c3f65d94e5) of this [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784).

Definition: `public function GetTableSchema()`

Returns: [TableSchema](classes_essentials_model_tableschema.class#wiki-454811dd62c658e0dcdbf9c3f65d94e5)

### <a id='6d86bbcbc6646e952e3b0b2829ad6a23'/>greaterThan
Check if a fields value is greater than something.

Definition: `public function greaterThan($property, $value, $value_is_sql=false)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check against

 * `bool $value_is_sql` if true, $value is treaded as SQL keyword/function/... and will fremain unescaped (sample: now())

### <a id='93dc9056aef86f3c7039d0ba4974abc9'/>greaterThanOrEqualTo
Check if a fields value is greater than or equal to something.

Definition: `public function greaterThanOrEqualTo($property, $value)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check against

### <a id='a2adfb5bd89626055a805d8102720c88'/>groupBy
Adds a groupBy statement to the query.

Definition: `public function groupBy($property)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname to group by

### <a id='1bfad22f0925978f310a37440bfdff43'/>gt
**SHORTCUT** [Model::greaterThan](classes_essentials_model_model.class#wiki-6d86bbcbc6646e952e3b0b2829ad6a23)($property, $value)	


### <a id='b37b2584364bc47a5fcadf2da504e0d3'/>gte
**SHORTCUT** [Model::greaterThanOrEqualTo](classes_essentials_model_model.class#wiki-93dc9056aef86f3c7039d0ba4974abc9)($property, $value)	


### <a id='f11e4adeb2fa476f8a3f0f16e3e6f6b3'/>HasChanged
Checks if a column has changed.

Definition: `public function HasChanged($col)`

Returns: `bool` true if changed, else false

Parameters:

 * `string $col` Name of the column to check

### <a id='8c8a967d48820852e5baf0bfe77ebf12'/>HasColumn
Checks if this [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) has a column $name.

Definition: `public function HasColumn($name)`

Returns: `bool` true or false

Parameters:

 * `string $name` Column name to check for

### <a id='51f1f344c102359e0bdd70eb9ae5c847'/>HasValue
Checks if there's a value set for the given column.

Definition: `public function HasValue($name)`

Returns: `bool`

Parameters:

 * `string $name` Column name

### <a id='061c0f607446c5f26244624e0434c72d'/>having
Adds a HAVING statement.

Definition: `public function having($defaultOperator)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $defaultOperator` 'AND' or 'OR'

### <a id='13b5bfe96f3e2fe411c9f66f4a582adf'/>in
Checks if a fields value is one of the $values.

Definition: `public function in($property, $values)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `array $values` Array of values to check against

### <a id='fe751f91653488b32d2d76eb8c538f76'/>isDateInRange
Filters by "the given date is between start & end".

Definition: `public function isDateInRange($startfieldname, $endfieldname, $date=false)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) $this

Parameters:

 * `string $startfieldname` Name of the column containing the start date(-time)

 * `string $endfieldname` Name of the column containing the end date(-time)

 * `mixed $date` The date value to be chacked against

### <a id='b8542c20f1de8c05e30d8f35d6d6bcd2'/>isFuture
**SHORTCUT** [Model::newerThan](classes_essentials_model_model.class#wiki-f86822cce4f087054b9778044aee4742)($property,0,'second')	
Filters by date values in the future

### <a id='771318a7d90a3f8a1d88be5db9ce456c'/>isNull
Checks if a fields value is NULL.

Definition: `public function isNull($property)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

### <a id='09722fe2ef483f3f68c279f9702d895f'/>isPast
**SHORTCUT** [Model::olderThan](classes_essentials_model_model.class#wiki-b9c6d0b90a05f2cd7e36ec3d38916441)($property,0,'second')	


### <a id='72a44aae982abdd6672d5896c64a3c73'/>IsQuery
Returns true is this is a query, false if this represents a datatset

Definition: `public function IsQuery()`

Returns: `bool` true or false

### <a id='a715eb0c19dc4332b6d23abdb65e4d04'/>IsRow
Returns true is this is a dataset, false if this represents a query

Definition: `public function IsRow()`

Returns: `bool` true or false

### <a id='731b886d80d2ea138da54d30f43b2005'/>join
Join two database tables.

Definition: `public function join($direction, $model)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $direction` E.g. 'LEFT', 'RIGHT' or 'FULL'. Also 'LEFT OUTER'.

 * `Model $model` An instance of a Model subclass.

### <a id='3c6e0b8a9c15224a8228b9a98ca1531d'/>key
**IMPLEMENTS** [Iterator::key](https://www.php.net/manual/en/iterator.key.php)	


### <a id='be1ab1632e4285edc3733b142935c60b'/>like
Check if a fields value is LIKE another value.	
See http://www.w3schools.com/sql/sql_like.asp

Definition: `public function like($property, $value, $flipped=false)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check against

 * `bool $flipped` If true, expects the roles of $property and $value switched

### <a id='aa9f73eea60a006820d0f8768bc8a3fc'/>limit
**SHORTCUT** [Model::page](classes_essentials_model_model.class#wiki-71860c77c6745379b0d44304d66b6a13)(0,$limit);	


### <a id='f19dbf2edb3a0bd74b0524d960ff21eb'/>Load
Loads a Model using SQL.	
All field values will be loaded from DB.

Definition: `public function Load($where, $arguments=false)`

Returns: `bool` true if dataset was found, else false

Parameters:

 * `string $where` WHERE-part of the SQL statement.

 * `array|mixed $arguments` Arguments used in $where

### <a id='214c4405f21e8ee843d5c79c77ae4e7d'/>LogDebug
**SHORTCUT** [ResultSet::LogDebug](classes_essentials_model_resultset.class#wiki-214c4405f21e8ee843d5c79c77ae4e7d)	


### <a id='c212ed485e468706c9967c195254d265'/>lowerThan
Check if a fields value is lower than something.

Definition: `public function lowerThan($property, $value)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check against

### <a id='3139933b94e8b09bfa905ff4a4d61a3a'/>lowerThanOrEqualTo
Check if a fields value is lower than or equal to something.

Definition: `public function lowerThanOrEqualTo($property, $value)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check against

### <a id='d91af6958918af87d6a057c1cdf5b225'/>lt
**SHORTCUT** [Model::lowerThan](classes_essentials_model_model.class#wiki-c212ed485e468706c9967c195254d265)($property, $value)	


### <a id='099fc18a9d7ef617eeb705cdf7310b40'/>lte
**SHORTCUT** [Model::lowerThanOrEqualTo](classes_essentials_model_model.class#wiki-3139933b94e8b09bfa905ff4a4d61a3a)($property,$value)	


### <a id='529a05ca6c1263aab080ec4f20754411'/>Make
Static creator method for easy Model instaciation and instant method chaining	
```php	
$new_datasets = MyModelClass::Make()->youngerThan('created',1,'month');	
```
There's also a shortcut syntax to load a dataset automatically, but this will only work if the tables primary key	
constist of only one column:	
```php	
$loaded = MyModelClass::Make(null,2);	
```

Definition: `public static function Make($datasource=null, $pk_value=false)`

Returns: `static` Returns the created model or null, if nothing can be found for a specified $pk_value

Parameters:

 * `DataSource $datasource` [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) to bind to, defaults to [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)::$DefaultDatasource

 * `mixed $pk_value` Primary key value

### <a id='5bc03fd3f9f178853fb4efc8013d5d1e'/>MakeFromData
Creates a typed [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) object from array-based data.	
You may optionally add a datasource.	
```php	
function make_new_contact(array $data)	
{	
ContactModel::MakeFromData($data)->Save();	
}	
```

Definition: `public static function MakeFromData($data, $datasource=null, $allFields=false, $className=false)`

Returns: `static` The newly created typed [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)

Parameters:

 * `array $data` Associative array with data

 * `DataSource $datasource` Optional datasource to assign to the created [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)

 * `bool $allFields` If true, all data is taken to the result, not only that one that are present in the columns of the type

 * `bool $className` Optional classname to allow anonymous calls like [Model::MakeFromData](classes_essentials_model_model.class#wiki-5bc03fd3f9f178853fb4efc8013d5d1e)

### <a id='bc68613fd1fb63c55cd63311464adfbf'/>neq
**SHORTCUT** [Model::notEqual](classes_essentials_model_model.class#wiki-80bfff5241ffe1f0c9eb31d4e01a3581)($property,$value)	


### <a id='0f21c4749270bffc160866782e32474c'/>neqBinary
Check if a fields value is binary NOT equal to another value.

Definition: `public function neqBinary($property, $value)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check against

### <a id='f86822cce4f087054b9778044aee4742'/>newerThan
Condition: column $property must be datetime and it's value newer than given interval	
See [DateTimeEx::youngerThan](classes_base_datetimeex.class#wiki-e2d4b33fb502e06299390d8146558d7f)

Definition: `public function newerThan($property, $value, $interval)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Properpy-/Fieldname

 * `int $value` Offset value

 * `string $interval` Unit

### <a id='d0cab90d8d20d57e2f2b9be52f7dd25d'/>next
**IMPLEMENTS** [Iterator::next](https://www.php.net/manual/en/iterator.next.php)	


### <a id='5483bf26dec486ec0175e2a3ca816a0a'/>noop
This is just a 'no operation' method.	
You may use to ensure there's a valid query built by adding `1=1` to the conditions	
```php	
$q = MyModel::Make()->noop();	
$m1 = $q->eq('id',1)->current();	
$m2 = $q->eq('id',2)->current();	
```

Definition: `public function noop()`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

### <a id='2f9808abd6e77830c77c4ee645f63298'/>notBinary
Check if a field has NOT a BINARY value.

Definition: `public function notBinary($property, $value)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check for

### <a id='80bfff5241ffe1f0c9eb31d4e01a3581'/>notEqual
Check if a field has NOT a value.

Definition: `public function notEqual($property, $value)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check for

### <a id='f3b45b74588c59c7ffc26692135ae58c'/>notIn
Checks if a fields value is NOT one of the $values.

Definition: `public function notIn($property, $values)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `array $values` Array of values to check against

### <a id='78a62b57a46b05718f1fc38e9be60223'/>notNull
Checks if a fields value is NOT NULL.

Definition: `public function notNull($property)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

### <a id='f35e4ea2b27bed80c675b685f609bd49'/>offsetExists
**IMPLEMENTS** [ArrayAccess::offsetExists](https://www.php.net/manual/en/arrayaccess.offsetexists.php)	


### <a id='8be5df56c5973c592537c8cbad88dbd1'/>offsetGet
**IMPLEMENTS** [ArrayAccess::offsetGet](https://www.php.net/manual/en/arrayaccess.offsetget.php)	


### <a id='375852330937ef864eb9094b035cc38d'/>offsetSet
**IMPLEMENTS** [ArrayAccess::offsetSet](https://www.php.net/manual/en/arrayaccess.offsetset.php)	


### <a id='953a5899650dbe1ec17e60caea723dd8'/>offsetUnset
**IMPLEMENTS** [ArrayAccess::offsetUnset](https://www.php.net/manual/en/arrayaccess.offsetunset.php)	


### <a id='b9c6d0b90a05f2cd7e36ec3d38916441'/>olderThan
Condition: column $property must be datetime and it's value older than given interval	
See [DateTimeEx::olderThan](classes_base_datetimeex.class#wiki-b9c6d0b90a05f2cd7e36ec3d38916441)

Definition: `public function olderThan($property, $value, $interval)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Properpy-/Fieldname

 * `int $value` Offset value

 * `string $interval` Unit

### <a id='3f902c3ad085b00eb57cf1cad6f8c848'/>orAll
Marks that from now on all following conditions will be `OR` combined.	
```php	
$q = MyModel::Make()->orAll()->eq('id',1)->eq('id',2);	
```

Definition: `public function orAll()`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

### <a id='4294376261299ba2cafafdb77ca4deeb'/>orderBy
Adds a orderBy statement to the query.

Definition: `public function orderBy($property, $direction, $checkfieldname=true)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname to order by

 * `string $direction` 'ASC' or 'DESC'

 * `bool $checkfieldname` Check the fieldname or not (true|false)

### <a id='e4ddf076a3d98a94972283ce0a52faac'/>orX
Marks that the next X conditions will be `OR` combined.	
```php	
$q1 = MyModel::Make()->orX(2)->eq('id',1)->andX(2)->gt('sort',2)->lt('sort',10);	
// SELECT FROM my_model WHERE id=1 OR (sort>2 AND sort<10)	
```

Definition: `public function orX($count)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `int $count` How many following calls shall be OR-combined

### <a id='15773549ac72a773120e125f74b04393'/>ot
**SHORTCUT** [Model::olderThan](classes_essentials_model_model.class#wiki-b9c6d0b90a05f2cd7e36ec3d38916441)($property, $value, $interval)	


### <a id='71860c77c6745379b0d44304d66b6a13'/>page
Adds paging to the query.

Definition: `public function page($offset, $items)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `int $offset` Zero-based offset

 * `int $items` Maximum items to return

### <a id='5075140835d0bc504791c76b04c33d2b'/>process
Calls a callback function for each result dataset.	
Callback function will receive each row as [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) object and must return the (eventually changed) [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) object.	
Note that this method will not clone the result, but return the object itself!

Definition: `public function process($callback)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) Returns `$this`

Parameters:

 * `mixed $callback` Anonymous callback function

### <a id='66c1b4c7f3dc385b68a9fa903ccd016d'/>Query
Queries the database for [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)s but using an SQL statement.	
Use this if you do not like the QueryBuilder or if you have really complicated queries.

Definition: `public static function Query($sql, $args, $datasource=null)`

Returns: `static` The result set

Parameters:

 * `string $sql` Statement

 * `array $args` Arguments

 * `DataSource $datasource` Use this datasource

### <a id='53e61336bb49ec978968786b07dea50b'/>results
Returns an array containing all results.	
In fact you may use the [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) itself in foreach loops or stuff, but sometimes	
it is better to get a plain array. For example if you need to test with [is_array](https://www.php.net/manual/en/function.is-array.php).

Definition: `public function results()`

Returns: `array` Array of results (may be empty)

### <a id='1015307c21fadb78521ae845ea7074f7'/>rewind
**IMPLEMENTS** [Iterator::rewind](https://www.php.net/manual/en/iterator.rewind.php)	


### <a id='6257a56b75834838bd31114166828edb'/>rlike
Check if a fields value is RLIKE another value.	
MySQL specific: see http://dev.mysql.com/doc/refman/5.1/en/regexp.html

Definition: `public function rlike($property, $value, $flipped=false)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $property` Property-/Fieldname

 * `mixed $value` Value to check against

 * `bool $flipped` If true switches the roles of $property and $value

### <a id='cc3021f05ef05afc5762f5607222975a'/>SanitizeValues
**DEPRECATED** (2022/07) This uses a non existant function, so atm does nothing	
Uses <system_sanitize_parameters> to sanitze all field values.

### <a id='c9cc8cce247e49bae79f15173ce97354'/>Save
Saves this model to the database.	
New datasets will be inserted, loaded ones will be updated automatically.	
If $columns_to_update is given only those columns will be stored. This may be useful to avoid DB conflicts in multithread scenarios.

Definition: `public function Save($columns_to_update=false, $changed=null)`

Returns: `bool` In fact always true, WdfDbException will be thrown in error case

Parameters:

 * `array $columns_to_update` (Optional) If given only these fields will be updated. If not Model tries to detect changed columns automatically.

 * `array $changed` (Optional) Save will fill this array with all changes in the form ['name'=>['old','new'],...]

### <a id='a27a6549ade38cc036f7b8c58a840510'/>scalar
Returns a single value from the first result object in the query.	
```php	
$name = $ds->Query('sometable')->eq('id')->scalar('name');	
```

Definition: `public function scalar($property, $default=null)`

Returns: `mixed` The value of $default

Parameters:

 * `array|string $property` Property name

 * `mixed $default` Default if nothing was found

### <a id='e0626222614bdee31951d84c64e5e9ff'/>Select
**SHORTCUT** [Model::Make](classes_essentials_model_model.class#wiki-529a05ca6c1263aab080ec4f20754411)($datasource)	


### <a id='644c45fc2b003bf415a3fb655412508d'/>shuffle
Like [Model::orderBy](classes_essentials_model_model.class#wiki-4294376261299ba2cafafdb77ca4deeb) but adds 'ORDER BY rand()'.

Definition: `public function shuffle()`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

### <a id='ac5c74b64b4b8352ef2f181affb5ac2a'/>sql
Adds a raw SQL part to the statement.

Definition: `public function sql($sql_statement_part, $args)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `string $sql_statement_part` The raw SQL code

 * `array $args` The arguments of the raw SQL query part

### <a id='a2d3455b6cf08fefb63f76bed85ce7a7'/>startsWith
**SHORTCUT** [Model::like](classes_essentials_model_model.class#wiki-be1ab1632e4285edc3733b142935c60b)($property,"$value%")	


### <a id='8a5bf3695a31d2da46734641ae952f26'/>TryGetClassFromTablename
Tries to find a model by its table name.	
ATM this is crap. We'll need some kind of database schema description	
to be able to map models to tables and on the same time ensure table structure.	
That way we will get real Code-First ORM.

Definition: `public static function TryGetClassFromTablename($tablename, $ds=null)`

Returns: `string` The [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) classname if found, an empty string otherwise.

Parameters:

 * `string $tablename` The name of the table

 * `DataSource $ds` Optional datasource to use.

### <a id='1bd0737c2020a17b96068565fee85593'/>TypedValue
**INTERNAL** Wrapper around private method to allow overriding without breaking internal functionality	


### <a id='9af6de1e20c0aee5176e05aeb9d84cc2'/>TypeOf
**INTERNAL** Wrapper around private method to allow overriding without breaking internal functionality	


### <a id='06933067aafd48425d67bcb01bba5cb6'/>Update
Passes all given arguments as column names to the Save method.	
Use it like this: `$model->Update('age','last_action');`	
when you want to ensure that only these columns are written.	
See [Model::Save](classes_essentials_model_model.class#wiki-c9cc8cce247e49bae79f15173ce97354)() for more information.

Definition: `public function Update($args)`

Returns: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) `clone $this`

Parameters:

 * `mixed $args` The columns names to save

### <a id='9f7d0ee82b6a6ca7ddeae841f3253059'/>valid
**IMPLEMENTS** [Iterator::valid](https://www.php.net/manual/en/iterator.valid.php)	


### <a id='e2d4b33fb502e06299390d8146558d7f'/>youngerThan
**SHORTCUT** [Model::newerThan](classes_essentials_model_model.class#wiki-f86822cce4f087054b9778044aee4742)($property, $value, $interval)	


### <a id='fa0ed5b5c600145bdd9a299952b99651'/>yt
**SHORTCUT** [Model::newerThan](classes_essentials_model_model.class#wiki-f86822cce4f087054b9778044aee4742)($property, $value, $interval)	


### <a id='adcd3557392e908f126e8a7d22383259'/>__log_dynamic_property_access


Definition: `protected function __log_dynamic_property_access($name)`

Returns: NOT DOCUMENTED

Parameters:

 * `$name` NOT DOCUMENTED