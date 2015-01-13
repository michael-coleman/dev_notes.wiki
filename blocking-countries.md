[Back to home](Home.md) | [Back to security](security.md)

# Mass blocking of entire countries - generally overview 
See Iptables or apache for country wide blocks specific to those services

************

## Online services that provide ip address lists for blocking

### ip2location[.]com 
This service is probably the **easiest to use** free service that I have seen, and would be good for a **MANUAL - 1 off snapshot of IP addresses** - and may provide the option for dynamically serving an updated list of  IP addresses.

* select the countries you want to block
* select the method, iptables, htaccess etc and 
* Download  a file that is **pre-formatted** with IPTABLES rules or htaccess rules etc

<http://www.ip2location.com/free/visitor-blocker>  

### ipdeny[.]com
This site  seems may be useful for a more advanced/difficult  option of using a **regularly updated** list of IP addresses.  
It seems to only provide the IP addresses themselves - rather than pre formatted - Iptables or htaccess ready files.  

* site - <http://www.ipdeny.com/ipblocks/>
* here is a tutorial on using a shell script which dynamically refreshes its ip address list using ipdeny as a source -  <http://www.cyberciti.biz/faq/block-entier-country-using-iptables/>


************

## Resources

* doing a search on server fault provides lots of good leads - <http://serverfault.com/search?q=block+countries>

