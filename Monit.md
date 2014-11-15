```
check process cif-worker with pidfile /var/run/cif-worker.pid
        start program = "/etc/init.d/cif-worker start" with timeout 60 seconds
        stop program = "/etc/init.d/cif-worker stop"
        group cif

check process cif-router with pidfile /var/run/cif-router.pid
        start program = "/etc/init.d/cif-router start" with timeout 60 seconds
        stop program = "/etc/init.d/cif-router stop"
        group cif

check process cif-starman with pidfile /var/run/cif-starman.pid
        start program = "/etc/init.d/cif-starman start" with timeout 60 seconds
        stop program = "/etc/init.d/cif-starman stop"
        group cif

check process cif-smrt with pidfile /var/run/cif-smrt.pid
        start program = "/etc/init.d/cif-smrt start" with timeout 60 seconds
        stop program = "/etc/init.d/cif-smrt stop"
        group cif

check host elasticsearch_connection with address 0.0.0.0
  if failed url http://0.0.0.0:9200/ with timeout 15 seconds then alert
  group elasticsearch

check host elasticsearch_cluster_health with address 0.0.0.0
  if failed url http://0.0.0.0:9200/_cluster/health
    and content == 'yellow'
    with timeout 60 seconds
  then alert
  group elasticsearch

```