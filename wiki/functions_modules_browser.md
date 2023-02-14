# Functions in file modules\/browser.php

## <a id='b565a0a16768988bbedc8e8284d63f69'/>browser_init
Initializes the browser module.

Definition: `public function browser_init()`

Returns: `void`

## <a id='19dec163628d272eba439e6a6f634c17'/>browser_is
Checks the remote browser.	
If $version is given will check the major version too, if $gt_match is true, greater versions will match too.	
Samples:	
```php	
browser_is('msie',7,false); // true for InternetExplorer 7	
browser_is('msie',7,true); // true for InternetExplorer 7, 8, 9, ...	
browser_is('msie'); // true for every InternetExplorer	
```

Definition: `public function browser_is($id, $version, $gt_match=true)`

Returns: `bool` true or false

Parameters:

 * `string $id` Browser id (msie, firefox,...)

 * `int $version` Major version to check

 * `bool $gt_match` If true greater versions match too

## <a id='9a0b02063da4c091719ff63a20528c63'/>isIE
**SHORTCUT** [browser_is](functions_modules_browser#wiki-19dec163628d272eba439e6a6f634c17)('MSIE')	


## <a id='bc48be17d44fc03f5ebad2e379a1b423'/>isIE6
**SHORTCUT** [browser_is](functions_modules_browser#wiki-19dec163628d272eba439e6a6f634c17)('MSIE',6,false)	


## <a id='54de7e4a09bd40fba66333ff35b06a3b'/>isIE7
**SHORTCUT** [browser_is](functions_modules_browser#wiki-19dec163628d272eba439e6a6f634c17)('MSIE',7,false)	


## <a id='ed0bcad480e91f3d3e2443362bad9f16'/>isIE8
**SHORTCUT** [browser_is](functions_modules_browser#wiki-19dec163628d272eba439e6a6f634c17)('MSIE',8,false)	


## <a id='e305c7882d4e8fe077eb11e02375508d'/>isIE9
**SHORTCUT** [browser_is](functions_modules_browser#wiki-19dec163628d272eba439e6a6f634c17)('MSIE',9,false)	


## <a id='b74c35eeced323b5a402eb97d9422cf3'/>isIE10
**SHORTCUT** [browser_is](functions_modules_browser#wiki-19dec163628d272eba439e6a6f634c17)('MSIE',10,false)	


## <a id='18011fcde088229219508e2be71ba149'/>isMinIE7
**SHORTCUT** [browser_is](functions_modules_browser#wiki-19dec163628d272eba439e6a6f634c17)('MSIE',7,true)	


## <a id='a2dc1c8e3e5c002255f88804c8c4104a'/>isMinIE8
**SHORTCUT** [browser_is](functions_modules_browser#wiki-19dec163628d272eba439e6a6f634c17)('MSIE',8,true)	


## <a id='fdd62f0658531916f872e7ce71f93e4d'/>isFirefox
**SHORTCUT** [browser_is](functions_modules_browser#wiki-19dec163628d272eba439e6a6f634c17)('FIREFOX')	


## <a id='b99d443ef83afadbb94800965b548e13'/>isMinFirefox3
**SHORTCUT** [browser_is](functions_modules_browser#wiki-19dec163628d272eba439e6a6f634c17)('FIREFOX',3,true)	


## <a id='6fce2118f1b23077e9b169d0d448e598'/>browserDetails
**INTERNAL** Fetches all browser information from `$_SERVER['HTTP_USER_AGENT']`	
