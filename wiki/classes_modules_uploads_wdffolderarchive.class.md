# Classes in file modules\/uploads\/wdffolderarchive.class.php

##  class <a id='22c6bd28ff00a373cf7be54dcc8e065d'/>WdfFolderArchive
Represents a monitored/archived folder.	
This class automatically monitors the given folder for files and creates an archive for them.	
Note that this will need you to install 7-zip manually in the system:	
https://www.7-zip.org/download.html

### <a id='34ec78fcc91ffb1e54cd85e4a0924332'/>add
Adds contents to the archive.	
This will first create (or overwrite) a file locally on disk and then add it to the archive.

Definition: `public function add($path_inside_archive, $content, $keep_local=false)`

Returns: `bool` True if the file was added, false otherwise.

Parameters:

 * `mixed $path_inside_archive` File-path inside the archive.

 * `mixed $content` File contents.

 * `mixed $keep_local` If false, the temporary file will be removed from the disk.

### <a id='c3bda5155df938ea78ee9e645103a42a'/>archiveExists
Checks if the archive file exists.

Definition: `public function archiveExists()`

Returns: `bool` True if the archive file exists, false otherwise

### <a id='c506ff134babdd6e68ab3e6350e95305'/>bool
Walks files in the archive.	
The flags $present_in_archive and $not_present_in_archive can be used to filter the files.

Definition: `public function bool($present_in_archive, bool $present_local, $callback, $force_local_scan=false)`

Returns: `void`

Parameters:

 * `bool $present_in_archive` File must be present in the archive.

 * `bool $present_local` File must be present on disk.

 * `mixed $callback` Callback to be called for each file. If it returns FALSE, processing is aborted.

 * `mixed $force_local_scan` If true, buffer is skipped and local files are (re-)scanned.

### <a id='857af22f119fefbfa24769ed2ad6d5e7'/>contains
Checks if a path exists inside the archive.

Definition: `public function contains($path_inside_archive)`

Returns: `bool` True if the path exists, false otherwise

Parameters:

 * `mixed $path_inside_archive` Path inside the archive

### <a id='4dc96d6ccd237063c344b65fda173c8a'/>CreateFromBaseFolder
Creates an archive for each folder in the given base folder.	
Note that this will be the folder where the archive will be saved.

Definition: `public static function CreateFromBaseFolder($folder)`

Returns: `array` Created archives

Parameters:

 * `mixed $folder` Base folder

### <a id='099af53f601532dbd31e0ea99ffdeb64'/>delete
Removes a file or folder from the archive.

Definition: `public function delete($path_inside_archive)`

Returns: `array` Array of file paths that were removed.

Parameters:

 * `string $path_inside_archive` Path inside the archive.

### <a id='68934a3e9455fa72420237eb05902327'/>false
Lists all files in the archive.

Definition: `public function false($callback)`

Returns: `array` Array of files. If callback is used, will always be empty.

Parameters:

 * `mixed $callback` Optional callback for each file. If it returns false, processinf is aborted

### <a id='b5eda0a74558a342cf659187f06f746f'/>get
Returns file contents from the archive.

Definition: `public function get($path_inside_archive)`

Returns: `mixed` File contents or NULL

Parameters:

 * `mixed $path_inside_archive` File path inside the archive.

### <a id='33b71f0a3c5ec042e87b4c38dad16037'/>removeEmptyLocalFolders
Removes all empty folders in the monitored folder.

Definition: `public function removeEmptyLocalFolders()`

Returns: `void`

### <a id='5fc76a0915591875a5f0e3b8b0728605'/>updateAll
Rescans everything and updates the archive from disk.

Definition: `public function updateAll()`

Returns: `array` Array of files that have been added or updated.

### <a id='51cfa33612fbc41ff4a70be2f7746cb2'/>updateFile
Updates a file inside the archive from disk.

Definition: `public function updateFile($path_inside_archive)`

Returns: `bool` True if the file was updated, false otherwise.

Parameters:

 * `mixed $path_inside_archive` Path inside the archive.

### <a id='e14ef3e4cb495c2ccb1b2d50fdbd2156'/>updateFolder
Updates a folder in the archive.

Definition: `public function updateFolder($path_inside_archive)`

Returns: `array` Array of updated files

Parameters:

 * `mixed $path_inside_archive` Path inside the archive