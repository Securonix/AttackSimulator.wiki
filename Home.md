# Welcome to the AttackSimulator wiki!

**Purpose**: The AttackSimulator application provides a web based application to generate data feeds that are  published via syslog. The following features are available using AttackSimulator:
* Generate events in any format
* Variable substitution within feeds (Example: Time, AccountNme, IPAddress etc)
* Simulate real production data feeds based on an "Environment"
* Built-in variable generators like randomvaluegenerator, randomstringgenerator, randomexternalipgenerator, sequentialvaluegenerator,datevaluegenerator
* Allows using Lookup information during the generation of feeds (Example: store possible protocols in a table & use these protocols in data feeds)
* Multiple users can sign into Attack Simulator & each user has their own unique environment
* Setup multiple syslog destinations  to send the data feeds

## Installation Steps:
* Pre-requsite: MySQL 5.6 & Tomcat 8
* Run the DB schema
* Deploy Tomcat
* Open Code in your IDE & Build it (AttackSimulator.war)
* DB credentials are currently in multiple files (jdbc.properties)
* Deploy war file in Tomcat (place war file in Tomcat_home/webapps)
* Start Tomcat (bin/startup.sh)

## End User Guide
* Click on First Time User/Register link
* Enter details , choose username & password to login
* Email will be sent to administrator for approval
* Once approved, you can login using the username & password provided during registration
* Generate an Environment that mimics a real world organization
** Enter number of "employees" in the company
** Enter the number of devices that should be in DMZ
** Enter the IPAddress of the syslog server & port that is open on the syslog server
** Select countries from which network traffic will be observed
* During the environment generation process, AttackSimulator will randomly pick up a set of users from the master user repository and make them part of your environment. Similarly, a set of DMZ devices will be generated & ip addresses from the countries you selected will be reserved for the events that are generated
* Now, you can download the users file in comma delimited format & use it to ingest within SNYPR
* Click on Orders tab in left panel
* Choose the data source for which you want data. Place your order
* Click on Run button to begin sending the data

## Database Schema

-- **Purpose**: Used for storing configurations for simulating an attack <br/>
**select * from attackconfiguration;** -- Schema: (feedtype, description,transactionfile <br/>
**select * from attackdefinition;** -- Schema: (feedtype, orderid, feedconfigid,userid,attackelement1,attackelement2 <br/>
**select * from attackdetails;** -- Schema: (orderid, nextorderid <br/>
**select * from attackorders;** -- Schema: (attackid,attackerid,threatid,username,secuserid,transactionfile,destinationip,destinatioportdayofattack,timeofattack,frequency <br/>

-- **Purpose:** DMZ machines for an environment <br/>
-- **Schema:** (secuserid,dmzaddress,dmzhostname) <br/>
**select * from dmzusermapping;** <br/>

-- **Purpose**: Countries for an environment <br/>
-- **Schema**: (secuserid,country) <br/>
**select * from extusermapping; <br/>**

-- Purpose: Master Table of ipaddress range per country <br/>
-- Schema: (iprangebegin,iprangeend,countrycode,country) <br/>
**select * from ipcountry;  <br/>**

-- Schema: (feedtype,configfield1,configfield2,configfield3..configfield20) <br/>
**select * from feedconfiguration;**

-- Schema: (feedconfigid,feedconfigfield,feedconfigfieldvalue) <br/>
**select * from feedconfigurationoptions; **

-- Purpose: Master Table relating feedtype to template file used to generate the events <br/>
-- Schema: (feedtype,transactionfilepath) <br/>
**select * from feedmaster; <br/>**

-- **Purpose**: List of Orders placed by a user <br/>
-- **Schema**: (userid,feedtype,frequency,startdate,enddate,destinationip,destinationport,approved,threadid,weekendfactor) <br/>
**select * from orders; <br/>**

-- **Purpose**: Stores the user information for AttackSimulator users <br/>
**select * from sec_role; <br/>**
**select * from sec_user; <br/>**
**select * from sec_user_sec_role; <br/>**

-- **Purpose**: Stores the Syslog destination for sending events <br/>
-- **Schema**:(secuserid,destinationip,destinationport) <br/>
**select * from usersyslogdetails; <br/>**

-- **Purpose**: Employee User Details in an Environment <br/>
-- **Schema**: (secuserid, userid,ipaddress1,ipaddress2,ipaddress3,workemail,lanid,account1,username,desktophostname,desktopipaddress,internalip) <br/>
**select * from sysipusermapping; <br/>**
**select * from userip; -- variable table firstname lastname ipaddress <br/>**
**select * from useripaddress; -- variable table firstname lastname ipaddress <br/>**
**select * from usermaster; -- Master table used to randomly select users from when generating an environment <br/>**
-- **Purpose**: Master table used to randomly select users from when generating an environment <br/>**
**select * from users; 

-- **Purpose**: List of variables used in Template files. <br/>
-- Variables can be of type: <br/>
-- --  **tablevaluegenerator**: parmas1: name of table to query, params2: query used - eg: department like '%Finance%'<br/>
-- -- **randomvaluegenerator**: Randomly choose an integer in range parmas1: minimum integer params2: maximum integer<br/>
-- -- **datevaluegenerator**: Randomly Generate a date in sopecified format parmas1: Format like yyyy-MM-dd'T'HH:mm:ss or even specify epoch <br/>
-- -- **sequentialvaluegenerator**: Sequentially generate integer starting from specified number parmas1: Integer <br/>
-- -- **dmztablegenerator**: Queries dmzusermapping table & picks up some dmzaddress <br/>
-- -- **randomexternalipgenerator**: Chooses IPAddress from one of the chosen countries from user environment to use in external traffic <br/>
-- -- **randomstringgenerator**: Generates a random string of specified length. params1: length of string <br/>
-- **Schema**: variablename, variablegenerator,params1, params2,params3,params4,params5 <br/>
**select * from variablemaster;** <br/>