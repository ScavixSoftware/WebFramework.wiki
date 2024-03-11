# Classes in file essentials\/logging\/requestlogentry.class.php

##  class <a id='d7c18a95478187fe07ed502f952ae9e2'/>RequestLogEntry
Represents an entry in the wdf_requests table.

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


### <a id='8346db516e5f3aa534827e7d6c166744'/>Optimize
Optimizes the requests table.	
Optimization will be done by renaming the table, optimizing that new table and then renaming it back.	
Of there's a new table created in the meantime, if will be renamed before and it's data will be integrated.

Definition: `public static function Optimize()`

Returns: `void`

### <a id='a6122a65eaa676f700ae68d393054a37'/>Start
**INTERNAL** Starts a new request	
