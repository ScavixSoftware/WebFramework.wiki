# Classes in file lib\/controls\/chartjs.class.php

##  class <a id='be29b916d2f72262a795269b03b3476d'/>ChartJS
Represents a Chartt.js chart

**Namespace**: [ScavixWDF\Controls](namespacetree#wiki-afbdd231deebc87eb0f6baa6e7bb6d72)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='ddc35f88fa71b6ef142ae61f35364653'/>Bar
**SHORTCUT** Create a Bar chart	


### <a id='3c4d09e4ef50b370ae0efacdb43ec2dd'/>dataset
Get/Set dataset related configuration.

Definition: `public function dataset($index, $name, $value=null)`

Returns: `mixed` Returns $this is value is given, else the data requested

Parameters:

 * `int $index` Datase index

 * `string $name` Config name

 * `mixed $value` Optional value

### <a id='dab16f379efa0e0584cb2757ac0a9cf1'/>DatePoint
**INTERNAL** Handler for points of type Date	


### <a id='05eb8a145a93d8f6c1a98edbaba870ce'/>eachSeries
Iterates series.

Definition: `public function eachSeries($callback)`

Returns: `static`

Parameters:

 * `callable $callback` Callback that received each searies

### <a id='a552c74784b3a82177bca6c8adde0efb'/>fill
Fill the chart with data using a callback.

Definition: `public function fill($seriesCallback)`

Returns: `static`

Parameters:

 * `callable $seriesCallback` Callback that will receive the series name and must return an array with data

### <a id='869bdfc03a55fb5057cdaa91d910faf1'/>getAjaxData
Prepare the data to be ajax usable.

Definition: `public function getAjaxData()`

Returns: `array` The data

### <a id='3d4dcd6fc8845fa8dfc04c3ea01eb0fb'/>legend
Gets/Sets the legend.

Definition: `public function legend($name, $value=null)`

Returns: `mixed` Returns $this if value is given, else the data requested

Parameters:

 * `string $name` Name

 * `mixed $value` Optional value

### <a id='4803e6b9e63dabf04de980788d6a13c4'/>Line
**SHORTCUT** Create a Line chart	


### <a id='bba686a1847c69a094bf740ed27d15ee'/>MultiSeriesTime
**SHORTCUT** Create a multi-series time chart	


### <a id='4d29ea5f748c4cfda37434ce76a5e788'/>opt
Sets or gets an option	
if you specify a $value will set it and retunr `$this`. else will return the option value

Definition: `public function opt($name, $value=null)`

Returns: `mixed` If setting an option returns `$this`, else returns the option value

Parameters:

 * `string $name` option name

 * `mixed $value` option value or null

### <a id='996589a1a7e9604b0dbd63858a59b247'/>Pie
**SHORTCUT** Create a Pie chart	


### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [Control::PreRender](classes_base_control.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='8e7bb02b763a2e07d30b4ab24beb7fa1'/>scales
Get/Set scale related configuration.

Definition: `protected function scales($axes, $index, $name, $value=null)`

Returns: `mixed` Returns $this is value is given, else the data requested

Parameters:

 * `string $axes` Axes name

 * `int $index` Axes index

 * `string $name` Config name

 * `mixed $value` Optional value

### <a id='c7ad02b0fd90f82a5297b097c7de0aae'/>scaleX
**SHORTCUT** [ChartJS::scales](classes_lib_controls_chartjs.class#wiki-8e7bb02b763a2e07d30b4ab24beb7fa1)	


### <a id='486d255dea8ee21c5975159ff784f2e6'/>scaleY
**SHORTCUT** [ChartJS::scales](classes_lib_controls_chartjs.class#wiki-8e7bb02b763a2e07d30b4ab24beb7fa1)	


### <a id='efc0773522a62352956eaf07a3060e59'/>setChartData
Sets data.

Definition: `public function setChartData(iterable $data, string $x_value_row, $pointType)`

Returns: `static`

Parameters:

 * `iterable $data` The actual data

 * `string $x_value_row` Name of the field that represents the series name

 * `string $pointType` Optional classname of the Point handler

### <a id='897a61a038755467536318f3c55af740'/>setColorRange
Sets a [ColorRange](classes_base_color.class#wiki-c1373e6c3abababd7635ddd76be0db2c) for the chart.

Definition: `public function setColorRange(ColorRange $range)`

Returns: `static`

Parameters:

 * `\ScavixWDF\Base\Color\ColorRange $range` Range of colors

### <a id='4c34c79c10cce44c56dce1725f2dcb0d'/>setPieData
Sets data for a Pie chart.

Definition: `public function setPieData($name_value_pairs)`

Returns: `static`

Parameters:

 * `array $name_value_pairs` key-value pairs of data

### <a id='fca1c9cbbc303518516e1c61c3b691ee'/>setSeries
Sets series names.

Definition: `public function setSeries($seriesNames, $append=false)`

Returns: `static`

Parameters:

 * `array $seriesNames` Series names

 * `bool $append` If true, series will be appended, else existing will be replaced

### <a id='cb0173c18e727a6f5f200e4bf57bf485'/>setSeriesData
Sets series data.

Definition: `public function setSeriesData(iterable $data, string $series_row, string $x_value_row, string $y_value_row, $pointType)`

Returns: `static`

Parameters:

 * `iterable $data` The actual data

 * `string $series_row` Name of the field with the series name

 * `string $x_value_row` Name of the field with the x-values

 * `string $y_value_row` Name of the field with the y-values

 * `string $pointType` Optional classname of the Point handler

### <a id='f835c026178369e2bb9e585de527c063'/>setStacked
Sets this chart to be stacked.

Definition: `public function setStacked()`

Returns: `static`

### <a id='94480d9b9a003628716e15428e709a68'/>setTimeAxesX
Sets the xAxes to be a time-scale.

Definition: `public function setTimeAxesX($unit=false)`

Returns: `static`

Parameters:

 * `string $unit` OPtional unit specifier

### <a id='51e19f59e833beaf5a38207229f438f7'/>setTitle
Sets the chart title.

Definition: `public function setTitle($text)`

Returns: `static`

Parameters:

 * `string $text` Title

### <a id='f51810adfc3473acf04e9ce443c01880'/>setType
Sets the chart type.

Definition: `public function setType($type)`

Returns: `static`

Parameters:

 * `string $type` The type name

### <a id='4f16bdb26178458c662c113a646ba9e3'/>StackedBar
**SHORTCUT** Create a Stacked-Bar chart	


### <a id='7574bf08e95567ff9c242fe970dc51fe'/>StrPoint
**INTERNAL** Handler for points of type String	


### <a id='02ba86f9103eebd68839758b49eed1f8'/>TimePoint
**INTERNAL** Handler for points of type Time	


### <a id='5bd7e3d8a4f2c1171807213fd9ed9b41'/>xLabels
Gets/Sets X-Axes labels.

Definition: `public function xLabels($labels=null)`

Returns: `mixed` $this if lables is given, else the data requested

Parameters:

 * `array $labels` Optional labels as array