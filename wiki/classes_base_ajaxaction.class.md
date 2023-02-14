# Classes in file base\/ajaxaction.class.php

##  class <a id='a84e70a2312c5c70650d9c364e5c527f'/>AjaxAction
Helper class to build common JavaScript codes for usage in AJAX aware controls.

**Namespace**: [ScavixWDF\Base](namespacetree#wiki-eade4e71dc4bedea01b1cce359c166d0)

### <a id='01e5d3a960920007d7d29fc91d5bb81b'/>CloseConfirmation
Return JS code to close a previously generated confirmation dialog	
See [AjaxAction::Confirm](classes_base_ajaxaction.class#wiki-70d9be9b139893aa6c69b5e77e614311)

Definition: `public static function CloseConfirmation($text_base)`

Returns: `string` JS code to close the dialog if present

Parameters:

 * `string $text_base` Text base the user confirmed

### <a id='70d9be9b139893aa6c69b5e77e614311'/>Confirm
High level confirm procedure.	
This will return a standard confirmation dialog that will perform the specified action	
when OK is clicked. Will also set a session variable so that the OK action PHP side code	
can simply test with [AjaxAction::IsConfirmed](classes_base_ajaxaction.class#wiki-68b08f36828089cabbd6b6a804b3273a)($text_base) if the confirmation was really shown and accepted by the user.

Definition: `public static function Confirm($text_base, $controller, $event, $data)`

Returns: [uiConfirmation](classes_lib_jquery-ui_dialog_uiconfirmation.class#wiki-a02e0b0dde7d80937c36d0957fe18ccb) Dialog ready to be shown to the user

Parameters:

 * `string $text_base` Text constants basename (like CONFIRMATION). Confirmation will need TITLE_$text_base and TXT_$text_base

 * `mixed $controller` Controller for OK action

 * `string $event` Method for OK action

 * `array|string $data` Data for OK action

### <a id='236021ae4902bcfa8979441ad0417e8c'/>ConfirmDlg
Like [AjaxAction::Confirm](classes_base_ajaxaction.class#wiki-70d9be9b139893aa6c69b5e77e614311), but returning a Dialog that may/should be extended in code.

Definition: `public static function ConfirmDlg($text_base, $controller, $event, $data)`

Returns: `\ScavixWDF\JQueryUI\Dialog\uiFormDialog`

Parameters:

 * `string $text_base` Text constants basename (like CONFIRMATION). Confirmation will need TITLE_$text_base and TXT_$text_base

 * `mixed $controller` Controller for OK action

 * `string $event` Method for OK action

 * `array|string $data` Data for OK action

### <a id='68b08f36828089cabbd6b6a804b3273a'/>IsConfirmed
Checks if the user has seen and accepted a confirmation.	
See [AjaxAction::Confirm](classes_base_ajaxaction.class#wiki-70d9be9b139893aa6c69b5e77e614311)

Definition: `public static function IsConfirmed($text_base)`

Returns: `bool` True if user clicked OK

Parameters:

 * `string $text_base` Text base the user confirmed

### <a id='03d947a2158373c3b9d74325850cb8b9'/>Post
Creates a wdf.post call.

Definition: `public static function Post($controller, $event, $data, $callback)`

Returns: `string` Valid JS code performing wdf.post

Parameters:

 * `mixed $controller` Controller to call

 * `string $event` Method to call

 * `array|string $data` Data to be posted

 * `string $callback` JS callback method

### <a id='02a3a357710cc2a5dfdfb74ed012fb59'/>Url
Creates a valid URL to a controler('s method).

Definition: `public static function Url($controller, $event)`

Returns: `string` A valid URL for use in JavaScript wdf object

Parameters:

 * `mixed $controller` Controller object, Classname or _storage_id of the controller

 * `string $event` Optional method to be called