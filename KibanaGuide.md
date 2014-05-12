![so your managers can understand this.](https://cloud.githubusercontent.com/assets/474878/2748630/59642a20-c7cd-11e3-8ae6-fb6d3408b453.png)
Install
===
_(debian based example)_

1. run the prep script from the source directory. This will download, install and configure nginx, kibana and the default CIF dashboard.

  ```
  $ sudo contrib/router/kibana_debian.sh
  ```
1. point a browser at: ``http://localhost/kibana``

Notes
===
1. this will listen by default on ``http://127.0.0.1:80``, to open this up, change to ``*:80`` in ``/etc/nginx/sites-available/kibana.conf``
1. this instance left somewhat unsecured by default, for improved security guidance use [this guide as a reference](http://www.ragingcomputer.com/2014/02/securing-elasticsearch-kibana-with-nginx).