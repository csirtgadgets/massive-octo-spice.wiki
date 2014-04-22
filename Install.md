Platform Requirements
===
Small Instance
====
* an x86-64bit platform (vm or bare-metal)
* at-least 8GB ram
* at-least 8 cores
* at-least 100GB of free (after OS install) disk space

Large Instance
====
* an x86-64bit platform (bare-metal)
* at-least 32GB ram
* at-least 32 cores
* at-least 500GB of free (after OS install) disk space
* RAID + LVM knowledge

Operating System
====
_([currently only debian/ubuntu](http://csirtgadgets.org/contribute))_
```
$ sudo bash ./prep/operatingsystem.sh
```

ElasticSearch
====
Make sure [Elastic Search](http://www.elasticsearch.org/overview/elasticsearch/) is [installed, configured and started](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup.html).

Installation
==
Configure
===
1. configure and install:

    ```
    $ ./configure --prefix=/opt/cif
    $ make
    $ sudo make deps
    $ make test
    $ sudo make install
    $ sudo make fix-perms
    $ make es-init
    ```

1. configure your environment:

    ```
    $ echo "PATH=/opt/cif/bin:$PATH" >> ~/.profile
    $ source ~/.profile
    $ cif -h
    ```

    notes:  
    * ``configure.ac`` defaults to ``/opt/cif`` even without ``--prefix``  
    * ``sudo make deps`` could take upwards of 30min or more on slower systems  
    * to skip cpanm dep testing [faster, not recommended]: ``sudo make deps NOTESTS=-n``  
    * ``make es-init`` should respond back with ``{"acknowledged":true}`` upon success  
    * ``sudo fix-perms`` will default to the ``--with-user`` and ``--with-group`` and only affects ``${sysconfdir}/etc``

Router
===
1. test that the router is working:
    ```
    $ sudo -u cif /opt/cif/bin/cif-router -d
    [2014-04-19T15:41:04,481Z][INFO]: frontend started on: tcp://*:4961
    [2014-04-19T15:41:04,486Z][INFO]: publisher started on: tcp://*:4963
    [2014-04-19T15:41:04,487Z][INFO]: router started...
    ^C
    ```

1. start the router as daemon:

    ```
    $ sudo -u cif /opt/cif/bin/cif-router -D start
    ```
1. test connectivity to the router:

    ```
    $ cif -p
    pinging: tcp://localhost:4961...
    roundtrip: 0.332042 ms
    roundtrip: 0.345236 ms
    roundtrip: 0.391154 ms
    roundtrip: 0.371904 ms
    done...
    ```

Smrt
===
1. do a cif-smrt initial test run:

    ```
    $ sudo -u cif cif-smrt --randomstart 0 --consolemode -d -r /opt/cif/etc/rules/default
    [2014-04-19T16:00:51,868Z][INFO]: cleaning up tmp...
    [2014-04-19T16:00:52,012Z][INFO]: generating ping request...
    [2014-04-19T16:00:52,077Z][INFO]: sending ping...
    [2014-04-19T16:00:52,089Z][INFO]: ping returned
    [2014-04-19T16:00:52,106Z][INFO]: processing: bin/cif-smrt -d -r /opt/cif/etc/rules/default/bruteforceblocker.cfg -f ssh
    [2014-04-19T16:00:52,427Z][INFO]: starting at: 2014-04-19T00:00:00Z
    [2014-04-19T16:00:52,431Z][INFO]: processing...
    [2014-04-19T16:00:54,532Z][INFO]: building events: 1273
    [2014-04-19T16:00:55,335Z][INFO]: sending: 78
    [2014-04-19T16:00:55,955Z][INFO]: took: ~0.921849
    [2014-04-19T16:00:55,956Z][INFO]: rate: ~84.6125558524227 o/s
    [2014-04-19T16:00:55,956Z][INFO]: processing: bin/cif-smrt -d -r /opt/cif/etc/rules/default/drg.cfg -f ssh
    ...
    ```

1. start cif-smrt daemon:

  ```
  $ sudo /opt/cif/bin/cif-smrt -D start
  ```
  
    notes:  
    * cif-smrt will not start right away, it will randomly start it's first pull sometime in the following 30min period and then continue randomly every hour after that. 

Kibana
===
Install [Kibana](https://github.com/csirtgadgets/massive-octo-spice/wiki/Kibana) to get some basic, customizable dashboards.
