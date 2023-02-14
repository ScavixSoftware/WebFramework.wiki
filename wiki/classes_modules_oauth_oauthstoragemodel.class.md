# Classes in file modules\/oauth\/oauthstoragemodel.class.php

##  class <a id='b4a5d5614044bb6c90dc91064a1469c4'/>OAuthStorageModel
Represents a dataset in the wdf_oauthstore table.

**Namespace**: [ScavixWDF\Model](namespacetree#wiki-94cebf04e02aa08c1ab26d403426b59d)

**Extends**: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)

### <a id='eaacfc6e91cc3f3151ac0fa785198c6e'/>ChangeLocalId
Change a (previously anonymous) local ID.

Definition: `public function ChangeLocalId($new_local_id)`

Returns: `static`

Parameters:

 * `mixed $new_local_id` The new ID for the dataset.

### <a id='d3902c00b97c93946c2dd1a6ad47f123'/>GetAnonId
Generates a anonymous local ID.	
This may be used later once the OAuth flow returns.	
Use case: Registration with OAuth without local user account.

Definition: `public static function GetAnonId()`

Returns: `mixed` The local id

### <a id='75123a1cfa4419846e9ee39334411ab9'/>GetTableName
**IMPLEMENTS** <Model::GetTableName()>	


### <a id='0ddec9606e61d8bae01ef39bc2880230'/>GetTokenData
Return oauth token data.

Definition: `public function GetTokenData()`

Returns: `array`

### <a id='13348442cc6a27032d2b4aa28b75a5d3'/>Search
Searches datasets for a local_id, optionally filtered for a provider.

Definition: `public static function Search($local_id, $provider_name=false)`

Returns: [OAuthStorageModel](classes_modules_oauth_oauthstoragemodel.class#wiki-b4a5d5614044bb6c90dc91064a1469c4)

Parameters:

 * `mixed $local_id` The local user ID

 * `string $provider_name` Optional provider filter

### <a id='f25683c37731c03c08e5305741f7d86c'/>UpdateFromOwner
**INTERNAL** Updates this datasets oauth owner data.	


### <a id='4546a800a92f11d2a21b79087b5d7eac'/>UpdateFromToken
**INTERNAL** Updates this datasets oauth token data.	


### <a id='ad3d06d03d94223fa652babc913de686'/>Validate
Checks if this dataset still contains valid OAuth data.

Definition: `public function Validate()`

Returns: `bool` True is valid, else false