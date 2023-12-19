# Classes in file base\/datetimeex.class.php

##  class <a id='db78c362b1a080c25a40fccf6816153d'/>DateTimeEx
Extends [DateTime](https://www.php.net/manual/en/class.datetime.php) with sime useful methods.

**Extends**: [DateTime](https://www.php.net/manual/en/class.datetime.php)

### <a id='9d8d2d5ab12b515182a505f54db7f538'/>Age
Calculates the age in x	
Depending on $unit returns the age of the object in years, months, days, hours, minutes or secods.

Definition: `public function Age($unit, $zero_point=false)`

Returns: `float` The calculated age

Parameters:

 * `string $unit` Values: sec, min, hour, day, weeks, month, year

 * `DateTimeEx $zero_point` The point in time this DateTimeEx object shall be compared to. Defaults to [DateTimeEx::Now](classes_base_datetimeex.class#wiki-1e1cc9bdeb2f29f5480106aec7e9bc48)()

### <a id='f1f2b2fcbb82793a13c4e75d4f7b7b72'/>age_secs
**SHORTCUT** [DateTimeEx::Age](classes_base_datetimeex.class#wiki-9d8d2d5ab12b515182a505f54db7f538)(DateTimeEx::SECONDS)	


### <a id='78d828b36f532df34b0e0e4b382229a1'/>FirstDayOfMonth
Returns a new DateTimeEx object representing the first day of the month.	
If `$date` is given that date's first day of month will be returned.

Definition: `public static function FirstDayOfMonth($date=false)`

Returns: [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d) The created instance

Parameters:

 * `mixed $date` Starting point for the calculation

### <a id='d6452a8571b9103daece73d7fd828045'/>FirstDayOfWeek
Returns a new DateTimeEx object representing the first day of the week.	
If `$date` is given that date's first day of week will be returned.

Definition: `public static function FirstDayOfWeek($date=false)`

Returns: [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d) The created instance

Parameters:

 * `mixed $date` Starting point for the calculation

### <a id='ba62778e58877908d2493fc5b6dd4b39'/>FirstDayOfYear
Returns a new DateTimeEx object representing the first day of the year.	
If `$date` is given that date's first day of year will be returned.

Definition: `public static function FirstDayOfYear($date=false)`

Returns: [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d) The created instance

Parameters:

 * `mixed $date` Starting point for the calculation

### <a id='0a242d6d00de8913665fd8ecf38ce042'/>formatIso8601
**SHORTCUT** [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d)('Y-m-d\TH:i:s.v').'Z'	


### <a id='cccf8e22ca0b883dbc5b8efd393e7631'/>FromOtherTZ
Returns a new DateTimeEx from datamatching another Timzone.

Definition: `public static function FromOtherTZ($source, $other_timezone, $format=false)`

Returns: [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d)

Parameters:

 * `mixed $source` [DateTimeEx::Make](classes_base_datetimeex.class#wiki-529a05ca6c1263aab080ec4f20754411) compatible creation data

 * `string $other_timezone` The timezone $source is from

 * `string $format` Optional Format, see [DateTimeEx::Make](classes_base_datetimeex.class#wiki-529a05ca6c1263aab080ec4f20754411)

### <a id='c7f5cd7bb0e6c63ef3090570755ad44b'/>getTimestampMs
Returns the milliseconds since 1970-01-01 00:00:00.

Definition: `public function getTimestampMs()`

Returns: `int`

### <a id='049acce86eda81acfc89151ebf3133a5'/>is_future_date
Checks if this represents a date/time in the future.	
That sounds mystic, in fact just `return $this > self::Now();`

Definition: `public function is_future_date(bool $date_only=false)`

Returns: `bool` true or false

Parameters:

 * `bool $date_only` If true compared only the date part (default: false)

### <a id='5c7c07bc82f4d353023419238578b80e'/>is_past_date
Checks if this represents a date/time in the past.	
In fact just `return $this < self::Now();`

Definition: `public function is_past_date(bool $date_only=false)`

Returns: `bool` true or false

Parameters:

 * `bool $date_only` If true compared only the date part (default: false)

### <a id='e5474940dd658bb1552d748b31bb0435'/>is_today
Checks if this DateTimeEx is today.

Definition: `public function is_today()`

Returns: `bool` True if today, else false

### <a id='529a05ca6c1263aab080ec4f20754411'/>Make
Creates a new DateTimeEx object ready for method chaining.

Definition: `public static function Make($source=false, $format=false)`

Returns: [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d) The created instance

Parameters:

 * `mixed $source` [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d), [DateTime](https://www.php.net/manual/en/class.datetime.php) or anything [DateTime](https://www.php.net/manual/en/class.datetime.php) accepts in it's constructor

 * `string $format` Optional format to use when parsing $source

### <a id='1506aeeb8c3a699b1e3c87db03156428'/>midnight
Returns the midnight value.

Definition: `public function midnight()`

Returns: [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d) $this

### <a id='1e1cc9bdeb2f29f5480106aec7e9bc48'/>Now
Returns a new DateTimeEx object representing 'now'.

Definition: `public static function Now()`

Returns: [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d) The created instance

### <a id='dfd0a82c4bf37b1e90b690a22a20692e'/>Offset
Adds an offset.	
Will not modify this object but return a clone.	
$value and $interval are in fact only separated for good readability:	
```php	
$dte->Offset(1,'day')->Offset('1 day',''); // all the same	
$dte->Offset('1 day ','+ 1 year')->Offset(1,'day + 1 year'); // all the same	
```

Definition: `public function Offset($value, $interval)`

Returns: [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d) A new instance

Parameters:

 * `string $value` See [DateInterval::createFromDateString](https://www.php.net/manual/en/dateinterval.createfromdatestring.php)

 * `string $interval` See [DateInterval::createFromDateString](https://www.php.net/manual/en/dateinterval.createfromdatestring.php)

### <a id='b9c6d0b90a05f2cd7e36ec3d38916441'/>olderThan
Checks if this object is older than x	
Best to understand with some samples:	
```php	
$dte->olderThan(1,'day');	
$dte->olderThan(30,'seconds');	
$dte->olderThan(15,'months');	
```

Definition: `public function olderThan($value, $interval)`

Returns: `bool` true or false

Parameters:

 * `int $value` Offset value

 * `string $interval` Unit

### <a id='7298d5183d72f64ee2d1f114ab63b2ee'/>ot_days
**SHORTCUT** [DateTimeEx::olderThan](classes_base_datetimeex.class#wiki-b9c6d0b90a05f2cd7e36ec3d38916441)($days,DateTimeEx::DAYS)	


### <a id='515b107333f5804d27011dc5a209e02a'/>ot_hours
**SHORTCUT** [DateTimeEx::olderThan](classes_base_datetimeex.class#wiki-b9c6d0b90a05f2cd7e36ec3d38916441)($days,DateTimeEx::HOURS)	


### <a id='ea7ec86ed1d1af83c6765ff1b5e7c5bf'/>ot_mins
**SHORTCUT** [DateTimeEx::olderThan](classes_base_datetimeex.class#wiki-b9c6d0b90a05f2cd7e36ec3d38916441)($days,DateTimeEx::MINUTES)	


### <a id='1dd1c5fb7f25cd41b291d43a89e3aefd'/>Today
Returns a new DateTimeEx object representing the current day at midnight.

Definition: `public static function Today()`

Returns: [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d) The created instance

### <a id='6a0f4f3b7fb04fbba3d443087885a4bc'/>ToOtherTZ
Returns this as seem in another timezone.

Definition: `public function ToOtherTZ($other_timezone)`

Returns: [DateTimeEx](classes_base_datetimeex.class#wiki-db78c362b1a080c25a40fccf6816153d)

Parameters:

 * `string $other_timezone` Target timzone

### <a id='e2d4b33fb502e06299390d8146558d7f'/>youngerThan
Checks if this object is younger than x	
Best to understand with some samples:	
```php	
$dte->youngerThan(1,'day');	
$dte->youngerThan(30,'seconds');	
$dte->youngerThan(15,'months');	
```

Definition: `public function youngerThan($value, $interval)`

Returns: `bool` true or false

Parameters:

 * `int $value` Offset value

 * `string $interval` Unit

### <a id='c5318835ae2d2ee01b2712a515c8c490'/>yt_days
**SHORTCUT** [DateTimeEx::youngerThan](classes_base_datetimeex.class#wiki-e2d4b33fb502e06299390d8146558d7f)($days,DateTimeEx::DAYS)	


### <a id='dc12d521c9111a0935b32ada0689b3dd'/>yt_hours
**SHORTCUT** [DateTimeEx::youngerThan](classes_base_datetimeex.class#wiki-e2d4b33fb502e06299390d8146558d7f)($days,DateTimeEx::HOURS)	


### <a id='dd145ad0c2faea9d8fa47ac314ab4dd4'/>yt_mins
**SHORTCUT** [DateTimeEx::youngerThan](classes_base_datetimeex.class#wiki-e2d4b33fb502e06299390d8146558d7f)($days,DateTimeEx::MINUTES)	
