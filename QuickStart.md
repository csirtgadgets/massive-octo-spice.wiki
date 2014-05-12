## QuickStart
### Prerequisites:
#### Operating Environment
* use the [debian prep script](https://github.com/csirtgadgets/massive-octo-spice/blob/develop/contrib/debian/debian.sh) as a guide.
* Make sure [Elastic Search](http://www.elasticsearch.org/overview/elasticsearch/) is [installed, configured and started](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup.html).
* configure [bind](Bind) appropriately

#### GeoIP
Maxmind GeoIP is disabled by default, by appending the ``--enable-geoip`` flag, the ``GeoLite2-Country.mmdb``  will be downloaded and installed (requires network access to maxmind.com).
### Configure
1. configure and install:

    ```bash
    $ ./configure --prefix=/opt/cif --enable-geoip --with-user=cif \
      --with-group=cif
    $ make
    $ sudo make deps
    $ make test
    $ sudo make install
    $ sudo make fixperms
    $ make es-init
    ```

1. configure your environment:

    ```bash
    $ echo "PATH=/opt/cif/bin:$PATH" >> ~/.profile
    $ source ~/.profile
    $ cif -h
    ```

    notes:  
    * ``sudo make deps`` could take upwards of 30min or more on slower systems  
    * ``make es-init`` should respond back with ``{"acknowledged":true}`` upon success  
    * ``sudo fixperms`` will default to the ``--with-user`` and ``--with-group`` and only affects ``${sysconfdir}/etc``

### Router

1. perform an initial cif-router [test run](TestRouter).
1. start the router as daemon:

    ```bash
    $ sudo -u cif /opt/cif/bin/cif-router -D start
    ```

### Smrt

1. perform an initial cif-smrt [test run](TestSmrt).
1. start cif-smrt daemon:

  ```bash
  $ sudo /opt/cif/bin/cif-smrt -D start
  ```
  
    notes:  
    * cif-smrt will not start right away, it will randomly start it's first pull sometime in the following 30min period and then continue randomly every hour after that. 

## Integration Guides
From here, check out our [Integration Guides](IntegrationGuides) to get moving!