# Functions in file modules\/creditcard.php

## <a id='edf8cdd30b41546bbc2225ea96ac97bd'/>creditcard_getnames
Returns a list of supported credit cards.

Definition: `public function creditcard_getnames()`

Returns: `array` List of supported cards

## <a id='88a9a7162fd3313395b845c64c0eded5'/>creditcard_check
Syntactically checks a credit card number.	
Valid values for $cardname are returned ny [creditcard_getnames](functions_modules_creditcard#wiki-edf8cdd30b41546bbc2225ea96ac97bd).

Definition: `public function creditcard_check($cardnumber, $cardname, $errornumber, $errortext)`

Returns: `boolean` true or false

Parameters:

 * `type $cardnumber` Number to check

 * `type $cardname` Card name

 * `type $errornumber` <b>OUT</b> The error number

 * `type $errortext` <b>OUT</b> The error message