[Back to home](Home.md)

## Displaying phperrors

The directives which control displaying errors in php, are in 2 locations:

* **`php.ini`** i.e. need to set certain directives in "Error reporting" section of `php.ini`
* In the script itself
(Obviously the `php.ini` has priority)

## Quick overview
To to display errors:

*  **`php.ini` must be configured to allow error reporting**
* If `php.ini` is modified - apache2 server must be restarted to re-parse config

location in Ubuntu:
~~~~
/etc/php5/apache2/php.ini
~~~~
If you open and read php.ini - its pretty well commented

## Modifying **php.ini**

### Displaying Errors - Option 1, modify individual directives in `php.ini`
Open `php.ini` and reconfigure appropriate directives (these values shoud be checked)
~~~~
display_errors  - (Im not sure what exact syntax - but its documented within php.ini)
~~~~

### Displaying Errors - Option 2, Replace `php.ini-production` with `php.ini-development`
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
  
