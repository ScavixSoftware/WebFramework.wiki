# Classes in file modules\/zend\/pdf\/pdfdocument.class.php

##  class <a id='0656c83bb41fda09a1c0333e522555f4'/>PdfDocument
Extends <Zend_Pdf> with some useful/essential methods.

**Extends**: [Zend_Pdf](http://framework.zend.com/)

**Subclasses**: [InvoicePdf](classes_modules_invoices_invoicepdf.class#wiki-85e9351d4f95619a38bf60c8ec41304b)

### <a id='69ffc67b42d7974f4d517a83d85b7c23'/>drawImage
Drwas an image to the current page.

Definition: `public function drawImage($image, $x1, $y1, $x2, $y2)`

Returns: [PdfDocument](classes_modules_zend_pdf_pdfdocument.class#wiki-0656c83bb41fda09a1c0333e522555f4) `$this`

Parameters:

 * `mixed $image` Local path to image as string or <Zend_Pdf_Image>

 * `int $x1` X coordinate of the top left corner

 * `int $y1` Y coordinate of the top left corner

 * `int $x2` X coordinate of the bottom right corner

 * `int $y2` Y coordinate of the bottom right corner

### <a id='a14a3f6ea4198632c3e25f65d397e2b2'/>drawLine
Draws a line on the current page.

Definition: `public function drawLine($x1, $y1, $x2, $y2, $color)`

Returns: [PdfDocument](classes_modules_zend_pdf_pdfdocument.class#wiki-0656c83bb41fda09a1c0333e522555f4) `$this`

Parameters:

 * `int $x1` X coordinate of the start point

 * `int $y1` Y coordinate of the start point

 * `int $x2` X coordinate of the end point

 * `int $y2` Y coordinate of the end point

 * `string $color` Valid HTML color value, see <Zend_Pdf_Color_Html>

### <a id='27c5a9495dbabc2bca62d5edcdf0631c'/>drawRectangle
Drwas a rectangle to the current page.

Definition: `public function drawRectangle($x1, $y1, $x2, $y2, $line_color, $fill_color)`

Returns: [PdfDocument](classes_modules_zend_pdf_pdfdocument.class#wiki-0656c83bb41fda09a1c0333e522555f4) `$this`

Parameters:

 * `int $x1` X coordinate of the top left corner

 * `int $y1` Y coordinate of the top left corner

 * `int $x2` X coordinate of the bottom right corner

 * `int $y2` Y coordinate of the bottom right corner

 * `string $line_color` Valid HTML color value for the border, see <Zend_Pdf_Color_Html>

 * `string $fill_color` Valid HTML color value to fill the rectangle, see <Zend_Pdf_Color_Html>

### <a id='04018a48650a0f6c4609896ff87070ee'/>drawText
Draws text on the curren page.

Definition: `public function drawText($x, $y, $font_size, $text, $alignment=self)`

Returns: `int` Returns the height of the drawn text (to easily change the $y coordinate for the next call)

Parameters:

 * `int $x` X coordinate

 * `int $y` Y coordinate

 * `int $font_size` Font size

 * `string $text` The text to be drawn

 * `int $alignment` PdfDocument::AL_LEFT, PdfDocument::AL_CENTER or PdfDocument::AL_RIGHT

### <a id='943cb169e9daf60008011ad899155b37'/>GetCurrentPage
Gets the current active page.	
Creates one if needed.

Definition: `public function GetCurrentPage()`

Returns: `Zend_Pdf_Page` The current page

### <a id='c4741031c3d3cb6c776cf0ac94c39105'/>RenderToFile
Renders the document to a PDF file.

Definition: `public function RenderToFile($filename)`

Returns: `void`

Parameters:

 * `string $filename` Filename to store in