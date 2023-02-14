# Functions in file modules\/curlwrapper.php

## <a id='c5519dbf47a2a149dbebec65dfa050ce'/>curlwrapper_init
**INTERNAL** Just init	


## <a id='6f3f11d419cb96213153413a13b4eee2'/>setDownloadProxy
Sets a proxy for all subsequent downloads.

Definition: `public function setDownloadProxy($ip, $port, $type=CURLPROXY_SOCKS5)`

Returns: `void`

Parameters:

 * `string $ip` Hostname/IP Address

 * `int|string $port` Port

 * `int $type` CURLPROXY_HTTP or CURLPROXY_SOCKS5

## <a id='36b019bb3c47475c0570a0fd18781e33'/>releaseDownloadProxy
Removes the Proxy specification set with [setDownloadProxy](functions_modules_curlwrapper#wiki-6f3f11d419cb96213153413a13b4eee2)

Definition: `public function releaseDownloadProxy()`

Returns: `void`

## <a id='965303f2b5d28e5cc7ce7b5c1b702b81'/>sendHTTPRequest
**SHORTCUT** [downloadData](functions_modules_curlwrapper#wiki-35d8ac73370165e4aebb234249c44828)($url,$postdata,$request_header,$cacheTTLsec,$request_timeout,$response_header,$cookie_file)	


## <a id='35d8ac73370165e4aebb234249c44828'/>downloadData
Downloads remote contents into a string.

Definition: `public function downloadData($url, $postdata=false, $request_header, $cacheTTLsec=false, $request_timeout, $response_header=false, $cookie_file=false)`

Returns: `string` The downloaded data

Parameters:

 * `string $url` URL to download

 * `array|string $postdata` Data to POST, associative array or string from [http_build_query](https://www.php.net/manual/en/function.http-build-query.php)

 * `array|bool $request_header` Headers to send along with the request (one entry per header)

 * `int $cacheTTLsec` If set: time to life in cache

 * `int $request_timeout` Timeout in seconds

 * `array $response_header` <b>OUT</b> Will contain the response headers

 * `string $cookie_file` Name of the cookie file to use

## <a id='51a7a76a7dd5d9e4651fe3d4c74d16d6'/>downloadFile
Downloads a file via HTTP(s).	
$url may contain username:password for basic http auth, but this is the only supported	
authentication method.	
URL Examples:	
http://myusername:andpassord

Definition: `public function downloadFile($url, $postdata=false, $request_header, $follow_location=true, $cookie_file=false)`

Returns: `array|false` Array following the rules of the $_FILES superglobal (but without the first dimension) or FALSE if an error occured. Note that $_FILES may contain an error too!

Parameters:

 * `string $url` URL to file/script to download

 * `array|bool $postdata` Optional data to post to the URI

 * `array|bool $request_header` Headers to send along with the request (one entry per header)

 * `bool $follow_location` If true follows redirects

 * `string $cookie_file` Name of the cookie file to use

## <a id='5cd12ec31ce563705aaf0ce709fcc765'/>downloadFile_header
**INTERNAL** Used to capture the downloaded files name	
