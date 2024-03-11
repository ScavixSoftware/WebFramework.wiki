# Classes in file lib\/controls\/listing\/wdflistingfilter.class.php

##  class <a id='7c1d1c555e730ad0d7aa8e33cacdcc21'/>WdfListingFilter
Simple filters for [WdfListing](classes_lib_controls_listing_wdflisting.class#wiki-b37a553739f081e48b2eedc9daebc344) controls.

**Extends**: [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='0311ca2fb00a312364481fe9ecc7c333'/>addEqualsInput
Adds a EQ filter.

Definition: `public function addEqualsInput($control, $column)`

Returns: `mixed`

Parameters:

 * `mixed $control` Input control (like [TextInput](classes_lib_controls_form_textinput.class#wiki-c852755f85e80bfa21ab754f8dde93dc))

 * `mixed $column` Column name

### <a id='91158f41a42ba5da7ccd36c96987fc7f'/>addEqualsSelect
Adds a EQ [Select](classes_lib_controls_form_select.class#wiki-e0626222614bdee31951d84c64e5e9ff) control.

Definition: `public function addEqualsSelect($name, $title, $column)`

Returns: `mixed`

Parameters:

 * `mixed $name` Name-attribute for the control.

 * `mixed $title` Title-attribute for the control.

 * `mixed $column` Column name

### <a id='493b0d41d224138fe78ba1586a9546eb'/>addSearchInput
Adds a search [TextInput](classes_lib_controls_form_textinput.class#wiki-c852755f85e80bfa21ab754f8dde93dc) control.	
Note: This performs a case-insensitive substring search.

Definition: `public function addSearchInput($name, $title, $columns)`

Returns: `mixed`

Parameters:

 * `mixed $name` Name-attribute for the control.

 * `mixed $title` Title-attribute for the control.

 * `mixed $columns` Columns to search in

### <a id='d2e512f246e827d3b7bdbf414f8b7768'/>dataFromPost
**INTERNAL** 	


### <a id='d63c38c924280dd21b64e72b5cf68e1a'/>getInput
Returns an input control by name.

Definition: `public function getInput($name)`

Returns: `mixed`

Parameters:

 * `mixed $name` The control name.

### <a id='3123fd1539f08fa570ab9f5d92be0f11'/>getSql
**INTERNAL** Returns prepare SQL fragment	


### <a id='faa0c7b1433b0c97fcdc15fa47c8180f'/>getValue
Returns the value of a filter by name.

Definition: `public function getValue($name, $default=false)`

Returns: `mixed`

Parameters:

 * `mixed $name` The filter name.

 * `mixed $default` An optional default value.

### <a id='b6c42dd3d41e461b9ba48690d0260bf3'/>resetValues
**INTERNAL** Resets all filter values.	


### <a id='f83547451add6b4f2b7ca59af70cd085'/>setListing
Do not use! Use [WdfListing](classes_lib_controls_listing_wdflisting.class#wiki-b37a553739f081e48b2eedc9daebc344)::setFilter() instead.

Definition: `public function setListing($listing)`

Returns: `static`

Parameters:

 * `mixed $listing` WdfListing instance

### <a id='d8d86578aa4d5afff64c0b98a9a7bb8f'/>setValue
Sets the value of a filter by name.

Definition: `public function setValue($name, $value)`

Returns: `mixed`

Parameters:

 * `mixed $name` Filter name

 * `mixed $value` Filter value (in null is given, the value is removed)