 
If there is already installed instance, we make sure that there is no database. Precense of an installed instance is not a problem at all. However we need to make sure that there was no database run within the existing instance, all the $ORACLE_HOME paths are empty. If yes, we should stop the existing Oracle database and drop it, running the following commands in sqlplus:


sqlplus / as sysdba 

SHUTDOWN IMMEDIATE; 

STARTUP FORCE MOUNT EXCLUSIVE RESTRICT;
 
DROP DATABASE; 


After that, we need to make sure that the $ORACLE_HOME/dbs/* catalog path is empty, so that no password files and init_ type of files remained from past database are no longer available:

rm -rf $ORACLE_HOME/dbs/* 

db_home1/ and oraInventory are remained untouched.









