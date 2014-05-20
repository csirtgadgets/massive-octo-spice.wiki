# Kibana

Since CIF is built upon [ElasticSearch](http://elasticsearch.org), Kibana can be installed to talk directly to the ElasticSearch instance and create some eye-candy:

![so your managers can understand this.](https://cloud.githubusercontent.com/assets/474878/2748630/59642a20-c7cd-11e3-8ae6-fb6d3408b453.png)

## Installation
1. install [Kibana](https://github.com/elasticsearch/kibana) into ``/var/www/kibana``
1. integrate with [a webserver](https://github.com/elasticsearch/kibana/tree/master/sample)
1. read [the guide](http://www.elasticsearch.org/guide/en/kibana/current/)  
1. copy the demo CIF dashboard  

 ```bash
 $ sudo cp contrib/router/kibana-dashboard.json /var/www/kibana/app/dashboards/cif.json
 $ sudo chown -R www-data:www-data /var/www/kibana/app/dashbards/cif.json
 ```

## Notes
* Make sure the permissions are correct for ``/var/www/kibana``

## References
* http://www.ragingcomputer.com/2014/02/securing-elasticsearch-kibana-with-nginx