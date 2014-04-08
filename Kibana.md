1. Install Nginx (if prep/....sh didn't do this for you)
1. [Install the latest Kibana](http://www.elasticsearch.org/overview/kibana/installation)
1. copy contrib/router/kibana-nginx.conf to your /etc/nginx/sites-enabled directory

    ```
    $ cd /var/www/kibana
    $ mv www/app/dashboards/default.json www/app/dashboards/default.json.orig
    ```
1. copy contrib/router/kibana-dashboard.json to /var/www/kibana/www/app/dashboards/default.json
1. set the perms on default.json to www-data:www-data/660
1. restart nginx