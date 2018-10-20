






# Running the project from master

This is a guide to help you run the application locally from master. The set up process is divided into two parts, both front-end and back-end components need to be setup in order to run the web application locally.

Q. What are the main differences between Master and Production branches?

> Production branch contains code ready to be build for production and deployment (ie. all routes are set up for the server) and Master branch is the code ready to be launched locally either for demonstration purposes or development.

## **Prerequisite**s

There are certain things needed to run this project. 

* **Windows 10 (Home/Pro) Operating System** - Running the web application

* **Microsoft Visual Studio Community** - Running the backend server component

* **Visual Studio Code**  - Running the frontend client component

* **Internet Information Service (IIS)** - Hosting the web application locally

  * The following items are installed on IIS 
  * ![IIS Items selected image](https://i.imgur.com/tNQoIve.png)

* **SQL Server Express** - SQL engine used to store data from server

* Latest **Node** and NPM (as of Oct 2018) - executing the frontend

* (OPTIONAL) **SQL Server Management**  - Checking data in the database

## Preparing the front-end

Open the client folder with Visual Studio Code. Run the following commands to run.

```bash
# install dependencies
npm install

# serve with hot reload at localhost:8080
npm run dev
```

Note: Some packages are outdated as of Oct 2018. So seeing warning messages is normal. 

A web browser should open loading the homepage.

## Preparing the back-end

Run Visual Studio Community 2017 in administrator mode. This project needs admin privileges to utilize IIS for development.  One thing you should notice if you didn't run it in admin mode is that the server project will not be visible in the solution folder or an error in the web browser stating that IIS doesn't have enough privileges to access the web.confg file.

* Click on Build-> Clean Solution 
* Build -> Rebuild Solution

### Preparing IIS

If you run the backend you will encounter an error [0x80070005](https://support.microsoft.com/en-us/help/942055/http-error-500-19-error-when-you-open-an-iis-7-0-webpage) which means that IIS can't read configuration file due to insufficient permission.

1. Right click on the folder "server" in the repo and click on **Properties**.
2. Click on **Security**
3. Click on **Edit**
4. Click **Add**
5. When prompted on the object names to select type in "**IIS_IUSRS**" and click on **Check Names**
6. It should change it to "[YouPCName]\IIS_IUSRS"
7. Click **OK**
8. Add another user called "**IUSR**" and add it to the list
9. Your security for the folder should look like this 
10. ![](https://i.imgur.com/JsRDk4q.png)

To see if it works rerun the server end on Visual Studio. A web browser should open showing the directory of your app.

### Setting up the database

Default Connection string to SQL Express:

```xml
<connectionStrings>
        <add name="WhatfitsDb" providerName="System.Data.SqlClient" connectionString="data source=.\SQLEXPRESS; initial catalog=WhatfitsDb; integrated security=SSPI" />
    </connectionStrings>
```

There are two approaches on setting up the database.  For local development, its being stored in SQL Express.

**Approach #1** - Using Entity Framework

1. Running Entity Framework to create the tables and seed the data on the tables is simple with two  commands.
2. Click on **Tools**-> **NuGet Manager Console** ->**Package Manager Console** 
3. Once the Package Manager Console opens change **Default project** from **server** to **Whatfits.Models** 
4. ![](https://i.imgur.com/hX3rSxv.png)
5. Run the following code on the **Package manager**

```powershell
update-database -configuration Whatfits.Models.Migrations.AccountMigrations.Configuration; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.ChatMigrations.Configuration; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.FollowsMigrations.Configuration; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.NotificationMigrations.Configuration; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.ReviewsMigrations.Configuration; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.SearchMigrations.Configuration; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.WorkoutLogMigrations.Configuration; update-database -configuration Whatfits.Models.Migrations.ContentMigrations.EventsMigrations.Configuration
```

> We're basically moving all the tables to the database with this long command.

Check the database to see if it created the tables.

**Approach #2** - Running a script

Copy and paste the database script with the seed data on any query page for SQL client. It should create and populate the tables.

### Preparing the database for IIS

If you run the project right now you will encounter errors since IIS does not have permission to access the database. You need to do the following:

1. Open SQL Server Management Studio

2. Expand the SQL Server Folder until you see a folder called "Security"

3. Right click on security and click on New Login
4. ![](https://i.imgur.com/oRShbuN.png)

5. In the Login Name section type in "IIS APPPOOL\DefaultAppPool" and click on OK at the bottom
6. ![](https://i.imgur.com/bHyrEwL.png)

7. Expand the Logins folder and right click on the new login we just created (IIS APPPOOL\DefaultAppPool) and click on Properties

8. On the left, click on UserMapping

9. Here you want to click on WhatfitsDb and at the bottom section you want to give it db_datareader and db_datawriter and click OK ![](https://i.imgur.com/a0HJv32.png)


## Preparing misc. items

In order to use the web application correctly you need access to the Geocode API key. Contact one of the team members for that key or get your own.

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

### Adding Images to IIS 

This web application needs to give IIS permission to access a folder on the directory to access and store images.

1. On a directory you need to create the following folders: "images/profileImages/".  In there you should get the generic profile picture which will be provided by you by the team.

![](https://i.imgur.com/7GoleUs.png)

> This is a screenshot of an example on how it should be structured. images folder can be located anywhere on your computer.

2. Open up IIS and expand on the Sites folder and right click on Default Web Site and click on Add Virtual Directory
3. Type in for Alias: "images" and give it the physical path. We are trying to map the images folder so our back end can access  that folder and files. Click OK 
4. ![](https://i.imgur.com/ZZEF8sH.png)
4. ![](https://i.imgur.com/aQA4otT.png)
5. Right click on the new images virtual directory and click on convert to application
6.  ![](https://i.imgur.com/r9mdo0g.png) and click OK
6. At this point you need to give IIS permission to access this folder to read and write. Right click on the folder 'images' and click on properties
7. Go to the security tab and edit
8. Add the following items 
   1. IUSR
   2. NETWORK SERVICE
   3. IIS_IUSRS
   4. IIS APPPOOL\DefaultAppPool
9. Make sure that DefaultAppPool has write permission ![](https://i.imgur.com/LFQcmIx.png)
10. Restart IIS
11. At this point IIS should have access to your images by testing it out on IIS click on your "images" application and on the right click on "Browse*:80 (http)"
12. By default Directory browsing should be disabled however since we have one file and knows its name we can access it directly by typing this in to the browser (localhost/images/profileImages/genericProfileImage.jpg) ![](https://i.imgur.com/SgMEVYP.png)

 




