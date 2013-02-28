# Functions in file modules/textdata.php

## <a id='13ce5342b92d28773074d4a858bf8399'/>textdata_init
Initializes the textdata module	
This module provides functions for text-file processing

Definition: `public function textdata_init()`

Returns: `void`

## <a id='28f4157ae64d2d4125f3f79b1414ab74'/>csv_to_array
Parses CSV data into an array.	
See http://www.php.net/manual/de/function.str-getcsv.php#95132

Definition: `public function csv_to_array($csv, $delimiter, $enclosure, $escape, $terminator)`

Returns: `array` An array with one entry per line, each beeing an array of fields

Parameters:

 * `string $csv` CSV data as string

 * `string $delimiter` CSV delimiter used

 * `string $enclosure` CSV enclosure string

 * `string $escape` CSV escape string

 * `string $terminator` CSV line terminator

## <a id='822bbe34acbb3434f534718801be608a'/>csv_header
Extracts the header from a CSV data string	
This is usually the first line which contains the field names.

Definition: `public function csv_header($csv, $delimiter, $enclosure, $escape, $terminator)`

Returns: `array` An array with one entry per field

Parameters:

 * `string $csv` CSV data as string

 * `string $delimiter` CSV delimiter used

 * `string $enclosure` CSV enclosure string

 * `string $escape` CSV escape string

 * `string $terminator` CSV line terminator

## <a id='e746dab87281da7b6fe791fb1328bcf6'/>csv_detect_delimiter
Tries to detect the CSV field delimiter	
This may be one of: ';'  ','  '|'  '\t'

Definition: `public function csv_detect_delimiter($csv, $terminator)`

Returns: `string` The delimiter that seems to match best

Parameters:

 * `string $csv` CSV data as string

 * `string $terminator` CSV line terminator

## <a id='949dcd535812c0b01bbb089ab924ee2c'/>ldif_valid
Check if a file contains valid LDIF data.

Definition: `public function ldif_valid($file)`

Returns: `bool` true or false

Parameters:

 * `string $file` File path

## <a id='5fd7e38104fa3081345effe8846745ad'/>ldif_to_array
Reads LDIF data from a file into an array.	
Sample:	
```php	
$data_untouched = ldif_to_array($ldif_file);	
	
$fieldmaps = array(	
'mozillaAbPersonAlpha' => array(	
'cn'=>'name',	
'mail'=>'email',	
'homePhone'=>'phone_private'	
));	
$data_mapped = ldif_to_array($ldif_file,$fieldmaps);	
```

Definition: `public function ldif_to_array($file, $fieldmaps=false, $add_groups=true)`

Returns: `array` Array of datasets

Parameters:

 * `string $file` File path

 * `array $fieldmaps` Defines a mapping from LDIF data to own data structures

 * `bool $add_groups` If true adds group information to resulting data

## <a id='0223c25c6ee133feac08b77554d2bbc0'/>vcard_valid
Checks if a file contains valid VCARD data.

Definition: `public function vcard_valid($file)`

Returns: `bool` true or false

Parameters:

 * `string $file` File path

## <a id='9571d8b3595d865b5bbce7bf83c9c81d'/>vcard_to_array
Reads VCARD data from a file into an array	
```php	
$data_untouched = vcard_to_array($vcard_file);	
	
$fieldmap = array(	
'displayname'=>'name',	
'organization'=>'orga',	
'email'=>'login'	
);	
$data_mapped = vcard_to_array($vcard_file,$fieldmap);	
```

Definition: `public function vcard_to_array($file, $fieldmap=false)`

Returns: `array` Array of datasets

Parameters:

 * `string $file` File path

 * `array $fieldmap` Defines a mapping from VCARD data to own data structures