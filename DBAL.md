
The database abstraction layer follows a simple DB-first pattern.    
It is in fact a ORM with a high level API, that allows you to query most data in a one-liner
or at least create 'typed' Queries that result in Object lists.    

Basic classes
-------------
There are some basic classes you found be familiar with:
* [DataSource](classes_essentials_model_datasource.class) provides database access
* [Model](classes_essentials_model_model.class) is the base class for all models
* [CommonModel](classes_essentials_model_commonmodel.class) is an anonymous model class
* [ResultSet](classes_essentials_model_resultset.class) wraps a query result

The DBAL will create properties according to the table definitions found in the database.    
This can be as simple as this:
```php
$data = DataSource::Get()->Query('mytable')->like('name','%peter%');
foreach( $data as $entry )
{
	// do something
	echo "{$data->id}: {$data->name}\n";
}
```
In this sample the DBAL will create a [ResultSet](classes_essentials_model_resultset.class) ($data) containing objects of type
[CommonModel](classes_essentials_model_commonmodel.class), each with properties for each table column.    

You will of course want to create your own classes with some business logic inside.
This is done by extending the [Model](classes_essentials_model_model.class) class:
```php
class MyData extends Model
{
	function GetTablename(){ return 'mytable'; }

	function CanBeRemoved()
	{
		return random_int(0,100)<50;
	}
}
```
Note that there's no need of defining the columns. Those are added to objects of type MyData when they are queried from the database. Just go ahead and use it:
```php
// dump all mydata assigned to account_id=1 created in the last 24 hours:
foreach( MyData::Make()->eq('account_id',1)->youngerThan('created',24,'hour') as $md )
{
	log_debug("MyData [{$md->id}]",$md->AsArray());
	if( $md->CanBeRemoved() )
		$md->Delete();
}
```
