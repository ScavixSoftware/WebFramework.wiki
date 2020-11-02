
DBAL
====
The database abstraction layer follows a simple DB-first pattern.    
It is in fact a ORM with a high level API, that allows you to query most data in a one-liner
or at least create 'typed' Queries that result in Object lists.    

Basic classes
-------------
There are two basic classes you found be familiar with:
* [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) provides database access
* [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784) is the base class for all models
* [CommonModel](classes_essentials_model_commonmodel.class#wiki-3542c90e3927dc9b058df8d8543eeea4) is an anonymous model class

The DBAL will create properties according to the table definitions found in the database.    
This can be as simple as this:
```
$data = DataSource::Get()->Query('mytable')->like('name','%peter%');
foreach( $data as $entry )
{
	// do something
	echo "{$data->id}: {$data->name}\n";
}
```
In this sample the DBAL will create a ResultSet ($data) containing objects of type CommonModel, each with properties
for each table column.