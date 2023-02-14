# Functions in file modules\/mail.php

## <a id='5dcee005d2b9af9b89a3a5e58df08907'/>mail_init
Initializes the mail module.

Definition: `public function mail_init()`

Returns: `void`

## <a id='a2b3b451f9d3863ded00c35266c86535'/>mail_prepare
Prepares an email.

Definition: `public function mail_prepare($recipient, $subject, $message, $plainmessage, $attachments)`

Returns: `PHPMailer` A PHPMailer object ready to be sent.

Parameters:

 * `string $recipient` The mail recipient

 * `string $subject` The subject

 * `string $message` The message (may be HTML formatted)

 * `string $plainmessage` Optional plain message (may differ from $message)

 * `array $attachments` Array of filenames to attach

## <a id='c18f6d24fd3762ee93fc36358f8e1722'/>mail_send
Sends an email.

Definition: `public function mail_send($recipient, $subject, $message, $plainmessage, $attachments)`

Returns: `bool|string` true on success or string on error

Parameters:

 * `mixed $recipient` Email recipient as string. If $recipient is <PHPMailer> will ignore all other arguments and use this.

 * `string $subject` The subject

 * `string $message` The message (may be HTML formatted)

 * `string $plainmessage` Optional plain message (may differ from $message)

 * `array $attachments` Array of filenames to attach

## <a id='e48c02f28df9b7e1c3ac4f3dc2d3367a'/>is_mail
Checks if a string is a syntactically correct email address.

Definition: `public function is_mail($string)`

Returns: `bool` true or false

Parameters:

 * `string $string` String to check

## <a id='304662f32cb1434858f125e54df464a8'/>mail_validate
Checks for valid email address.

Definition: `public function mail_validate($email, $check_dns_too=true)`

Returns: `bool` true or false

Parameters:

 * `string $email` Value to check

 * `bool $check_dns_too` If true will check the domain part for valid DNS records too