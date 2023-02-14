# Functions in file modules\/payment.php

## <a id='1c11fd1b6c734495cc51e412807f5d1b'/>payment_init
Initializes the payment module.

Definition: `public function payment_init()`

Returns: `void`

## <a id='b0256f2f3e592d1394d2fb40f7468df0'/>payment_list_providers
Returns a list of payment providers.

Definition: `public function payment_list_providers()`

Returns: `array` List of [PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774) objects

## <a id='e9b6407f1f951dd31f83398a3dac1122'/>check_vat_number
Checks if a vat number is valid

Definition: `public function check_vat_number($vat_number)`

Returns: `bool` true if valid, else false

Parameters:

 * `string $vat_number` VAT number to be checked