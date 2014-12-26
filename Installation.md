# Installing Ximdex CMS v3.6 on your web server

**NEW!:** In the brand new version **3.6** of Ximdex CMS you can run the new **web installer**! Read the following guide to see how. 

You maybe should read the  [technical requirements](http://ximdex.org/documentacion/requirements_en.html) first to check if your system is ready to work properly with Ximdex CMS.

## Step#1: Welcome

Anyway, the web installer will notice you about _wrong permissions_ on your web directory or _missing packages_ (like _php5-xsl_ or _php5-curl_, for example) when you check your system configuration at the first time:

![Install Ximdex CMS v.3.6](https://photos-4.dropbox.com/t/2/AACaR2TlFDL29SBVeA6IhKZzbWmTcRUKMMD_1uJciNImFg/12/6796675/png/1024x768/3/1419588000/0/2/install2.png/CIPrngMgASgBKAI/LwnFbcN4lbrOjXY-iqhGF27a_3ppIdFwrJI_CkAiPPM)

We suppose that you have unzipped Ximdex CMS into your **web directory** (commonly, in Apache Web Server for Debian distributions, is located in **/var/www/** or **/var/www/html/**) and that you have full write permissions on that folder. 

Installer wizard will warn you about this and also it suggests you the commands that you have to execute to solve the problem.

![Check server config image](https://photos-6.dropbox.com/t/2/AACuAFrA3La8xAQeDVcluYEtxF4xbbtz-C6Uq4BcFiMfKQ/12/6796675/png/1024x768/3/1419584400/0/2/install1.png/CIPrngMgASgBKAI/lrusGsgK9fhdvDk3192Q3_uNTA-3IXELUVORKD6H8mk)

Once you have installed the required packages and configured properly your web server, the web installer will let you start with the installation process by clicking:

![Start Installation](https://photos-3.dropbox.com/t/2/AACg5Me79hEya-3x9atAK2kueB0Bu_nF-JWpfrGKEFaVMw/12/6796675/png/1024x768/3/1419346800/0/2/install3.png/CIPrngMgASgBKAI/JSv9GlouJD08fU4UTdhYrivxw29arTH33_LARKiDO7U)


## Step#2: Database configuration

Ximdex CMS works with a _mysql-like_ database like MySQL or MariaDB. You need to fill the root user and password in order to create the database.

![Database Parameters](https://photos-5.dropbox.com/t/2/AABuYvzp-Qq93rvJMXYkoSg27swGj2jlSEB6AJLi9AG-Pw/12/6796675/png/1024x768/3/1419588000/0/2/install4.png/CIPrngMgASgBKAI/3bxrJkNmqi4SAehFAZ1rPQRI3i-ZEsDigoNhpJPCsTA)

Some easy questions you should answer:

1. **Host:** _Where is your database?_ By default Ximdex CMS expect to be in **localhost**.
1. **Port:** _In what port is your database answering to requests?_ By default Ximdex CMS uses the MySQL's default port, the port **3306**.
1. **Database Admin User:** By default is the **root** user but it can be changed for another priviledged user on your database management system.
1. **Database Admin password:** You have to type the priviledged user password.
1. **Database name:** _How will your Ximdex database be named?_ By default Ximdex CMS uses the **same name** as its folder.

After install the Ximdex CMS's database, we ask you for an _unprivilegded user_ to access to the database for security reasons:

![User](https://photos-4.dropbox.com/t/2/AACvlm-Jx6a9esNTimco7pWp2nVUsgEKWAZ9vVvsL88ymQ/12/6796675/png/1024x768/3/1419354000/0/2/install5.png/CIPrngMgASgBKAI/K88wdB4CbX4502_Tp-P_Ob5fslj0YpkZYWZggAcs2uQ)

1. **Database user:** The unpriviledged user that Ximdex CMS will use. Could be also the root user but it is not appropiate if you share the MySQL server with another applications.
1. **User database password:** You have to type the new password.

## Step#3: Initial settings

In this step we ask you some additional information for the _admin user_ and the interface's language: 

![User](https://photos-5.dropbox.com/t/2/AAAGXPgQaIu4iIC962PlK_0ywjrOI4cJ5KPZ-c988XwS7g/12/6796675/png/1024x768/3/1419350400/0/2/install6.png/CIPrngMgASgBKAI/yFTV7IOJ55NKn56-yHJXO18rySUX5F1qBU7lNrRagNE)

1. **Ximdex admin user:** username for the Ximdex CMS admin user. We called **Ximdex** by default.
1. **Ximdex admin password:** password for the admin user.
1. **Interface language:** here you have to select the language you prefer for the Ximdex CMS interface. Avaliables languages are: spanish, english, german and brazilian portuguese.

Also we ask you to share your usage statistics with us in order to keep improving our CMS.

## Step#4: Ximdex CMS's default modules

Now, we are going to install some modules that help you to start working with Ximdex CMS. They are:

* **Xtags:** allows to tag your content based on well-known ontologies (Schema.org, for example) or with your own vocabularies.

* **Xtour:** shows you a little tour with the main features of Ximdex CMS when you log in for the first time.

* **Xnews:** helps you to create news and bulletins.

![Ximdex Modules](https://photos-3.dropbox.com/t/2/AAAKzu4nDzJuackiFQu2c_YdyrwpKkWUeQtZF7m9_AJhNQ/12/6796675/png/1024x768/3/1419588000/0/2/install7.png/CIPrngMgASgBKAI/IRUId0t_uxEuilBwQ9I1yb_hjhpEXA_RNJBL7ApZ6vY)

And thst's all!. The last screen on the installer shows you a couple of _crontab lines_ that you must add to your **cron** if you want to publish your content.

![Get Started!](https://photos-5.dropbox.com/t/2/AAAj6hYMwDKdFBEgQSJp4BhbcigKr96sPJ-kGNTszAq2qg/12/6796675/png/1024x768/3/1419595200/0/2/install8.png/CIPrngMgASgBKAI/OCQdr29cMrQ8AbszX2GSi7UtdNZsN5iMHchi6D7YQFo)

Clicking in the _Get Started_ button, you will be redirected to the Ximdex CMS login form:

![Login Form](https://photos-2.dropbox.com/t/2/AADJU1DfV-9HB4FQMI_J8s2wIYQJ8T23U9nZG_kykLxTMQ/12/6796675/png/1024x768/3/1419595200/0/2/install9.png/CIPrngMgASgBKAI/nJrt7eYjLw3mtk8gxkxjC6yXFWDqBvDRWtUVa5cTOXw)

Using the previous created admin user, you will access as administrator into Ximdex CMS: 

![Finish](https://photos-1.dropbox.com/t/2/AACKlrlMDk-VyDEiN_UOtX4E7jL-u6bX0nscCyZEZCimfQ/12/6796675/png/1024x768/3/1419361200/0/2/install10.png/CIPrngMgASgBKAI/qVygoDIUlDV8hke7vHw-gdVLd-Nl6TGV0qjh4YlyISI)

Enjoy enriching and managing your content!

Please, if you have any trouble during this process, go to the [FAQ's section](https://github.com/XIMDEX/ximdex/wiki/faqs) or email us at **help@ximdex.org**.