# Installing MOT site

# Requirements

* Apache
* MySQL
* PHP

# Installation

1. Copy the entire repo somewhere in your document root.
2. Create a new database
3. Run sql/mot.sql into the new database
4. Rename includes/config.php-example to includes/config.php
5. Edit config.php with your database details

If that all works, you should now be able to access the system. 

# First login

Initial credentials to use are:

```
Username: mot@astromech.net
Password: r2builders
```

This account will give you full access to the system.

From here, it is recommended that you

1. Reset the password to something secret.
2. Edit the email to one you will receive.
3. Create yourself a new member account, and give it full permissions.
4. Go into 'Edit Config' and select the functionality that you want the site to have.
