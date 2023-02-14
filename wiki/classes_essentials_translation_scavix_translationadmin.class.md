# Classes in file essentials\/translation\/scavix\/translationadmin.class.php

##  class <a id='1c9350b228bf83f557a036b40603e330'/>TranslationAdmin
[SysAdmin](classes_essentials_admin_sysadmin.class#wiki-a0a02c22a8a05cda7b40dce67cd6e622) handler for translations.

**Namespace**: [ScavixWDF\Translation](namespacetree#wiki-23864d18a844126874bd23d175c73801)

**Extends**: [TranslationAdminBase](classes_essentials_translation_translationadminbase.class#wiki-fe90201953bfdbb9e433e2b6f88ac100) &raquo; [SysAdmin](classes_essentials_admin_sysadmin.class#wiki-a0a02c22a8a05cda7b40dce67cd6e622) &raquo; [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) &raquo; [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='7b501527b1381c6c4144ff896a74d8af'/>ClearJsTextBuffer
**INTERNAL** Clears the JS Text buffer to get fresh results	


### <a id='2e975baa2d42c2dc40cb819c55c3a786'/>CreateString
**INTERNAL** Create new string handler	


### <a id='4ea7755f84f02d23876d90be2f9765cf'/>Fetch
**INTERNAL** Fetch action handler	


### <a id='72d6d7a1885885bb55a565fd1070581a'/>Import
**INTERNAL** Fetch action handler	


### <a id='d19ae35612eae97f1c6d937721f8e471'/>ImportJSON
**INTERNAL** 	
Imports a file with translations into the translation system.	
File must contain vaid JSON data with key-value pairs of strings in an array.	
Sample:	
```json	
[	
{"term":"TXT_TERM1","content":"My contents of terms 1"},	
{"or":"TXT_TERM2","can_be":"My contents of terms 2"},	
{"whatever":"TXT_TERM3","wtf_too":"My contents of terms 3"}	
]	
```
Notes:	
- The key names will be ignored, only the order counts	
- The contents must be in the language defined by the `$lang` parameter	
- The uploaded file must be given as 'json_file' (`$_FILES['json_file']`)

### <a id='1063e38cb53d94d386f21227fcd84717'/>Remove
**INTERNAL** Removes a term. Removes a term from all translations.	


### <a id='904a8304056d77e4547744781b7ceb50'/>Rename
**INTERNAL** Renames a term. Sometimes you may want to correct a terms name, so use this one.	


### <a id='80bedff38f8ae8cd091e24c4a6affbd5'/>SaveString
**INTERNAL** Save string handler	


### <a id='deccbe4e9083c3b5f7cd2632722765bb'/>Translate
**INTERNAL** Entry point for translation admin.	


### <a id='ec9c5a506dcfc43fcc01916c5c9e3bf5'/>TranslateOne
**INTERNAL** Allow to translate a term in all languages	
