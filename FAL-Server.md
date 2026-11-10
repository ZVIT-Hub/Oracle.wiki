Being a deprecated log transportation mechanism FAL server sometimes is still used for transporting redo logs that are in gap.

Configuring FAL Server on Standby:

ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;

ALTER SYSTEM SET FAL_SERVER='ORCL_PRMS' SCOPE=BOTH;

ALTER SYSTEM SET FAL_CLIENT='ORCL_STBY2' SCOPE=BOTH;

Switching to Primary:
If the redo logs awaited in gap are big in size we set a bigger timeout for log capture and transportation done by FAL Server.

ALTER SYSTEM SET LOG_ARCHIVE_DEST_3='SERVICE=ORCL_STBY2 SYNC NET_TIMEOUT=30 REOPEN=15 VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=ORCL_STBY2' SCOPE=BOTH;

Defer and Enable transportation process on Primary after that:

ALTER SYSTEM SET LOG_ARCHIVE_DEST_STATE_3=DEFER SCOPE=BOTH;

ALTER SYSTEM SET LOG_ARCHIVE_DEST_STATE_3=ENABLE SCOPE=BOTH;

Monitor alert.log on Primary and Standby simultaneously
