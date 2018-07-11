# Classes in file modules\/oauth_php\/signature_method\/OAuthSignatureMethod.class.php

## abstract class <a id='1e745f0a0a2a6c17bac424e25a17cce1'/>OAuthSignatureMethod
Interface for OAuth signature methods

### <a id='b068931cc450442b63f5b3d276ea4297'/>name
Return the name of this signature

Definition: `abstract public function name()`

Returns: `string`

### <a id='ac201fd270c3b96beab24f2829780ab2'/>signature
Return the signature for the given request

Definition: `abstract public function signature($request, $base_string, $consumer_secret, $token_secret)`

Returns: `string`

Parameters:

 * `$request` NOT DOCUMENTED

 * `$base_string` NOT DOCUMENTED

 * `$consumer_secret` NOT DOCUMENTED

 * `$token_secret` NOT DOCUMENTED

### <a id='e8418d1d706cd73548f9f16f1d55ad6e'/>verify
Check if the request signature corresponds to the one calculated for the request.

Definition: `abstract public function verify($request, $base_string, $consumer_secret, $token_secret, $signature)`

Returns: `string`

Parameters:

 * `$request` NOT DOCUMENTED

 * `$base_string` NOT DOCUMENTED

 * `$consumer_secret` NOT DOCUMENTED

 * `$token_secret` NOT DOCUMENTED

 * `$signature` NOT DOCUMENTED