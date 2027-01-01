# DBPROJECT

A Windows Forms desktop app in C# that manages users and customers stored in a Microsoft SQL Server database.

## What it does

- Login screen that checks the login name and password against the `users` table (active users only).
- Main window with a System menu (Users, Change Password, Edit User Profile) and buttons for Customers, Vendors and Items.
- Users: a grid of all users with inline add and edit, delete with confirmation and search. Double click a row to open the full edit form with profile details, photo, active flag, role assignment (assign, remove, assign all, remove all), password change and sending an email over SMTP.
- Customers: a grid of all customers with inline add and edit, delete with confirmation and search. Double click a row to edit the customer profile and photo, or send the customer an email with attachments.
- Reusable dialogs for messages (OK, warning, yes/no, yes/no/cancel), input prompts (text, number, decimal, date, password) and a wait screen.
- Vendors and Items open as forms, but they have no data logic yet.

## Built with

- C# and Windows Forms
- .NET Framework 4.7.2
- Microsoft SQL Server, accessed with `System.Data.SqlClient` and stored procedures

## How to run it locally

1. Use Windows with Visual Studio and the .NET Framework 4.7.2 developer pack installed.
2. Open `DBPROJECT.sln` in Visual Studio.
3. Prepare a SQL Server database. By default the app connects to the server `localhost` and the database `ROYTEKDB` with your Windows sign-in. To use a SQL Server login instead, set the environment variables `DBPROJECT_DB_USER` and `DBPROJECT_DB_PASSWORD` before you start Visual Studio. To use another server or database, add `server` and `database` keys under `appSettings` in `App.config`.
4. The database schema is not in this repository. The app expects `users` and `customers` tables and these stored procedures: `spGetAllUsers`, `spusersAddEdit`, `spusersDelete`, `spGetUserProfile`, `spUpdateUser`, `spUpdateUserPwd`, `spGetUserEmail`, `spGetUserRoles`, `spGetAvailableRoles`, `spAssignUserRole`, `spUnAssignUserRole`, `spAssignAllUserRoles`, `spUnassignAllUserRoles`, `spClearUserPhoto`, `spUserMustChangePwd`, `spRemoveMustChangePwd`, `spGetAllCustomers`, `spCustomersAddEdit`, `spCustomersDelete`, `spGetCustomerProfile`, `spUpdateCustomer`.
5. Press F5 to build and run. The app opens the main window and asks you to log in.

## Project structure

- `DBPROJECT.sln`, `DBPROJECT.csproj`: solution and project files
- `Program.cs`: entry point, starts `frmMain`
- `Globals.cs`: connection settings, shared helpers and password encoding
- `frmMain.*`, `frmLogin.*`: main window and login
- `frmUser.*`, `frmEditUser.*`, `frmUserProfile.*`, `frmChangePassword.*`, `frmUserEmail.*`: user screens
- `frmCustomers.*`, `frmEditCustomer.*`, `frmCustomerEmail.*`: customer screens
- `frmVendors.*`, `frmItems.*`: placeholder screens
- `frmAsk*`, `frmMessage*`, `frmWait.*`: shared dialogs
- `images/`: icons and images used by the forms
- `Properties/`: assembly info, resources and settings

## School project

This was built as a school project.
