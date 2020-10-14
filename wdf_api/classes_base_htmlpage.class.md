# Classes in file base\/htmlpage.class.php

##  class <a id='eccd73a7ec388a7226a94ca9311e8fef'/>HtmlPage
Base class for all Html pages.	
Will perform all rendering and collect js, css, meta and more.

**Namespace**: [ScavixWDF\Base](namespacetree#wiki-eade4e71dc4bedea01b1cce359c166d0)

**Implements**: [ICallable](classes_system_objects#wiki-a59c0e8d365935597ef13eb1938e05e6)

**Extends**: [Template](classes_base_template.class#wiki-278c491bdd8a53618c149c4ac790da34) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

**Subclasses**: [SysAdmin](classes_essentials_admin_sysadmin.class#wiki-a0a02c22a8a05cda7b40dce67cd6e622)

### <a id='8868a8ff0a6f03cb1daf58a955c20e3d'/>addCss
Adds a link tag (type=css) to the page	
Like this: &lt;link rel='stylesheet' type='text/css' href='$src'/&gt;

Definition: `public function addCss($src, $key)`

Returns: [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) `$this`

Parameters:

 * `string $src` The src attribute

 * `string $key` Optional data-key attribute for the link tag

### <a id='a225983979de43f8beec8814ec49a883'/>addDocReady
Adds code to the document ready event.

Definition: `public function addDocReady($js_code, $jq_wrapped=true)`

Returns: [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) `$this`

Parameters:

 * `mixed $js_code` JS code as string or array

 * `bool $jq_wrapped` If true adds the code to the ready event handler, else will be added inline into the head script element

### <a id='e1b0a2014ecda0a1abadb0f099fb9487'/>addHeaderRaw
Adds raw code to the header

Definition: `public function addHeaderRaw($code, $pre=false)`

Returns: [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) `$this`

Parameters:

 * `string $code` The raw code

 * `bool $pre` Should it be added before the standard css and js files in the header?

### <a id='60f82c59bda55222eb5d67f716bef359'/>AddIE9PinningTask
Adds a task to the InternetExplorer 'Jump List'	
See http://msdn.microsoft.com/en-us/library/ie/gg491725%28v=vs.85%29.aspx

Definition: `public function AddIE9PinningTask($name, $url, $icon_url, $window_type)`

Returns: [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) `$this`

Parameters:

 * `string $name` The task name that appears in the Jump List

 * `string $url` The address that is launched when the item is clicked

 * `string $icon_url` The icon resource that appears next to the task in the Jump List

 * `string $window_type` One of 'tab', 'self' or 'window'

### <a id='b4208478c93bd343b20c8a4faece619c'/>addJs
Adds a script tag to the page	
Like this: &lt;script type='text/javascript' src='$src'&gt;&lt;/script&gt;

Definition: `public function addJs($src, $key)`

Returns: [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) `$this`

Parameters:

 * `string $src` The src attribute

 * `string $key` Optional data-key attribute for the script tag

### <a id='0d1a7db3358cda90ba29cd86161c36b5'/>addLink
Adds a link tag to the page	
Like this: &lt;link rel='$rel' type='$type' title='$title' href='$href'/&gt;

Definition: `public function addLink($rel, $href, $type, $title)`

Returns: [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) `$this`

Parameters:

 * `string $rel` The rel attribute

 * `string $href` The href attribute

 * `string $type` The type attribute

 * `string $title` The title attribute

### <a id='2f5175560542441bce11885cfd38e856'/>addMeta
Adds a meta tag to the page	
Like this &lt;meta name='$name' content='$content' scheme='$scheme'/&gt;

Definition: `public function addMeta($name, $content, $scheme, $type)`

Returns: [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) `$this`

Parameters:

 * `string $name` The name

 * `string $content` The content

 * `string $scheme` The scheme

 * `string $type` The meta-tags name ('name','http-equiv',...)

### <a id='ba12deb139f325b2eef42ee4bdf4897e'/>AddPolyfills
Adds polyfill to the rendered HTML page.	
This feature uses https://polyfill.io to magically make your	
website work in nearly every browser.

Definition: `public static function AddPolyfills($pf)`

Returns: `void`

Parameters:

 * `array|string $pf` Requested polyfills

### <a id='037d52bd3647c64f92e9fe5fd4376b89'/>SetIE9PinningData
Sets InternetExplorer 'Pinned Site Metadata'	
See http://msdn.microsoft.com/en-us/library/ie/gg491732%28v=vs.85%29.aspx

Definition: `public function SetIE9PinningData($application, $tooltip, $start_url, $button_color=false)`

Returns: [HtmlPage](classes_base_htmlpage.class#wiki-eccd73a7ec388a7226a94ca9311e8fef) `$this`

Parameters:

 * `string $application` See [application-name](http://msdn.microsoft.com/en-us/library/ie/gg491732%28v=vs.85%29.aspx#application-name)

 * `string $tooltip` See [msapplication-tooltip](http://msdn.microsoft.com/en-us/library/ie/gg491732%28v=vs.85%29.aspx#msapplication-tooltip)

 * `string $start_url` See [msapplication-starturl](http://msdn.microsoft.com/en-us/library/ie/gg491732%28v=vs.85%29.aspx#msapplication-starturl)

 * `string $button_color` See [msapplication-navbutton-color](http://msdn.microsoft.com/en-us/library/ie/gg491732%28v=vs.85%29.aspx#msapplication-navbutton-color)

### <a id='2c457306ffece3e9320051be76a1b4d5'/>WdfRender
**OVERRIDE** [Template::WdfRender](classes_base_template.class#wiki-2c457306ffece3e9320051be76a1b4d5)	


### <a id='15c7cbab98febe16433287cfce8c1f6d'/>WdfRenderAsRoot
**OVERRIDE** [Template::WdfRenderAsRoot](classes_base_template.class#wiki-15c7cbab98febe16433287cfce8c1f6d)	


### <a id='e73fd58146475678530a4e335d7f34fe'/>__initialize
This is WDF constructor equivalent

Definition: `public function __initialize($title, $body_class=false)`

Returns: NOT DOCUMENTED

Parameters:

 * `string $title` Page title

 * `string $body_class` Optional value for the class attribute of the &lt;body&gt; element