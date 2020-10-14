# Classes in file base\/renderable.class.php

## abstract class <a id='f77c38be501be6af485917f8d6525bde'/>Renderable
Base class for all HTML related stuff.

**Namespace**: [ScavixWDF\Base](namespacetree#wiki-eade4e71dc4bedea01b1cce359c166d0)

**Implements**: [JsonSerializable](https://www.php.net/manual/en/class.jsonserializable.php)

**Subclasses**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1), [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34)

### <a id='632a2406bbcbcd553eec45ac14b40a0a'/>after
Inserts content after this element.

Definition: `public function after($content)`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) `$this`

Parameters:

 * `mixed $content` Content to be inserted

### <a id='9516dfb15f51c7ee19a4d46b8c0dbe1d'/>append
Appends content to this Renderable.	
This works exactly as [Renderable::content](classes_base_renderable.class#wiki-9a0364b9e99bb480dd25e1f0284c8555) but will return `$this` instead of the appended content.

Definition: `public function append($content)`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) `$this`

Parameters:

 * `mixed $content` The content to be appended

### <a id='a55f79ea0fe7caa4604b9c92d9cb6814'/>appendTo
Append this Renderable to another Renderable.

Definition: `public function appendTo($target)`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) `$this`

Parameters:

 * `mixed $target` Object of type [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='d7ba9bbfda42b9657f14ee37ef76150b'/>capture
Captures `$this` to the given `$variable`.	
This may me used to capture an instance from a method chain like this:	
```php	
TextInput::Make()->capture($tb)->appendTo($some_container)->par()->prepend($tb->CreateLabel('enter mail:'));	
```

Definition: `public function capture($variable)`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) `$this`

Parameters:

 * `Renderable $variable` Variable to assign `$this` to

### <a id='b62c37b22c00dc55f994ec7f8da938ce'/>CategorizeResources
**INTERNAL** Prepares given resources to be processed	


### <a id='48f59366053b17a00fc4feaf9a0df38b'/>clearContent
Clears all contents.

Definition: `public function clearContent()`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) `$this`

### <a id='95eb60add4a468892d9be1ba83b2c946'/>closest
Returns the next Control of a given type when stepping up the object tree.

Definition: `public function closest($classname)`

Returns: `mixed` The closest object or false if not found

Parameters:

 * `string $classname` Class to search for

### <a id='9a0364b9e99bb480dd25e1f0284c8555'/>content
Adds content to the Renderable.	
Note that this will not return `$this` but the $content.	
This allows for method chaining like this:	
```php	
$this->content( new Control('div') )->css('border','1px solid red')->addClass('mydiv')->content('DIVs content');	
```

Definition: `public function content($content, $replace=false)`

Returns: `mixed` The content added

Parameters:

 * `mixed $content` The content to be added

 * `bool $replace` if true replaces the whole content.

### <a id='8b04d5e3775d298e78455efc5ca404d5'/>first
Returns the first content.	
Note that this does not behave like [Renderable::get](classes_base_renderable.class#wiki-b5eda0a74558a342cf659187f06f746f)(0) because it wont throw an [Exception](https://www.php.net/manual/en/class.exception.php)	
when there's no content, but return a new empty [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) object.

Definition: `public function first()`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) First content or new empty [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1)

### <a id='b5eda0a74558a342cf659187f06f746f'/>get
Gets the content at index $index.

Definition: `public function get($index)`

Returns: `mixed` Content at index $index

Parameters:

 * `int $index` Zero based index of content to get

### <a id='8d7d68cce90257374ac2e02c5a690e45'/>GetCurrentRenderer
**INTERNAL** Returns the current rendering object.	


### <a id='87e7cf624390029c609cec633a9fa5e6'/>GetRenderingRoot
**INTERNAL** Gets the current rendering root object	


### <a id='800ed34aa3fde2a081676bbe4c6bf0b1'/>hasContentOfInstance
Returns if there is an element in the content with the given instance type

Definition: `public function hasContentOfInstance($type)`

Returns: `bool` True if an element of given instance was found

Parameters:

 * `mixed $type` Instance type to search for (via InstanceOf)

### <a id='ec1417371a72531b5112734934f97d18'/>HasCurrentRenderer
**INTERNAL** Checks if the rendering stack is empty	


### <a id='d01a17ee3fdf72229bfb351a5f80de6c'/>HasRenderingRoot
**INTERNAL** Checks if there's a current rendering root object	


### <a id='9f2f07693bd0041b7e3b3277b9c85edb'/>indexOf
Returns the zero based index of `$content`.	
Checks the content array for the given `$content` and returns it's index of found.	
Returns -1 if not found.

Definition: `public function indexOf($content)`

Returns: `int` Zero based index or -1 if not found

Parameters:

 * `mixed $content` Content to search for

### <a id='e0df5f3dfd2650ae5be9993434e2b2c0'/>insert
Inserts something to the contents of this Renderable.

Definition: `public function insert($content, $index)`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) `$this`

Parameters:

 * `mixed $content` Content to be prepended

 * `int $index` Zero base index where to insert

### <a id='29751a9944117387be110c82891122a4'/>insertBefore
Adds this Renderable before another Renderable.	
In fact it will be inserted before the other Renderable into the other Renderables parent.

Definition: `public function insertBefore($target)`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) `$this`

Parameters:

 * `Renderable $target` Object of type [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='0fca5899e83d21ce7af7b697220d4e15'/>jsonSerialize
Returns all data needed for serializing this object into JSON.	
Note: This does _not_ return a string, but an object to be serialized.

Definition: `public function jsonSerialize()`

Returns: `object|array` If SlimSerialisation is active, returns an array, else returns $this

### <a id='98bd1c45684cf587ac2347a92dd7bb51'/>last
Returns the last content.	
Note that this does not behave like [Renderable::get](classes_base_renderable.class#wiki-b5eda0a74558a342cf659187f06f746f)(&lt;last_index&gt;) because it wont throw an [Exception](https://www.php.net/manual/en/class.exception.php)	
when there's no content at last_index, but return a new empty [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) object.

Definition: `public function last()`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) Last content or new empty [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1)

### <a id='2fa47f7c65fec19cc163b195725e3844'/>length
Gets the number of contents.

Definition: `public function length()`

Returns: `int` Length of the contents array

### <a id='d0cab90d8d20d57e2f2b9be52f7dd25d'/>next
Return `$this` objects direct successor.	
Checks the parents content for `$this` and returns the object that was inserted directly after `$this`.	
Note that this method may throw an [Exception](https://www.php.net/manual/en/class.exception.php) when there's no parent or if `$this` is the last child.

Definition: `public function next()`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) This objects successor in it's parent's content

### <a id='d018268506e2868537a478629b59e7c1'/>par
Returns this Renderables parent object.	
Note that this will throw an [Exception](https://www.php.net/manual/en/class.exception.php) when `$this` has not (yet) been added to another [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde).

Definition: `public function par()`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) Parent object

### <a id='ccb49260629def84bc85cf509e4610c7'/>PopRenderer
**INTERNAL** Removes an object from the rendering stack.	


### <a id='67e583b1e62d699d84ae6db4aa9aa627'/>prepend
Prepends something to the contents of this Renderable.

Definition: `public function prepend($content)`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) `$this`

Parameters:

 * `mixed $content` Content to be prepended

### <a id='486aa00400c94ac2210aff8a12b97bb9'/>prependTo
Prepends this Renderable to another Renderable.

Definition: `public function prependTo($target)`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) `$this`

Parameters:

 * `mixed $target` Object of type [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**INTERNAL** Dummy. Can be used in subclasses by overriding.	


### <a id='fcb08b164ac83e09964deb24f2d2e80b'/>prev
Return `$this` objects direct predecessor.	
Checks the parents content for `$this` and returns the object that was inserted directly before `$this`.	
Note that this method may throw an [Exception](https://www.php.net/manual/en/class.exception.php) when there's no parent or if `$this` is the first child.

Definition: `public function prev()`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) This objects predecessor in it's parent's content

### <a id='0a86e36a97f8adf744974fbd1a1a50bf'/>PushRenderer
**INTERNAL** Adds an object to the rendering stack.	


### <a id='3205c0ded576131ea255ad2bd38b0fb2'/>script
Adds JavaScript-Code to the [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) object.

Definition: `public function script($scriptCode)`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) `$this`

Parameters:

 * `array|string $scriptCode` JS code to be added

### <a id='e80a9c901075c323734c0c17ebb935c8'/>StartSlimSerialize
**INTERNAL** Starts slim serialization mode (see [Renderable::jsonSerialize](classes_base_renderable.class#wiki-0fca5899e83d21ce7af7b697220d4e15))	


### <a id='e1e275dd9d0734f48547ade19bdf3910'/>StopSlimSerialize
**INTERNAL** Stops slim serialization mode (see [Renderable::jsonSerialize](classes_base_renderable.class#wiki-0fca5899e83d21ce7af7b697220d4e15))	


### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
Renders this Renderable.	
Extending classes must implement this ([Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1), [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34)).

Definition: `public abstract function WdfRender()`

Returns: `string` The rendered object

### <a id='15c7cbab98febe16433287cfce8c1f6d'/>WdfRenderAsRoot
Renders this Renderable as controller.	
Extending classes must implement this ([Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1), [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34)).

Definition: `public abstract function WdfRenderAsRoot()`

Returns: `string` The rendered object

### <a id='6b5717d6b82f85ff02a54a187c8eb8ca'/>WdfRenderInline
Renders this instance without dependencies direcly.

Definition: `public function WdfRenderInline()`

Returns: `string` Rendered HTML content

### <a id='ccfc59a528a109fa4204e8ea06e8b68b'/>wrap
Wraps this Renderable into another one.	
Not words, just samples:	
```php	
$wrapper = new Control('div');	
$inner = new Control('span');	
$inner->content('INNER');	
$inner->wrap($wrapper)->content("I am below 'INNER'");	
// or	
$inner = new Control('span');	
$inner->content('INNER');	
$inner->wrap('div')->content("I am below 'INNER'");	
// or	
$inner = new Control('span');	
$inner->content('INNER');	
$inner->wrap(new Control('div'))->content("I am below 'INNER'");	
```

Definition: `public function wrap($tag_or_obj)`

Returns: [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) The (new) wrapping control

Parameters:

 * `mixed $tag_or_obj` String or [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde), see samples