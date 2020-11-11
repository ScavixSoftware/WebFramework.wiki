# Classes in file lib\/google\/gvtable.class.php

##  class <a id='6d17a3c60aba3ff427eb1a1fb8f2b5bf'/>gvTable
A data table	
See https://google-developers.appspot.com/chart/interactive/docs/gallery/table

**Namespace**: [ScavixWDF\Google](namespacetree#wiki-16b8a3fc30ccafe840ac79ecaa37d393)

**Extends**: [GoogleVisualization](classes_lib_google_googlevisualization.class#wiki-8e0b76eaf181bf93240896711abf859b) &raquo; [GoogleControl](classes_lib_google_googlecontrol.class#wiki-fb737e17205e2271e777caea0f597892) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='4d29ea5f748c4cfda37434ce76a5e788'/>opt
**OVERRIDE** [GoogleVisualization::opt](classes_lib_google_googlevisualization.class#wiki-4d29ea5f748c4cfda37434ce76a5e788)	
Sets an option.	
Overrides parent to capture 'title' option as tables does not handle that.	
We will instead create a &ltdiv class='caption'/&gt; element with the title once the table has been rendered.

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
**OVERRIDE** [GoogleVisualization::__initialize](classes_lib_google_googlevisualization.class#wiki-e73fd58146475678530a4e335d7f34fe)	
This is WDF constructor equivalent