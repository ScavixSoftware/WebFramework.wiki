# Classes in file lib\/controls\/listing\/wdflisting.class.php

##  class <a id='b37a553739f081e48b2eedc9daebc344'/>WdfListing
High level listing control.	
It represents a database table with paging, sorting and more features.

**Implements**: <>

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='a3919157f85dc06d5e018f1d8f6aed5c'/>addAction
**SHORTCUT** [Table::AddRowAction](classes_lib_controls_table_table.class#wiki-27c4e50909f1b2da9ef947d64307e805)	


### <a id='85d8f42f886bb5574cb2b42aaba65bb8'/>addColCallback
Adds a callback for column rendering.

Definition: `public function addColCallback($colnames, $callback)`

Returns: `static`

Parameters:

 * `array|string $colnames` Column name(s)

 * `callable $callback` Callback, signature: function($value, $row){ return 'rendered value'; }

### <a id='8996ee47a9184b5d1cceaf2566d37313'/>addColClass
Adds a CSS class to columns.

Definition: `public function addColClass($name, $class=false)`

Returns: `static`

Parameters:

 * `array|string $name` Column name or array of column names and class-values.

 * `mixed $class` Optional Class-Value, if $name is a string.

### <a id='f4e0b04051ab0453e9e18d0bde082fd9'/>addColumn
Adds a column to be rendered.

Definition: `public function addColumn($name, $label, $format=false, $alignment)`

Returns: `static`

Parameters:

 * `mixed $name` Column name. If this matches a databse column, those values will be rendered.

 * `mixed $label` Column label.

 * `mixed $format` Column format or callback with signature function($v,$row){ return 'rendered'; }.

 * `mixed $alignment` Column alignment.

### <a id='e2709d208e9f3ecd78662e18f12a90f0'/>addComplexColumn
Adds a column based on a subquery.

Definition: `public function addComplexColumn($name, $label, $sql, $arguments, $format=false, $alignment)`

Returns: `static`

Parameters:

 * `mixed $name` Column name.

 * `mixed $label` Colulmn label

 * `mixed $sql` SQL statement

 * `mixed $arguments` SQL arguments

 * `mixed $format` Column format or callback.

 * `mixed $alignment` Column alignment.

### <a id='b4e395c7259bf6f026148e38358239ee'/>addField
Adds a column based on a subquery.

Definition: `public function addField($sql, $arguments)`

Returns: `static`

Parameters:

 * `mixed $sql` SQL statement (something like "(select a from tab) as colname" )

 * `mixed $arguments` SQL arguments.

### <a id='a71be7ae21765662b892d807a33221e4'/>addJoin
Adds a join clause to the underlying query.

Definition: `public function addJoin($j)`

Returns: `static`

Parameters:

 * `mixed $j` Valid SQL JOIN clause

### <a id='127b46e11fefac47dfe03a1558a6eaa4'/>addMultiAction
Adds a multi-action to the listing.

Definition: `public function addMultiAction($label, $url)`

Returns: `static`

Parameters:

 * `mixed $label` Action label

 * `mixed $url` URL to be called when the action is triggered

### <a id='d6e78b019962e8c26da1b8ee46461f8a'/>addPager
Adds a pager to the listing

Definition: `public function addPager($items_per_page, $allow_reset_pager=true)`

Returns: `static`

Parameters:

 * `mixed $items_per_page` Items per page

 * `mixed $allow_reset_pager` Internal: Allows the internal logic to reset the pager to page 1

### <a id='33ba48de8a103023d865e6ed5f47b67b'/>addRowCallback
Adds a callback for row preprocessing.

Definition: `public function addRowCallback($callback)`

Returns: `static`

Parameters:

 * `mixed $callback` Callback, signature: function($row,$tr){ return $row; }

### <a id='9490430e7058aa131796455adcc8af65'/>addRowDataCallback
Adds a callback for data preprocessing.

Definition: `public function addRowDataCallback($callback)`

Returns: `static`

Parameters:

 * `mixed $callback` Callback, signature: function($row){ return $row; }

### <a id='fa34015b3a8375a7e7e25427bb514099'/>addSummaryCol
Adds a summary column to the table.

Definition: `public function addSummaryCol($name, $label=false, $format=false)`

Returns: `static`

Parameters:

 * `mixed $name` Column name.

 * `mixed $label` Column label.

 * `mixed $format` Column format or callback function.

### <a id='7649109b801cdf10129bb41ff140e9cf'/>clearColumns
Clears all columns.

Definition: `public function clearColumns()`

Returns: `static`

### <a id='a516bbcfe024488c3bc26c21e7c2ae6b'/>countRows
Returns the number of found rows.	
Note that this is not the total number of rows, but the number of rows on the current result page.

Definition: `public function countRows()`

Returns: `mixed`

### <a id='d89c1ccfa31eca089f025f72e4012814'/>CreateSettingsSnapshot
**INTERNAL** Used in browser-navigation to jump to the correct listing state.	


### <a id='54b1072db4225937310e331992a5897c'/>delColumn
Deletes a column.

Definition: `public function delColumn($name)`

Returns: `static`

Parameters:

 * `mixed $name` Column name

### <a id='0095a9fa74d1713e43e370a7d7846224'/>Export
**INTERNAL** Ajax callback for data export.	


### <a id='a788440d02fd1e65cf105edd79f14d47'/>extendInnerTable
**INTERNAL** 	


### <a id='de16dcbd452598b9e1ad9c0f0da25589'/>filterToVisible
**INTERNAL** Filter array values to visible values.	


### <a id='61a8c668a56f7ff71c9770c27849e27c'/>getResultSet
**INTERNAL** Get the underlying [ResultSet](classes_essentials_model_resultset.class#wiki-753634afefcc71d8909e469be3d9661c)	


### <a id='75123a1cfa4419846e9ee39334411ab9'/>GetTableName
Returns the queried tables name.

Definition: `public function GetTableName()`

Returns: `mixed`

### <a id='ea3f2b716e37357dfa99a7a13d357d5f'/>GotoPage
**INTERNAL** Will be polled via AJAX to change the page if you defined a pager using [DatabaseTable](classes_lib_controls_table_databasetable.class#wiki-adfab757d8335e0aaa13ea2730b3e8e8)	


### <a id='9f2f07693bd0041b7e3b3277b9c85edb'/>indexOf
**INTERNAL** Get index of (visible) column by name.	


### <a id='5733774d44618df7c750decb80b48339'/>initDataChanged
**INTERNAL** 	


### <a id='19fad0416b4b101ab72faccf4c323024'/>isVisible
Checks if a column is visible

Definition: `protected function isVisible($column_name)`

Returns: `bool` True is visible, false otherwise

Parameters:

 * `mixed $column_name` Column name

### <a id='529a05ca6c1263aab080ec4f20754411'/>Make
Constructs a WdfListing control.

Definition: `public static function Make($args)`

Returns: `static`

Parameters:

 * `array $args` One, two or three arguments. If one, must be Model datatype. If two must be Model datatype and database table, if Three must be Model datatype, UI controller and database table.

### <a id='e4ce889b88bfba2baab87939346aada5'/>makeSlim
**SHORTCUT** $this->setOptional($columns_to_remove)->setItemsPerPage($items_per_page)	


### <a id='321a4d4bf818deb5ce505a3c9d2e418d'/>moveColumn
Moves a column to another position.

Definition: `public function moveColumn($colToMoveName, $insertBeforeName)`

Returns: `static`

Parameters:

 * `mixed $colToMoveName` Column name to move

 * `mixed $insertBeforeName` Column name to insert before

### <a id='5864e34b27ddd68b6ddead70927f8c58'/>OnAddHeader
**INTERNAL** Header rendering	


### <a id='bfa7c9c5f492d5f1b66388007880c0f5'/>OnAddRow
**INTERNAL** Row rendering	


### <a id='1753e52045b22e7e1c3e3bf425c3205c'/>prependColumn
Prepends a column to the list of columns.

Definition: `public function prependColumn($name, $label, $format=false, $alignment)`

Returns: `static`

Parameters:

 * `mixed $name` Column name

 * `mixed $label` Column label

 * `mixed $format` Column format or callback with signature function($v,$row){ return 'rendered'; }.

 * `mixed $alignment` Column alignment.

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**INTERNAL** 	


### <a id='4d1c8263ba1036754f8db14a98f9f006'/>Reload
**INTERNAL** Will be polled via AJAX to reload listing. Optionally for a specific state.	


### <a id='526d688f37a86d3c3f27d0c5016eb71d'/>Reset
**INTERNAL** Resets the wrapped [DatabaseTable](classes_lib_controls_table_databasetable.class#wiki-adfab757d8335e0aaa13ea2730b3e8e8)	


### <a id='2b5b2d2a8d735cff6be03d8ebd74f62c'/>resetExtension
**INTERNAL** 	


### <a id='1753cb04cf29a1f2e8dea11d8c489ebc'/>ResetPager
Resets the pager to page 1.

Definition: `public function ResetPager()`

Returns: `static`

### <a id='c019a16c3dcb1c3794507a7bfd27ea0b'/>RestoreSettings
**INTERNAL** Used in automatic setting store	


### <a id='e14a5eab00e3646ef8af08095876e9eb'/>RestoreSettingsSnapshot
**INTERNAL** Used in browser-navigation to jump to the correct listing state.	


### <a id='509933c3c737838fd8fe2f77e4573ecb'/>setAlignment
Set a columns alignment.

Definition: `public function setAlignment($name, $alignment)`

Returns: `static`

Parameters:

 * `mixed $name` Column name

 * `mixed $alignment` Column alignment.

### <a id='10372d5ee087a094de6ef452d565f95e'/>setController
Sets the controller to be used as details target.

Definition: `public function setController($controller)`

Returns: `static`

Parameters:

 * `mixed $controller` Controller name

### <a id='ca8f3ae138d388b70e6631bf95509908'/>setCulture
Sets the used [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534).

Definition: `public function setCulture($ci)`

Returns: `static`

Parameters:

 * `\ScavixWDF\Localization\CultureInfo|string $ci` The ci to use.

### <a id='da93e8467eca253670ab1b36c64a03cc'/>setDataType
Sets the Model datatype.

Definition: `public function setDataType($type)`

Returns: `static`

Parameters:

 * `mixed $type` Model datatype (like MyCustomModel::class)

### <a id='86f1bced02f2647718e95298dbf064b4'/>setEmptyContent
Sets content to be displayed if no data is found.

Definition: `public function setEmptyContent($content)`

Returns: `static`

Parameters:

 * `mixed $content` Content to be displayed.

### <a id='8479ddf6983ec3c9ff7800108a54fa3e'/>setExportable
Toggles the export feature.

Definition: `public function setExportable($on=true)`

Returns: `static`

Parameters:

 * `mixed $on` If true, the export feature is enabled.

### <a id='b032f5ba6ed6259ac40d063de675ab71'/>setFilter
Sets a data filter.	
Data filters are combined using AND and will be used as WHERE clause.	
$sql may be a string or a [WdfListingFilter](classes_lib_controls_listing_wdflistingfilter.class#wiki-7c1d1c555e730ad0d7aa8e33cacdcc21) object.

Definition: `public function setFilter($sql, $params, $replace=false)`

Returns: `static`

Parameters:

 * `mixed $sql` SQL query or [WdfListingFilter](classes_lib_controls_listing_wdflistingfilter.class#wiki-7c1d1c555e730ad0d7aa8e33cacdcc21) object.

 * `mixed $params` Parameters for the SQL query.

 * `mixed $replace` If true all previous setFilter calls will be replaced.

### <a id='8f1d116a5c1261ec1794e8d3d3654481'/>SetFilterValues
**INTERNAL** Sets values for the current [WdfListingFilter](classes_lib_controls_listing_wdflistingfilter.class#wiki-7c1d1c555e730ad0d7aa8e33cacdcc21)	


### <a id='dc07fac974851ee9d8daa9f9956992ba'/>setFormat
Set a columns format and alignment.

Definition: `public function setFormat($name, $format, $alignment)`

Returns: `static`

Parameters:

 * `mixed $name` Column name

 * `mixed $format` Column format or callback with signature function($v,$row){ return 'rendered'; }.

 * `mixed $alignment` Column alignment.

### <a id='6a88e0381022ca5498abfb803616c82e'/>setGearMode
Set gear mode.	
"Gear" is the top-right icon that allows advanced listing interaction.

Definition: `public function setGearMode($gear_mode, $optional_default=false)`

Returns: `static`

Parameters:

 * `mixed $gear_mode` Once of the GEAR_MODE_* constants.

 * `mixed $optional_default` Default 'visible' value for optional columns.

### <a id='d36b7b989e2064b2e9610d622db8af5a'/>setGroupBy
Sets data grouping.

Definition: `public function setGroupBy($groupby)`

Returns: `static`

Parameters:

 * `mixed $groupby` SQL ready GROUP BY clause (may be just a column name)

### <a id='307355e4cfcb2bb455cb2253891dd64f'/>setItemsPerPage
Sets pagers items per page.

Definition: `public function setItemsPerPage($perpage, $allow_reset_pager=true)`

Returns: `static`

Parameters:

 * `mixed $perpage` Items per page

 * `mixed $allow_reset_pager` Internal: Allows the internal logic to reset the pager to page 1

### <a id='c53e894e581382c14b118c48f8162991'/>setLabel
Set a columns label.

Definition: `public function setLabel($name, $label)`

Returns: `static`

Parameters:

 * `mixed $name` Column name

 * `mixed $label` Column label

### <a id='1e938e0f590afbc6ce8a1de7e3affafa'/>setLogSql
Toggles SQL logging.

Definition: `public function setLogSql($on=true)`

Returns: `static`

Parameters:

 * `mixed $on` If true, the SQL logging is enabled.

### <a id='d8c401a18944a5f01db2e56fa448337f'/>setMultiActionGrouping
Allows tuning the multi-action-grouping feature.	
If there are many multi-actions, they can be grouped into a select control.

Definition: `public function setMultiActionGrouping($on=true, int $treshold)`

Returns: `static`

Parameters:

 * `mixed $on` If true, grouping will be enabled.

 * `int $treshold` The minimum number of actions to allow grouping.

### <a id='e31a742732203e80f0f4b4d5cef81d14'/>setMultiSelectable
Controls the multi-selectable frature.

Definition: `public function setMultiSelectable($valuerowid, $checkboxname, $label, $url)`

Returns: `static`

Parameters:

 * `mixed $valuerowid` Name of the row that holds the dataset id values (id, uid,...)

 * `mixed $checkboxname` Name of the chackbox controls

 * `mixed $label` If label and URL are given, shortcuts to [WdfListing::addMultiAction](classes_lib_controls_listing_wdflisting.class#wiki-127b46e11fefac47dfe03a1558a6eaa4)

 * `mixed $url` If label and URL are given, shortcuts to [WdfListing::addMultiAction](classes_lib_controls_listing_wdflisting.class#wiki-127b46e11fefac47dfe03a1558a6eaa4)

### <a id='934280c0ba559da3817fe6d37331f4ea'/>setMultiSelectableOff
Disables the multi-selectable frature.

Definition: `public function setMultiSelectableOff()`

Returns: `static`

### <a id='7257fd3e33f394a1b9d43da632ed9307'/>setOptional
Sets columns optional, they will be hidden in the GEAR dropdown.

Definition: `public function setOptional($column_name)`

Returns: `static`

Parameters:

 * `array|string $column_name` Column name or array of column names.

### <a id='ed8619ec268f7b6225c8397715f6af20'/>setOrder
Sets the order of the listing data.	
Multiple setOrder calls will result in multiple ORDER BY clauses.

Definition: `public function setOrder($orderby)`

Returns: `static`

Parameters:

 * `mixed $orderby` SQL ready ORDER BY clause (may be just a column name)

### <a id='edef3a5ffb9a4bf7e6467a0dadb36aab'/>setPagerText
Sets a text to be displayed next to the pager.

Definition: `public function setPagerText($text)`

Returns: `static`

Parameters:

 * `mixed $text` Text to be displayed.

### <a id='4990c57ae443641d299148852a293cfb'/>setPersistKeyExtra
Sets up an extra key for automatich state storage.

Definition: `public function setPersistKeyExtra($extra)`

Returns: `static`

Parameters:

 * `mixed $extra` Some extra seed

### <a id='9c0eb8e8d47986cbc04087275a903092'/>setReadonly
Toggles read-only mode.	
In read-only mode, the user cannot click on rows to be redirected to 'details' page.

Definition: `public function setReadonly($on=true)`

Returns: `static`

Parameters:

 * `mixed $on` If true, the read-only mode is enabled.

### <a id='a6d0e6d93dca4798f11caaa069fb6cc3'/>setSortable
Toggles the sorting feature.

Definition: `public function setSortable($on=true)`

Returns: `static`

Parameters:

 * `mixed $on` If true, the sorting feature is enabled.

### <a id='7bec3b0f3823781f1bf35b0ff67dcab7'/>setSummary
Sets up the summary feature.

Definition: `public function setSummary($args)`

Returns: `static`

Parameters:

 * `array $args` Array of summary specifications, that is column_name, label, format

### <a id='7d4486783a87ef0b0cf3a838044ab876'/>setTable
Sets the table to be queried for data.

Definition: `public function setTable($table)`

Returns: `static`

Parameters:

 * `mixed $table` Table name

### <a id='6b46ae48421828d9973deec5fa9aa0c3'/>Sort
**INTERNAL** Switch data sorting	


### <a id='8c4aa541ee911e8d80451ef8cc304806'/>Storage
Returns the storage buffer.

Definition: `public static function Storage()`

Returns: `\ScavixWDF\WdfBuffer`

### <a id='80724c4df9db2318ab49527b1f68368d'/>ToggleColumn
**INTERNAL** Toggles a columns visibility	


### <a id='44e969cbdc64b389605cf67c1803c658'/>visibleColumns
**INTERNAL** Get visible column names.	


### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**INTERNAL** 	
