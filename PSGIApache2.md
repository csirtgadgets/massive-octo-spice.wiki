# Overview
There are many different ways to provide a simple [PSGI](http://plackperl.org/) interface to the cif-router interface which uses [ZeroMQ](http://zeromq.org). This document describes how to do this via apache2. Other ways include [Nginx](PSGINginx).

# Configuration
  * install mod-perl
  * configure the default-ssl site  

    ```diff
    <IfModule mod_ssl.c>
    <VirtualHost _default_:443>
        ServerAdmin webmaster@localhost
    +   Include /etc/apache2/cif.conf

        DocumentRoot /var/www
        ...
    ```
    `/etc/apache2/sites-available/default-ssl` under ubuntu