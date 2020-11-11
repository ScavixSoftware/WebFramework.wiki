# Functions in file modules\/invoices.php

## <a id='06916d62c1840d535c65742501246ef0'/>invoices_init
initializes the invoices module.

Definition: `public function invoices_init()`

Returns: `void`

## <a id='b848a472a21881107fb40f45230d1fc0'/>invoices_check_requirements
**INTERNAL** Checks if all invoices requirements are loaded/configured	


## <a id='c5f4f5743a52a93a8af39a2d67b1aaeb'/>invoiceStandardLogo
Returns the standard logo.	
This is defined in `cfg_get('invoices','logofile')`

Definition: `public function invoiceStandardLogo()`

Returns: `string` The path to the standard logo

## <a id='6bb10f71c5f3fbf554204117cf8b9b75'/>writePdfToFile
**SHORTCUT** [PdfDocument::RenderToFile](classes_modules_zend_pdf_pdfdocument.class#wiki-c4741031c3d3cb6c776cf0ac94c39105)($filename)	


## <a id='e9b6407f1f951dd31f83398a3dac1122'/>check_vat_number
Checks if a vat number is valid

Definition: `public function check_vat_number($vat_number)`

Returns: `bool` true if valid, else false

Parameters:

 * `type $vat_number` VAT number to be checked