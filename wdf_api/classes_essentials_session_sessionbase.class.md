# Classes in file essentials\/session\/sessionbase.class.php

## abstract class <a id='f6f19dd0d8cd59b8979c57fd2020e8b6'/>SessionBase
Base class for SessionHandlers.	
Implements basic functionalities and defines some more as	
abstract which must be implemented by inherited classes.

**Namespace**: [ScavixWDF\Session](namespacetree#wiki-f4f962d579053c46c366847eaad311aa)

**Subclasses**: [DbSession](classes_essentials_session_dbsession.class#wiki-89dda6cfbd96fe0b6fe06681ba13e9a8), [PhpSession](classes_essentials_session_phpsession.class#wiki-c55db4f4ff8315b49a522fd7b312bd9c)

### <a id='a4545ad333ff41c182f4ea050e04e8b5'/>CreateId
Creates a object id	
ScavixWDF will create IDs for [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) objects automatically and ensures uniqueness for	
the whole session. This method creates such an id based on the given objects classname.	
It will store it to `$obj->_storage_id` and return it.

Definition: `public function CreateId($obj)`

Returns: `string` The generated object id

Parameters:

 * `object $obj` Object which needs an id

### <a id='f2a6c498fb90ee345d997f888fce3b18'/>Delete
Removes an object from the object store.

Definition: `public abstract function Delete($id)`

Returns: `void`

Parameters:

 * `string $id` Key of the object to remove

### <a id='2a8eb028670e972535e8e246be645821'/>Exists
Checks if an object exists in the object store.

Definition: `public abstract function Exists($id)`

Returns: `bool` true or false

Parameters:

 * `string $id` Key of the object to check for

### <a id='b1e2e64e3ccb40330d7f17212e2d7d20'/>GenerateSessionId
Generates a secure session id	
See http://www.php-security.org/2010/05/09/mops-submission-04-generating-unpredictable-session-ids-and-hashes/index.html#more-204

Definition: `public function GenerateSessionId($maxLength)`

Returns: `string` Session id

Parameters:

 * `int $maxLength` Maximum length of resulting id

### <a id='17229586d3c63a13bfdc6c71c569c867'/>KeepAlive
Perform a session keep alive.

Definition: `public abstract function KeepAlive($request_key)`

Returns: `void`

Parameters:

 * `string $request_key` Key in the REQUEST variable containing the request_id value

### <a id='27e03a2d27a59d4fc0e3efb538bcf7de'/>KillAll
Clears the complete object store.

Definition: `public abstract function KillAll()`

Returns: `void`

### <a id='21620633bc5152e2c92b4700cce61314'/>RegenerateId
Regenerates the session id	
See http://www.php.net/manual/en/function.session-regenerate-id.php

Definition: `public function RegenerateId($destroy_old_session=false)`

Returns: `bool` true or false

Parameters:

 * `bool $destroy_old_session` Whether to delete the old associated session file or not

### <a id='63e990cae50543723e60745fccef173a'/>RequestId
Returns a (new) request id	
ScavixWDF creates a new ID for every request and passed it to every subsequent AJAX call.	
This method does the real magic and creates a new request id or returns the current.

Definition: `public function RequestId()`

Returns: `string` A new request id or the current one

### <a id='2bd339d85ee3b33e513359ce781b60cc'/>Restore
Restores an object from the object store.

Definition: `public abstract function Restore($id)`

Returns: `object` The restored object

Parameters:

 * `string $id` Key of the object to restore

### <a id='fd119d2b662085fa54a3dd22e0688cea'/>Sanitize
Implement to perform sanitations like checking if users IP has changed.

Definition: `public abstract function Sanitize()`

Returns: `void`

### <a id='fdb0c388de01d545017cdf9ccf00eb72'/>Store
Store an object into the object store.

Definition: `public abstract function Store($obj, $id)`

Returns: `void`

Parameters:

 * `object $obj` Object to be stored

 * `string $id` Key to store object under (use [create_storage_id](functions_essentials_session#wiki-c9c85650843366ace3051d93cd596c52) if not given)

### <a id='06933067aafd48425d67bcb01bba5cb6'/>Update
Ensures object validity	
Calls [store_object](functions_essentials_session#wiki-2bcb5b3e5dce680ae57c3aae822b0fb2) for every [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde) object in the object store to ensure that the stored	
objects really match the serialized ones. This is needed because fields/properties can change after	
the initial save and our caching will hide that from system.	
	
No need to call this manually, ScavixWDF will do!

Definition: `public function Update()`

Returns: `void`