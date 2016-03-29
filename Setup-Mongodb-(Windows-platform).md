Download the windows installer from : [https://www.mongodb.org/downloads#production](https://www.mongodb.org/downloads#production)

Install Mongodb software by double-cliking the downloaded msi.

### Configure the Mongodb Data Directory

Open a new command prompt. In the command window type the following commands:

* `c:`
* `cd c:\`
* `mkdir mongodb`
* `cd mongodb`
* `mkdir data`


Leave this command window opened.
Create a new file at the root directory of the project. Name this file _**mongodb.conf**_

Copy the following content in mongodb.conf:


See [https://docs.mongodb.org/manual/reference/configuration-options/](https://docs.mongodb.org/manual/reference/configuration-options/) for complete configuration options.


This page is still in progress