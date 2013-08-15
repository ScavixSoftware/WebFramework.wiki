# Classes in file lib/google/googlevisualization.class.php

## abstract class <a id='8e0b76eaf181bf93240896711abf859b'/>GoogleVisualization
Base class for google visualization controls.

**Namespace**: [ScavixWDF\Google](namespacetree#wiki-16b8a3fc30ccafe840ac79ecaa37d393)

**Implements**: [ICallable](classes_system_objects#wiki-a59c0e8d365935597ef13eb1938e05e6)

**Extends**: [GoogleControl](classes_lib_google_googlecontrol.class#wiki-fb737e17205e2271e777caea0f597892) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [gvAreaChart](classes_lib_google_gvareachart.class#wiki-7e9a4d5e122632276647ba33886f255e), [gvBarChart](classes_lib_google_gvbarchart.class#wiki-b629ed600e75d858273484427434a00b), [gvColumnChart](classes_lib_google_gvcolumnchart.class#wiki-bdce5979d2eb9a129131167b512cf97a), [gvGeoChart](classes_lib_google_gvgeochart.class#wiki-7adf4d433c738d256b8a17a2b993edcd), [gvPieChart](classes_lib_google_gvpiechart.class#wiki-a9dd5a7c9c5893bbac294cf74f78ce34), [gvTable](classes_lib_google_gvtable.class#wiki-6d17a3c60aba3ff427eb1a1fb8f2b5bf)

### <a id='dcd7b0024c6600282fcf4411571e6bf9'/>addDataRow
Adds a data row.	
If you did not yet specify a header this row will be used as it.	
Calling this will set this into inline mdoe thus removing all database related settings ([GoogleVisualization::setDbQuery](classes_lib_google_googlevisualization.class#wiki-bb0af2f724c06c39ea802255a2a63e8b)).

Definition: `public function addDataRow()`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

### <a id='8c759ddb195ed5c5937c11b3ab1729a4'/>EntityFromTable
Creates a google query entity from a database table.	
See https://developers.google.com/chart/interactive/docs/reference#queryobjects

Definition: `public function EntityFromTable($table_name, $alias=false)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `string $table_name` Table name

 * `string $alias` Alias name this can be referenced as

### <a id='529a05ca6c1263aab080ec4f20754411'/>Make
Static creator function.

Definition: `public static function Make($title=false)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) Created control

Parameters:

 * `string $title` Title string

### <a id='4d29ea5f748c4cfda37434ce76a5e788'/>opt
Sets an option.	
Valid options vary for the different visualizations.

Definition: `public function opt($name, $value=null)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `string $name` Option name

 * `mixed $value` OPtion value

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [GoogleControl::PreRender](classes_lib_google_googlecontrol.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='66c1b4c7f3dc385b68a9fa903ccd016d'/>Query
**INTERNAL** AJAX callback for google queries. See https://developers.google.com/chart/interactive/docs/reference#queryobjects	


### <a id='25f824eb095266597fadb1149cfc82ff'/>setDataHeader
Sets the data header.	
Calling this will set this into inline mdoe thus removing all database related settings ([GoogleVisualization::setDbQuery](classes_lib_google_googlevisualization.class#wiki-bb0af2f724c06c39ea802255a2a63e8b)).

Definition: `public function setDataHeader()`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

### <a id='95166edba21d736a74e28bcba51a138b'/>setDataRows
Sets all data rows.	
If you did not yet specify a header first row will be used as it.	
Calling this will set this into inline mdoe thus removing all database related settings ([GoogleVisualization::setDbQuery](classes_lib_google_googlevisualization.class#wiki-bb0af2f724c06c39ea802255a2a63e8b)).

Definition: `public function setDataRows($rows)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `array $rows` Two-dimensional array containing all the rows data

### <a id='bb0af2f724c06c39ea802255a2a63e8b'/>setDbQuery
Sets up a google query from a database table.	
See https://developers.google.com/chart/interactive/docs/reference#queryobjects	
Calling this will set the [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) in database mode thus clearing all inline data set with	
[GoogleVisualization::setDataHeader](classes_lib_google_googlevisualization.class#wiki-25f824eb095266597fadb1149cfc82ff) and [GoogleVisualization::addDataRow](classes_lib_google_googlevisualization.class#wiki-dcd7b0024c6600282fcf4411571e6bf9)

Definition: `public function setDbQuery($table_name, $query)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `string $table_name` Table name

 * `mixed $query` The [goolge query](https://google-developers.appspot.com/chart/interactive/docs/querylanguage)

### <a id='8840bcb1a79ec28dc964ac0182acf57f'/>setSize
**SHORTCUT** [GoogleVisualization::opt](classes_lib_google_googlevisualization.class#wiki-4d29ea5f748c4cfda37434ce76a5e788)('width',$width)-&gt;[GoogleVisualization::opt](classes_lib_google_googlevisualization.class#wiki-4d29ea5f748c4cfda37434ce76a5e788)('height',$height)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($type=false, $options, $query=false, $ds=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $type` Type of google visualization

 * `array $options` Options. Depends on $type

 * `string $query` A valid google query string. See [queryobjects](https://developers.google.com/chart/interactive/docs/reference#queryobjects)

 * `DataSource $ds` DataSource to use, will fall back to GoogleVisualization::$DefaultDatasource or (if that is not set) to [model_datasource](functions_essentials_model#wiki-e8e93e7b3748e2b795ecccac10801221)('internal')