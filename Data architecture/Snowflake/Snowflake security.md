# Securable object
It's a <span style="color:rgb(216, 203, 251)">Snowflake object like a table, database, warehouse or view</span>. Which can be accessed only if we have been explicitly given priviliges to access the objects.
![[Pasted image 20261127134536.png|544]]
# Role
Roles are <span style="color:rgb(216, 203, 251)">objects to which priviliges on other objects can be given</span>.
![[Pasted image 20261127134646.png|573]]
- <span style="color:rgb(216, 203, 251)">Priviliges can be assigned to roles</span>.
- <span style="color:rgb(216, 203, 251)">Roles can be assigned to other users and priviliges</span> in the role are avaiable to the user.
- <span style="color:rgb(216, 203, 251)">Roles can be assigned to other roles and priviliges</span> from the grantor role are available to grantee role.
# Priviliges
If we assume a role and create an object with that role the assugmed role will be the owner of the object.
## Ownership
The OWNERSHIP privilige is the higherst level of priviliges available for a given object and <span style="color:rgb(216, 203, 251)">gives the owner full control over the object</span>.
## Create
The CREATE privilege <span style="color:rgb(216, 203, 251)">grants the ability to create objects</span> in Snowflake.
## Modify
It enables alter of tables, change of Data Types, column Names and addition or removal of columns in tables.
## Operate
Grants the ability to perform operational actions like Starting, Stopping, Suspending and Resuming objects. It <span style="color:rgb(216, 203, 251)">applies to Warehouses and Tasks</span>.
# Access control framework model
## Discretionary access control (DAC)
<span style="color:rgb(216, 203, 251)">Each object has an owner who in turn can grant access to that object</span>. So if I create a table and I am the owner of the table I can now grant access to it to any user I like.
## Role based access control (RBAC)
<span style="color:rgb(216, 203, 251)">Access privileges are assigned to roles</span>, which are in turn assigned to users. The user needs to switch to the role with the appropiate privilege.
# Types of roles
## System-defined roles
They are roles that are available in Snowflake right of the box.
![[Pasted image 20261127185816.png|415]]
### ACCOUNTADMIN
- It's the account administrator and top role which <span style="color:rgb(216, 203, 251)">has access and privilege to all the objects in the account</span>.
- No more than 3 users should have this role.
- <span style="color:rgb(216, 203, 251)">ACCOUNTADMIN has access to the billing information</span> which is at the account level.
### SECURITYADMIN
- It can create Users, Roles, grant privileges on objects that it doesn't own and has the Manage Grant privilege.
- <span style="color:rgb(216, 203, 251)">Manages network security</span> for the Snowflake account and is used to create Netowrk policies.
### SYSADMIN
- It's a role that <span style="color:rgb(216, 203, 251)">can create objects like database, schema, tables and warehouses</span> to name a few.
### USERADMIN
- It's a role that can create users and roles.
- It can manage the user and roles it creates.
### PUBLIC
- PUBLIC role <span style="color:rgb(216, 203, 251)">is automatically granted to every user</span> and every role in our account.
- If we grant access of an object to the PUBLIC role <span style="color:rgb(216, 203, 251)">all users in our database will have access to the object</span>.
## Custom roles
![[Pasted image 20261127192724.png|598]]
Custom roles are <span style="color:rgb(216, 203, 251)">needed to provide different level of privileges to different users</span> depending on their job responsibilities in the project.
# Dynamic data masking
It's a column level security feature that uses masking policies to <span style="color:rgb(216, 203, 251)">selectively mask plain text data in tables or views at query time</span>.
## Types of data that are masked
### PII
(Personally identifiable information) it's any <span style="color:rgb(216, 203, 251)">information that can be used to identify an individual either directly or indirectly</span>.
- Full name.
- Social security number.
- Diver's license number.
- Passport number.
- Phone number.
- Date of birth.
### PCI DSS
(Payment card industry data security standard) it's a global <span style="color:rgb(216, 203, 251)">standard for the security of credit card transactions</span>.
- Credit card number.
- Card holder name.
- Card expiration date.
- Cardholder personal identification number (PIN).