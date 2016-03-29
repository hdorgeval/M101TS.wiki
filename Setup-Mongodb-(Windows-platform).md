Download the windows installer from : [https://www.mongodb.org/downloads#production](https://www.mongodb.org/downloads#production)

Install Mongodb software by double-cliking the downloaded msi.

### Configure the Mongodb Data Directory

Open a new command prompt. In the command window type the following commands:

`c:`
`cd c:\`
`mkdir mongodb`
`cd mongodb`
`mkdir data`

Leave this command window opened.
Create a new file at the root directory of the project. Name this file _**mongodb.conf**_

Copy the following content in mongodb.conf:

systemLog: 
   verbosity: 0 
   destination: file 
   path: 'c:\mongodb\mongod.log' 
   logAppend: true 
   logRotate: "rename" 
   timeStampFormat: "iso8601-local"
storage:
   dbPath : 'c:\mongodb\data'
   directoryPerDB : true
   journal:
      enabled: true
   engine : "wiredTiger"
   wiredTiger:
      engineConfig:
          cacheSizeGB : 1
          directoryForIndexes : true
net:
   bindIp: 127.0.0.1
   port: 27017
setParameter:
   enableLocalhostAuthBypass: false





See [https://docs.mongodb.org/manual/reference/configuration-options/](https://docs.mongodb.org/manual/reference/configuration-options/) for complete configuration options.


This page is still in progress