# Classes in file essentials\/resources\/jquerytask.class.php

##  class <a id='7d5533b805c3bb5f08b804ea03464b15'/>jQueryTask
Processes jQuery UI Themes.	
This task will translate a jQuery UI from the Themeroller into a LESS file plus some images.	
Everything will be downloaded to a local folder.

### <a id='1828fe659ac93eb756af5af34a0bc9fc'/>GrabUI
Downloads a fully working and consistent copy of jQuery UI to a given folder.

Definition: `public function GrabUI($args)`

Returns: `void`

Parameters:

 * `mixed $args` Arguments are: target=<target folder, subfolder 'jquery-ui' will becreted> [version=<jquery-ui-version>] [<varname>=<varvalue>|url=<themeroller-url>]

### <a id='c5301693c4e792bcd5a479ef38fb8f8d'/>Run
**IMPLEMENTS** \ScavixWDF\Tasks\Task::Run()	


### <a id='04dcdf4b618187af6f1732b9b0564fb7'/>UpdateUI
Updates the standard jQuery UI assets that are delivered with the Scavix-WDF.

Definition: `public function UpdateUI($args)`

Returns: `void`

Parameters:

 * `mixed $args` Optional arguments, version=<v> may override the standard version 1.13.2