# Classes in file essentials/resources/lessphp/lessc.inc.php

##  class <a id='72ec9d416e3447148d45e741035f415b'/>lessc
**INTERNAL** This is http://leafo.net/lessphp	
The less compiler and parser.	
Converting LESS to CSS is a three stage process. The incoming file is parsed	
by [lessc_parser](classes_essentials_resources_lessphp_lessc.inc#wiki-62a8591a574e0ef07bc6513fea27c55b) into a syntax tree, then it is compiled into another tree	
representing the CSS structure by [lessc](classes_essentials_resources_lessphp_lessc.inc#wiki-72ec9d416e3447148d45e741035f415b). The CSS tree is fed into a	
formatter, like `lessc_formatter` which then outputs CSS as a string.	
	
During the first compile, all values are *reduced*, which means that their	
types are brought to the lowest form before being dump as strings. This	
handles math equations, variable dereferences, and the like.	
	
The [parse](functions_essentials_resources_lessphp_lessc.inc#wiki-2e88eca8ada4443dd53a1261d68b5abd) function of [lessc](classes_essentials_resources_lessphp_lessc.inc#wiki-72ec9d416e3447148d45e741035f415b) is the entry point.	
	
In summary:	
	
The [lessc](classes_essentials_resources_lessphp_lessc.inc#wiki-72ec9d416e3447148d45e741035f415b) class creates an intstance of the parser, feeds it LESS code,	
then transforms the resulting tree to a CSS tree. This class also holds the	
evaluation context, such as all available mixins and variables at any given	
time.	
	
The [lessc_parser](classes_essentials_resources_lessphp_lessc.inc#wiki-62a8591a574e0ef07bc6513fea27c55b) class is only concerned with parsing its input.	
	
The `lessc_formatter` takes a CSS tree, and dumps it to a formatted string,	
handling things like indentation.

##  class <a id='62a8591a574e0ef07bc6513fea27c55b'/>lessc_parser
NOT DOCUMENTED

### <a id='4de8aa8803f1d41cf317eb0eadc2eb3c'/>assign
Consume an assignment operator
Can optionally take a name that will be set to the current property name

Definition: `protected function assign($name=null)`

Returns: NOT DOCUMENTED

Parameters:

 * `$name [default: null]` NOT DOCUMENTED

### <a id='795320b16ab9526757aa25289c8e035c'/>expHelper
recursively parse infix equation with $lhs at precedence $minP

Definition: `protected function expHelper($lhs, $minP)`

Returns: NOT DOCUMENTED

Parameters:

 * `$lhs` NOT DOCUMENTED

 * `$minP` NOT DOCUMENTED

### <a id='63973cd3ad7ccf2c8d5dce94b215f683'/>expression
Attempt to consume an expression.

Definition: `protected function expression($out)`

Returns: NOT DOCUMENTED

Parameters:

 * `$out` NOT DOCUMENTED

### <a id='2e88eca8ada4443dd53a1261d68b5abd'/>parse

NOT DOCUMENTED

### <a id='4e2f7dc3c1e9bff4e7a1b32e134140f1'/>parseChunk
Parse a single chunk off the head of the buffer and append it to the
current parse environment.
Returns false when the buffer is empty, or when there is an error.	
This function is called repeatedly until the entire document is	
parsed.	
	
This parser is most similar to a recursive descent parser. Single	
functions represent discrete grammatical rules for the language, and	
they are able to capture the text that represents those rules.	
	
Consider the function lessc::keyword(). (all parse functions are	
structured the same)	
	
The function takes a single reference argument. When calling the	
function it will attempt to match a keyword on the head of the buffer.	
If it is successful, it will place the keyword in the referenced	
argument, advance the position in the buffer, and return true. If it	
fails then it won't advance the buffer and it will return false.	
	
All of these parse functions are powered by lessc::match(), which behaves	
the same way, but takes a literal regular expression. Sometimes it is	
more convenient to use match instead of creating a new function.	
	
Because of the format of the functions, to parse an entire string of	
grammatical rules, you can chain them together using &&.	
	
But, if some of the rules in the chain succeed before one fails, then	
the buffer position will be left at an invalid state. In order to	
avoid this, lessc::seek() is used to remember and set buffer positions.	
	
Before parsing a chain, use $s = $this->seek() to remember the current	
position into $s. Then if a chain fails, use $this->seek($s) to	
go back where we started.

Definition: `protected function parseChunk()`

Returns: NOT DOCUMENTED

### <a id='9602b952913db0444a013e59553f377e'/>propertyValue

NOT DOCUMENTED

### <a id='52bb11dd75b033fadc24c413c190f474'/>throwError

NOT DOCUMENTED

### <a id='48e31d49def4afe92573021e6198bcc5'/>__construct
if we are in parens we can be more liberal with whitespace around
operators because it must evaluate to a single value and thus is less
ambiguous.	
Consider:	
property1: 10 -5; // is two numbers, 10 and -5	
property2: (10 -5); // should evaluate to 5

Definition: `public function __construct($lessc, $sourceName=null)`

Returns: NOT DOCUMENTED

Parameters:

 * `$lessc` NOT DOCUMENTED

 * `$sourceName [default: null]` NOT DOCUMENTED

##  class <a id='2cc3c1b143ab1e212fd752680a171e47'/>lessc_formatter_classic
NOT DOCUMENTED

**Subclasses**: [lessc_formatter_compressed](classes_essentials_resources_lessphp_lessc.inc#wiki-eefe4849f1aa4a1552c472eb88f44d90), [lessc_formatter_lessjs](classes_essentials_resources_lessphp_lessc.inc#wiki-250a02cbfb33c02ec14c3079ac7ce96e)

### <a id='14511f2f5564650d129ca7cabc333278'/>block

NOT DOCUMENTED

### <a id='894c97e66da43bac046d7b6412e9377d'/>indentStr

NOT DOCUMENTED

### <a id='1a8db4c996d8ed8289da5f957879ab94'/>property

NOT DOCUMENTED

##  class <a id='eefe4849f1aa4a1552c472eb88f44d90'/>lessc_formatter_compressed
NOT DOCUMENTED

**Extends**: [lessc_formatter_classic](classes_essentials_resources_lessphp_lessc.inc#wiki-2cc3c1b143ab1e212fd752680a171e47)

### <a id='894c97e66da43bac046d7b6412e9377d'/>indentStr

NOT DOCUMENTED

##  class <a id='250a02cbfb33c02ec14c3079ac7ce96e'/>lessc_formatter_lessjs
NOT DOCUMENTED

**Extends**: [lessc_formatter_classic](classes_essentials_resources_lessphp_lessc.inc#wiki-2cc3c1b143ab1e212fd752680a171e47)