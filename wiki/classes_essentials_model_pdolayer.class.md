# Classes in file essentials\/model\/pdolayer.class.php

##  class <a id='88530aadec8632b1c6fd220d3390541c'/>PdoLayer
Just the original slightly extended	
We need some more functionalities, so extending PDO and using this when connecting to DB in [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106).

**Namespace**: [ScavixWDF\Model](namespacetree#wiki-94cebf04e02aa08c1ab26d403426b59d)

**Extends**: [PDO](https://www.php.net/manual/en/class.pdo.php)

### <a id='0ee63ccea22773b7b711a299adc32792'/>prepare
Overrides parent to perform preparations	
For historical reasons we had some weird argument placeholders in various SQL queries.	
This is central point to replace them. Additionally polls drivers PreprocessSql method before	
passing flow to parents method.	
See [PDO::prepare](https://www.php.net/manual/en/pdo.prepare.php)

Definition: `public function prepare(string $statement, $driver_options)`

Returns: `mixed` PDOStatement (in our case ResultSet) or false

Parameters:

 * `string $statement` This must be a valid SQL statement for the target database server

 * `array $driver_options` This array holds one or more key=>value pairs to set attribute values for the PDOStatement object that this method returns