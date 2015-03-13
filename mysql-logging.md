[Back to home](Home.md) | [Back to mysql](mysql.md)

# Mysql logging

My experience is that mysql does not log anything on ubuntu 14.04 by default, or at least with the settings I have on current install.
Also there are 3 locations for logging.  

### syslog

* `/var/log/syslog` - (confirmed) by default no **error or query logging**

### /var/log folder

* `/var/log/mysql.log` - (confirmed) by default no **error or query logging**
* `/var/log/mysql.err` - (confirmed) by default no **error or query logging**

### /var/log/mysql folder

* `/var/log/mysql/mysql.log` - (confirmed) **YES !!** by default no **both query and error logging**
* `/var/log/mysql/mysql.err` - no logging  by default - but if you comment out the following:

(as per this article) - <http://www.pontikis.net/blog/how-and-when-to-enable-mysql-logs>

file: /etc/mysql/conf.d/mysqld_safe_syslog.cnf 
```
# [mysqld_safe]
# syslog
```
Mysql will generate some logging
e.g. restarts etc - but not full error logging. however `/var/log/mysql/mysql.log` seems to give pretty good reporting anyway.

### possible method (havent tried) to increase logging verbosity (if needed)
Then, add in `/etc/mysql/my.cnf` the following lines:

```
[mysqld_safe]
log_error=/var/log/mysql/mysql_error.log
 
[mysqld]
log_error=/var/log/mysql/mysql_error.log
```
*****
## Resources

* Good basic introduction to the logging situation in debian / Ubuntu - <http://www.pontikis.net/blog/how-and-when-to-enable-mysql-logs> 
* official docs - <http://dev.mysql.com/doc/refman/5.7/en/server-logs.html>