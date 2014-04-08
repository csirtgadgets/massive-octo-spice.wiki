* Install Nginx (if prep/....sh didn't do this for you)
* [Install the latest Kibana](http://www.elasticsearch.org/overview/kibana/installation)
* copy contrib/router/kibana-nginx.conf to your /etc/nginx/sites-enabled directory
```
$ cd /var/www/kibana
$ mv www/app/dashboards/default.json www/app/dashboards/default.json.orig
```
* copy contrib/router/kibana-dashboard.json to /var/www/kibana/www/app/dashboards/default.json
* set the perms on default.json to www-data:www-data/660
* restart nginx
* 