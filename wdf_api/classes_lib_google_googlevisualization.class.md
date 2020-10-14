# Classes in file lib\/google\/googlevisualization.class.php

## abstract class <a id='8e0b76eaf181bf93240896711abf859b'/>GoogleVisualization
Base class for google visualization controls.

**Namespace**: [ScavixWDF\Google](namespacetree#wiki-16b8a3fc30ccafe840ac79ecaa37d393)

**Implements**: [ICallable](classes_system_objects#wiki-a59c0e8d365935597ef13eb1938e05e6)

**Extends**: [GoogleControl](classes_lib_google_googlecontrol.class#wiki-fb737e17205e2271e777caea0f597892) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [gvAreaChart](classes_lib_google_gvareachart.class#wiki-7e9a4d5e122632276647ba33886f255e), [gvBarChart](classes_lib_google_gvbarchart.class#wiki-b629ed600e75d858273484427434a00b), [gvColumnChart](classes_lib_google_gvcolumnchart.class#wiki-bdce5979d2eb9a129131167b512cf97a), [gvGauge](classes_lib_google_gvgauge.class#wiki-cd80209d385802a868ca18eb11765df4), [gvGeoChart](classes_lib_google_gvgeochart.class#wiki-7adf4d433c738d256b8a17a2b993edcd), [gvLineChart](classes_lib_google_gvlinechart.class#wiki-9ac521df18260e485e791f76c3749fec), [gvOrgChart](classes_lib_google_gvorgchart.class#wiki-54f51050e80f6f33884274a19771fa39), [gvPieChart](classes_lib_google_gvpiechart.class#wiki-a9dd5a7c9c5893bbac294cf74f78ce34), [gvSteppedAreaChart](classes_lib_google_gvsteppedareachart.class#wiki-5301acf6b1b56c4dd50de85c54886352), [gvTable](classes_lib_google_gvtable.class#wiki-6d17a3c60aba3ff427eb1a1fb8f2b5bf), [gvWordTree](classes_lib_google_gvwordtree.class#wiki-2ca265b52df1d05b4046e93117b06dea)

### <a id='f4e0b04051ab0453e9e18d0bde082fd9'/>addColumn
Manually adds a column specification to the visualization.

Definition: `public function addColumn($name, $label=false, $type=false, $style=false)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `string $name` Column name

 * `string $label` Column label

 * `string $type` Type of values

 * `string $style` Style of values

### <a id='cc27dab993abe53ff88244ed90aac5d8'/>addColumnRole
Adds a role to the last added column.	
A role consists of a name and a callback that will be polled for each column in each data row.	
The callback must return the value for the column role.	
Note that this is only implementend for role 'annotation'.	
	
See https://developers.google.com/chart/interactive/docs/roles

Definition: `public function addColumnRole($role, $callback=false)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `string $role` Role specifier

 * `Closure $callback` Callback function

### <a id='dcd7b0024c6600282fcf4411571e6bf9'/>addDataRow
Adds a data row.	
If you did not yet specify a header this row will be used as it.	
Calling this will set this into inline mdoe thus removing all database related settings ([GoogleVisualization::setDbQuery](classes_lib_google_googlevisualization.class#wiki-bb0af2f724c06c39ea802255a2a63e8b)).

Definition: `public function addDataRow()`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

### <a id='33ba48de8a103023d865e6ed5f47b67b'/>addRowCallback
Adds a callback method that will be called for each added data row.

Definition: `public function addRowCallback($callback)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `Closure $callback` Method to be called

### <a id='8c759ddb195ed5c5937c11b3ab1729a4'/>EntityFromTable
Creates a google query entity from a database table.	
See https://developers.google.com/chart/interactive/docs/reference#queryobjects

Definition: `public function EntityFromTable($table_name, $alias=false)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `string $table_name` Table name

 * `string $alias` Alias name this can be referenced as

### <a id='799d28f86c1331ded46c1ee2d7600b19'/>linkSelect
Interconnects two visualizations 'select' events.

Definition: `public function linkSelect($other_vis)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `GoogleVisualization $other_vis` The other visualization

### <a id='529a05ca6c1263aab080ec4f20754411'/>Make
Static creator function.

Definition: `public static function Make($title=false)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) Created control

Parameters:

 * `string $title` Title string

### <a id='0f1eff1a854a1f483908d791cbf8e4b8'/>makeContinousDateAxis
Ensures a continous axis of type Date.

Definition: `public function makeContinousDateAxis($format)`

Returns: `$this`

Parameters:

 * `string $format` Optional format

### <a id='ffb2ea71ede850ec36f566594e1f5341'/>makeContinousIntAxis
Ensures a continous axis of type Integer.

Definition: `public function makeContinousIntAxis()`

Returns: `$this`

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

### <a id='6d3d7961f1958e09b847cc35e5aca535'/>setDataSource
Sets the [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) to be used

Definition: `public function setDataSource($datasource)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `mixed $datasource` Optional [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) to use. This may also be the name of the [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) to use as `string`.

### <a id='bb0af2f724c06c39ea802255a2a63e8b'/>setDbQuery
Sets up a google query from a database table.	
See https://developers.google.com/chart/interactive/docs/reference#queryobjects	
Calling this will set the [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) in database mode thus clearing all inline data set with	
[GoogleVisualization::setDataHeader](classes_lib_google_googlevisualization.class#wiki-25f824eb095266597fadb1149cfc82ff) and [GoogleVisualization::addDataRow](classes_lib_google_googlevisualization.class#wiki-dcd7b0024c6600282fcf4411571e6bf9)

Definition: `public function setDbQuery($table_name, $query, $datasource=false)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `string $table_name` Table name

 * `mixed $query` The [goolge query](https://google-developers.appspot.com/chart/interactive/docs/querylanguage)

 * `DataSource $datasource` Optional [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) to use. This may also be the name of the [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) to use as `string`.

### <a id='84f644e53ba025cd63dd1d40c7dedee2'/>setMultiSeriesResultSet
Sets up a [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c) as source of multiple data series.

Definition: `public function setMultiSeriesResultSet($rs, $xAxisCol, $newColSpecifier, $newColValue, $newcolformat)`

Returns: `$this`

Parameters:

 * `ResultSet $rs` The resultset containing the series data

 * `string $xAxisCol` Name of column containing the xAxis data

 * `string $newColSpecifier` Name of column containing the series identifiers

 * `string $newColValue` Name of column containing the real series data

 * `string $newcolformat` Optional format of the data values

### <a id='523c5f89e563273cfbcc86fcb1a3b2ec'/>setResultSet
Adds a [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c) as data for this visualization.	
The set may contain any column but it must contain all columns defined	
thru [GoogleVisualization::addColumn](classes_lib_google_googlevisualization.class#wiki-f4e0b04051ab0453e9e18d0bde082fd9) or [GoogleVisualization::addColumnRole](classes_lib_google_googlevisualization.class#wiki-cc27dab993abe53ff88244ed90aac5d8).

Definition: `public function setResultSet($rs)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `type $rs` [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c) with data.

### <a id='8840bcb1a79ec28dc964ac0182acf57f'/>setSize
**SHORTCUT** [GoogleVisualization::opt](classes_lib_google_googlevisualization.class#wiki-4d29ea5f748c4cfda37434ce76a5e788)('width',$width)-&gt;[GoogleVisualization::opt](classes_lib_google_googlevisualization.class#wiki-4d29ea5f748c4cfda37434ce76a5e788)('height',$height)	


### <a id='41cbcefd01e763bd73b74179e9b223ef'/>setSqlQuery
Sets up an SQL query (optionally with arguments) as data for this visualization.

Definition: `public function setSqlQuery($sql, $args, $datasource=false)`

Returns: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) `$this`

Parameters:

 * `string $sql` The SQL statement

 * `array $args` Optional arguments

 * `mixed $datasource` Optional [DataSource](classes_essentials_model_datasource.class#wiki-54deb50017902b27c72b4f5361249106) to be used

### <a id='51e19f59e833beaf5a38207229f438f7'/>setTitle
**SHORTCUT** [GoogleVisualization::opt](classes_lib_google_googlevisualization.class#wiki-4d29ea5f748c4cfda37434ce76a5e788)('title',$title);	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($type=false, $options, $query=false, $ds=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $type` Type of google visualization

 * `array $options` Options. Depends on $type

 * `string $query` A valid google query string. See [queryobjects](https://developers.google.com/chart/interactive/docs/reference#queryobjects)

 * `DataSource $ds` DataSource to use, will fall back to GoogleVisualization::$DefaultDatasource or (if that is not set) to [model_datasource](functions_essentials_model#wiki-e8e93e7b3748e2b795ecccac10801221)('internal')