# Functions in file modules\/uploads\/folderarchivetask.class.php

## <a id='06933067aafd48425d67bcb01bba5cb6'/>Update
Updates the archive with (missing/updated) files from disk (can last quite long!).	
Note: If mode is 'move' files will be removed after beein archived.	
```
// Syntax: folderarchive-update <folder> [mode=(copy|move|clean)]	
```

Definition: `public function Update($args)`

Returns: `void`

Parameters:

 * `array $args` Cli arguments

## <a id='97478353818fc5590dc34b57b81a4b23'/>Extract
Extracts a file/folder from the archive to a local folder.	
```
// Syntax: folderarchive-extract <folder> <path-in-archive> <local-folder>	
```

Definition: `public function Extract($args)`

Returns: `void`

Parameters:

 * `array $args` Cli arguments