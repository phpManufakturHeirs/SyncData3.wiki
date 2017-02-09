If you execute SyncData3 the first time, it will try to receive all needed information from your parent Content Management System and execute the setup for SyncData3.

SyncData3 creates a `.htaccess` protected directory `/syncdata/config` for the configuration files:

* [[doctrine.json]] - database settings
* [[swiftmailer.json]] - email settings
* [[syncdata.json]] - settings for SyncData3
* [[INSTALLATION_NAME]] - unique identifiers for installations