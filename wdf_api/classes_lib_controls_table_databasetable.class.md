# Classes in file lib\/controls\/table\/databasetable.class.php

##  class <a id='adfab757d8335e0aaa13ea2730b3e8e8'/>DatabaseTable
Allows to easily integrate database tables into UI.

**Namespace**: [ScavixWDF\Controls\Table](namespacetree#wiki-2f2870a08f5e5a9621415c3c41112991)

**Implements**: [ICallable](classes_system_objects#wiki-a59c0e8d365935597ef13eb1938e05e6)

**Extends**: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [uiDatabaseTable](classes_lib_jquery-ui_uidatabasetable.class#wiki-4dff77ecae50099f45517454c4450d54)

### <a id='2c2d7b52994075393477f0bbcae0597d'/>AddFooter
Default AddFooter method	
Creates a table footer with the given keys as text.	
Uses [Table::Footer](classes_lib_controls_table_table.class#wiki-ded40f2a77c30efc6062db0cbd857746)() internally

Definition: `public function AddFooter($keys)`

Returns: `void`

Parameters:

 * `array $keys` Array of columns this [DatabaseTable](classes_lib_controls_table_databasetable.class#wiki-adfab757d8335e0aaa13ea2730b3e8e8) contains

### <a id='9302928fb093d24ef798b299825e5025'/>AddHeader
Default AddHeader method	
Creates a table header with the given keys as text.	
Uses [Table::Header](classes_lib_controls_table_table.class#wiki-bf50d5e661106d0abe925af3c2e6f7e7)() internally

Definition: `public function AddHeader($keys)`

Returns: `void`

Parameters:

 * `array $keys` Array of columns this [DatabaseTable](classes_lib_controls_table_databasetable.class#wiki-adfab757d8335e0aaa13ea2730b3e8e8) contains

### <a id='95f25db5d9d7374993130515d3235d18'/>AddPager
**OVERRIDE** [Table::AddPager](classes_lib_controls_table_table.class#wiki-95f25db5d9d7374993130515d3235d18) and hides $total_items argument	


### <a id='e6f2581443e044355bc2066a224f7b6f'/>AddRow
Default AddRow method	
This will be called for each row to add (from the execution routines).	
If you override this in derivered classes you can easily react on that.	
Uses [Table::NewRow](classes_lib_controls_table_table.class#wiki-db20f8b8a9d1f572071bc0d83800b51a)() internally

Definition: `public function AddRow($data)`

Returns: `void`

Parameters:

 * `array $data` Row as assaciative array

### <a id='ecdc2cc2c5e49f2b18fa008b5c9b7463'/>AssignOnAddFooter
Allows to assign your own handler to the AddFooter function	
Sometimes you do not want to inherit from this, but create a table and assign the handlers	
to another object.

Definition: `public function AssignOnAddFooter($handler, $function)`

Returns: [DatabaseTable](classes_lib_controls_table_databasetable.class#wiki-adfab757d8335e0aaa13ea2730b3e8e8) `$this`

Parameters:

 * `object $handler` Object containing the handler method

 * `string $function` Name of the handler method

### <a id='ab15e3dc8ede1afb90d00f8655592c93'/>AssignOnAddHeader
Allows to assign your own handler to the AddHeader function	
Sometimes you do not want to inherit from this, but create a table and assign the handlers	
to another object.

Definition: `public function AssignOnAddHeader($handler, $function)`

Returns: [DatabaseTable](classes_lib_controls_table_databasetable.class#wiki-adfab757d8335e0aaa13ea2730b3e8e8) `$this`

Parameters:

 * `object $handler` Object containing the handler method

 * `string $function` Name of the handler method

### <a id='6b3eab73f733d4e0054e975372b30c74'/>AssignOnAddRow
Allows to assign your own handler to the AddRow function	
Sometimes you do not want to inherit from this, but create a table and assign the handlers	
to another object.

Definition: `public function AssignOnAddRow($handler, $function)`

Returns: [DatabaseTable](classes_lib_controls_table_databasetable.class#wiki-adfab757d8335e0aaa13ea2730b3e8e8) `$this`

Parameters:

 * `object $handler` Object containing the handler method

 * `string $function` Name of the handler method

### <a id='dc30bc0c7914db5918da4263fce93ad2'/>Clear
**OVERRIDE** [Table::Clear](classes_lib_controls_table_table.class#wiki-dc30bc0c7914db5918da4263fce93ad2)	


### <a id='0095a9fa74d1713e43e370a7d7846224'/>Export
**INTERNAL** Currently untested, so marked **internal**	


### <a id='52600e5be768512cc215866649a5eee8'/>GetData
**INTERNAL** Builds the SQL query and executed it	


### <a id='77f76b64b1c4a5cc339f806eff8c0322'/>GetSQL
Returns the SQL statement used in this table.

Definition: `public final function GetSQL()`

Returns: `string` The SQL statement

### <a id='4c4fe83394d9fbfddc9006ebb8716f2d'/>LogIfSlow
Write a log information if querying was slow.

Definition: `public function LogIfSlow($min_ms)`

Returns: `$this`

Parameters:

 * `int $min_ms` Minimum milliseconds that must be reached to really write info to log

### <a id='02756e57041e41de2f173046c0b95c45'/>OverrideExecuteSql
Allows to override the default execute method	
This will allow you to integrate your own execution handler

Definition: `public function OverrideExecuteSql($handler, $function)`

Returns: `void`

Parameters:

 * `object $handler` Object containing the handler method

 * `string $function` Name of handler method

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** Calls [DatabaseTable::GetData](classes_lib_controls_table_databasetable.class#wiki-52600e5be768512cc215866649a5eee8)() and loops thru the [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c) creating the table content before calling [Table::PreRender](classes_lib_controls_table_table.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($datasource, $datatype=false, $datatable=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `DataSource $datasource` DataSource to use

 * `string $datatype` Datatype to be rendered

 * `string $datatable` Data tyble to be rendered