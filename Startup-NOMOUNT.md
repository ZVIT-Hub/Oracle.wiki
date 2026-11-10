Copying $ORACLE_HOME/dbs/orapwORCL password file from Primary to the same folder of Standby's host, renaming it to orapwORCL_STBY2 or any unique name

scp $ORACLE_HOME/dbs/orapwORCL oracle@standby-host:$ORACLE_HOME/dbs/

cd $ORACLE_HOME/dbs/

mv $ORACLE_HOME/dbs/orapwORCL $ORACLE_HOME/dbs/orapw_STBY2

creating temporary pfile and fulfilling it with basic parameters for starting standby instance in NOMOUNT mode:

vi $ORACLE_HOME/dbs/initORCL_STBY2.ora 

db_name=ORCL

db_unique_name=ORCL_STBY2

Save file and exit

sqlplus / as sysdba

STARTUP NOMOUNT

Switching to Primary and setting Log Archive Configuration, adding our Standby's Unique Name into the list of allowed list:

ALTER SYSTEM SET LOG_ARCHIVE_CONFIG='DG_CONFIG=(ORCL_PRMS,ORCL_STBY,ORCL_STBY2)' SCOPE=BOTH;






