# Classes in file essentials\/session\/objectstore.class.php

## abstract class <a id='4ba74563164839d0b8410b3f864f8e58'/>ObjectStore
ObjectStore class is used to store objects without blowing up the PHP session.	
When objects are serialized into the $_SESSION variable, PHP startup time increases	
dramatically once a fair number of objects is reached. To avoid this we use a special	
ObjectStore. In fact, we implemented different stores for different scenarios, all inherited from this	
base class.

**Namespace**: [ScavixWDF\Session](namespacetree#wiki-f4f962d579053c46c366847eaad311aa)

**Subclasses**: [APCStore](classes_essentials_session_apcstore.class#wiki-d1c527887b14bcbb6b3d7e6ef7e19dce), [DbStore](classes_essentials_session_dbstore.class#wiki-aa463889315d37e5426871792a69aac4), [FilesStore](classes_essentials_session_filesstore.class#wiki-0ec23b428592f32af64973d061f83a78), [RedisStore](classes_essentials_session_redisstore.class#wiki-8c3d0f327d19934814a9070874765c2b), [SessionStore](classes_essentials_session_sessionstore.class#wiki-8b5a7fde5a1d4c5ceeaae9793ec90dc0)

### <a id='8c6384dda98d8864d00e29dc96179970'/>Cleanup
**INTERNAL** Cleans things up	


### <a id='a4545ad333ff41c182f4ea050e04e8b5'/>CreateId
**INTERNAL** Creates a unique object ID	


### <a id='f2a6c498fb90ee345d997f888fce3b18'/>Delete
Removes an object from the store.

Definition: `public abstract function Delete($id)`

Returns: `void`

Parameters:

 * `string $id` The object ID

### <a id='2a8eb028670e972535e8e246be645821'/>Exists
Checks, if an object is stored.

Definition: `public abstract function Exists($id)`

Returns: `bool` true or false

Parameters:

 * `string $id` The object ID

### <a id='f31e5ac5b712c152e41167b064a1bdac'/>GetStats
**INTERNAL** Used for performance testing	


### <a id='10b5b21ed1ee90eca305b558caf7d03b'/>Migrate
Changes the session ID.

Definition: `public abstract function Migrate($old_session_id, $new_session_id)`

Returns: `void`

Parameters:

 * `string $old_session_id` The old session ID

 * `string $new_session_id` The new session ID

### <a id='2bd339d85ee3b33e513359ce781b60cc'/>Restore
Loads an object from the store.

Definition: `public abstract function Restore($id)`

Returns: `mixed` The object or false

Parameters:

 * `string $id` The object ID

### <a id='fdb0c388de01d545017cdf9ccf00eb72'/>Store
Stores an object.

Definition: `public abstract function Store($obj, $id)`

Returns: `void`

Parameters:

 * `mixed $obj` Object to be stored

 * `string $id` Optional id

### <a id='06933067aafd48425d67bcb01bba5cb6'/>Update
Updates used objects.

Definition: `public abstract function Update($keep_alive=false)`

Returns: `void`

Parameters:

 * `bool $keep_alive` If true, updates the 'used' timestamps too