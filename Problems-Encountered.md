This page is for the compilation of problems encountered during development, as well as the solution and fixes.

***

**Error:** java.sql.SQLException: Unable to load authentication plugin 'caching_sha2_password'.

**Reason:** Spring is searching for caching_sha2_password authentication plugin. However, my mySQL version doesn't use caching_sha2_password (it uses the older mysql_native_password). 

**Fix:** It's more like a temporary solution than an actual fix (just to get things moving). In mysql, create a new user (or your current one if you want to) and give a password explicitly identified with mysql_native_password so Spring won't search for caching_sha2_password. Give all privileges to that user for your local MoneyBudget database.

Replace the text in **BOLD** with your desired values: 
> CREATE USER '**USERNAME**'@'localhost' IDENTIFIED WITH mysql_native_password BY '**PASSWORD**';

> grant all privileges on **DATABASE NAME** to '**USERNAME**'@'localhost' 

Edit the database username and password in application.properties file accordingly. 