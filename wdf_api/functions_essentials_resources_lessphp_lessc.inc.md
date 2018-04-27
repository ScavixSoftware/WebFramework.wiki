# Functions in file essentials/resources/lessphp/lessc.inc.php

## <a id='7326739eee2a60d09c747af8820f1b50'/>toRGB
Converts a hsl array into a color value in rgb.
Expects H to be in range of 0 to 360, S and L in 0 to 100

Definition: `protected function toRGB($color)`

Returns: NOT DOCUMENTED

Parameters:

 * `$color` NOT DOCUMENTED

## <a id='92f2c7f37c6ca9dbeb7a389ff3bc0959'/>funcToColor
Convert the rgb, rgba, hsl color literals of function type
as returned by the parser into values of color type.

Definition: `protected function funcToColor($func)`

Returns: NOT DOCUMENTED

Parameters:

 * `$func` NOT DOCUMENTED

## <a id='14287e5dd16e760087fd261df77a3313'/>lib_red

NOT DOCUMENTED

## <a id='42f7d42a650dc598de4262a872209bd4'/>lib_green

NOT DOCUMENTED

## <a id='e009723d6dc0695cf1de1259358a05f5'/>lib_blue

NOT DOCUMENTED

## <a id='48e31d49def4afe92573021e6198bcc5'/>__construct
Initialize any static state, can initialize parser for a file
$opts isn't used yet

Definition: `public function __construct($fname=null)`

Returns: NOT DOCUMENTED

Parameters:

 * `$fname [default: null]` NOT DOCUMENTED

## <a id='03638f60b1ca9b72e82ca23e29daf48c'/>compile

NOT DOCUMENTED

## <a id='53d2822beb18b901d8421b5007320f3b'/>compileFile

NOT DOCUMENTED

## <a id='e8a476f0a50d28865e62aa4983901c84'/>checkedCompile

NOT DOCUMENTED

## <a id='93b478730e6fdfe228770157f204c2b9'/>cachedCompile
Execute lessphp on a .less file or a lessphp cache structure	
The lessphp cache structure contains information about a specific	
less file having been parsed. It can be used as a hint for future	
calls to determine whether or not a rebuild is required.	
	
The cache structure contains two important keys that may be used	
externally:	
	
compiled: The final compiled CSS	
updated: The time (in seconds) the CSS was last compiled	
	
The cache structure is a plain-ol' PHP associative array and can	
be serialized and unserialized without a hitch.

Definition: `public function cachedCompile($in, $force=false)`

Returns: `array` lessphp cache structure

Parameters:

 * `mixed $in` Input

 * `bool $force` Force rebuild?

## <a id='2e88eca8ada4443dd53a1261d68b5abd'/>parse

NOT DOCUMENTED

## <a id='0185fc3d7b7cb1e4847cf4f08b1be94e'/>setFormatter

NOT DOCUMENTED

## <a id='20fda319a0c209c788eb29fa1a0374a5'/>setPreserveComments

NOT DOCUMENTED

## <a id='ea71a962ecf66c12b7a3806a96b3d9f8'/>registerFunction

NOT DOCUMENTED

## <a id='d44492affc7ee056990771709d271744'/>unregisterFunction

NOT DOCUMENTED

## <a id='ee28e003213243991a5385dca4a35c6d'/>setVariables

NOT DOCUMENTED

## <a id='3d6c254c3cfbcaad2776146708ab1324'/>unsetVariable

NOT DOCUMENTED

## <a id='fa1d259e0e195154f58150c12a29444a'/>setImportDir

NOT DOCUMENTED

## <a id='3d6a7950243629e1d153ab27e766c388'/>addImportDir

NOT DOCUMENTED

## <a id='efa0d252ecab381514685771b6d7e6fe'/>allParsedFiles

NOT DOCUMENTED

## <a id='52bb11dd75b033fadc24c413c190f474'/>throwError
Uses the current value of $this->count to show line and line number

Definition: `protected function throwError($msg=null)`

Returns: NOT DOCUMENTED

Parameters:

 * `$msg [default: null]` NOT DOCUMENTED

## <a id='886dbad18ad5e172bd26a3ffa769060e'/>ccompile

NOT DOCUMENTED

## <a id='ecd2df50c1ce0c847682cbac7afa67e5'/>cexecute

NOT DOCUMENTED