# Running the project from master

This is a guide to help you run the application locally from master. 

Q. What are the main differences between Master and Production?

A. Production branch contains code ready to be build for production and deployed. While master contains the code to be run locally. (Routes might be different and different steps are used to set up the project.)

## Prerequisite

There are certain things needed to run this project. 

* Windows 10 (Home/Pro) Operating System - Running the web application

* Microsoft Visual Studio Community (64x) - Running the backend server component

* Visual Studio Code  - Running the frontend client component

* Internet Information Service (IIS) - Hosting the web application locally

* SQL Server Express - SQL engine used to store data from server

* Latest Node and NPM (as of Oct 2018) - executing the frontend

* (OPTIONAL) SQL Server Management  - Checking data in the database


## Let's begin

This guide is divided between the front and back ends.

## Preparing the frontend

Open the client folder with Visual Studio Code. Run the following commands to run.

```bash
# install dependencies
npm install

# serve with hot reload at localhost:8080
npm run dev
```

Note: Some packages are outdated as of Oct 2018, run:

```bash
# 
npm audit fix
```

## Preparing the backend

Run Visual Studio Community 2017 in administrator mode. This project needs admin privileges to utilize IIS for development.  One thing you should notice if you didn't run it in admin mode is that the server project will not be visible in the solution folder.

* Click on Build-> Clean Solution 
* Build -> Rebuild Solution

### Setting up the database

There are two approaches on setting up the database.  For local development, its being stored in SQL Express.

```xml
<connectionStrings>
        <add name="WhatfitsDb" providerName="System.Data.SqlClient" connectionString="data source=.\SQLEXPRESS; initial catalog=WhatfitsDb; integrated security=SSPI" />
    </connectionStrings>
```

**Approach #1** - Using Entity Framework

1. Running Entity Framework to create the tables and seed the data on the tables is simple with two  commands.
2. Click on Tools-> Nuget Manager Console ->Package Manager Console 
3. Once the Package Manager Console opens change **Default project** from **server** to **Whatfits.Models**
4. Run the following code on the Package manager

```powershell
update-database -configuration Whatfits.Models.Migrations.AccountMigrations.Configuration -verbose; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.ChatMigrations.Configuration -verbose; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.FollowsMigrations.Configuration -verbose; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.NotificationMigrations.Configuration -verbose; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.ReviewsMigrations.Configuration -verbose; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.SearchMigrations.Configuration -verbose; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.WorkoutLogMigrations.Configuration -verbose; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.EventsMigrations.Configuration -verbose
```

> We're basically moving all the tables to the database with this long command.

Check the database to see if it created the tables.

**Approach #2** - Running a script

Copy and paste the database script with the seed data on any query page for SQL client. It should create and populate the tables.

## Preparing IIS

If you run the backend you will encounter an error [0x80070005](https://support.microsoft.com/en-us/help/942055/http-error-500-19-error-when-you-open-an-iis-7-0-webpage) which means that IIS can't read configuration file due to insufficient permission.

### The fix

1. Right click on the folder "server" in the repo and click on Properties.
2. Click on Security
3. Click on Edit
4. Click Add
5. When prompted on the object names to select type in "IIS_IUSRS" and click on Check Names
6. It should change it to "[YouPCName]\IIS_IUSRS"
7. Click OK
8. Add another user called "IUSR" and add it to the list

To see if it works rerun the server end on Visual Studio. A web browser should open showing the directory of your app.

## Preparing the database for IIS

If you run the project right now you will encounter errors since IIS does not have permssion to access the database. You need to do the following:

1. Open SQL Server Management Studio
2. 

## Preparing misc. items

### Adding the keys (Web.conf)

You need valid keys in order to use certain functionalities such as Google's Geocode API.

```xml
<add key="mapKey" value="&amp;key=[Key]
```

For production code replace  the default connection string to the following.

```xml
<connectionStrings>
        <add name="WhatfitsDb" providerName="System.Data.SqlClient"  connectionString="Data Source=[SQLDatabase];Initial Catalog=WhatfitsDb;Persist Security Info=False;User ID=[UserName];Password=[Password];MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"/>
    </connectionStrings>
```

## 





