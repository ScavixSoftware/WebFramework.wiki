# Classes in file lib\/google\/gmap.class.php

##  class <a id='c143d7fa9e220fbee6919ae7892e2575'/>gMap
This is a google map.	
See https://developers.google.com/maps/documentation/javascript/tutorial

**Namespace**: [ScavixWDF\Google](namespacetree#wiki-16b8a3fc30ccafe840ac79ecaa37d393)

**Extends**: [GoogleControl](classes_lib_google_googlecontrol.class#wiki-fb737e17205e2271e777caea0f597892) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='d0fdbd3dad8dff2f70179649dc4bbf07'/>AddAddress
Adds an address to the map.	
Will use googles geolocation to resolve the address to a marker.

Definition: `public function AddAddress($address, $title=false)`

Returns: [gMap](classes_lib_google_gmap.class#wiki-c143d7fa9e220fbee6919ae7892e2575) `$this`

Parameters:

 * `string $address` The address as string

 * `string $title` An optional title

### <a id='a986597b4a2b6265ca5c6b7f1e183995'/>AddMarker
Adds a marker to the map.

Definition: `public function AddMarker($lat, $lng, $options)`

Returns: [gMap](classes_lib_google_gmap.class#wiki-c143d7fa9e220fbee6919ae7892e2575) `$this`

Parameters:

 * `float $lat` Latitute

 * `float $lng` Longitude

 * `array $options` See https://developers.google.com/maps/documentation/javascript/reference#MarkerOptions

### <a id='9545d882ed75a677ed37a1d565e3e7db'/>AddMarkerTitled
Shortcut for a named marker.

Definition: `public function AddMarkerTitled($lat, $lng, $title, $options)`

Returns: [gMap](classes_lib_google_gmap.class#wiki-c143d7fa9e220fbee6919ae7892e2575) `$this`

Parameters:

 * `float $lat` Latitude

 * `float $lng` Longitude

 * `string $title` Marker title

 * `array $options` See https://developers.google.com/maps/documentation/javascript/reference#MarkerOptions

### <a id='6a1a91bc8fc084bd3a553ad3f5ef5f66'/>FindGeoLocation
Finds a geolocation from a search string.

Definition: `static public function FindGeoLocation($search)`

Returns: `mixed` An object containing formatted_address, latitude and longitude or false on error

Parameters:

 * `string $search` Search string

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [GoogleControl::PreRender](classes_lib_google_googlecontrol.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='a3b8cc40ce36bc022d08c98fe0a3e37a'/>setCenterPoint
Sets the maps center point.

Definition: `public function setCenterPoint($lat, $lng)`

Returns: [gMap](classes_lib_google_gmap.class#wiki-c143d7fa9e220fbee6919ae7892e2575) `$this`

Parameters:

 * `float $lat` Latitude

 * `float $lng` Longitude

### <a id='f51810adfc3473acf04e9ce443c01880'/>setType
Sets the maps type.

Definition: `public function setType($type)`

Returns: [gMap](classes_lib_google_gmap.class#wiki-c143d7fa9e220fbee6919ae7892e2575) `$this`

Parameters:

 * `string $type` One of gMap::ROADMAP, gMap::SATELLITE, gMap::HYBRID, gMap::TERRAIN

### <a id='65b15adebf1d9ae4d6c0bece4c8fb7c6'/>setUiDisabled
En-/Disabled the default map UI

Definition: `public function setUiDisabled($disabled=false)`

Returns: [gMap](classes_lib_google_gmap.class#wiki-c143d7fa9e220fbee6919ae7892e2575) `$this`

Parameters:

 * `bool $disabled` If true UI will be disabled

### <a id='554e74e87e1cca93d3284df2c688b243'/>setZoom
Sets the maps zoom level.

Definition: `public function setZoom($zoomlevel)`

Returns: [gMap](classes_lib_google_gmap.class#wiki-c143d7fa9e220fbee6919ae7892e2575) `$this`

Parameters:

 * `int $zoomlevel` The initial zoom level

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($options)`

Returns: NOT DOCUMENTED

Parameters:

 * `array $options` See https://developers.google.com/maps/documentation/javascript/tutorial#MapOptions