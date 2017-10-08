
## Host node installation

Host node installation is a little more complicated.
First, you'll need to install a LEMP stack on your server. It's assumed that you already know how to do this.

Then, download the web directory, and move the contents to your NGINX web directory.
Afterwards, restore the MySQL table named 'restoreThis.sql' within the web directory into a database of your choice.

Enter your database details into the configuration file at the root of your web directory, and that should be it.

Last thing: To create your first user, please use the utility stored in the web directory, named 'createFirstUser.php' from the command line. An administrative user will be created using your database details and once you've logged in, you'll have the chance to change the password.