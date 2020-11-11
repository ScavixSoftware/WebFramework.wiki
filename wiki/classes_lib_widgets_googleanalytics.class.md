# Classes in file lib\/widgets\/googleanalytics.class.php

##  class <a id='49c1f6ba43ca57e6df16f92e17e5052c'/>GoogleAnalytics
Provides automatic GA tracking.

**Namespace**: [ScavixWDF\Widgets](namespacetree#wiki-3cb64abd913352e64c0ba0cfd8561c09)

**Extends**: [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($account_code, $js_varname, $track_immediately=true, $track_prefix)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $account_code` Your GA account

 * `string $js_varname` Name of the JS variable

 * `bool $track_immediately` If true calls _trackPageview() instantly

 * `string $track_prefix` Prefix for tracked events