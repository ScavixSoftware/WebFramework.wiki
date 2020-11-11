# Classes in file essentials\/translation\/translationadminbase.class.php

## abstract class <a id='fe90201953bfdbb9e433e2b6f88ac100'/>TranslationAdminBase
Base class for translation handlers.

**Namespace**: [ScavixWDF\Translation](namespacetree#wiki-23864d18a844126874bd23d175c73801)

**Extends**: [SysAdmin](classes_essentials_admin_sysadmin.class#wiki-a0a02c22a8a05cda7b40dce67cd6e622) &raquo; [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) &raquo; [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [TranslationAdmin](classes_essentials_translation_scavix_translationadmin.class#wiki-1c9350b228bf83f557a036b40603e330)

### <a id='2e975baa2d42c2dc40cb819c55c3a786'/>CreateString
Creates a new string from unknowns table.	
This transforms an unknown string (found in sourcecode) into a full translation term that can be	
edited in the translation system.

Definition: `public abstract function CreateString($term, $text)`

Returns: `void`

Parameters:

 * `string $term` The identifier (like TXT_MYSTRING1)

 * `string $text` Content, in the default application language

### <a id='b325ae2b77e4577fa4aeefdc7a48d4c3'/>DeleteString
**INTERNAL** Delete a string	


### <a id='801ab24683a4a8c433c6eb40c48bcd9d'/>Download
**INTERNAL** Download all the translation files in a ZIP archive	


### <a id='4ea7755f84f02d23876d90be2f9765cf'/>Fetch
Fetch strings from the translation system into the project.	
They will be stored in the strings directory as PHP files for easy inclusion.

Definition: `public abstract function Fetch($languages=false)`

Returns: `void`

Parameters:

 * `array $languages` Array of language codes to be fetched

### <a id='72d6d7a1885885bb55a565fd1070581a'/>Import
Import strings from the XX.inc.php translation system into the database

Definition: `public abstract function Import($languages=false, $clearbeforeimport=false)`

Returns: `void`

Parameters:

 * `array $languages` Array of language codes to be fetched

 * `bool $clearbeforeimport` If true, clears all strings before importing new ones

### <a id='d521df8412fcc8e4eaf270b4c990b511'/>NewStrings
**INTERNAL** New string page	
