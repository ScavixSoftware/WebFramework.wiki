# Classes in file modules\/payment\/gate2shop.class.php

##  class <a id='9108b16eb29d91556814735f87bd5dc5'/>Gate2Shop
Gate2Shop payment provider.

**Namespace**: [ScavixWDF\Payment](namespacetree#wiki-cd00062a283798146bbfb329c37272d4)

**Extends**: [PaymentProvider](classes_modules_payment_paymentprovider.class#wiki-0b0338e43c86ba9ae611bca2aea03774)

### <a id='f60d934289f1939477ad1062af4e832b'/>CheckIPNCall
Verify that the IPN is a valid IPN call from G2S

Definition: `private function CheckIPNCall(IShopOrder $order, $ipndata)`

Returns: NOT DOCUMENTED

Parameters:

 * `$order` NOT DOCUMENTED

 * `$ipndata` NOT DOCUMENTED

### <a id='fde9022d359fde02e66535805a589923'/>HandleIPN
**OVERRIDE** [PaymentProvider::HandleIPN](classes_modules_payment_paymentprovider.class#wiki-fde9022d359fde02e66535805a589923)	


### <a id='5c0f102a9f4e7901ea0400f1c83d343f'/>HandleReturnFromPP
**OVERRIDE** [PaymentProvider::HandleReturnFromPP](classes_modules_payment_paymentprovider.class#wiki-5c0f102a9f4e7901ea0400f1c83d343f)	


### <a id='a4b75044cb59c749c2aa7e1e9ee61a92'/>SanitizeStatusFromPP
**OVERRIDE** [PaymentProvider::SanitizeStatusFromPP](classes_modules_payment_paymentprovider.class#wiki-a4b75044cb59c749c2aa7e1e9ee61a92)	


### <a id='0d53cb984e5a96e26f27b470965f4288'/>StartCheckout
**OVERRIDE** [PaymentProvider::StartCheckout](classes_modules_payment_paymentprovider.class#wiki-0d53cb984e5a96e26f27b470965f4288)	
