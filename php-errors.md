[Back to home](Home.md)

## Displaying phperrors

In order to display errors in php, you need to turn on error reporting in 2 locations

* **`php.ini`** i.e. need to set certain directives in "Error reporting" section of `php.ini`
* In the script itself

location in Ubuntu:
~~~~
/etc/php5/apache2/php.ini
~~~~
If you open and read php.ini - its pretty well commented

## Displaying Errors - Option 1, per directives
Open `php.ini` and reconfigure appropriate directives (these values shoud be checked)
~~~~
display_errors 
~~~~
