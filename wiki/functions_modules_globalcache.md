# Functions in file modules\/globalcache.php

## <a id='ab823ad50ef9b4b7f1e325b42dfbd195'/>globalcache_init
Initializes the globalcache module.

Definition: `public function globalcache_init()`

Returns: `void`

## <a id='2a441819fff75b3ff500afc48aea26ca'/>globalcache_cleanupkey
Cleans up a key	
Zend only allows A-Za-z0-9 characters, so everything else will be stripped out

Definition: `public function globalcache_cleanupkey($key)`

Returns: `string` Valid key

Parameters:

 * `string $key` The key to be cleaned up

## <a id='d6d04d23c263e9c2b28a38fe1b4a95fa'/>globalcache_initialize
**INTERNAL** Delayed init method	


## <a id='0eb3e5cfe13721d191b40cd231e3687e'/>globalcache_set
Save a value/object in the global cache.

Definition: `public function globalcache_set($key, $value, $ttl=false)`

Returns: `bool` true if ok, false on error

Parameters:

 * `string $key` the key of the value

 * `mixed $value` the object/string to save

 * `int $ttl` time to live (in seconds) of the caching

## <a id='e03f3e905e698e9dbc6645a45afcbcd1'/>globalcache_get
Get a value/object from the global cache.

Definition: `public function globalcache_get($key, $default=false)`

Returns: `mixed` The object from the cache or `$default`

Parameters:

 * `string $key` the key of the value

 * `mixed $default` a default return value if the key can not be found in the cache

## <a id='edae67bc428bbd3195313de28d69d234'/>globalcache_clear
Empty the whole cache.

Definition: `public function globalcache_clear()`

Returns: `bool` true if ok, false on error

## <a id='493f117e0a1b7b2256a9849ced073b3a'/>globalcache_delete
Delete a value from the global cache.

Definition: `public function globalcache_delete($key)`

Returns: `bool` true if ok, false on error

Parameters:

 * `string $key` the key of the value

## <a id='152f06e3eb3925909bf21fbf91bf8134'/>globalcache_info
Returns information about the cache usage.	
Note: this currently returns various different information and format thus needs to be streamlined.

Definition: `public function globalcache_info()`

Returns: `mixed` Cache information

## <a id='5ab129c8e28454d418a5f32f4c3b7d79'/>globalcache_list_keys
Gets a list of all keys in the cache.

Definition: `public function globalcache_list_keys()`

Returns: `array` list of all keys