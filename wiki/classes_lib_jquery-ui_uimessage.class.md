# Classes in file lib\/jquery-ui\/uimessage.class.php

##  class <a id='873291e6817e3557d273bfb3454715cc'/>uiMessage
This is an inline message.	
Will use the jQueryUI standard theming.

**Namespace**: [ScavixWDF\JQueryUI](namespacetree#wiki-7471c7e0039c6c62538840305c5464f4)

**Extends**: [uiControl](classes_lib_jquery-ui_uicontrol.class#wiki-b2e070f8556fc98ac81af849577ef3ce) &raquo; [Control](classes_base_control.class#wiki-a1595abbb4c3a326636dd178757cd6c1) &raquo; [Renderable](classes_base_renderable.class#wiki-f77c38be501be6af485917f8d6525bde)

### <a id='6857eb24ed3c0638e61b153045a4b94d'/>addLine
Adds a line to the message.

Definition: `public function addLine($message, $icon)`

Returns: `static`

Parameters:

 * `mixed $message` The message to be added

 * `string $icon` Icon to be used

### <a id='f55d41237ffe00f47945766aa3a406da'/>addLines
Adds lines to the message.

Definition: `public function addLines($messages, $icon)`

Returns: `static`

Parameters:

 * `array $messages` Array of messages to be added

 * `string $icon` Icon to be used

### <a id='9516dfb15f51c7ee19a4d46b8c0dbe1d'/>append
**OVERRIDE** [Renderable::append](classes_base_renderable.class#wiki-9516dfb15f51c7ee19a4d46b8c0dbe1d)	


### <a id='9a0364b9e99bb480dd25e1f0284c8555'/>content
**OVERRIDE** [Renderable::content](classes_base_renderable.class#wiki-9a0364b9e99bb480dd25e1f0284c8555)	


### <a id='902b0d55fddef6f8d651fe1035b7d4bd'/>Error
Creates a new uiMessage as error.

Definition: `public static function Error($message, $closeable=true, $autoclose=false)`

Returns: `static` A new uiMessage

Parameters:

 * `string $message` Error text

 * `bool $closeable` Display close button true|false

 * `bool|int $autoclose` If int, represents the number of seconds until autoclose. If True will be 10 seconds, if false autoclose is disabled.

### <a id='d11c7e9c409c6ca80008c5dd01d44d1e'/>Hint
Creates a new uiMessage as hint.

Definition: `public static function Hint($message, $closeable=true, $autoclose=false)`

Returns: `static` A new uiMessage

Parameters:

 * `string $message` Hint text

 * `bool $closeable` Display close button true|false

 * `bool|int $autoclose` If int, represents the number of seconds until autoclose. If True will be 10 seconds, if false autoclose is disabled.

### <a id='3f5279fdb6fd8f17a2efc14b5dea071a'/>prependLine
Prepends a line to the message.

Definition: `public function prependLine($message, $icon)`

Returns: `static`

Parameters:

 * `mixed $message` The message to be added

 * `string $icon` Icon to be used