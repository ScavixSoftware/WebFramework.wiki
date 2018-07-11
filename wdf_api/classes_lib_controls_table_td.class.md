# Classes in file lib\/controls\/table\/td.class.php

##  class <a id='7205636bb6ee2cc464c30ce1cda43caa'/>Td
Just a table cell (td).

**Namespace**: [ScavixWDF\Controls\Table](namespacetree#wiki-2f2870a08f5e5a9621415c3c41112991)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='5facb49a36931ada220367d04af96259'/>GetContent
Returns this cells contents.	
Note: This will return the unformatted content and ignore an eventually active [CellFormat](classes_lib_controls_table_cellformat.class#wiki-04d2866056c84b2899a936a29913cd97).

Definition: `public function GetContent()`

Returns: `string` Contents

### <a id='c2c666a9ff2b692c561220e3d525ca52'/>SetContent
Set new content.

Definition: `public function SetContent($content)`

Returns: `void`

Parameters:

 * `mixed $content` The new content

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($options=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `array $options` No valid options defined yet