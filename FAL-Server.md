Being a deprecated log transportation mechanism FAL server is still used for transporting redo logs that are in gap.

Configuring FAL Server on Standby:

ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;

ALTER SYSTEM SET FAL_SERVER='ORCL_PRMS' SCOPE=BOTH;

ALTER SYSTEM SET FAL_CLIENT='ORCL_STBY2' SCOPE=BOTH;


 
