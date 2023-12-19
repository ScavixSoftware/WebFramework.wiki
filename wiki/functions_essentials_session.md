# Functions in file essentials\/session.php

## <a id='15ce315bcc9578ca65870c220f80e5b3'/>session_init
Initializes the session essential.

Definition: `public function session_init()`

Returns: `void`

## <a id='7187d5531bb09ee2f438f8621ed87ff8'/>session_run
**INTERNAL** Starts the session handler.	


## <a id='161cc0a3722a5596f973aa5e2efc6658'/>unserializer_active
Checks if the unserializer is doing something.

Definition: `public function unserializer_active()`

Returns: `bool` true if running, else false

## <a id='51c3f59625962b899c03595d6cdfb284'/>equals
Tests two objects for equality.	
Checks reference-equality or storage_id equality (if storage_id is set)

Definition: `public function equals($o1, $o2, $compare_classes=true)`

Returns: `bool` true if eual, else false

Parameters:

 * `object $o1` First object to compare

 * `object $o2` Second object to compare

 * `bool $compare_classes` Seems to be deprecated

## <a id='3b07b18ff0b52229d083bfc341d86995'/>session_sanitize
**SHORTCUT** [SessionBase::Sanitize](classes_essentials_session_sessionbase.class#wiki-fd119d2b662085fa54a3dd22e0688cea)	


## <a id='22fc4916d74b39857f70d777b4c7f1e5'/>session_kill_all
Truncates the session.

Definition: `public function session_kill_all()`

Returns: `void`

## <a id='b7b182f6a178752e6badb4031ab22ee6'/>session_keep_alive
**INTERNAL** Keeps session alive	


## <a id='2dd8b3aff25f034e23b7cf6fc3b6c344'/>session_update
**INTERNAL** Keeps used stored objects alive	


## <a id='f68d2c3658a26018e43729b214bc84c9'/>request_id
**SHORTCUT** [SessionBase::RequestId](classes_essentials_session_sessionbase.class#wiki-63e990cae50543723e60745fccef173a)	


## <a id='2bcb5b3e5dce680ae57c3aae822b0fb2'/>store_object
**SHORTCUT** [SessionBase::Store](classes_essentials_session_sessionbase.class#wiki-fdb0c388de01d545017cdf9ccf00eb72)	


## <a id='024767cfb4b74c2b68f4d254252b1ab7'/>delete_object
**SHORTCUT** [SessionBase::Delete](classes_essentials_session_sessionbase.class#wiki-f2a6c498fb90ee345d997f888fce3b18)	


## <a id='433a6a5eb67b0bd03de1d37df855f9e7'/>in_object_storage
**SHORTCUT** [SessionBase::Exists](classes_essentials_session_sessionbase.class#wiki-2a8eb028670e972535e8e246be645821)	


## <a id='c91ce11bbc7571571a46d047023f284f'/>restore_object
**SHORTCUT** [SessionBase::Restore](classes_essentials_session_sessionbase.class#wiki-2bd339d85ee3b33e513359ce781b60cc)	


## <a id='c9c85650843366ace3051d93cd596c52'/>create_storage_id
**SHORTCUT** [SessionBase::CreateId](classes_essentials_session_sessionbase.class#wiki-a4545ad333ff41c182f4ea050e04e8b5)	


## <a id='cd8de859861f81657a98dc5716275966'/>regenerate_session_id
**SHORTCUT** [SessionBase::RegenerateId](classes_essentials_session_sessionbase.class#wiki-21620633bc5152e2c92b4700cce61314)	


## <a id='8a0601522693756d2b3b82535226fe19'/>generate_session_id
**SHORTCUT** [SessionBase::GenerateSessionId](classes_essentials_session_sessionbase.class#wiki-b1e2e64e3ccb40330d7f17212e2d7d20)	


## <a id='5714949caf7cff7c969af06eba7067b8'/>session_serialize
**SHORTCUT** [Serializer::Serialize](classes_essentials_session_serializer.class#wiki-32a7aaf47c67e07f529ea3feea00dec9)	


## <a id='98c2c8d64f48b58d59c07b4b0ff282e1'/>session_unserialize
**SHORTCUT** [Serializer::Unserialize](classes_essentials_session_serializer.class#wiki-e0180a781132712484be757c4c716eeb)	


## <a id='6d90be9862b7839d9d1b199e20eb5d84'/>session_needs_url_arguments
**INTERNAL** Checks if there's need to use GET arguments for session (because of missing cookies), for example if running in an iframe.	
