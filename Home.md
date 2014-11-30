# Personal dev docs

********

## Configuring firewall on Ubuntu server

* [introduction ufw and iptables](iptables-ufw-overview.md) - intro
* [modifying iptables rules](modifying-iptables.md) - configuring iptables
* [Saving iptables rules](persisting-rules.md) - allowing iptables rules on reboot
* [iptables rules template](iptables-template.md) - example template code for iptables config

********

## Display PHP Errors to screen (for use in development environment only)

* [Display Errors in PHP](php-errors.md) - Display PHP Errors to screen

**********
Note: in order to display errors in php, you need to set certain directives in "Error reporting" section of `php.ini`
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


