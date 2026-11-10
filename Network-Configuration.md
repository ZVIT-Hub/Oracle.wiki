--Configuring network related files--
Configuring tnsnames.ora on Primary and Standby:

ORCL_PRMS = (DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.10)(PORT = 1521)) (CONNECT_DATA = (SERVICE_NAME = ORCL_PRMS)))

ORCL_STBY2 = (DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.30)(PORT = 1521)) (CONNECT_DATA = (SERVICE_NAME = ORCL_STBY2)))

tnsping ORCL_PRMS


Configuring listener.ora on Standby:

SID_LIST_LISTENER = (SID_LIST = (SID_DESC = (GLOBAL_DBNAME = ORCL_STBY2)(ORACLE_HOME = /u01/app/oracle/product/19.3.0/dbhome_1)(SID_NAME = ORCL_STBY2)))

Stop and start listener on Standby:

lsnrctl stop

lsnrctl start









