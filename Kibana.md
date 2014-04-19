_(debian based example)_

1. install [kibana](http://www.elasticsearch.org/overview/kibana/installation/)

  ```
  $ sudo mkdir /var/www && sudo chown -R www-data:www-data /var/www && sudo chmod 770 /var/www
  $ wget https://download.elasticsearch.org/kibana/kibana/kibana-3.0.1.tar.gz
  $ tar -zxvf kibana-3.0.1.tar.gz -C
  $ sudo mv kibana-3.0.1 /var/www/kibana
  $ sudo mv /var/www/kibana/app/dashboards/default.json /var/www/kibana/app/dashboards/default.json.orig
  $ sudo wget https://raw.githubusercontent.com/csirtgadgets/massive-octo-spice/develop/contrib/router/kibana-dashboard.json -O /var/www/kibana/app/dashboards/default.json
  $ sudo chown -R www-data:www-data /var/www/kibana
  ```
1. install [nginx](http://wiki.nginx.org/Install)
1. place the [sample kibana config](https://github.com/csirtgadgets/massive-octo-spice/blob/master/contrib/router/kibana-nginx.conf) in ``/etc/nginx/sites-enabled``
```
#
# Nginx proxy for Elasticsearch + Kibana
#
# In this setup, we are password protecting the saving of dashboards. You may
# wish to extend the password protection to all paths.
#
# Even though these paths are being called as the result of an ajax request, the
# browser will prompt for a username/password on the first request
#
# If you use this, you'll want to point config.js at http://localhost:80/ instead of
# http://localhost:9200
#
 
## FOR IMPROVED SECURITY
## http://www.ragingcomputer.com/2014/02/securing-elasticsearch-kibana-with-nginx
 
server {
    listen                *:443 ;
 
    server_name     kibana.myhost.org;
    access_log      /var/log/kibana.access.log;
    error_log       /var/log/kibana.error.log;
 
    location /kibana {
        root /var/www;
        index  index.html  index.htm;
    }
 
    location ~ ^/_aliases$ {
        proxy_pass http://127.0.0.1:9200;
        proxy_read_timeout 90;
    }
    location ~ ^/.*/_aliases$ {
        proxy_pass http://127.0.0.1:9200;
        proxy_read_timeout 90;
    }
    location ~ ^/_nodes$ {
        proxy_pass http://127.0.0.1:9200;
        proxy_read_timeout 90;
    }
    location ~ ^/.*/_search$ {
        proxy_pass http://127.0.0.1:9200;
        proxy_read_timeout 90;
    }
 
    location ~ ^/.*/_mapping {
        proxy_pass http://127.0.0.1:9200;
        proxy_read_timeout 90;
    }
}
```
1. copy and place the [sample kibana dashboard](https://github.com/csirtgadgets/massive-octo-spice/blob/develop/contrib/router/kibana-dashboard.json)