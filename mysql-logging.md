[Back to home](Home.md) | [Back to mysql](mysql.md)

# Mysql logging

My experience is that mysql does not log anything on ubuntu 14.04 by default
Also there are 3 locations for logging.  

### syslog

* `/var/log/syslog` - (confirmed) by default no **error or query logging**

### /var/log folder

* `/var/log/mysql.log` - (confirmed) by default no **error or query logging**
* `/var/log/mysql.err` - (confirmed) by default no **error or query logging**

### /var/log/mysql folder

* `/var/log/mysql/mysql.log` - (confirmed) **YES !!** by default no **both query and error logging**
* `/var/log/mysql/mysql.err`




*****
## Resources

* Good basic introduction to the logging situation in debian / Ubuntu - <http://www.pontikis.net/blog/how-and-when-to-enable-mysql-logs> 
* official docs - <http://dev.mysql.com/doc/refman/5.7/en/server-logs.html>