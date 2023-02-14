# Functions in file modules\/oauth.php

## <a id='312e25e21892474c9a0dbd85446c134a'/>oauth_init
Initializes the OAuth module.

Definition: `public function oauth_init()`

Returns: `void`

## <a id='637e79618ac7aeaab3307f8894e4c5fa'/>oauth_authorize
Starts OAuth process.

Definition: `public function oauth_authorize($local_id, $provider_name, $provider_config)`

Returns: `void`

Parameters:

 * `mixed $local_id` Local user identifier

 * `string $provider_name` Name of the OAuth provider to be used

 * `array $provider_config` Provider specific config (key-value-pairs)

## <a id='8051c1ac1543b8add99f63d503d53e81'/>oauth_add_config
Add an OAuth provider config.

Definition: `public function oauth_add_config($provider_name, $client_id, $client_secret, $options)`

Returns: `void`

Parameters:

 * `string $provider_name` Name of the OAuth provider

 * `string $client_id` Client ID

 * `string $client_secret` Client Secret

 * `array $options` More (optional) options