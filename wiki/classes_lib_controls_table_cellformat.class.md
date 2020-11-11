# Classes in file lib\/controls\/table\/cellformat.class.php

##  class <a id='04d2866056c84b2899a936a29913cd97'/>CellFormat
Handles cell formatting in a [Table](classes_lib_controls_table_table.class#wiki-51c45b795d5d18a3e4e0c37e8b20a141).	
Never instanciate this class yourself, this will be done by [Table::SetFormat](classes_lib_controls_table_table.class#wiki-e38a1dd00914f223327a301066c45635) or [Table::SetColFormat](classes_lib_controls_table_table.class#wiki-ee6554b0ef3943a888e538d42aca96ad).	
Valid formats are:	
- duration	
- fixed, pre, preformatted	
- date	
- time	
- datetime	
- curreny	
- int, integer	
- percent	
- float, double, f2, d2	
In fact you may also use `array('float',4)` if you want a float with four decimal places but this array syntax only applies to float/double.	
How the values are actually formatted depends on the [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) you chose.

**Namespace**: [ScavixWDF\Controls\Table](namespacetree#wiki-2f2870a08f5e5a9621415c3c41112991)

### <a id='520d0db389f362bf79ef56ca0af3dcab'/>Format
**INTERNAL** Performs formatting of a table cell ([Td](classes_lib_controls_table_td.class#wiki-7205636bb6ee2cc464c30ce1cda43caa))	


### <a id='c55ee7a090c0bf391eaa14c80594b75d'/>FormatContent
Formats a given string.

Definition: `public function FormatContent($full_content, $culture=false)`

Returns: `string` The formatted string

Parameters:

 * `string $full_content` The string to format

 * `CultureInfo $culture` [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) object or false if not present

### <a id='460a06fcfead396dae25efe5fed6c99c'/>GetFormat
Gets the format.

Definition: `public function GetFormat()`

Returns: `string` The format