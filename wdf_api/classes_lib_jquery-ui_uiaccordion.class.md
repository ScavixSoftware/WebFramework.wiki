# Classes in file lib\/jquery-ui\/uiaccordion.class.php

##  class <a id='0bd1d95265ae5f81a147e3cf3d2cd1b9'/>uiAccordion
Wrapper around jQueryUI Accordion	
See http://jqueryui.com/accordion/

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='67db9408419e74b242a2900b34adc89d'/>AddContentToSection
Adds Content to the specific section.

Definition: `public function AddContentToSection($section, $content)`

Returns: `void`

Parameters:

 * `string $section` the section name

 * `mixed $content` the content which will be appended

### <a id='725bae95e30bcbd40ec1f571fbfe0994'/>AddSection
Adds a Section to the accordion	
Also returns the div for the new section

Definition: `public function AddSection($section_title)`

Returns: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) the content container for the created

Parameters:

 * `string $section_title` name of the section

### <a id='9f8f53680b26c10da3b993add473b9e0'/>PreRender
**OVERRIDE** [uiControl::PreRender](classes_lib_jquery-ui_uicontrol.class#wiki-9f8f53680b26c10da3b993add473b9e0)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($options)`

Returns: NOT DOCUMENTED

Parameters:

 * `array $options` See http://api.jqueryui.com/accordion/