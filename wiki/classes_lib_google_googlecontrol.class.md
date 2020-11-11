# Classes in file lib\/google\/googlecontrol.class.php

##  class <a id='fb737e17205e2271e777caea0f597892'/>GoogleControl
Base class for all google controls.	
Ensures all libraries are loaded correctly and stuff.

**Namespace**: [ScavixWDF\Google](namespacetree#wiki-16b8a3fc30ccafe840ac79ecaa37d393)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [gMap](classes_lib_google_gmap.class#wiki-c143d7fa9e220fbee6919ae7892e2575), [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b)

### <a id='b578dd4a981a323eabf5e6c22ce3d18b'/>AddLoaderCode
**INTERNAL** PreRender HOOK handler	


### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [Control::PreRender](classes_base_control.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='ca8f3ae138d388b70e6631bf95509908'/>setCulture
Assigns a culture to this control.	
This will be used for value formatting.

Definition: `public function setCulture(CultureInfo $ci)`

Returns: [GoogleControl](classes_lib_google_googlecontrol.class#wiki-fb737e17205e2271e777caea0f597892) `$this`

Parameters:

 * `CultureInfo $ci` The culture object

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($tag, $frozen=true, $gchartsversion)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $tag` Allows to specify another tag for the wrapper control, default for google controls is &lt;span&gt;

 * `$frozen [default: true]` NOT DOCUMENTED

 * `$gchartsversion` NOT DOCUMENTED