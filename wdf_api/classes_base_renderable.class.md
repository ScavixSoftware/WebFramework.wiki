# Classes in file base/renderable.class.php

## abstract class <a id='f77c38be501be6af485917f8d6525bde'/>Renderable
Base class for all HTML related stuff.

**Namespace**: [ScavixWDF\Base](namespacetree#wiki-eade4e71dc4bedea01b1cce359c166d0)

**Subclasses**: [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1), [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34)

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
Renders this control.	
Extending classes must implement this ([Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1), [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34)).

Definition: `public abstract function WdfRender()`

Returns: `string` The rendered control

### <a id='15c7cbab98febe16433287cfce8c1f6d'/>WdfRenderAsRoot
Renders this control as controller.	
Extending classes must implement this ([Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1), [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34)).

Definition: `public abstract function WdfRenderAsRoot()`

Returns: `string` The rendered control