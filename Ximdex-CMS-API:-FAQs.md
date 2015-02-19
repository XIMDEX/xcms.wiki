## Returning a 404 error

That's because your Apache2 web server is not properly configured. You should edit your sites-enabled configuration (usually _000-default.conf_) and create an new **<Directory>** directive for your Ximdex CMS instance.

Here is an example:

    <Directory /var/www/**myximdex**>
      Options Indexes FollowSymLinks MultiViews
      AllowOverride All
      Order allow,deny
      Allow from all
    </Directory>

Perhaps your Apache Server doesn't have enabled the mod rewrite module. To enable it, run this command (in Debian/Ubuntu):

`$> sudo a2enmod rewrite`

After that, restart your web server and try again!
