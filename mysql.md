[Back to home](Home.md)

# Mysql

* [Allowing remote users to connect](mysql-admin.md) - Allowing remote users to connect

***********

## How to create a trigger

Heres how phpmyadmin creates a trigger (taken from a phpmyadmin database export file).
Also phpmyadmin allows you to create triggers via a gui - and its mostly straight forward, however the learge text area where you set your trigger code requires you to know the internals of a trigger loop e.g. it might look something like this ` FOR EACH ROW SET NEW.created_at = CURRENT_TIMESTAMP`

```
#!mysql
--
-- Triggers `jobs`
--
DROP TRIGGER IF EXISTS `jobs_created_at`;
DELIMITER //
CREATE TRIGGER `jobs_created_at` BEFORE INSERT ON `jobs`
 FOR EACH ROW SET NEW.created_at = CURRENT_TIMESTAMP
//
DELIMITER ;
```