# Classes in file modules\/payment\/ishoporderitem.class.php

##  interface <a id='97745ff2e14aebb2225c7647a8a059bc'/>IShopOrderItem
Order items [Model](classes_essentials_model_model.class#wiki-a559b87068921eec05086ce5485e9784)s must implement this.

**Namespace**: [ScavixWDF\Payment](namespacetree#wiki-cd00062a283798146bbfb329c37272d4)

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