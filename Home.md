# Welcome to the AttackSimulator wiki!

## Database Schema

-- Purpose: Template attack file
select * from attackconfiguration; -- Schema: (feedtype, description,transactionfile
select * from attackdefinition; -- Schema: (feedtype, orderid, feedconfigid,userid,attackelement1,attackelement2
select * from attackdetails; -- Schema: (orderid, nextorderid
select * from attackorders; -- Schema: (attackid,attackerid,threatid,username,secuserid,transactionfile,destinationip,destinatioportdayofattack,timeofattack,frequency

-- Purpose: DMZ machines for an environment
-- Schema: (secuserid,dmzaddress,dmzhostname)
select * from dmzusermapping;

-- Purpose: Countries for an environment
-- Schema: (secuserid,country)
select * from extusermapping;

-- Purpose: Master Table of ipaddress range per country
-- Schema: (iprangebegin,iprangeend,countrycode,country)
select * from ipcountry; 

select * from feedconfiguration; -- Schema: (feedtype,configfield1,configfield2,configfield3..configfield20)
select * from feedconfigurationoptions; -- Schema: (feedconfigid,feedconfigfield,feedconfigfieldvalue)

-- Purpose: Master Table relating feedtype to template file used to generate the events
-- Schema: (feedtype,transactionfilepath)
select * from feedmaster; 

-- Purpose: List of Orders placed by a user
-- Schema: (userid,feedtype,frequency,startdate,enddate,destinationip,destinationport,approved,threadid,weekendfactor)
select * from orders; 

select * from sec_role;
select * from sec_user;
select * from sec_user_sec_role;

-- Purpose: Syslog destination for sending events
-- Schema:(secuserid,destinationip,destinationport)
select * from usersyslogdetails;

-- Purpose: Employee User Details in an Environment
-- Schema: (secuserid, userid,ipaddress1,ipaddress2,ipaddress3,workemail,lanid,account1,username,desktophostname,desktopipaddress,internalip)
select * from sysipusermapping; 
select * from userip; -- variable table firstname lastname ipaddress
select * from useripaddress; -- variable table firstname lastname ipaddress
select * from usermaster; -- Master table used to randomly select users from when generating an environment 
select * from users; -- Master table used to randomly select users from when generating an environment

-- Purpose: List of variables used in Template files. 
-- Variables can be of type:
-- --  tablevaluegenerator: parmas1: name of table to query, params2: query used - eg: department like '%Finance%'
-- -- randomvaluegenerator: Randomly choose an integer in range parmas1: minimum integer params2: maximum integer
-- -- datevaluegenerator: Randomly Generate a date in sopecified format parmas1: Format like yyyy-MM-dd'T'HH:mm:ss or even specify epoch
-- -- sequentialvaluegenerator: Sequentially generate integer starting from specified number parmas1: Integer
-- -- dmztablegenerator: Queries dmzusermapping table & picks up some dmzaddress
-- -- randomexternalipgenerator: Chooses IPAddress from one of the chosen countries from user environment to use in external traffic
-- -- randomstringgenerator: Generates a random string of specified length. params1: length of string
-- Schema: variablename, variablegenerator,params1, params2,params3,params4,params5
select * from variablemaster;