# Classes in file essentials\/logging\/requestlogentry.class.php

##  class <a id='d7c18a95478187fe07ed502f952ae9e2'/>RequestLogEntry
Represents an entry in the wdf_requests table.

**Extends**: [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)

### <a id='8c6384dda98d8864d00e29dc96179970'/>Cleanup
Cleans up entries older than a given age.

Definition: `public static function Cleanup($maxage, $limit)`

Returns: `void`

Parameters:

 * `string $maxage` Age string like '30 day' or '1 year'

 * `int $limit` Maximum number of entries to delete

### <a id='3e679cff5b3a6f6f8f32aead541a0a12'/>Drop
**INTERNAL** Drops a previously started request from the DB (discaroding it)	


### <a id='a20ddccbb6f808ec42cd66323e6c6061'/>Finish
**INTERNAL** Finishes a previously started request	


### <a id='75123a1cfa4419846e9ee39334411ab9'/>GetTableName
**IMPLEMENTS** <Model::GetTableName()>	


### <a id='7a62e4bc7057e4e939b78d2105887931'/>onBeforeOptimize
May be overridden by subclasses to perform additional actions before the table is optimized.

Definition: `protected static function onBeforeOptimize(DataSource $ds, $tablename)`

Returns: `bool`

Parameters:

 * `\ScavixWDF\Model\DataSource $ds` The datasource instance used

 * `mixed $tablename` The name of the table to be processed

### <a id='8346db516e5f3aa534827e7d6c166744'/>Optimize
Optimizes the requests table.	
Optimization will be done by renaming the table, optimizing that new table and then renaming it back.	
Of there's a new table created in the meantime, if will be renamed before and it's data will be integrated.

Definition: `public static function Optimize()`

Returns: `void`

### <a id='a6122a65eaa676f700ae68d393054a37'/>Start
**INTERNAL** Starts a new request	
