# Classes in file essentials\/model\/commonmodel.class.php

##  class <a id='3542c90e3927dc9b058df8d8543eeea4'/>CommonModel
Wrapper for anonymous chained database queries	
Sometimes you will be too lazy to create a model class for each of your database tables.	
Or perhaps there are some cross-tables that is not needed for, but you need to query them.	
So this is for you:	
```php	
$dataSource->Query('my_db_table')->all();	
```
Will create a CommonModel and let you perform all chaining methods on it as if it was a real typed model.

**Namespace**: [ScavixWDF\Model](namespacetree#wiki-94cebf04e02aa08c1ab26d403426b59d)

**Extends**: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)

### <a id='920f4a0c5c8b9a0747380cf7c7f0b3c5'/>Convert
Converts this instance to another Type.	
Can be called for single objects or for complete resultsets.

Definition: `public function Convert($className)`

Returns: `Model|array` The converted object/result array

Parameters:

 * `string $className` Name of class to be used

### <a id='75123a1cfa4419846e9ee39334411ab9'/>GetTableName
Returns the table name	
In CommonModel this is what you wanted to query.

Definition: `public function GetTableName()`

Returns: `string` Table name