# Functions in file modules\/minify.php

## <a id='50b6618eb39dc6b72d0469370ec6eb22'/>minify_init
Initializes the minify module.	
Note that this module can be used best from SysAdmin!

Definition: `public function minify_init()`

Returns: `void`

## <a id='ea072699da6bb0c74549e2241bf84528'/>minify_pre_render_handler
Handler for HOOK_PRE_RENDER	
Checks if there are minified files present as sets up ScavixWDF to use them.	
Do not call this directly!

Definition: `public function minify_pre_render_handler($args)`

Returns: `void`

Parameters:

 * `mixed $args` Do not call!

## <a id='869709d47dcc88ab9fe1bdf8af379404'/>minify_forbidden
Checks if minifying a classes resources is explicitely forbidden	
Uses NoMinify attribute to check that

Definition: `public function minify_forbidden($classname)`

Returns: `bool` true or false

Parameters:

 * `string $classname` Classname to check for

## <a id='d21a9e703b7dd5d0a63a54dac779faaa'/>minify_all
Performs minifying.	
This is best called from SysAdmin.

Definition: `public function minify_all($paths, $target_base_name, $nc_argument)`

Returns: `void`

Parameters:

 * `array $paths` Array fo paths to scan for content

 * `string $target_base_name` Base name for the minify files

 * `string $nc_argument` NoCache argument to add to the filename

## <a id='6baae0fe8b569142108f6cb0d9bced3e'/>use_minified_file
**INTERNAL** Used from [minify_pre_render_handler](functions_modules_minify#wiki-ea072699da6bb0c74549e2241bf84528)().	


## <a id='f16fbbc01cc47ae8f56fcc23507f0a07'/>minify_js
**INTERNAL** Performs JavaScript minifying	


## <a id='70089f2331ef01647479c00bc1e6010e'/>minify_css
**INTERNAL** Performs CSS minifying	


## <a id='092bbaad8f54effb702354cfa7f19ba1'/>minify_css_translate_url
**INTERNAL** Translates an URL in a CSS file into something absolute	


## <a id='e7860e7a96147a7801334cf5147a529a'/>minify_collect_files
**INTERNAL** Collects files for minifying	


## <a id='7263fe3c71e3114aa0952c65cf20f5cc'/>minify_resolve_dependencies
**INTERNAL** Resolves dependencies	


## <a id='431a3992aa80a215fd2c698c584de122'/>minify_collect_from_file
**INTERNAL** Collects dependencies from a file	
