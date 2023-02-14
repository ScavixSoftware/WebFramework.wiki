# Classes in file lib\/controls\/table\/colgroup.class.php

##  class <a id='8a52afac54d5704a4730e32189314fcf'/>ColGroup
Represents a colgroup element but in div annotation.

**Namespace**: [ScavixWDF\Controls\Table](namespacetree#wiki-2f2870a08f5e5a9621415c3c41112991)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='2350d593a3b4ff42f521b2a154c95233'/>NewCol
Adds a col element.

Definition: `public function NewCol($width=false, $align=false)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) The created col element

Parameters:

 * `mixed $width` Columns width

 * `string $align` Alignment

### <a id='43ad04e3390b4469e8e3e0d4ef838844'/>SetAlignment
Sets the alignment.

Definition: `public function SetAlignment($alignment)`

Returns: `static`

Parameters:

 * `array $alignment` Array of alignments for each column l(eft)|r(ight)|c(enter)

### <a id='6509868c7f1159cce1ef4a452538b22e'/>SetCol
Sets properties of a specified col element.

Definition: `public function SetCol($index, $width=false, $align=false)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) The changed col element

Parameters:

 * `int $index` Zero based index of col element

 * `mixed $width` Columns width

 * `string $align` Alignment