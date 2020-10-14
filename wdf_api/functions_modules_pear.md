# Functions in file modules\/pear.php

## <a id='0844802c199a96439f929a29821324ae'/>pear_init
Initializes the pear module.	
Note: We do not deliver any PEAR files. Please set the path there manually: [cfg_set](functions_system_functions#wiki-427690182c0c7e6b1c960af62fd1d113)('pear','include_path','/path/to/pear')* *

Definition: `public function pear_init()`

Returns: `void`

## <a id='c8fa195cdb40479d83b496b718578721'/>pear_load
Loads a pear module.	
Sample: `pear_load('HTTP/Request.php')`

Definition: `public function pear_load($module)`

Returns: `void`

Parameters:

 * `string $module` Path to module relative to the pear subdir