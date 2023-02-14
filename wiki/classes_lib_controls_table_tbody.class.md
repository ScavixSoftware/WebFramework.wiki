# Classes in file lib\/controls\/table\/tbody.class.php

##  class <a id='c6fe630084a297e2eaea2c1fbcb8dbd7'/>TBody
This is tbody in div annotation.

**Namespace**: [ScavixWDF\Controls\Table](namespacetree#wiki-2f2870a08f5e5a9621415c3c41112991)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [TFoot](classes_lib_controls_table_tfoot.class#wiki-6f152e7113f861c34f8554568769c37b), [THead](classes_lib_controls_table_thead.class#wiki-dcca76c14c5d7102df5bff480a155221)

### <a id='c5386d723786b66e611019f62052eff7'/>GetCell
**SHORTCUT** To get a cell from the current row ([Tr::GetCell](classes_lib_controls_table_tr.class#wiki-c5386d723786b66e611019f62052eff7))	


### <a id='6aa0426d35bb1ce778592a03c52711f9'/>GetCellContentArray
Returns all cells contents as array.	
Note that this will return a two-dimensional array as it	
loops thru all rows and for each thru all it's cells.

Definition: `public function GetCellContentArray()`

Returns: `array` Contents of all cells

### <a id='ea300844766e6c1126a71ef12f12ffb8'/>GetCurrentRow
Return the current row, if any.

Definition: `public function GetCurrentRow()`

Returns: [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7) The last added row object or false

### <a id='29557872d574cffb3659fe950f26c09f'/>GetMaxCellCount
Returns the maximum cell count.	
Loops thru all rows and finds the maximum count of cells in a row.

Definition: `public function GetMaxCellCount()`

Returns: `int` Maximum cell count

### <a id='bf50d5e661106d0abe925af3c2e6f7e7'/>Header
Creates a header.	
We treat tbody headers as the first row in the tbody element.

Definition: `public function Header()`

Returns: [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7) The created header

### <a id='d6109424ddd6effc7d6b133272893c16'/>NewCell
**SHORTCUT** To create a new cell in the current row ([Tr::NewCell](classes_lib_controls_table_tr.class#wiki-d6109424ddd6effc7d6b133272893c16))	


### <a id='db20f8b8a9d1f572071bc0d83800b51a'/>NewRow
Creates a new row.

Definition: `public function NewRow($data=false, $options=false)`

Returns: [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7)

Parameters:

 * `array $data` If given creates new cells in the row (see [Tr::NewCell](classes_lib_controls_table_tr.class#wiki-d6109424ddd6effc7d6b133272893c16))

 * `array $options` See [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7) for options

### <a id='530f488f7a9800411efc6926ab189708'/>Rows
Returns all rows.

Definition: `public function Rows()`

Returns: `array` List of [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7) objects

### <a id='43ad04e3390b4469e8e3e0d4ef838844'/>SetAlignment
Sets the alignment for all rows.

Definition: `public function SetAlignment($alignment)`

Returns: `static`

Parameters:

 * `array $alignment` Array of alignments for each column l(eft)|r(ight)|c(enter)

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** [Control::WdfRender](classes_base_control.class#wiki-2c457306ffece3e9320051be76a1b4d5)	


### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct
Constructs a new [TBody](classes_lib_controls_table_tbody.class#wiki-c6fe630084a297e2eaea2c1fbcb8dbd7).	
Possible options:	
- 'collapsible' := true|false	
- 'visible' := true|false

Definition: `public function __construct($options, $class, $parent_table=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `array $options` Options

 * `string $class` Classname

 * `Table $parent_table` The parent table this belongs to