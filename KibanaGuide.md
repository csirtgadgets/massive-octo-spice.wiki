# Kibana

Since CIF is built upon [ElasticSearch](http://elasticsearch.org), Kibana can be installed to talk directly to the ElasticSearch instance and create some eye-candy:

![so your managers can understand this.](https://cloud.githubusercontent.com/assets/474878/2748630/59642a20-c7cd-11e3-8ae6-fb6d3408b453.png)

_Keep in mind, if you're going to run Kibana on the same host as CIF, you might need to alter the default proxy paths in `/etc/apache2/cif.conf` as by default, the CIF API runs under `/`. It might be best to run kibana under a different host or the API as a separate virtual host_

```
ProxyPass /api http://localhost:5000/ keepalive=Off
ProxyPassReverse /api http://localhost:5000/
```

## Installation
 1. install [Kibana3](https://github.com/elasticsearch/kibana/tree/3.0#kibana) into ``/var/www/kibana``
 1. integrate with [a webserver](https://github.com/elasticsearch/kibana/blob/3.0/sample)
  
  ```apache
  <Location /kibana>
    Allow from all
    Options -Multiviews
  </Location>
  ```
 1. read [the guide](http://www.elasticsearch.org/guide/en/kibana/current/)  
 1. copy the demo CIF dashboard  

  ```bash
  $ sudo cp contrib/kibana-dashboard.json /var/www/kibana/app/dashboards/cif.json
  $ sudo chown -R www-data:www-data /var/www/kibana/app/dashboards/cif.json
  ```
 1. log into the demo dash: ``https://localhost/kibana/index.html#/dashboard/file/cif.json``

## Notes
* Make sure the permissions are correct for ``/var/www/kibana``
* If you're using apache, make sure mod-proxy is enabled (ubuntu: ``libapache2-mod-proxy-html``)
* with apache, this can be included in ``sites-enabled/default-ssl`` as an ``Include`` directive to ``/etc/apache2/kibana.conf`` where the [sample apache config](https://github.com/elasticsearch/kibana/blob/3.0/sample/apache_ldap.conf) can be placed.  

 ```apache
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    Include /etc/apache2/cif.conf
    Include /etc/apache2/kibana.conf

    DocumentRoot /var/www
    ...
 ```

## References
* http://www.ragingcomputer.com/2014/02/securing-elasticsearch-kibana-with-nginx