# Classes in file modules\/oauth\/oauthhandler.class.php

##  class <a id='fff93f999631161f407e728af11bb7b5'/>OAuthHandler
Handles the complete OAuth process.

**Namespace**: [ScavixWDF\OAuth](namespacetree#wiki-fe1a5812cae9566c39d13ea1d33f2344)

### <a id='0c5c43c7900a58a998c872f937ae33ad'/>authorize
Starts the OAuth process.

Definition: `public function authorize()`

Returns: `void;`

### <a id='652760fd106d8121536f705680aa39ff'/>getProviderInstance
Creates a provider-specific handler instance.

Definition: `public function getProviderInstance()`

Returns: `\League\OAuth2\Client\Provider\AbstractProvider|null` Provider

### <a id='2cf227ab813addcab2428da642073312'/>getTokenInstance
Creates an AccessToken from given data.

Definition: `public function getTokenInstance($data)`

Returns: `\League\OAuth2\Client\Token\AccessToken` The access token

Parameters:

 * `array $data` The token data

### <a id='b6ea89f918dbe1383242e39584ec7e07'/>isAuthorized
Checks if the given model has valid oauth data.

Definition: `public function isAuthorized($model=false)`

Returns: `bool` True or false

Parameters:

 * `OAuthStorageModel|false $model` Optional model with stored oauth data