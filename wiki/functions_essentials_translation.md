# Functions in file essentials\/translation.php

## <a id='90c1dfc5c6c5201248a586a7502f41dc'/>translation_init
Initializes the translation essential.

Definition: `public function translation_init()`

Returns: `void`

## <a id='afb59a75039d78ff173dd06de6d1534f'/>translation_do_includes
**INTERNAL** Includes the translation files	


## <a id='cf27964546c31929d9c5044f684fc689'/>translation_add_function
Adds a custom translation function.	
Use this to add your own placeholder replacer function. Should accept a single argument which contains	
the string and return the ready string.	
```php	
function my_trans($text)	
{	
return str_replace('{username}',"It's Me, Mario!",$text);	
}	
translation_add_function('my_trans');	
```

Definition: `public function translation_add_function($func)`

Returns: `void`

Parameters:

 * `string $func` Name of translation function

## <a id='ff8dc8c1ce98de4b0935df03cbf2dfba'/>__translate_callback
**INTERNAL** [preg_replace_callback](https://www.php.net/manual/en/function.preg-replace-callback.php) handler	


## <a id='1c7eb6d35908ca447fb8cb54c07431d8'/>translation_add_unknown_strings
**INTERNAL** Used to add some new/unknown strings to the translation system	


## <a id='078a594953d3b142f669263e4c593045'/>noTranslate
Ensures that a specific content remains untranslated.	
This may be useful when automatic translation would match one of you texts.	
Also very good to prevent user-input from beeing translated!

Definition: `public function noTranslate($content)`

Returns: `string` Returns the string containing attributes to ensure it will not be translated (NT)

Parameters:

 * `string $content` Content to remain untranslated

## <a id='2d91a8fedc4c2b4540f6c436d35e7d53'/>detect_language
Detects the users supposed language.	
Uses [Localization::detectCulture](classes_essentials_localization_localization.class#wiki-f17c2d125db6ccba633f9c527533de00) to detect the users language.

Definition: `public function detect_language()`

Returns: `string` ISO2 code of detected language

## <a id='bcda24b9660849e0fd9f470f146774d0'/>translation_set_language
Sets the language and return the current one.

Definition: `public function translation_set_language($code_or_ci)`

Returns: `string` the previously set language

Parameters:

 * `mixed $code_or_ci` Culture code or [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534)

## <a id='ff6bf725a6c40b552333fdaa49168a6b'/>getStringLang
Like [getString](functions_essentials_translation#wiki-6dcf13197d7a5901a5ad213f34001fe4)(), but for a specific language.

Definition: `public function getStringLang($lang, $constant, $arreplace=null, $unbuffered=false)`

Returns: `string` The translated string

Parameters:

 * `string $lang` Language to get string for

 * `string $constant` String to translate

 * `array $arreplace` Array with replacement data

 * `bool $unbuffered` If true skips buffering

## <a id='1769b910d8a78077374def1e29cb77c3'/>_text
**SHORTCUT** for [getString](functions_essentials_translation#wiki-6dcf13197d7a5901a5ad213f34001fe4)($constant, $arreplace, $unbuffered, $encoding)	


## <a id='6dcf13197d7a5901a5ad213f34001fe4'/>getString
**SHORTCUT** for [getStringOrig](functions_essentials_translation#wiki-e8d4bc98f104737fc428b4d84a28beac)($constant, $arreplace, $unbuffered, $encoding)	


## <a id='e8d4bc98f104737fc428b4d84a28beac'/>getStringOrig
Returns a localized string from the current user's language.	
Replaces all placeholders in string from arreplace i.e. TXT_TEST => "this is a {tt}" with arreplace = aray("{tt}" => "test") => returns "this is a test"	
Buffers all strings on first access of this function.

Definition: `public function getStringOrig($constant, $arreplace=null, $unbuffered=false, $encoding=null)`

Returns: `string` Translated string

Parameters:

 * `string $constant` Text constant. i.e. TXT_...

 * `array $arreplace` Replacement array

 * `bool $unbuffered` Reload from session instead of from cache buffer of current script

 * `string $encoding` E.g. cp1252. Default "null" => UTF-8 will be returned

## <a id='757be5336a89adec8040b399cac90773'/>getJsString
**SHORTCUT** for [getString](functions_essentials_translation#wiki-6dcf13197d7a5901a5ad213f34001fe4) but ensuring that it is escaped for use in JS	


## <a id='00960abbc90f871bec31b3d633fb0697'/>ReplaceVariables
**INTERNAL** Replaces variables in strings	


## <a id='ffa926db127884e62432920972f6d9d9'/>getAvailableLanguages
Returns a list of all languages that have enough translated strings to be usable.

Definition: `public function getAvailableLanguages($min_percent_translated=false)`

Returns: `array` Array of language codes

Parameters:

 * `int $min_percent_translated` Specifies how many percent must be translated for a language to be 'available'

## <a id='b631934b6edb1ce69cae1b7df8bdb670'/>checkForExistingLanguage
Checks if there are translations for the given culture.

Definition: `public function checkForExistingLanguage($cultureCode)`

Returns: `string|bool` The given culture code or false

Parameters:

 * `string $cultureCode` Culture code to check for

## <a id='04ce03d99d3910fe2ce3347ce7e104d8'/>translation_known_constants
Returns a list of all known constants.

Definition: `public function translation_known_constants()`

Returns: `array` List of all constants

## <a id='8c9bc758cc875f49674a4ba06833d4c3'/>translation_skip_buffering
**INTERNAL** Skips buffering for the current call	


## <a id='00423b9c39870e252709b3b66137f06c'/>translation_string_exists
Checks if a string constant exists.	
You can use this to test if a string is a translation constant too.

Definition: `public function translation_string_exists($constant)`

Returns: `bool` true or false

Parameters:

 * `string $constant` Constant to check for existance

## <a id='e10f7e99c40513e138ee2f4374687b25'/>translation_is_valid_constant
Checks if the given text is a valid constant according to the translation regex pattern.

Definition: `public function translation_is_valid_constant($constant)`

Returns: `bool`

Parameters:

 * `string $constant` Text to be tested

## <a id='149f169c72503ab6507c500f7024f8b8'/>translation_ensure_nt
**INTERNAL** Ensures that a string will not be translated	


## <a id='41042607c869800412b9434d71e3d247'/>default_string
'Registers' a string in the translation system with a default value.	
This is used in ScavixWDF when components require user-interaction without forcing the implementor to	
create 100ths of strings as the first he must do.

Definition: `public function default_string($constant, $text)`

Returns: `string` The $constant value

Parameters:

 * `string $constant` Constant name

 * `string $text` The defauilt text

## <a id='3b84f8cfd144e7211160037ebacbf0e7'/>tds
**SHORTCUT** for [default_string](functions_essentials_translation#wiki-41042607c869800412b9434d71e3d247)($constant, $text)	


## <a id='de9f1dac804851c925ca40a7e067fc91'/>set_trans_data
**SHORTCUT** for [clear_trans_data](functions_essentials_translation#wiki-f3a5bb66414efca1b82156881897f11c)() followed by [add_trans_data](functions_essentials_translation#wiki-91e8260eb741b778b8f4bc414c5b7217)($name,$data)	


## <a id='91e8260eb741b778b8f4bc414c5b7217'/>add_trans_data
Adds data to the automatic translation system.	
Use this to add a bunch of data to the translation system.	
Sample is best to understand:	
```php	
function SomeControllersInitMethod()	
{	
$str_const = default_string('TXT_TEST','Hello {user.name}! I want to tell you all about {product.name}. Is {user.email} your email address?');	
add_trans_data('user',UserModel::Make()->eq('id',1)->current());	
add_trans_data('product',ProductModel::Make()->eq('id',1)->current());	
$this->content($str_content);	
}	
```

Definition: `public function add_trans_data($name, $data, $depth)`

Returns: `void`

Parameters:

 * `string $name` Name of the data

 * `mixed $data` The data do add. Can be int, bool string, object, array, ...

 * `int $depth` Current recursion depth. Ignore this, it's internal only.

## <a id='f3a5bb66414efca1b82156881897f11c'/>clear_trans_data
Clears the translation data store.

Definition: `public function clear_trans_data()`

Returns: `void`