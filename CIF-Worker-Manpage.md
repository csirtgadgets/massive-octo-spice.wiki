## Name

cif-worker

## Synopsis

cif-worker [options]

## Description

`cif-worker` is the "analytics" pipeline subscribed from `cif-router`. It's responsible for processing messages and generating new intelligence from those messages.

* Resolves FQDN's from URLs
* Resolves IP addresses from FQDNs

## Options

```
 Options:
    --remote=STRING         specify a remote to connect to, default tcp://localhost:4961
    --token=STRING          specify a default token/apikey to use
    --publisher=STRING      specify a remote publisher to connect to and receive data, default tcp://localhost:4963
 
    -C,  --config=FILE       specify cofiguration file, default: /etc/cif/cif-worker.yml
    -d,  --debug             turn on debugging (max verbosity)
    -v+, --verbosity         turn up verbosity
    -h,  --help              this message
    
 Daemon Options:
    -D, --daemon            run as daemon
    -u, --user              run daemon as user, default: cif
    -g, --group             run daemon as group, default: cif
    -p, --pid               pidfile location, default: /var/run/cif-worker.pid
    --logging               turn on logging [to file]
    --logfile               logfile location, default: /var/log/cif-worker.log
    
 Notification Options:
    --notify:               turn on notification, default: off.
    --notify-to:            default: root@localhost
    --notify-from:          default: cif
    --notify-subj:          default: [cif-worker] ERROR
    --notify-level:         default: error
```

## Files

/etc/cif/cif-worker.yml

## Examples
```
    /opt/cif/bin/cif-worker -C /etc/cif/cif-worker.yml
    /opt/cif/bin/cif-worker -D start -C /etc/cif/cif-worker.yml -p /var/run/cif-worker.pid
```