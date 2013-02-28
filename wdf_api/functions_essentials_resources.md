# Functions in file essentials/resources.php

## <a id='3094683c1227ec65d00600293e6f0c5a'/>resources_init
Initializes the resources essential.

Definition: `public function resources_init()`

Returns: `void`

## <a id='ea44349ccb7f66af29e7c56b277916bf'/>resourceExists
Checks if a resource exists and returns it if so.

Definition: `public function resourceExists($filename, $return_url=false, $as_local_path=false)`

Returns: `string` Depending on $return_url returns: (the resource URL or false on error) OR (true or false)

Parameters:

 * `string $filename` The resource name

 * `bool $return_url` If true returns an URL, else returns true or false depending on if the resource exists

 * `bool $as_local_path` If true returns not URL, but a filepath in local filesystem. Needs $return_url=true.

## <a id='25aefc4ba6a55c229631b15209094dd9'/>resFile
Returns aresource file, as local path or as URI.

Definition: `public function resFile($filename, $as_local_path=false)`

Returns: `string` An URL to the resource or the local file path. FALSE on error.

Parameters:

 * `string $filename` The resource filename (relative or name only)

 * `bool $as_local_path` If true returns no URL, but a local path