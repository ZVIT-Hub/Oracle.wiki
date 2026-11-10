After adding groups on Standby, we need to set a Log archive destination on Primary side:

sqlplus / as sysdba

Checking the existing destination:

SELECT
    DEST_ID,
    STATUS,
    TARGET,
    DESTINATION
FROM V$ARCHIVE_DEST WHERE STATUS != 'INACTIVE';


Adding new destination for a new standby:

ALTER SYSTEM SET LOG_ARCHIVE_DEST_3='SERVICE=ORCL_STBY2 ASYNC NOREGISTER VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=ORCL_STBY2' SCOPE=BOTH;

Activating the log transportation:

ALTER SYSTEM SET LOG_ARCHIVE_DEST_STATE_3=ENABLE SCOPE=BOTH;

Checking existing destinations again:

SELECT
    DEST_ID,
    STATUS,
    TARGET,
    DESTINATION
FROM V$ARCHIVE_DEST WHERE STATUS != 'INACTIVE';

Monitoring alert.log for potential errors


