# Classes in file modules\/payment\/shoporderaddress.class.php

##  class <a id='064d187135f42d9d24f043d594a29c6c'/>ShopOrderAddress
Prototype of an Address Model.	
Your own address class must inherit from this. Usually this data is stored alongside the order itself	
so a typical [IShopOrder::GetAddress](classes_modules_payment_ishoporder.class#wiki-4b37df5000a8cd402c25b56635be5a5c) method would just create a new [ShopOrderAddress](classes_modules_payment_shoporderaddress.class#wiki-064d187135f42d9d24f043d594a29c6c) object and assign all	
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

**Namespace**: [ScavixWDF\Payment](namespacetree#wiki-cd00062a283798146bbfb329c37272d4)