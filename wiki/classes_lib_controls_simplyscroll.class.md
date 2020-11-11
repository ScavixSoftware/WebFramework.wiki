# Classes in file lib\/controls\/simplyscroll.class.php

##  class <a id='e53be9bc166f3e98964efe323006b283'/>SimplyScroll
Wraps a simplyscroll object	
See:	
http://logicbox.net/jquery/simplyscroll	
http://logicbox.net/blog/simplyscroll-jquery-plugin	
http://plugins.jquery.com/project/simplyScroll

**Namespace**: [ScavixWDF\Controls](namespacetree#wiki-afbdd231deebc87eb0f6baa6e7bb6d72)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='cdf76d3808a974985311dcb45840c468'/>AddImage
Adds an image to the scroller.

Definition: `public function AddImage($src, $clicktarget=false, $title=false)`

Returns: [SimplyScroll](classes_lib_controls_simplyscroll.class#wiki-e53be9bc166f3e98964efe323006b283) `$this`

Parameters:

 * `string $src` Image src

 * `string $clicktarget` Controller (or id) to redirect to when image is clicked

 * `string $title` Image alt text

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($options)`

Returns: NOT DOCUMENTED

Parameters:

 * `type $options` SimplyScroll options (see http://logicbox.net/jquery/simplyscroll)