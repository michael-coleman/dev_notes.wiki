[home](Home) | | [PHP](php) | [PHP language and builtins](php-language)

# Dealing with Dates and Time in PHP - including timezone and locale info

------
## Dates and time

* php.net API reference - datetime - <http://php.net/manual/en/book.datetime.php>  

#### Tux radar Practical PHP - Date time section

<http://www.tuxradar.com/practicalphp/4/5/0>  
(Date Time chapters are within the **functions** section) , notably this covers the below basic PHP time / date functions  
(and others not mentioned below)  
.  
return Unix timestamp

* <http://php.net/manual/en/function.time.php>
* <http://www.tuxradar.com/practicalphp/4/5/1>
```
int time ( void )
```
Converting from a (human readable) string to Unix epoch time 

* <http://php.net/manual/en/function.strtotime.php>
* <http://www.tuxradar.com/practicalphp/4/5/2>
```
int strtotime ( string $time [, int $now = time() ] )
```
Converting to a (Human readable string)

* <http://php.net/manual/en/function.date.php>
* <http://www.tuxradar.com/practicalphp/4/5/3>
```
string date ( string $format [, int $timestamp = time() ] )
```

------

### Date time Concepts overview

**Question:** Where does PHP source the 'root' time from?

From <http://php.net/manual/en/intro.datetime.php>

> These functions allow you to get the date and time **from the server where your PHP scripts are running**.  
> You can use these functions to format the date and time in many different ways.  
> The date and time information is internally stored as a 64-bit number so all conceivably useful dates (including  
> negative years) are supported. The range is from about 292 billion years in the past to the same in the future.

------
# Timezones  and locale

## Conceptual overview
**Question**: What is the relationship between Date Time and Locale - what has precedence?
e.g. I know from Simple Invoices that when I change the following settings in `/config/config.php`

* `local.locale = en_GB` or `en_NZ` or whatever - this doesn't change anything when it comes to, smarty->now() function  anyway.  
* `phpSettings.date.timezone = Europe/London` to `Pacific/Auckland` - YES definitely changes the smarty->now() function

------
## Timezones - usage

NOTE: If no timezone is specified in PHP, PHP will fall back to **the configuration of the server itself** (confirmed Ive tested this).  
Otherwise, I believe there are 2 ways you can set timezone in PHP 

1. uncomment (by default its commented and unassigned) and assign value to `date.timezone` parameter in `php.ini` file. 
2. `date_default_timezone_set()` function (tutorial below) - <http://php.net/manual/en/function.date-default-timezone-set.php>  
Note: this accepts, as a parameter, any instance of the timezones specified in the list of PHP supported timezones below.

------
## Timezone resources

* List of timezones supported by PHP - <http://php.net/manual/en/timezones.php> 

------
## Timezone tutorials 

#### How to tutorial - PHP Timezone Function - Display time of a different country 
<https://www.youtube.com/watch?v=f36ISX0YITs>  
Covers  

* function#date_default_timezone_set - <http://php.net/manual/en/function.date-default-timezone-set.php>

```
bool date_default_timezone_set ( string $timezone_identifier )
```

