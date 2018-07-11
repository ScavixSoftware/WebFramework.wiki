# Classes in file modules\/payment\/ishoporder.class.php

##  interface <a id='1c67f96d00c3c22f1ab9002cd0e3acbb'/>IShopOrder
Order [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)s must implement this interface.

**Namespace**: [ScavixWDF\Payment](namespacetree#wiki-cd00062a283798146bbfb329c37272d4)

### <a id='4084bac208fb93578848c85b59b7f697'/>DoAddVat
Checks if VAT needs to be paid.

Definition: `public function DoAddVat()`

Returns: `boolean` true or false

### <a id='c02ee5aedb85fb260e052cd6216f5ea2'/>FromOrderId
Creates an instance from an order id.

Definition: `public static function FromOrderId($order_id)`

Returns: [IShopOrder](classes_modules_payment_ishoporder.class#wiki-1c67f96d00c3c22f1ab9002cd0e3acbb) The new/loaded order [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)

Parameters:

 * `mixed $order_id` ID of order to load

### <a id='4b37df5000a8cd402c25b56635be5a5c'/>GetAddress
Gets the orders address.

Definition: `public function GetAddress()`

Returns: [ShopOrderAddress](classes_modules_payment_shoporderaddress.class#wiki-064d187135f42d9d24f043d594a29c6c) The order address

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

Returns: `array` A list of [IShopOrderItem](classes_modules_payment_ishoporderitem.class#wiki-97745ff2e14aebb2225c7647a8a059bc) objects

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

 * `int $payment_provider_type` Provider type identifier ([PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_PAYPAL, [PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_GATE2SHOP, ...)

 * `mixed $transaction_id` Transaction identifier (from the payment provider)

 * `string $statusmsg` An optional status message

### <a id='35410b18785622339b51096d89dcecea'/>SetPaid
Called when the order has been paid.	
This is a callback from the payment processor. Will be called when the customer has paid the order.

Definition: `public function SetPaid($payment_provider_type, $transaction_id, $statusmsg=false)`

Returns: `void`

Parameters:

 * `int $payment_provider_type` Provider type identifier ([PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_PAYPAL, [PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_GATE2SHOP, ...)

 * `mixed $transaction_id` Transaction identifier (from the payment provider)

 * `string $statusmsg` An optional status message

### <a id='d9e8fea9194ad4b49db82581f12a26bb'/>SetPending
Called when the order has reached pending state.	
This is a callback from the payment processor. Will be called when the customer has paid the order but the	
payment has not yet been finished/approved by the provider.

Definition: `public function SetPending($payment_provider_type, $transaction_id, $statusmsg=false)`

Returns: `void`

Parameters:

 * `int $payment_provider_type` Provider type identifier ([PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_PAYPAL, [PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_GATE2SHOP, ...)

 * `mixed $transaction_id` Transaction identifier (from the payment provider)

 * `string $statusmsg` An optional status message

### <a id='6da1ab8235835113c83c7c1d3d4909d5'/>SetRefunded
Called when the order has been refunded.	
This is a callback from the payment processor. Will be called when the payment was refunded for any reason.	
This can be reasons from the provider and/or from the customer (when he cancels the payment later).

Definition: `public function SetRefunded($payment_provider_type, $transaction_id, $statusmsg=false)`

Returns: `void`

Parameters:

 * `int $payment_provider_type` Provider type identifier ([PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_PAYPAL, [PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774)::PROCESSOR_GATE2SHOP, ...)

 * `mixed $transaction_id` Transaction identifier (from the payment provider)

 * `string $statusmsg` An optional status message