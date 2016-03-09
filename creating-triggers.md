[Back to Home](Home.md) | [Back to mysql](mysql.md)


Creating triggers
=================


Heres how phpmyadmin creates a trigger (taken from a phpmyadmin database export file).
Also phpmyadmin allows you to create triggers via a gui - and its mostly straight forward, however the learge text area where you set your trigger code requires you to know the internals of a trigger loop e.g. it might look something like this ` FOR EACH ROW SET NEW.created_at = CURRENT_TIMESTAMP`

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

------ 

 Trigger discussions with Claudia
----------------------------------

*I got your trigger code working - thought you might be interested.
I highlighted what I changed so you can see,
thanks*  
.  
your trigger code  

    #!mysql
    Drop table sample;
    CREATE TABLE sample (
    sample_id int AUTO_INCREMENT PRIMARY KEY,  -- moved primary key definition to bottom  of block 
    CustName varchar(20),
    Created  TIMESTAMP DATETIME, -- made a simple datetime - the trigger will handle the autoupdate
    Updated  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP -- just used mysql's regular column definition to perform a timestamp on UPDATE's
    PRIMARY KEY(`sample_id`)   --  primary key down here now
    );
    
    -- insert into sample (CustName) values ('Claudia');    -- had to put a gap between -- and line like this "-- comment etc etc"
    -- Select * from sample;
    
    CREATE TRIGGER myTable_Updatetime  
    BEFORE INSERT ON sample FOR EACH ROW
      BEGIN -   -- removed BEGIN and END, apparently if you are only running one statement you dont need them - and I think they were causing problems
        UPDATE sample SET New.Updated=CURRENT_TIMESTAMP;   -- apparently, the trigger fires while the server is in the middle of performing the original insert - so the table is locked out (i think) so you cant do normal INSERT , UPDATE, DELETE queries with a trigger - and thats why you need the "NEW" keyword.
    Also , if you try fire a trigger on an UPDATE or INSERT and then the trigger does a UPDATE or INSERT itself - it could cause the trigger to fire again when its sees its own insert - it goes into an infinite loop!
      END;
    
    
    insert into sample (CustName, Updated) values ('Mike', CURRENT_TIMESTAMP);
    Select * from sample;
    UPDATE sample SET Updated=CURRENT_TIMESTAMP;
    Select * from sample;
    insert into sample (CustName) values ('Tom');
    Select * from sample;
    


Here is finished code :
--------------------------

trigger adds  timestamp to `created` and then later on when the record is
updated,  `updated` gets timestamped (and created stays the same) - and I just
added sleep for 9 seconds between queries, so you can see the time difference
as it happens.

    #!mysql
    Drop table IF EXISTS sample;
    CREATE TABLE sample (
    sample_id int AUTO_INCREMENT,
    CustName varchar(20),
    Created DATETIME,
    Updated TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY(`sample_id`)
    );
    
    -- insert into sample (CustName) values ('Claudia');
    -- Select * from sample;
    
    CREATE TRIGGER myTable_Updatetime  
    BEFORE INSERT ON sample FOR EACH ROW
        SET New.Created=CURRENT_TIMESTAMP;



Sql block to test the above DDL
-------------------------------

    #!mysql
    insert into sample (CustName) values ('Mike');
    Select * from sample;
    SELECT sleep(9);
    UPDATE sample SET CustName='Mike - updated' WHERE sample_id = '1';
    Select * from sample;
    SELECT sleep(9);
    insert into sample (CustName) values ('Tom');
    Select * from sample;
    SELECT sleep(9);
    UPDATE sample SET CustName='Tom - updated' WHERE sample_id = 2;
    SELECT * from sample;
