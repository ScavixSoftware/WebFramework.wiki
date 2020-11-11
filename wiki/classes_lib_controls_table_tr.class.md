# Classes in file lib\/controls\/table\/tr.class.php

##  class <a id='94059bb88074d280b6902283edb526c7'/>Tr
A table row written as div.

**Namespace**: [ScavixWDF\Controls\Table](namespacetree#wiki-2f2870a08f5e5a9621415c3c41112991)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='56284b76007b9f31cdec47174c4de6af'/>Cells
Returns all cells.

Definition: `public function Cells()`

Returns: `array` List of [Td](classes_lib_controls_table_td.class#wiki-7205636bb6ee2cc464c30ce1cda43caa) objects

### <a id='7f775ff692c90f7ccc2bd682fe192562'/>CountCells
Gets the cell count.

Definition: `public function CountCells()`

Returns: `int` Count of cells

### <a id='1023796d4e12cc228c4a744dbfbfb34e'/>CurrentCell
Gets the current cell.

Definition: `public function CurrentCell()`

Returns: [Td](classes_lib_controls_table_td.class#wiki-7205636bb6ee2cc464c30ce1cda43caa) The current cell of false if none

### <a id='362e5c489b3cb3e0b574f7cd2a8c8fee'/>FormatCells
Applies the format to all cells.

Definition: `public function FormatCells($table=false)`

Returns: `void`

Parameters:

 * `Table $table` Optional [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) object (this [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7) belongs to)

### <a id='c5386d723786b66e611019f62052eff7'/>GetCell
Get the cell at index.

Definition: `public function GetCell($index)`

Returns: [Td](classes_lib_controls_table_td.class#wiki-7205636bb6ee2cc464c30ce1cda43caa) The cell

Parameters:

 * `int $index` Zero based index

### <a id='d6109424ddd6effc7d6b133272893c16'/>NewCell
Creates a new cell.

Definition: `public function NewCell($content=false, $options=false)`

Returns: [Td](classes_lib_controls_table_td.class#wiki-7205636bb6ee2cc464c30ce1cda43caa) The created cell

Parameters:

 * `mixed $content` Contents for it

 * `array $options` See [Td::__initialize](classes_lib_controls_table_td.class#wiki-e73fd58146475678530a4e335d7f34fe) for options

### <a id='43ad04e3390b4469e8e3e0d4ef838844'/>SetAlignment
Sets the alignment for all columns.

Definition: `public function SetAlignment($alignment)`

Returns: `$this`

Parameters:

 * `array $alignment` Array of alignments for each column l(eft)|r(ight)|c(enter)

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** [Control::WdfRender](classes_base_control.class#wiki-2c457306ffece3e9320051be76a1b4d5)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($options=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `array $options` Currently none