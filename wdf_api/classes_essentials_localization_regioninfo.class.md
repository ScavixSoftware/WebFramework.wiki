# Classes in file essentials\/localization\/regioninfo.class.php

##  class <a id='38a9a4294bbcafd6f7fe1dc36372170c'/>RegionInfo
This represents a region in a culture.	
Let's say this is the 'US' in 'en-US'.

**Namespace**: [ScavixWDF\Localization](namespacetree#wiki-2da43aac709b522066461eda0199dab0)

### <a id='0ff7ec80cd2469ba896ac2bedd20d6a7'/>ContainsCulture
Checks if this region contains a culture.	
Useful to check if a language is spoken in a region.

Definition: `public function ContainsCulture($culture)`

Returns: `bool` true or false

Parameters:

 * `mixed $culture` [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) or culture code

### <a id='a459c827df2d063f5eea23bc44b3b787'/>DefaultCulture
Gets the default culture.

Definition: `public function DefaultCulture()`

Returns: [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) The default culture or false on error

### <a id='36bf1b3ccc56c93387f80f2b57d4df52'/>GetCulture
Ensures the given $culture to a culture valid for this region.	
In other words: Checks all cultures that are valid for this region and returns the match.

Definition: `public function GetCulture($culture)`

Returns: [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) The found culture or false

Parameters:

 * `mixed $culture` [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534) or culture code