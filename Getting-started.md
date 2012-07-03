The repository SlmCmf has two goals: one is to document progress of the CMF and keep track of integration of the various modules. Secondly, it provides a ready-to-go application to directly start with the CMF and dive into its code base.

Installation
===
First, you need to get this Github repository onto the machine you want to test on (probably your local computer). So clone:

    git clone git://github.com/juriansluiman/SlmCmf.git

Next get into the SlmCmf directory and use Composer to load all dependencies of SlmCmf:

    curl -s http://getcomposer.org/installer | php
    php composer.phar install

This might take a while, but all dependencies are downloaded and an autoload file is generated. When finished you need to setup your webserver to point to the public directory of SlmCmf. For Apache, you can use something like this is you downloaded SlmCmf into `/var/www` and want to test the app on `cmf.localhost`:

    <VirtualHost *:80>
      DocumentRoot /var/www/SlmCmf/public
      ServerName cmf.localhost
    </VirtualHost>

Don't forget to add `cmf.localhost` to your `/etc/hosts` file for `127.0.0.1` otherwise your machine cannot resolve the DNS.

Next you need to open the file `config/autoload/module.doctrine_orm.local.php.dist` and save it as `config/autoload/module.doctrine_orm.local.php`. Update the values to your needs (especially the username, password and database name under the `connection` section).

As a last step, load the `data/schema.sql` file into your database and see if you can open [cmf.localhost](http://cmf.localhost) and watch the Twitter bootstrap site!