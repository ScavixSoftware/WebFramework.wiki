# Classes in file lib\/jquery-ui\/uicontrol.class.php

##  class <a id='b2e070f8556fc98ac81af849577ef3ce'/>uiControl
Base class for all jQueryUI controls	
This ensures that all resources are loaded. Also provides some basic methods for Icon handling.

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [uiAccordion](classes_lib_jquery-ui_uiaccordion.class#wiki-0bd1d95265ae5f81a147e3cf3d2cd1b9), [uiAutocomplete](classes_lib_jquery-ui_uiautocomplete.class#wiki-5878a43709b204174d673cba2c89aa0e), [uiButton](classes_lib_jquery-ui_uibutton.class#wiki-5e904064988fda78cbf907dbf1dc9293), [uiButtonSet](classes_lib_jquery-ui_uibuttonset.class#wiki-18d517626b83f4dbf0146d1a9ed3d168), [uiContainer](classes_lib_jquery-ui_uicontainer.class#wiki-6ac97d2f6ea159e00070ecb6d3dd5800), [uiCurrencyInput](classes_lib_jquery-ui_slider_uicurrencyinput.class#wiki-296a2b5a495aa468d0b13c0931b1e082), [uiDatePicker](classes_lib_jquery-ui_uidatepicker.class#wiki-6d37b080f8a224acfbb4314cea184b80), [uiDialog](classes_lib_jquery-ui_dialog_uidialog.class#wiki-afe7677de4b2801983c9b4f86648fd1a), [uiMessage](classes_lib_jquery-ui_uimessage.class#wiki-873291e6817e3557d273bfb3454715cc), [uiNavigation](classes_lib_jquery-ui_uinavigation.class#wiki-4c07ec3f37605cba60bb88fd88f3fb85), [uiPercentageInput](classes_lib_jquery-ui_slider_uipercentageinput.class#wiki-0056cb4fd0547260c763225183f245b7), [uiSelectMenu](classes_lib_jquery-ui_uiselectmenu.class#wiki-c23e14433cdb97aa2da8a6f1f959ede2), [uiSlider](classes_lib_jquery-ui_slider_uislider.class#wiki-9dc0a2e82605ed5137a281d3e3ec7466), [uiStarSelect](classes_lib_jquery-ui_uistarselect.class#wiki-36bc24afae1dffe2d7ef76a1aabd33ad), [uiTabs](classes_lib_jquery-ui_uitabs.class#wiki-822db4d3e2b540d2f72d6a9ac8032520), [uiTimeInput](classes_lib_jquery-ui_slider_uitimeinput.class#wiki-264dd5c70ae4e5079563967fc36eb18a), [uiTreeView](classes_lib_jquery-ui_uitreeview.class#wiki-6866d79c9c16f07e6f78610966129cd7)

### <a id='235a2f24c89c28b3e94afab97d5d1d1d'/>Draggable
Add draggable init code to the uiControl.

Definition: `public function Draggable($options)`

Returns: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) $this

Parameters:

 * `array $options` See http://api.jqueryui.com/draggable/

### <a id='84f3b1ef144469b76caf8e83be8549d2'/>Droppable
Add droppable init code to the uiControl.

Definition: `public function Droppable($options)`

Returns: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) $this

Parameters:

 * `array $options` See http://api.jqueryui.com/droppable/

### <a id='817434295a673aed431435658b65d9a7'/>Icon
Ensures that an icon is valid	
Checks agains the valid jQuery UI icons and return is, if present.	
Else throws an Exception.	
Have a look at the theme roller for valid icons: http://jqueryui.com/themeroller/

Definition: `public static function Icon($icon_to_test)`

Returns: `string` The icon string as given in like 'circle-plus'

Parameters:

 * `string $icon_to_test` Name of the icon like 'circle-plus'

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


### <a id='aff10bf1618da00a8a80b74044e719b2'/>Resizable
Add resizable init code to the uiControl.

Definition: `public function Resizable($options)`

Returns: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) $this

Parameters:

 * `array $options` See http://api.jqueryui.com/resizable/