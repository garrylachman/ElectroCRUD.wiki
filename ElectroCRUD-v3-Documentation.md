## Accounts

The Accounts module is responsible for managing the connection details to the database and serves as a container for projects. All the data related to a specific account will be stored under an account entity.

### Supported Databases

The application supports the following databases:

* MySQL / MariaDB
* SQLite
* PostgreSQL (Postgres)
* Microsoft SQL Server

### Account Creation

Account creation is the initial and mandatory step that you must complete in order to utilize the application. This process enables you to establish a new account with the necessary information to connect to the desired database.

> Please ensure that you have the required credentials and access rights for the selected database before creating an account.

#### Account Creation Steps:

1. Select **Accounts** from the sidebar, then choose **Add New**.
2. In the **Account Details** step, provide an account name (a unique identifier for the account) and select the database software (client) that your database is running on, such as MySQL, SQLite, PostgreSQL, or SQL Server.
4. In the **SSH Tunnel** step (if the server database is selected):
    * If you are not using an SSH tunnel, simply click on **Save & Continue** and proceed to the next step.
    * Toggle the **Enable / Disable SSH Tunneling** switch to the "on" position.
    * Enter the SSH server details in the provided form.
      > Please note that private key authentication is not currently supported, but it will be supported in future updates.
    * Click on **Save & Continue** to proceed.
5. In the **Database** step:
    * If you are using a file-based database like SQLite, click on **Choose File** and select the appropriate database file.
    * If you are using a server-based database, enter the database server details in the provided form.
    * Click on **Save & Continue** to proceed.
6. In the **Connectivity** step, click on the **Test** button to perform a connection test for both SSH and the database. If **ElectroCRUD** successfully establishes a connection, the **Finish** button will be enabled, allowing you to complete the account creation process.

By following these steps, you can create an account and establish a connection to your desired database, enabling you to use the full functionality of the application.

### Select Account
To select active account / switch to another account
1. Select **Accounts** from the sidebar.
2. In the **Accounts** list, click on the **Menu** button (three vertical dots) at the end of the account entry.
3. Choose **Use** from the menu.
4. If the account has been selected and successfully establishes a connection, a **connected** notification will appear in the right corner and the **status** in the list will be changed to green.