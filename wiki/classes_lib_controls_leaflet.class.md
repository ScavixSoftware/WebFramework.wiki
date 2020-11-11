# Classes in file lib\/controls\/leaflet.class.php

##  class <a id='2e28bd90d2723f1554bf19d42895119c'/>LeafLet
HTML anchor element	
Wraped as control to allow to inherit from this class and add code for AJAX handling in that derivered classes.

**Namespace**: [ScavixWDF\Controls](namespacetree#wiki-afbdd231deebc87eb0f6baa6e7bb6d72)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='d0fdbd3dad8dff2f70179649dc4bbf07'/>AddAddress
Adds an address to the map.	
Will use geolocation API to resolve the address to a marker.

Definition: `public function AddAddress($address, $title=false)`

Returns: [LeafLet](classes_lib_controls_leaflet.class#wiki-2e28bd90d2723f1554bf19d42895119c)

Parameters:

 * `string $address` The address as string

 * `string $title` An optional title

### <a id='a986597b4a2b6265ca5c6b7f1e183995'/>AddMarker
Adds a marker to the map.

Definition: `public function AddMarker($lat, $lng, $options)`

Returns: [LeafLet](classes_lib_controls_leaflet.class#wiki-2e28bd90d2723f1554bf19d42895119c)

Parameters:

 * `float $lat` Latitute

 * `float $lng` Longitude

 * `array $options` Optional options

### <a id='9545d882ed75a677ed37a1d565e3e7db'/>AddMarkerTitled
Shortcut for a named marker.

Definition: `public function AddMarkerTitled($lat, $lng, $title, $options)`

Returns: [LeafLet](classes_lib_controls_leaflet.class#wiki-2e28bd90d2723f1554bf19d42895119c)

Parameters:

 * `float $lat` Latitude

 * `float $lng` Longitude

 * `string $title` Marker title

 * `array $options` Optional options

### <a id='836a097d4542cf958f8aad946a53c53b'/>AddPolygon
Add a polygon.

Definition: `public function AddPolygon($color, $points)`

Returns: `$this`

Parameters:

 * `string $color` HTML color

 * `array $points` Array of points

### <a id='6a1a91bc8fc084bd3a553ad3f5ef5f66'/>FindGeoLocation
Find a location using the OpenStreetMap API.

Definition: `static public function FindGeoLocation($search, $sRef=false)`

Returns: `bool|stdClass`

Parameters:

 * `string $search` Search text

 * `string $sRef` Optional referrer string to send with the query

### <a id='4d29ea5f748c4cfda37434ce76a5e788'/>opt
Sets or gets an option	
if you specify a $value will set it and retunr `$this`. else will return the option value

Definition: `public function opt($name, $value=null)`

Returns: `mixed` If setting an option returns `$this`, else returns the option value

Parameters:

 * `string $name` option name

 * `mixed $value` option value or null

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [Control::PreRender](classes_base_control.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='28c595263d16c2c45484c84626911457'/>setAutoZoom
En-/Disables auto zooming.

Definition: `public function setAutoZoom($on)`

Returns: `$this`

Parameters:

 * `bool $on` If true on, else off

### <a id='a3b8cc40ce36bc022d08c98fe0a3e37a'/>setCenterPoint
Sets the maps center point.

Definition: `public function setCenterPoint($lat, $lng)`

Returns: `mixed`

Parameters:

 * `float $lat` Latitude

 * `float $lng` Longitude

### <a id='5e0c7be0a05d4727027d5980dc8fcc9f'/>setTileProvider
Sets the tile provider.

Definition: `public function setTileProvider($name)`

Returns: `$this`

Parameters:

 * `string $name` The provider name

### <a id='f51810adfc3473acf04e9ce443c01880'/>setType
**DEPRECATED** 	


### <a id='65b15adebf1d9ae4d6c0bece4c8fb7c6'/>setUiDisabled
Disables UI controls.

Definition: `public function setUiDisabled($disabled=false)`

Returns: `$this`

Parameters:

 * `bool $disabled` If true disabled, else not

### <a id='554e74e87e1cca93d3284df2c688b243'/>setZoom
Sets the maps zoom level.

Definition: `public function setZoom($zoomlevel)`

Returns: `mixed`

Parameters:

 * `int $zoomlevel` The initial zoom level