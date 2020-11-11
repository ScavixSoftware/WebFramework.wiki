# Classes in file modules\/invoices\/invoicepdf.class.php

##  class <a id='85e9351d4f95619a38bf60c8ec41304b'/>InvoicePdf
This is a PDF document with some invoice specific features.

**Extends**: [PdfDocument](classes_modules_zend_pdf_pdfdocument.class#wiki-0656c83bb41fda09a1c0333e522555f4) &raquo; [Zend_Pdf](http://framework.zend.com/)

### <a id='55c0010271ffa56800e55196d9acd283'/>AddItem
Adds an item to the invoice.

Definition: `public function AddItem($name, $amount, $price_single)`

Returns: [InvoicePdf](classes_modules_invoices_invoicepdf.class#wiki-85e9351d4f95619a38bf60c8ec41304b) `$this`

Parameters:

 * `string $name` Item name

 * `float $amount` Item amount

 * `float $price_single` Price per item

### <a id='d76e61e50109b81b2a4a4b06dded6576'/>RenderCreditnote
Prepare the variables for a credit note and generate the PDF then.

Definition: `public function RenderCreditnote()`

Returns: `void`

### <a id='5560f04f9a6923a941475c08e64ddb13'/>RenderInvoice
Prepare the variables for an invoice and generate the PDF then.

Definition: `public function RenderInvoice()`

Returns: `void`

### <a id='d7a1edd5cc53302c6278f2c36c436b8e'/>RenderPDF
Renders the PDF.	
Does not write the file! Call [writePdfToFile](functions_modules_invoices#wiki-6bb10f71c5f3fbf554204117cf8b9b75) afterwards to write the pdf file

Definition: `private function RenderPDF($add_taxes, $rev_charge_hint)`

Returns: `void`

Parameters:

 * `boolean $add_taxes` Add VAT taxes

 * `boolean $rev_charge_hint` Add the EU reverse charge hint