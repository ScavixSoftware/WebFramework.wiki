# Classes in file essentials\/session\/serializer.class.php

##  class <a id='a6503f935101663a5fc196e528a78907'/>Serializer
Serializer/Unserializer	
We have our very own that support some specialities like database reconnection, datetime formats, reflection,...	
As we implemented our own object storage and serialize it in one run, we can be sure that	
the referential integrity will be given.

**Namespace**: [ScavixWDF\Session](namespacetree#wiki-f4f962d579053c46c366847eaad311aa)

### <a id='32a7aaf47c67e07f529ea3feea00dec9'/>Serialize
Serializes a value	
Can be anything from complex object to bool value

Definition: `public function Serialize($data)`

Returns: `string` Serialized data string

Parameters:

 * `mixed $data` Value to serialize

### <a id='e0180a781132712484be757c4c716eeb'/>Unserialize
Restores something from a serialized data string	
Note that of course all types used in that string must be known to the unserializing application!

Definition: `public function Unserialize($data)`

Returns: `mixed` Whatever was serialized

Parameters:

 * `string $data` Serialized data