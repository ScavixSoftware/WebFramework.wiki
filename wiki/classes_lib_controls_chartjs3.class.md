# Classes in file lib\/controls\/chartjs3.class.php

##  class <a id='f61ac9e96403dcb4a4fb6eb0db91edf9'/>ChartJS3
Represents a Chart.js chart

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='f8b59a9bb377d86cdd82c13c0cedf8af'/>addPieData
Appends data for a Pie chart.

Definition: `public function addPieData($name_value_pairs)`

Returns: `static`

Parameters:

 * `array $name_value_pairs` key-value pairs of data

### <a id='f200847f29d81118158324be0b62a31c'/>addPlugin
Adds a plugin to be loaded.

Definition: `public function addPlugin($name)`

Returns: `static`

Parameters:

 * `string $name` Plugin name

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


### <a id='36be7b5e5d564e42b75a16a2efdeff65'/>Doughnut
**SHORTCUT** Create a Doughnut chart	


### <a id='05eb8a145a93d8f6c1a98edbaba870ce'/>eachSeries
Iterates series.

Definition: `public function eachSeries($callback)`

Returns: `static`

Parameters:

 * `callable $callback` Callback that received each searies

### <a id='a552c74784b3a82177bca6c8adde0efb'/>fill
Fill the chart with data using a callback.

Definition: `public function fill($seriesCallback)`

Returns: `$this`

Parameters:

 * `callable $seriesCallback` Callback that will receive the series name and must return an array with data

### <a id='87433be50a1bb4b9197d82428aa574fd'/>fillGaps
Fills all series with contiguous points.

Definition: `public function fillGaps($increment)`

Returns: `$this`

Parameters:

 * `\Closure|int $increment` An integer value or a callback, that receives a X-value and returns the next

### <a id='869bdfc03a55fb5057cdaa91d910faf1'/>getAjaxData
Prepare the data to be ajax usable.

Definition: `public function getAjaxData()`

Returns: `array` The data

### <a id='3d4dcd6fc8845fa8dfc04c3ea01eb0fb'/>legend
Gets/Sets the legend.

Definition: `public function legend($name, $value=null)`

Returns: `mixed` Returns $this is value is given, else the data requested

Parameters:

 * `string $name` Name

 * `mixed $value` Optional value

### <a id='4803e6b9e63dabf04de980788d6a13c4'/>Line
**SHORTCUT** Create a Line chart	


### <a id='bba686a1847c69a094bf740ed27d15ee'/>MultiSeriesTime
**SHORTCUT** Create a multi-series time chart	


### <a id='74a685cac71d2ea4733cd145116ea492'/>onMissingPoint
Sets a handler to be called when points are missing.	
This can be the case when harmonizing data (so that every series has the same X-Values) or when <fillGaps> is called.

Definition: `public function onMissingPoint($missingPointCallback)`

Returns: `$this`

Parameters:

 * `\Closure $missingPointCallback` Callback function that receives series_name, x and xval parameters and must return a point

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

Definition: `protected function scales($scaleId, $name, $value=null)`

Returns: `mixed` Returns $this is value is given, else the data requested

Parameters:

 * `$scaleId` NOT DOCUMENTED

 * `string $name` Config name

 * `mixed $value` Optional value

### <a id='c7ad02b0fd90f82a5297b097c7de0aae'/>scaleX
**SHORTCUT** [ChartJS3::scales](classes_lib_controls_chartjs3.class#wiki-8e7bb02b763a2e07d30b4ab24beb7fa1)	


### <a id='486d255dea8ee21c5975159ff784f2e6'/>scaleY
**SHORTCUT** [ChartJS3::scales](classes_lib_controls_chartjs3.class#wiki-8e7bb02b763a2e07d30b4ab24beb7fa1)	


### <a id='efc0773522a62352956eaf07a3060e59'/>setChartData
Sets data.

Definition: `public function setChartData(iterable $data, string $x_value_row, $pointType, $pointdatacallback=false)`

Returns: `$this`

Parameters:

 * `iterable $data` The actual data

 * `string $x_value_row` Name of the field that represents the series name

 * `string $pointType` Optional classname of the Point handler

 * `Closure $pointdatacallback` Optional closure receiving $row,$series,$x_value_row_name

### <a id='897a61a038755467536318f3c55af740'/>setColorRange
Sets a [ColorRange](classes_base_color.class#wiki-c1373e6c3abababd7635ddd76be0db2c) for the chart.

Definition: `public function setColorRange($range)`

Returns: `$this`

Parameters:

 * `\ScavixWDF\Base\Color\ColorRange $range` Range of colors

### <a id='29f45f26b2bdaa597d2a0d05ace04c0c'/>setColors
Sets the chart colors.

Definition: `public function setColors($colors)`

Returns: `$this`

Parameters:

 * `array $colors` Array of color valus

### <a id='a168cb85c9fb66888873e405d616a065'/>setDelayed
Sets if the chart should load it's data via AJAX.

Definition: `public function setDelayed($url, $refresh_interval)`

Returns: `static`

Parameters:

 * `string $url` The data URL

 * `int $refresh_interval` Optional interval to refresh the data (default: -1 = off)

### <a id='a889faa6f0cc16592fa31541fdcade54'/>setNamedColors
Sets the named chart colors.

Definition: `public function setNamedColors($colors)`

Returns: `$this`

Parameters:

 * `array $colors` Associative array of color valus

### <a id='d6afab41f606a78e0e09fdb944034e28'/>setPercentAxesY
Sets Y-Axis to be a percentual scale.

Definition: `public function setPercentAxesY()`

Returns: `$this`

### <a id='4c34c79c10cce44c56dce1725f2dcb0d'/>setPieData
Sets data for a Pie chart.

Definition: `public function setPieData($name_value_pairs)`

Returns: `static`

Parameters:

 * `array $name_value_pairs` key-value pairs of data

### <a id='fca1c9cbbc303518516e1c61c3b691ee'/>setSeries
Sets series names.

Definition: `public function setSeries($seriesNames, $append=false)`

Returns: `$this`

Parameters:

 * `array $seriesNames` Series names

 * `bool $append` If true, series will be appended, else existing will be replaced

### <a id='cb0173c18e727a6f5f200e4bf57bf485'/>setSeriesData
Sets series data.

Definition: `public function setSeriesData(iterable $data, string $series_row, string $x_value_row, string $y_value_row, $pointType, $pointdatacallback=false)`

Returns: `$this`

Parameters:

 * `iterable $data` The actual data

 * `string $series_row` Name of the field with the series name

 * `string $x_value_row` Name of the field with the x-values

 * `string $y_value_row` Name of the field with the y-values

 * `callable|string $pointType` Optional classname of the Point handler

 * `Closure $pointdatacallback` Optional closure receiving $row,$series,$series_row_name,$x_value_row_name,$y_value_row_name

### <a id='d40256e5d5a3ca669c668b65e608198b'/>setSeriesOrder
Defines the drawing order of the data series.

Definition: `public function setSeriesOrder($names)`

Returns: `static`

Parameters:

 * `array $names` Seriesnames in correct order

### <a id='f835c026178369e2bb9e585de527c063'/>setStacked
Sets this chart to be stacked.

Definition: `public function setStacked()`

Returns: `$this`

### <a id='94480d9b9a003628716e15428e709a68'/>setTimeAxesX
Sets the xAxes to be a time-scale.

Definition: `public function setTimeAxesX($unit=false)`

Returns: `$this`

Parameters:

 * `string $unit` OPtional unit specifier

### <a id='51e19f59e833beaf5a38207229f438f7'/>setTitle
Sets the chart title.

Definition: `public function setTitle($text)`

Returns: `$this`

Parameters:

 * `string $text` Title

### <a id='f51810adfc3473acf04e9ce443c01880'/>setType
Sets the chart type.

Definition: `public function setType($type)`

Returns: `$this`

Parameters:

 * `string $type` The type name

### <a id='4f16bdb26178458c662c113a646ba9e3'/>StackedBar
**SHORTCUT** Create a Stacked-Bar chart	


### <a id='7574bf08e95567ff9c242fe970dc51fe'/>StrPoint
**INTERNAL** Handler for points of type String	


### <a id='02ba86f9103eebd68839758b49eed1f8'/>TimePoint
**INTERNAL** Handler for points of type Time	


### <a id='ddbfc1b6aa0ad4d79c5dac7aa3b44888'/>tooltip
Gets/Sets the tooltip.

Definition: `public function tooltip($name, $value=null)`

Returns: `mixed` Returns $this is value is given, else the data requested

Parameters:

 * `string $name` Name

 * `mixed $value` Optional value

### <a id='7330b8d0e7ad27df0f6d9193adfe1269'/>WeekPoint
**INTERNAL** Handler for points of type Week	


### <a id='5bd7e3d8a4f2c1171807213fd9ed9b41'/>xLabels
Gets/Sets X-Axes labels.

Definition: `public function xLabels($labels=null)`

Returns: `mixed` $this is lables is given, else the data requested

Parameters:

 * `array $labels` Optional labels as array