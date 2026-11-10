RMAN may had been already copied redo log groups which were already created on Primary, when a Primary was previously in Standby role. In this case we check and act accordingly: 
Checking Redo logs groups on Standby:

1)
SELECT
    f.GROUP#,
    l.BYTES/1024/1024 AS SIZE_MB,
    f.TYPE,
    l.STATUS
FROM
    V$LOGFILE f
JOIN
    V$LOG l ON f.GROUP# = l.GROUP#;


2)
SELECT GROUP#, THREAD#, BYTES/1024/1024 AS SIZE_MB, STATUS FROM V$STANDBY_LOG;


If the required number of groups already exist we skip this step.
According to the rule , there should be (number of groups on Primary) + 1 number of groups on Standby.

Creating groups, starting the numeration incrementally from the last group on Standby:

ALTER DATABASE ADD STANDBY LOGFILE GROUP 4 '/u01/app/oracle/oradata/ORCL_PRMS/onlinelog/standby_redo04.log' SIZE 200M;

ALTER DATABASE ADD STANDBY LOGFILE GROUP 5 '/u01/app/oracle/oradata/ORCL_PRMS/onlinelog/standby_redo05.log' SIZE 200M;

ALTER DATABASE ADD STANDBY LOGFILE GROUP 6 '/u01/app/oracle/oradata/ORCL_PRMS/onlinelog/standby_redo06.log' SIZE 200M;

ALTER DATABASE ADD STANDBY LOGFILE GROUP 7 '/u01/app/oracle/oradata/ORCL_PRMS/onlinelog/standby_redo07.log' SIZE 200M;




