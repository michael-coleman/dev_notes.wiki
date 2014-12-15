[Back to home](Home.md)

## Displaying phperrors

The directives which control displaying errors in php, are in 3 locations:

* **`php.ini`** i.e. need to set certain directives in "Error reporting" section of `php.ini`
* `.htaccess` ?
* In the script itself
(Obviously the `php.ini` has priority)

************

## Quick overview
To to display errors:

*  **`php.ini` must be configured to allow error reporting**
* If `php.ini` is modified - apache2 server must be restarted to re-parse config
* PHP may allow error reporting to be overridden either in the actual php script itself or in a `.htaccess` config - but I suspect the ovverride needs to be parsed **before the error is thrown** - I havent had success with the script method

***********

## **php.ini** file location in Ubuntu:
~~~~
/etc/php5/apache2/php.ini
~~~~
If you open and read php.ini - its pretty well commented

**********

## Modifying **php.ini**

### Displaying Errors - Option 1, modify individual directives in `php.ini`
## php.ini error directives

### 2 entries in `php.ini` dictate the output of errors:
These are contained within the section beggining with:  
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;  
; Error handling and logging ;  
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;  
Note: take care to get the right line, if you do a search through the `php.ini` file, you will find many (usually commented ) instances of "display errors" or "error reporting" but the lines you are looking for will likely be uncommented i.e. they are actually being parsed, they will look something like this:  
```
453 ; Common Values:
 454 ;   E_ALL (Show all errors, warnings and notices including coding standards.)
 455 ;   E_ALL & ~E_NOTICE  (Show all errors, except for notices)
 456 ;   E_ALL & ~E_NOTICE & ~E_STRICT  (Show all errors, except for notices and coding standards warnings.)
 457 ;   E_COMPILE_ERROR|E_RECOVERABLE_ERROR|E_ERROR|E_CORE_ERROR  (Show only errors)
 458 ; Default Value: E_ALL & ~E_NOTICE & ~E_STRICT & ~E_DEPRECATED
 459 ; Development Value: E_ALL
 460 ; Production Value: E_ALL & ~E_DEPRECATED & ~E_STRICT
 461 ; http://php.net/error-reporting
 462 error_reporting = E_ALL & ~E_DEPRECATED & ~E_STRICT    {{{ THIS IS PHP's REPORTING LEVEL }}}
 463 
 464 ; This directive controls whether or not and where PHP will output errors,
 465 ; notices and warnings too. Error output is very useful during development, but
 466 ; it could be very dangerous in production environments. Depending on the code
 467 ; which is triggering the error, sensitive information could potentially leak
 468 ; out of your application such as database usernames and passwords or worse.
 469 ; It's recommended that errors be logged on production servers rather than
 470 ; having the errors sent to STDOUT.
 471 ; Possible Values:
 472 ;   Off = Do not display any errors
 473 ;   stderr = Display errors to STDERR (affects only CGI/CLI binaries!)
 474 ;   On or stdout = Display errors to STDOUT
 475 ; Default Value: On
 476 ; Development Value: On
 477 ; Production Value: Off
 478 ; http://php.net/display-errors
 479 display_errors = Off   {{{ THIS IS WHAT YOU ARE LOOKING FOR }}}


```

**IMPORTANT** the

In **production**, `display_errors` is usually set to `Off` (Which is a good thing, because error display in production sites is generally not desirable!).

However, in **development**, it should be set to `On`, so that errors get displayed. **Check**!

`error_reporting` (as of PHP 5.3) is set by default to `E_ALL & ~E_NOTICE & ~E_STRICT & ~E_DEPRECATED` (meaning, everything is shown except for notices, strict standards and deprecation notices). When in doubt, set it to `E_ALL` to display **all** the errors. **Check**!

*********

## To display errors to screen (after php.ini or htaccess is configured to allow error reporting)


**note: these dont work if you dont ovverride `php.ini`** - but if you got them working they would  provide a high level of error reporting.
```
ini_set('display_startup_errors',1);
ini_set('display_errors',1);
error_reporting(-1);
```
************
## Displaying Errors - Option 2, Replace `php.ini-production` with `php.ini-development`
For development environments its better to turn on error reporting permanantly - to show errors with meaningful messages.
location of development version in ubuntu
~~~~
/usr/share/php5/php.ini-development
~~~~
**Make a backup copy of original `php.ini`**
Replace original "production `php.ini` with development version

*******
## Resources

* [good explanation Stackoverflow](http://stackoverflow.com/questions/845021/how-to-get-useful-error-messages-in-php)
* [official php docs](http://php.net/manual/en/errorfunc.configuration.php#ini.error-reporting)
  
