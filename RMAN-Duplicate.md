Connecting to RMAN of both instances at the same time(AUXILIARY)
Running on Standby:

rman TARGET sys/oracle@ORCL_PRMS AUXILIARY sys/oracle@ORCL_STBY2

DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE NOFILENAMECHECK SPFILE SET DB_UNIQUE_NAME='ORCL_STBY2';

Checking Instance status:

select database_role, open_mode from v$database;

It should show that stage is MOUNTED and role is PHYSICAL STANDBY

Activating first attempt of MRP0 process:

ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;

Monitoring Alert.log
