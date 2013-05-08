# Classes in file modules/payment.php

## abstract class <a id='0b0338e43c86ba9ae611bca2aea03774'/>PaymentProvider
Payment providers must extend this class.

Subclasses: [Gate2Shop](classes_modules_payment_gate2shop.class#wiki-9108b16eb29d91556814735f87bd5dc5), [PayPal](classes_modules_payment_paypal.class#wiki-ad69e733ebae8d264bccaa38d68830e8), [TestingPaymentProvider](classes_modules_payment_testingpaymentprovider.class#wiki-93310ce0fb01fda9c188427a37e08702)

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

Returns: [PaymentProvider](classes_modules_payment#wiki-0b0338e43c86ba9ae611bca2aea03774) `$this`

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

##  interface <a id='1c67f96d00c3c22f1ab9002cd0e3acbb'/>IShopOrder
Order [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)s must implement this interface.

### <a id='4084bac208fb93578848c85b59b7f697'/>DoAddVat
Checks if VAT needs to be paid.

Definition: `public function DoAddVat()`

Returns: `boolean` true or false

### <a id='c02ee5aedb85fb260e052cd6216f5ea2'/>FromOrderId
Creates an instance from an order id.

Definition: `public static function FromOrderId($order_id)`

Returns: [IShopOrder](classes_modules_payment#wiki-1c67f96d00c3c22f1ab9002cd0e3acbb) The new/loaded order [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)

Parameters:

 * `$order_id` NOT DOCUMENTED

### <a id='4b37df5000a8cd402c25b56635be5a5c'/>GetAddress
Gets the orders address.

Definition: `public function GetAddress()`

Returns: [ShopOrderAddress](classes_modules_payment#wiki-064d187135f42d9d24f043d594a29c6c) The order address

### <a id='950e130b081ab0b3b303125805b0cdef'/>GetCurrency
Gets the currency code.

Definition: `public function GetCurrency()`

Returns: `string` A valid currency code

### <a id='db1d59a39a91ba92f7c4a7cd03d225eb'/>GetInvoiceId
Gets the invoice ID.

Definition: `public function GetInvoiceId()`

Returns: `mixed` Invoice identifier

### <a id='6f393178b4e5d1b199f4b8945e7459a5'/>GetLocale
Gets the order culture code.	
See [CultureInfo](classes_essentials_localization_cultureinfo.class#wiki-b2020762724d7d4d7bb3dae9f7319534)

Definition: `public function GetLocale()`

Returns: `string` Valid culture code

### <a id='916f767a2bfa15597730d20bc9525f1c'/>GetTotalPrice
Return the total price incl. VAT (if VAT applies for the given country).

Definition: `public function GetTotalPrice($price=false)`

Returns: `float` Price including VAT (if VAT applies for the country).

Parameters:

 * `float $price` The price without VAT.

### <a id='12ddebc81910a433edf5a15b6545f9ab'/>GetTotalVat
Return the total VAT (if VAT applies for the given country).

Definition: `public function GetTotalVat()`

Returns: `float` VAT in order currency

### <a id='beda3c61335b580c936316598c784478'/>GetVatPercent
Return the total VAT percent (if VAT applies for the given country).

Definition: `public function GetVatPercent()`

Returns: `float` VAT percent

### <a id='9686fe8bba58a1c9a5dcf3cb7e545860'/>ListItems
Returns all items.

Definition: `public function ListItems()`

Returns: `array` A list of [IShopOrderItem](classes_modules_payment#wiki-97745ff2e14aebb2225c7647a8a059bc) objects

### <a id='80b3178a44c13444f8639c3662d469d5'/>SetCurrency
Sets the currency

Definition: `public function SetCurrency($currency_code)`

Returns: `void`

Parameters:

 * `string $currency_code` A valid currency code

### <a id='f3ee40fc036e28eb721e70e63dcf2234'/>SetFailed
Called when the order has failed.	
This is a callback from the payment processor. Will be called when there was an error in the payment process.	
This can be synchronous (when cutsomer aborts in then initial payment ui) or asynchronous when something goes wrong	
later in the payment processors processes.

Definition: `public function SetFailed($payment_provider_type, $transaction_id, $statusmsg=false)`

Returns: `void`

Parameters:

 * `int $payment_provider_type` Provider type identifier ([PaymentProvider](classes_modules_payment#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_PAYPAL, [PaymentProvider](classes_modules_payment#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_GATE2SHOP, ...)

 * `mixed $transaction_id` Transaction identifier (from the payment provider)

 * `string $statusmsg` An optional status message

### <a id='35410b18785622339b51096d89dcecea'/>SetPaid
Called when the order has been paid.	
This is a callback from the payment processor. Will be called when the customer has paid the order.

Definition: `public function SetPaid($payment_provider_type, $transaction_id, $statusmsg=false)`

Returns: `void`

Parameters:

 * `int $payment_provider_type` Provider type identifier ([PaymentProvider](classes_modules_payment#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_PAYPAL, [PaymentProvider](classes_modules_payment#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_GATE2SHOP, ...)

 * `mixed $transaction_id` Transaction identifier (from the payment provider)

 * `string $statusmsg` An optional status message

### <a id='d9e8fea9194ad4b49db82581f12a26bb'/>SetPending
Called when the order has reached pending state.	
This is a callback from the payment processor. Will be called when the customer has paid the order but the	
payment has not yet been finished/approved by the provider.

Definition: `public function SetPending($payment_provider_type, $transaction_id, $statusmsg=false)`

Returns: `void`

Parameters:

 * `int $payment_provider_type` Provider type identifier ([PaymentProvider](classes_modules_payment#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_PAYPAL, [PaymentProvider](classes_modules_payment#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_GATE2SHOP, ...)

 * `mixed $transaction_id` Transaction identifier (from the payment provider)

 * `string $statusmsg` An optional status message

### <a id='6da1ab8235835113c83c7c1d3d4909d5'/>SetRefunded
Called when the order has been refunded.	
This is a callback from the payment processor. Will be called when the payment was refunded for any reason.	
This can be reasons from the provider and/or from the customer (when he cancels the payment later).

Definition: `public function SetRefunded($payment_provider_type, $transaction_id, $statusmsg=false)`

Returns: `void`

Parameters:

 * `int $payment_provider_type` Provider type identifier ([PaymentProvider](classes_modules_payment#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_PAYPAL, [PaymentProvider](classes_modules_payment#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_GATE2SHOP, ...)

 * `mixed $transaction_id` Transaction identifier (from the payment provider)

 * `string $statusmsg` An optional status message

##  class <a id='064d187135f42d9d24f043d594a29c6c'/>ShopOrderAddress
Prototype of an Address Model.	
Your own address class must inherit from this. Usually this data is stored alongside the order itself	
so a typical [IShopOrder::GetAddress](classes_modules_payment#wiki-4b37df5000a8cd402c25b56635be5a5c) method would just create a new [ShopOrderAddress](classes_modules_payment#wiki-064d187135f42d9d24f043d594a29c6c) object and assign all	
properties from itself.	
```php	
class MyShopOrder implements IShopOrder	
{	
public function GetAddress()	
{	
$res = new ShopOrderAddress();	
$res->Firstname = $this->fname;	
$res->Lastname = $this->lname;	
$res->Address1 = $this->street;	
$res->Zip = $this->zip;	
$res->City = $this->city;	
$res->Email = $this->email;	
return $res;	
}	
	
// more methods	
}	
```

##  interface <a id='97745ff2e14aebb2225c7647a8a059bc'/>IShopOrderItem
Order items [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)s must implement this.

### <a id='df35b39cfb39b7eccc79e2746206283d'/>GetAmount
Gets the price per item converted into the requested currency.

Definition: `public function GetAmount($currency)`

Returns: `float` The price per item converted into $currency

Parameters:

 * `string $currency` Currency code

### <a id='d80ef0c9fc16c03753b1825ae7711848'/>GetDiscount
Gets the discount.

Definition: `public function GetDiscount()`

Returns: `float` The discount

### <a id='f14fc3f482699fb59136f8bbdebc46d4'/>GetHandling
Gets the handling cost.

Definition: `public function GetHandling()`

Returns: `float` Cost for handling

### <a id='1b85530329f31f9498113c5001135116'/>GetName
Gets the items name.

Definition: `public function GetName()`

Returns: `string` The item name

### <a id='3e5e56caed6e0251ae4e99d0c26fe6fc'/>GetQuantity
Gets the quantity.

Definition: `public function GetQuantity()`

Returns: `float` The quantity

### <a id='549c6fe7d099dc092b7916ac1fb7f45b'/>GetShipping
Gets the shipping cost.

Definition: `public function GetShipping()`

Returns: `float` Cost for shipping