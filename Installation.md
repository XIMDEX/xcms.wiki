The following instructions are only a quick reference with the main steps to get Ximdex CMS running in a few minutes. The whole description and more information about how to install Ximdex CMS can be found [here](https://github.com/XIMDEX/ximdex/blob/master/INSTALLATION)

### Before installing Ximdex CMS
Ximdex CMS needs a Unix-like operating system to work properly. Take a look at the [technical requirements](http://ximdex.org/documentacion/requirements_en.html) to know what it's needed.

We suppose that you have copied the whole Ximdex CMS folder into your **Web Directory** (commonly, in Apache Web Server, used to be **/var/www/**)

Also, during the installation, you will need to specify a database user which has to have right privileges for creating databases and users.

### The Installation process

In a terminal, located inside the Ximdex CMS main folder (e.g /var/www/ximdex_34/), run the following command to start the installation process:

`$> ./install/install.sh`

Once executed and checked the important packages installed (php-gd, php-pear,...), you will be prompted to give the following information.

1. **Database server:** Where is your MySQL database? By default Ximdex CMS expect to be in **localhost**.
1. **Database port:** In what port is your database answering to the requests? By default Ximdex CMS uses the MySQL default port, the port **3306**.
1. **Admin database user:** By default is the **root** user but it can be changed for another priviledged user on the database.
1. **Admin database password:** You have to type the priviledged user password twice.
1. **Database name:** How will your Ximdex database be named? By default Ximdex CMS uses the **same name** as its folder.
1. **Database user:** The unpriviledged user that Ximdex CMS will use. Could be also the root user but it is not appropiate if you are sharing the MySQL server with another applications. By default it would be an user with the **same name** as the folder where Ximdex CMS is.
1. **User database password:** You have to type the password twice for the user you choose in the previous step.
1. **Ximdex Host:** Here you have to type the URL where your Ximdex CMS is going to be accessed. By default would be **http://localhost/{XimdexCMS_foldername}**.
1. **Ximdex Path:** The complete path in your server where Ximdex CMS is located. By default it will be **/var/www/{XimdexCMS_foldername}**.
1. **Ximdex admin user:** username for the Ximdex CMS admin. 
1. **Ximdex admin password:** you have to type the Ximdex CMS admin user password twice.
1. **Interface language:** here you have to select the language you prefer for the Ximdex CMS interface. Avaliables languages are: spanish, english, german and brazilian portuguese.
1. **Demo projects:** Ximdex CMS provides some test projects to help the user with his first contact with Ximdex CMS.
1. **Recommended modules:** Ximdex CMS allows you to install several modules to improve some features. 
1. **Installing a new crontab task:** Ximdex CMS requires you to install a crontab task into the system for publication issues. 
1. **That's all!**. Now you can access to the URL you typed in **step 8** and the Ximdex CMS login screen will appear.

If you have any trouble during this process, go to the [FAQ's section](https://github.com/XIMDEX/ximdex/wiki/faqs) or email us at **help@ximdex.org**.