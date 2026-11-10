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


Sometimes there is a log awaited by Standby which we need to push manually. By monitoring alert.log we see that a STANDBY is waiting for a particular log, indicating its sequence. Knowing the sequence we switch to Primary and search for its physical path:

SELECT NAME FROM V$ARCHIVED_LOG WHERE SEQUENCE# = 10 AND ARCHIVED = 'YES';

Finding the log archive destination we send it to the remote Standby server using:

scp /fra/ORCL_PRMS/archivelog/2026_10_28/o1_mf_1_10_og25fh2l_.arc oracle@192.168.56.30:/tmp/

Switching to Standby we need to register this missing log immediately, cancelling running active recovery process firstly:

ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL

ALTER DATABASE REGISTER LOGFILE '/tmp/o1_mf_1_10_og25fh2l_.arc'

Monitoring alert.log, Standby may wait for another missing log, with which we will need to repeat the same operation.


