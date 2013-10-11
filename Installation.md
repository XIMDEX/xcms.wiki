The following steps are only a quick reference with the main steps to get Ximdex CMS running in a few minutes. The whole description and more information about how to install Ximdex CMS can be found [here](https://github.com/XIMDEX/ximdex/blob/master/INSTALLATION)

### Before installing Ximdex CMS
Ximdex CMS needs a Unix-like operative system to work properly. Take a look at the technical requirements to know what it's needed.

We suppose that you have copied the whole Ximdex CMS folder into your **Web Directory** (commonly, in Apache Web Server, used to be **/var/www/**)

Also, you might know the priviledged user (root) to the MySQL database.

### The Installation proccess

In a terminal, go inside the Ximdex CMS (e.g /var/www/ximdex_34/) folder and run the following command to start the installation proccess:

`$> ./install/install.sh`

Once it has executed, you will be prompted to give the following information.

1. **Database server:** Where is your MySQL database? By default Ximdex CMS expect to be in **localhost**.
1. **Database port:** In what port is your database answering to the requests? By default Ximdex CMS uses the MySQL default port, the port **3306**.
1. **Admin database user:** By default is the **root** user but it can be changed for another priviledged user on the database.
1. **Admin database password:** You have to type twice the priviledged user password.
1. **Database name:** How will your Ximdex database be named? By default Ximdex CMS uses the **same name** that its folder.
1. **Database user:** The unpriviledged user that Ximdex CMS will use. Could be also the root user but it's not appropiate if you are sharing the MySQL server with another applications. By default it would be an user with the **same name** that the folder where Ximdex CMS is.
1. **User database password:** You have to type twice the password for the user you choose in the previous step.
1. **Ximdex Host:** Here you have to type de URL where your Ximdex CMS is going to be accessed.