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