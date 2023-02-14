# Classes in file reflection\/phpdoccomment.class.php

##  class <a id='06804e334eb25ba1e0d3ff0a6ca1df0d'/>PhpDocComment
Represents a PHP DocComment as described in http://en.wikipedia.org/wiki/PHPDoc	
Use [PhpDocComment::Parse](classes_reflection_phpdoccomment.class#wiki-c9ad95228aa735bdda1aebf38da022af) to create an instance.

**Namespace**: [ScavixWDF\Reflection](namespacetree#wiki-0cc74f45eaaba24870476bffe5696082)

### <a id='e33273b2352247772af501e6e17e5010'/>EnsureDescription
Ensures that there's a short description set.

Definition: `public function EnsureDescription($default_description)`

Returns: `void`

Parameters:

 * `string $default_description` Text to set if there's no ShortDesc yet

### <a id='fea1b2ac282ee3ffc914e2346711e102'/>EnsureTagDescription
Ensures that there's a description set for the given tag.	
Note that this will set the $default_description for all tags that match $tag, so do not use with 'param' and	
others that may appear multiple times.

Definition: `public function EnsureTagDescription($tag, $default_description)`

Returns: `void`

Parameters:

 * `string $tag` Tag name like 'internal', 'override'

 * `string $default_description` Text to set if there's none yet

### <a id='b5eda0a74558a342cf659187f06f746f'/>get
Returns a specific annotation	
If scheme is `@mySomething This is my comment` you can call it like `get('mySomething');`

Definition: `public function get($name)`

Returns: `mixed` The description (may be empty) or false

Parameters:

 * `string $name` Name of the annotation

### <a id='483267ee15fdcefa114143bababd8b16'/>getDeprecated
Gets the deprecated note if present	
Every DocComment may contain a @deprecated part.	
This method returns it

Definition: `public function getDeprecated()`

Returns: `mixed` The deprecated note if present or false

### <a id='2aad9593e270056c9c67862bb97fe63f'/>getParam
Returns docs for a specified parameter	
Every method parameter should have an @param block in the DocComment.	
This method returns it

Definition: `public function getParam($name)`

Returns: `mixed` The parameter description or false on error

Parameters:

 * `string $name` Parameter name

### <a id='eadbbc0780af345088deeab63e8cc3f8'/>getParams
Lists all param docs	
Every method parameter should have an @param block in the DocComment.	
This returns all of them

Definition: `public function getParams()`

Returns: `array` All param block

### <a id='9f263c774f174f62e6fd6a7086c3c6ef'/>getReturn
Gets the return documentation	
Every method should have a @return block in the DocComment.	
This method returns it

Definition: `public function getReturn()`

Returns: `mixed` The return doc or false on error

### <a id='5a8692e8390a37d67a251a382987d356'/>getTags
Returns tags with a given name.	
Sample:	
```php	
$docComment->getTags('param',array('type','var','desc'));	
```

Definition: `public function getTags($name, $scheme)`

Returns: `array` Array of associative arrays with tag data

Parameters:

 * `string $name` Tag name

 * `array $scheme` Array of properties the pure description shall be split into

### <a id='2073ea3ea34c471c3fc037577129659b'/>getTagValues
Returns an array of all tags values.	
Sample:	
```php	
//

Definition: `public function getTagValues($name)`

Returns: `array` Array of tag values

Parameters:

 * `mixed $name` Tag name

### <a id='3309a7a7941818e131b4dfb9a6349914'/>has
Checks if there's a specific annotation present.

Definition: `public function has($name)`

Returns: `bool` true or false

Parameters:

 * `string $name` Name of annotation to check

### <a id='4e61bd2ab241cce01775d4d6068876fd'/>hasOne
Check if theres at least one of the given annotations present	
Will use all given arguments as input	
```php	
$dc->hasOne('internal','deprecated','override');	
```

Definition: `public function hasOne($args)`

Returns: `bool` true or false

Parameters:

 * `mixed $args` Annotation names

### <a id='c9ad95228aa735bdda1aebf38da022af'/>Parse
Creates a PhpDocComment instance from a string	
See [WdfReflector::getCommentObject](classes_reflection_wdfreflector.class#wiki-ae9dfb9f35d7858a63cefcafa962ff0f) for how to use this best.

Definition: `public static function Parse($comment)`

Returns: `bool|PhpDocComment` False on error, else a PhpDocComment object

Parameters:

 * `string $comment` Valid DocComment string

### <a id='c77243745cc0e99c2e3a37ed2cf13d25'/>RenderAsMD
Returns the description ready for use in markdown syntax	
Markdown is our favorite for automated documentation creation as GitHub supports it directly for their Wiki.	
This method makes some preparations for the doccomment to be complatible with MD.

Definition: `public function RenderAsMD()`

Returns: `string` MD prepared string