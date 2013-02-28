# Functions in file modules/zend.php

## <a id='f4d8b25e25360cbeee5fa0dd156e6f21'/>zend_init
Initializes the zend module	
This module provides access to the Zend framework from within the WDF.

Definition: `public function zend_init()`

Returns: `void`

## <a id='99125102a8dde561fb33672c2b79841e'/>zend_load
Loads a Zend module.

Definition: `public function zend_load($module)`

Returns: `void`

Parameters:

 * `string $module` Module name (like Zend_Http_Client_Adapter_Curl)

## <a id='6b27b32c469bff437b9ed3d2dea6378b'/>zend_font_path
Returns the Zend font path.

Definition: `public function zend_font_path()`

Returns: `string` Absolute path in the filesysten to the fonts