# Classes in file lib\/controls\/table\/table.class.php

##  class <a id='51c45b795d5d18a3e4e0c37e8b20a141'/>Table
An HTML table in DIV notation.

**Namespace**: [ScavixWDF\Controls\Table](namespacetree#wiki-2f2870a08f5e5a9621415c3c41112991)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [DatabaseTable](classes_lib_controls_table_databasetable.class#wiki-adfab757d8335e0aaa13ea2730b3e8e8), [uiTable](classes_lib_jquery-ui_uitable.class#wiki-7cf644a4b4e4185638c87fcac9d15ee1)

### <a id='7fc0bc1e96eae812dc6ceeba8e963022'/>AddDataToRow
Adds a data object to the current row.	
This will be stored for AJAX acceess

Definition: `public function AddDataToRow($model)`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

Parameters:

 * `mixed $model` Data object

### <a id='9d893906a4ee1b691f54a2fe33189a43'/>AddNewRow
Adds a new row, takes all arguments given and uses each as new data-cell.

Definition: `public function AddNewRow()`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

### <a id='3d7b323471c2da25d81b1c1f0224c257'/>AddNewRowGroup
Same as NewRowGroup($options) but returns $this to allow method chaining.

Definition: `public function AddNewRowGroup($options=false)`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

Parameters:

 * `array $options` See [TBody](classes_lib_controls_table_tbody.class#wiki-c6fe630084a297e2eaea2c1fbcb8dbd7) for options

### <a id='95f25db5d9d7374993130515d3235d18'/>AddPager
Adds a Pager to the table	
Will be displayed in the tables footer. See [Table::SetDataCallback](classes_lib_controls_table_table.class#wiki-8a0bd951431f8b1f28e36721f012fd44) for details how to	
add data to a paged table.

Definition: `public function AddPager($total_items, $items_per_page, $current_page=false, $max_pages_to_show)`

Returns: [DatabaseTable](classes_lib_controls_table_databasetable.class#wiki-adfab757d8335e0aaa13ea2730b3e8e8) `$this`

Parameters:

 * `int $total_items` Total number of items

 * `int $items_per_page` Items per page to be displayed

 * `int $current_page` One (1) based index of current page

 * `int $max_pages_to_show` Maximum links to pages to be shown

### <a id='27c4e50909f1b2da9ef947d64307e805'/>AddRowAction
Adds an action to the current row.	
This is in fact a little icon displayed on hovering the row. Clicking on it	
will trigger an AJAX action.

Definition: `public function AddRowAction($icon, $label, $handler=false, $method=false)`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

Parameters:

 * `string $icon` Valid [uiControl::Icon](classes_lib_jquery-ui_uicontrol.class#wiki-817434295a673aed431435658b65d9a7)

 * `string $label` Action label (alt and tootltip text)

 * `object $handler` Object handling the action

 * `string $method` Objects method that handles the action

### <a id='dc30bc0c7914db5918da4263fce93ad2'/>Clear
Clears the complete table.

Definition: `public function Clear()`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

### <a id='8a52afac54d5704a4730e32189314fcf'/>ColGroup
Gets the [ColGroup](classes_lib_controls_table_colgroup.class#wiki-8a52afac54d5704a4730e32189314fcf) definition	
Creates one if needed.

Definition: `public function ColGroup()`

Returns: [ColGroup](classes_lib_controls_table_colgroup.class#wiki-8a52afac54d5704a4730e32189314fcf) The tables [ColGroup](classes_lib_controls_table_colgroup.class#wiki-8a52afac54d5704a4730e32189314fcf) object

### <a id='ded40f2a77c30efc6062db0cbd857746'/>Footer
Gets the table footer.	
Creates one if needed.

Definition: `public function Footer($clear=false)`

Returns: [TFoot](classes_lib_controls_table_tfoot.class#wiki-6f152e7113f861c34f8554568769c37b) The tables footer

Parameters:

 * `bool $clear` If true deleted previously set footer

### <a id='debbc5a762f200011a77b77bc789d2b0'/>GetColFormat
Gets the [CellFormat](classes_lib_controls_table_cellformat.class#wiki-04d2866056c84b2899a936a29913cd97) for a column.

Definition: `public function GetColFormat($index)`

Returns: [CellFormat](classes_lib_controls_table_cellformat.class#wiki-04d2866056c84b2899a936a29913cd97) The [CellFormat](classes_lib_controls_table_cellformat.class#wiki-04d2866056c84b2899a936a29913cd97) object

Parameters:

 * `int $index` Zero based column index

### <a id='ea300844766e6c1126a71ef12f12ffb8'/>GetCurrentRow
Returns the current row, if any.

Definition: `public function GetCurrentRow()`

Returns: [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7) The current row object or false

### <a id='b8895fed19506ed3f587d76e9c50bb28'/>GetRowModel
Gets the model for a specific row id.	
Note that $row_id is the id of the [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7) object, not the index in the row listing!

Definition: `public function GetRowModel($row_id)`

Returns: `mixed` The data object

Parameters:

 * `string $row_id` Id of the [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7) object

### <a id='ea3f2b716e37357dfa99a7a13d357d5f'/>GotoPage
**INTERNAL** Will be polled via AJAX to change the page if you defined a pager using [DatabaseTable::AddPager](classes_lib_controls_table_databasetable.class#wiki-95f25db5d9d7374993130515d3235d18)	


### <a id='bf50d5e661106d0abe925af3c2e6f7e7'/>Header
Gets the table header.	
Creates one if needed.

Definition: `public function Header()`

Returns: [THead](classes_lib_controls_table_thead.class#wiki-dcca76c14c5d7102df5bff480a155221) The tables header

### <a id='d6109424ddd6effc7d6b133272893c16'/>NewCell
Creates a new cell	
New row will be created if there's not one already.

Definition: `public function NewCell($content=false)`

Returns: [Td](classes_lib_controls_table_td.class#wiki-7205636bb6ee2cc464c30ce1cda43caa) The new [Td](classes_lib_controls_table_td.class#wiki-7205636bb6ee2cc464c30ce1cda43caa) object

Parameters:

 * `mixed $content` Content to be added to the cell automatically

### <a id='db20f8b8a9d1f572071bc0d83800b51a'/>NewRow
Creates a new row.	
Will be added to the current row group (which wis created if none yet).

Definition: `public function NewRow($data=false, $options=false)`

Returns: [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7) The new [Tr](classes_lib_controls_table_tr.class#wiki-94059bb88074d280b6902283edb526c7) object

Parameters:

 * `array $data` Data to be added to the row automatically

 * `array $options` Rows options, see [TBody::NewRow](classes_lib_controls_table_tbody.class#wiki-db20f8b8a9d1f572071bc0d83800b51a)

### <a id='59c6e2b8a74305f59ecab931e9a95a0b'/>NewRowGroup
Creates a new row group and sets it the current	
Newly created rows will then be added to this group.

Definition: `public function NewRowGroup($options=false)`

Returns: [TBody](classes_lib_controls_table_tbody.class#wiki-c6fe630084a297e2eaea2c1fbcb8dbd7) The row group

Parameters:

 * `array $options` See [TBody](classes_lib_controls_table_tbody.class#wiki-c6fe630084a297e2eaea2c1fbcb8dbd7) for options

### <a id='0459556a948dc9269f92c418d922d541'/>OnActionClicked
**INTERNAL** Handles row action clicks and calls the defined handlers ([Table::AddRowAction](classes_lib_controls_table_table.class#wiki-27c4e50909f1b2da9ef947d64307e805))	


### <a id='fb20e2e25efe48baa536d8f418ad2468'/>OnReordered
**INTERNAL** Handles the sort-drop event and calls the hanlder ([Table::Sortable](classes_lib_controls_table_table.class#wiki-73c130f2bcae405bc5d5cf58bb857991))	


### <a id='5a7dacb6e9b5ba37e22f825429355174'/>Persist
Store this tables current page in the Session.

Definition: `public function Persist($name, WdfBuffer $storage=null)`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) $this

Parameters:

 * `string $name` A (session-)unique name for the table

 * `WdfBuffer $storage` Optional external Buffer to use a storage container

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [Control::PreRender](classes_base_control.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='1753cb04cf29a1f2e8dea11d8c489ebc'/>ResetPager
Resets the current page to be the first.

Definition: `public function ResetPager()`

Returns: `$this`

### <a id='43ad04e3390b4469e8e3e0d4ef838844'/>SetAlignment
Takes one argument for each (previously set) column	
possible values: l, r, c (or: left, right, center) as strings	
sample $tab->SetAlignment('l','l','c','r') when there are 4+ columns	
to skip a column just pass an empty string: $tab->SetAlignment('l','','','r')

Definition: `public function SetAlignment()`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

### <a id='b3cb72615a9519bfd6a7037f2a36656d'/>SetCaption
Just sets the caption.

Definition: `public function SetCaption($cap)`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

Parameters:

 * `string $cap` Caption text

### <a id='ee6554b0ef3943a888e538d42aca96ad'/>SetColFormat
Sets the format for a specific column.

Definition: `public function SetColFormat($index, $format, $blank_if_false=false, $conditional_css)`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

Parameters:

 * `int $index` Zero based column index

 * `string $format` See [CellFormat](classes_lib_controls_table_cellformat.class#wiki-04d2866056c84b2899a936a29913cd97) for explanation

 * `bool $blank_if_false` If shall be empty if content is false (that may be 0 or '' too)

 * `type $conditional_css` See [CellFormat](classes_lib_controls_table_cellformat.class#wiki-04d2866056c84b2899a936a29913cd97) for explanation

### <a id='347ee8e45e565571451e00a1da9ae46a'/>SetCulture
Just sets the culture.	
This will be used when value are formatted using a [CellFormat](classes_lib_controls_table_cellformat.class#wiki-04d2866056c84b2899a936a29913cd97) specified via [Table::SetColFormat](classes_lib_controls_table_table.class#wiki-ee6554b0ef3943a888e538d42aca96ad) or [Table::SetFormat](classes_lib_controls_table_table.class#wiki-e38a1dd00914f223327a301066c45635)

Definition: `public function SetCulture($ci)`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

Parameters:

 * `CultureInfo $ci` [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) object speficying the culture

### <a id='8a0bd951431f8b1f28e36721f012fd44'/>SetDataCallback
Sets a handler to be called whenever the table needs data.	
Use this in conjuction with [Table::AddPager](classes_lib_controls_table_table.class#wiki-95f25db5d9d7374993130515d3235d18) to generate dynamic data.

Definition: `public function SetDataCallback($handler, $method)`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

Parameters:

 * `object $handler` Object that will handle the request.

 * `string $method` Name of the method to be called

### <a id='c13bb1e8b249a369432c84a3bdda0277'/>SetFooter
Takes all arguments given and uses each as row-title.

Definition: `public function SetFooter()`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

### <a id='e38a1dd00914f223327a301066c45635'/>SetFormat
Takes one argument for each (previously set) column	
possible values: see CellFormat class	
sample $tab->SetFormat('int','f2') when there are 2+ columns	
to skip a column just pass an empty string: $tab->SetFormat('int','','','f2')

Definition: `public function SetFormat()`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

### <a id='cd585d5ed4db64f95b162cb3287a45e5'/>SetHeader
Takes all arguments given and uses each as row-title.

Definition: `public function SetHeader()`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

### <a id='1dc818833cef0a48a9954eb4e830b9e9'/>SetStorage
Sets the storage container.

Definition: `public function SetStorage(WdfBuffer $storage)`

Returns: `void`

Parameters:

 * `WdfBuffer $storage` Buffer to be used as storage

### <a id='73c130f2bcae405bc5d5cf58bb857991'/>Sortable
Sets a sort handler for this table	
Note: this does not mean that the data can be sorted for display, but that the user may rearrange the rows via mouse drag and drop!

Definition: `public function Sortable($handler, $method)`

Returns: [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141) `$this`

Parameters:

 * `object $handler` Object handling the drop

 * `string $method` Method to be called

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** [Control::WdfRender](classes_base_control.class#wiki-2c457306ffece3e9320051be76a1b4d5)	
