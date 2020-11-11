# Classes in file modules\/payment\/paymentprovider.class.php

## abstract class <a id='0b0338e43c86ba9ae611bca2aea03774'/>PaymentProvider
Payment providers must extend this class.

**Namespace**: [ScavixWDF\Payment](namespacetree#wiki-cd00062a283798146bbfb329c37272d4)

**Subclasses**: [Gate2Shop](classes_modules_payment_gate2shop.class#wiki-9108b16eb29d91556814735f87bd5dc5), [PayPal](classes_modules_payment_paypal.class#wiki-ad69e733ebae8d264bccaa38d68830e8), [TestingPaymentProvider](classes_modules_payment_testingpaymentprovider.class#wiki-93310ce0fb01fda9c188427a37e08702)

### <a id='14a3b3b2230e91cec112141c5eeb578c'/>GetCheckoutInputFields
Return any fields that need to be shown in the checkout process before the checkout can be used

Definition: `public function GetCheckoutInputFields()`

Returns: `array`

### <a id='c774e63ab988330b9985dadcaa2d2505'/>GetStartCheckoutRenderable
Return the renderable object that shows any button, form or qr code to start the checkout process

Definition: `public function GetStartCheckoutRenderable(IShopOrder $order)`

Returns: `boolean`

Parameters:

 * `IShopOrder $order` The order to get UI for

### <a id='fde9022d359fde02e66535805a589923'/>HandleIPN
Handle the IPN (called DMN at g2s, ...) call from the payment provider

Definition: `public function HandleIPN($ipndata)`

Returns: `bool|string` True if everything went well, errormessage as string otherwise

Parameters:

 * `type $ipndata` Array with IPN data (i.e. POST data) from payment provider

### <a id='5c0f102a9f4e7901ea0400f1c83d343f'/>HandleReturnFromPP
Process the user returning from the PP.

Definition: `public function HandleReturnFromPP($ipndata)`

Returns: `bool` currently always true

Parameters:

 * `mixed $ipndata` Data returned from PP

### <a id='16a8a728860a54f27c3978acaa15ba78'/>IsAvailable
Possibility to disable/enable the payment provider list

Definition: `public function IsAvailable()`

Returns: `type`

### <a id='7e4a98cbdf1c9af43860e6287b2dcc0a'/>SanitizePaymentProcessorId
Ensure a valid processor_id

Definition: `public static function SanitizePaymentProcessorId($processor_id)`

Returns: `string` One of PROCESSOR_PAYPAL or PROCESSOR_GATE2SHOP.

Parameters:

 * `string $processor_id` One of PROCESSOR_PAYPAL or PROCESSOR_GATE2SHOP.

### <a id='a4b75044cb59c749c2aa7e1e9ee61a92'/>SanitizeStatusFromPP
Correct the status from the arguments passed by the PP.

Definition: `public function SanitizeStatusFromPP($status, $ipndata)`

Returns: `string` the status

Parameters:

 * `string $status` status passed by PP

 * `array $ipndata` data from the PP

### <a id='e475730012f4dec9e78acc28e5265bd6'/>SetVar
Sets data for the PaymentProvider.

Definition: `public function SetVar($name, $value)`

Returns: [PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774) `$this`

Parameters:

 * `string $name` Argument name

 * `mixed $value` Argument value

### <a id='0d53cb984e5a96e26f27b470965f4288'/>StartCheckout
Starts the checkout process

Definition: `abstract public function StartCheckout(IShopOrder $order, $ok_url=false, $cancel_url=false)`

Returns: [Form](classes_lib_controls_form_form.class#wiki-d359c6df99b25183d81f7d728b71de0e) Must return a [Form](classes_lib_controls_form_form.class#wiki-d359c6df99b25183d81f7d728b71de0e) control

Parameters:

 * `IShopOrder $order` The order to start checkout for

 * `string $ok_url` URL to be redirected to after payment

 * `string $cancel_url` URL to be redirected to when user cancels payment