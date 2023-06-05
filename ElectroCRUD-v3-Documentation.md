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

To select the active account or switch to another account, follow these steps:

1. Click on **Accounts** in the sidebar.
2. In the **Accounts** list, locate the desired account and click on the **Menu** button (three vertical dots) at the end of the account entry.
3. From the menu that appears, select **Use**.
4. If the account is successfully selected and a connection is established, a notification indicating "connected" will appear in the top right corner, and the status of the account in the list will change to green.

### Edit Account

To edit an existing account, perform the following steps:

1. Click on **Accounts** in the sidebar.
2. In the **Accounts** list, locate the account you want to edit and click on the **Menu** button (three vertical dots) at the end of the account entry.
3. From the menu, select **Edit**.

### Delete Account

To delete an account, perform the following steps:

1. Click on **Accounts** in the sidebar.
2. In the **Accounts** list, find the account you wish to delete and click on the **Menu** button (three vertical dots) at the end of the account entry.
3. Choose **Delete** from the menu.
4. In the confirmation dialog, click on **Delete** to confirm the deletion.

## Settings

### General Settings

#### Password Protection
The password protection feature allows you to lock the application at startup and by clicking on the Lock icon in the navigation bar.

To enable password protection, follow these steps:
1. Go to *Settings* > *General* > *Password*.
2. Toggle the *Enabled* switch to the "on" position.

Before enabling password protection, you need to change the password by following these steps:
1. Click on the **Change Password** button.
2. Enter a new password.
3. Click on the *Save* button.

### Data

#### Policies
Policies are rules applied to the data to protect sensitive information, such as Personally Identifiable Information (PII) <sup>[`?`](#glossary)</sup> or Protected Health Information (PHI) <sup>[`?`](#glossary)</sup>, from unauthorized access.

ElectroCRUD supports three types of rules:

1. *Full Masking*: Replaces all the characters in the data with a selected character. For example, if the character `#` is selected, `1234` will become `####`.
2. *Partial Masking*: Replaces a specified number of characters from either the left or right side of the data.
3. *Fake Data*: Replaces the original data with generated fake data. The data faker offers various presets, including names, countries, cities, IP addresses, addresses, file names, credit card numbers, and more.

Policies are associated with columns through tags. It is recommended to create specific tags for policies, such as `PII.NAME` and `PII.CC`, and avoid using tags created for other purposes.

##### Edit Policy

To edit an existing policy, perform the following steps:

1. In the **Policies** list, locate the policy you want to edit and click on the **Menu** button (three vertical dots) at the end of the policy entry.
2. From the menu, select **Edit**.

##### Delete Policy

To delete a policy, perform the following steps:

1. In the **Policies** list, locate the policy you want to edit and click on the **Menu** button (three vertical dots) at the end of the policy entry.
2. Choose **Delete** from the menu.
3. In the confirmation dialog, click on **Delete** to confirm the deletion.

## Glossary
| Term | Description |
| --- | --- |
| PII | Personally identifiable information |
| PHI | Personal health information |
| CRUD | Create, Read, Update, Delete |
| Secret Hash | Random chars that is combined with your password while encrypting / decrypting. Prevent burtforce attack to detect encryption algorithm |
