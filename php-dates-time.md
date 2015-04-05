[Back to home](Home.md) | [Back to PHP](php.md)

# Dealing with Dates and Time in PHP - including timezone and locale info

*******




**********
## Date time

#### php.net API reference - datetime
<http://php.net/manual/en/book.datetime.php>  
Obviously this is the main API reference guide (even though it's light on concept /begginer introductory material)  
Here are some particular useful items

* List of timezones supported by PHP - <http://php.net/manual/en/timezones.php>  

#### Tux radar Practical PHP - Date time section

<http://www.tuxradar.com/practicalphp/4/5/0>  
(Date Time chapters are within the **functions** section)  
Notably this covers the basic PHP time / date functions  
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

*************

### Date time Concepts overview

**Question:** Where does PHP source the 'root' time from?

From <http://php.net/manual/en/intro.datetime.php>

> These functions allow you to get the date and time from the server where your PHP scripts are running.  
> You can use these functions to format the date and time in many different ways.  
> The date and time information is internally stored as a 64-bit number so all conceivably useful dates (including  
> negative years) are supported. The range is from about 292 billion years in the past to the same in the future.

************

#### Introductory tutorials datetime


Provides basic intro to:  
    * `date()` function - note date function seems to 
    * 

* 

***********
## Dealing with Timezones  and locale in PHP

#### Question: What is the relationship between Date Time and Locale - what has precedence?
e.g. I know from Simple Invoices that when I change the following settings in `/config/config.php`

* `local.locale = en_GB` or `en_NZ` or whatever - this doesn't change anything when it comes to, smarty->now() function  anyway.  
* `phpSettings.date.timezone = Europe/London` to `Pacific/Auckland` - YES definitely changes the smarty->now() function

********
## Timezone tutorials 

* How to tutorial - PHP Timezone Function - Display time of a different country - <https://www.youtube.com/watch?v=f36ISX0YITs>  

