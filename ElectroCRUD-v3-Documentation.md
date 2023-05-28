## Accounts
The account module is responsible for managing the connection details to the database and acts as a container for projects. All the data related to a specific account will be stored under an account entity.

### Supported Databases
The application supports the following databases:

* MySQL / MariaDB
* SQLite
* PostgreSQL (Postgres)
* Microsoft SQL Server

### Account Creation
Account creation is the initial and mandatory step that you must complete in order to utilize the application. This process allows you to establish a new account with the necessary information to connect to the desired database.
> Please ensure that you have the required credentials and access rights for the selected database before creating an account.

Account creations steps:
1. Select "Accounts" from the sidebar menu.
2. In the accounts screen click on the "Add New" button.
3. "Account Details" step. 
    1. Fill in the account name (account identifier, any name your want).
    2. Select the database software (client) your database is running (MySQL, SQLite, PostgreSQL, SQL server).
4. "SSH Tunnel" step (if server database selected).
    * If you are using a ssh tunnel to connect your database server your must turn on the "Enable / Disable SSH Tunneling" switch. if you are not using ssh tunnel click on the "Save & Continue" button.
    * in "SSH Hostname": the ssh server's hostname, domain, or IP address.
    * in "Port": the ssh server's port (not the database port).
    * in "Username": your ssh username.
    * in "Password": your ssh password (right not key authentication is not supported).
5. "Database" step:
    * File Database: in the case of a file database like SQLite just click on the "choose file" button and select the database file.
    * Server Database: 
        * If you are using a ssh tunnel to connect your database server your must turn on the "Enable / Disable SSH Tunneling" switch.
        * 


