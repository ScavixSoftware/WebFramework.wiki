# Functions in file modules\/uploads\/wdffilemodel.trait.php

## <a id='fb292963786b4cceb84da7884738d9e2'/>getFolderArchive


Definition: `protected function getFolderArchive()`

Returns: NOT DOCUMENTED

## <a id='75123a1cfa4419846e9ee39334411ab9'/>GetTableName
**IMPLEMENTS** [Model::GetTableName](classes_essentials_model_model.class#wiki-75123a1cfa4419846e9ee39334411ab9)	


## <a id='f2a6c498fb90ee345d997f888fce3b18'/>Delete
Deletes this from DB and disk.

Definition: `public function Delete()`

Returns: `bool` True on success, false on failure.

## <a id='094a2a9d3c89c488e2759afca219fff2'/>processFile


Definition: `protected function processFile($filename, $name=false, $mime=false, $removesourcefile=true, $extra_columns)`

Returns: NOT DOCUMENTED

Parameters:

 * `$filename` NOT DOCUMENTED

 * `$name [default: false]` NOT DOCUMENTED

 * `$mime [default: false]` NOT DOCUMENTED

 * `$removesourcefile [default: true]` NOT DOCUMENTED

 * `$extra_columns` NOT DOCUMENTED

## <a id='ba94921f857b4a01c7f4384d7ae6ca10'/>ProcessUpload
Creates a new model from an uploaded file.

Definition: `public static function ProcessUpload($file, $forced_mime=false, $extra_columns)`

Returns: `static`

Parameters:

 * `mixed $file` The $_FILES entry

 * `mixed $forced_mime` Optionally set a mimetype

 * `mixed $extra_columns` Currently unused

## <a id='da7408c24327cc1d82e8b9adf9dfc541'/>ProcessUploads
Processes the complete $_FILES array.

Definition: `public static function ProcessUploads($forced_mime=false, $extra_columns)`

Returns: `array` Array of model instances

Parameters:

 * `mixed $forced_mime` Optionally set a mimetype

 * `mixed $extra_columns` Currently unused

## <a id='e0536782d356948c4e81fcbb62e4beac'/>IsImage
Checks if this is an image.

Definition: `public function IsImage($mime=false)`

Returns: `bool` True if this is an image, false otherwise.

Parameters:

 * `mixed $mime` If given, the given value will be checked instead of $this->mime.

## <a id='c8187e39ed3f30d292330f58da4d12b9'/>IsVideo
Checks if this is a video.

Definition: `public function IsVideo($mime=false)`

Returns: `bool` True if this is a video, false otherwise.

Parameters:

 * `mixed $mime` If given, the given value will be checked instead of $this->mime.

## <a id='a3465dacf93e369246bec15ab5c6735a'/>IsAudio
Checks if this is an audio.

Definition: `public function IsAudio($mime=false)`

Returns: `bool` True if this is an audio, false otherwise.

Parameters:

 * `mixed $mime` If given, the given value will be checked instead of $this->mime.

## <a id='9699d12b5b35751b1870d0aa5775aa87'/>GetFullPath
Returns the full path on disk.

Definition: `public function GetFullPath()`

Returns: `string` Full path on disk.

## <a id='2a8eb028670e972535e8e246be645821'/>Exists
Checks if the file exists on disk.

Definition: `public function Exists()`

Returns: `bool` True if the file exists on disk, false otherwise.

## <a id='f28e124275e2e19a4329fa00a0692596'/>GetSizeString
**SHORTCUT** static::FormatSize($this->size)	


## <a id='b3471f5e2a7a020d6096d27112059b94'/>FormatSize
Returns a human readable string representation of a file size.

Definition: `public static function FormatSize($size)`

Returns: `string` Human readable string representation the given size.

Parameters:

 * `int $size` Size in bytes.

## <a id='17b1d8d8fc05d23264c569211170a8bb'/>PassToBrowser
Passed the files contents to the requesting browser.	
Valid headers will be genrerated too.

Definition: `public function PassToBrowser($asattachment=true)`

Returns: `void`

Parameters:

 * `mixed $asattachment` If true, the file will be sent as an attachment (Content-Disposition).

## <a id='684f3532c9799eb41371fc2f5f42c85a'/>getContent
Returns the files contents.

Definition: `public function getContent()`

Returns: `mixed` Contents of the file or NULL