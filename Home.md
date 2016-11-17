# Migration of Legacy Application to CUBA Platform

In order to show how your legacy application can be migrated to CUBA, we will use official sample application for MS LightSwitch.

**CUBA application will not change the structure of existing tables**, so CUBA and LS applications will have an ability to work simultaneously, using the same instance of the database.

##LightSwith Application

You can find [development guide](https://msdn.microsoft.com/en-us/library/ee256749.aspx) for the Vision Clinic sample and develop it yourself or simply [download](https://code.msdn.microsoft.com/windowsdesktop/Visual-Studio-LightSwitch-c8e92df4) it. 

The Vision Clinic example stores data in two different databases, linking data between them. In order to simplify the example, we merge two databases into one and create a foreign key between `Product` and `InvoiceDetails` tables, so DB schema looks as follows:

![db-schema](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/screenshots/db-schema.png)

In fact, we need only the database, so you can find instructions of how to create it in the [Database](#Database) section.

## Database
To make your application up and running on MS SQL Server:

1. Download and install MS SQL Server 2012+ from the [official website](https://www.microsoft.com/en-US/download/details.aspx?id=43351).
1. Run [create-db.sql](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/mssql-db-scripts/create-db.sql) script; then run [insert-data.sql](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/mssql-db-scripts/insert-data.sql) script.
1. Enable SQL Server and Windows Authentication mode and `sa` user to login as it is shown [here](https://msdn.microsoft.com/en-us/library/ms188670.aspx). Remember password for the `sa`, it will be used for connecting the database from CUBA Application.