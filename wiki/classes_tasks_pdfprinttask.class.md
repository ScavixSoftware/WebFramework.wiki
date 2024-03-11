# Classes in file tasks\/pdfprinttask.class.php

##  class <a id='51ba2c181002cd003d3069df2fe7fd72'/>PdfPrintTask
Wraps PDF printing using puppeteer

**Extends**: [Task](classes_tasks_task.class#wiki-eaeb30f9f18e0c50b178676f3eaef45f)

### <a id='2972c42b5a8ce294b0a533b45327e8e9'/>detectPuppeteer
**INTERNAL** Checks if puppeteer is installed correctly	


### <a id='00ca4b5fa76095d69d8903ecfa966eb6'/>IsPrinterCall
Helper method to detect active puppeteer calls.	
May be used from within page renderer to detect if the call is from this task.

Definition: `public static function IsPrinterCall()`

Returns: `bool` true or false

### <a id='c5301693c4e792bcd5a479ef38fb8f8d'/>Run
Runs PDF creation.

Definition: `public function Run($args)`

Returns: `void`

Parameters:

 * `array $args` Named args: url=<url> pdf=<filename>

### <a id='b2e230f57fbae470e4f3c73b82013fb2'/>Url2Pdf
Actual PDF creation.	
This may be used sync from PHP code or async via Task.

Definition: `public static function Url2Pdf($url, $options)`

Returns: `string|false` Returns the PDF filename or false on error

Parameters:

 * `string $url` The URL to render as PDF

 * `string $options` Some parameters are available to be specified as options. See source code for details.