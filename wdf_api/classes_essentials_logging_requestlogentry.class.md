# Classes in file essentials\/logging\/requestlogentry.class.php

##  class <a id='d7c18a95478187fe07ed502f952ae9e2'/>RequestLogEntry
Represents an entry in the wdf_requests table.

**Namespace**: [ScavixWDF\Logging](namespacetree#wiki-b897984c0d896174d161daf5d576ebde)

**Extends**: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)

### <a id='8c6384dda98d8864d00e29dc96179970'/>Cleanup
Cleans up entries older than a given age.

Definition: `public static function Cleanup($maxage)`

Returns: `void`

Parameters:

 * `string $maxage` Age string like '30 day' or '1 year'

### <a id='a20ddccbb6f808ec42cd66323e6c6061'/>Finish
**INTERNAL** Finishes a previously started request	


### <a id='75123a1cfa4419846e9ee39334411ab9'/>GetTableName
**IMPLEMENTS** <Model::GetTableName()>	


### <a id='a6122a65eaa676f700ae68d393054a37'/>Start
**INTERNAL** Starts a new request	
