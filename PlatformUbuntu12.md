# Overview
This installation generally takes 15-30min on hardware with more than 4 cores. This is due to the CPAN dependencies that are being compiled and tested. Someday maybe someone will contrib a PPA... :+1: 

## Setting up the Environment  

```bash
$ sudo apt-get install -y curl cpanminus build-essential
$ sudo cpanm --self-upgrade Regexp::Common http://search.cpan.org/CPAN/authors/id/S/SH/SHERZODR/Config-Simple-4.59.tar.gz
$ ./configure --enable-geoip --sysconfdir=/etc/cif --localstatedir=/var --prefix=/opt/cif
$ sudo make ubuntu12
$ sudo service elasticsearch start
$ make && sudo make deps
$ make test
$ sudo make install
$ sudo make fixperms-rules
$ make elasticsearch
```

## Bind Interface
### Bind Forwarding
1. modify `/etc/bind/named.conf.options` to point at public-dns

    ```bash
    options {
        ...
        forward only;  
        forwarders {  
            8.8.8.8;  
            8.8.4.4;
        };
        ...
    };
    ```

### Forwarder Whitelisting
1. verify `/etc/bind/named.conf.local`

    ```bash
    // bypass any forwarders

    zone "cymru.com" {
        forward only;
        type forward;
        forwarders { };
    };

    zone "zen.spamhaus.org" {
        forward only;
        type forward;
        forwarders { };
    };

    zone "dbl.spamhaus.org" {
        forward only;
        type forward;
        forwarders { };
    };
    ```

### Bind Testing
1. reload bind
1. verify bind is working properly

    ```bash
    $ dig ns1.google.com
    ```

## Apache PSGI Interface
Apache is the default configured gateway to ``cif-router``, other solutions such as [Nginx](PSGINginx) can also be used with a little different configuration.  

1. configure the default-ssl site  
    ```diff
    <IfModule mod_ssl.c>
    <VirtualHost _default_:443>
        ServerAdmin webmaster@localhost
    +   Include /etc/apache2/cif.conf

        DocumentRoot /var/www
        ...
    ```  
1. configure the api configuration  

    ```apache
    <Location "/api">
        SetHandler perl-script
        PerlResponseHandler Plack::Handler::Apache2
        PerlSetVar psgi_app /opt/cif/bin/cif.psgi
    </Location>
    ```
1. restart apache  

  ```bash
  service apache2 restart
  ```

## Testing
### Router
1. start cif-router  

  ```bash
  $ sudo service cif-router start
  ```

1. test connectivity to the router 
 
  ```bash
  $ curl -w "\n" -X GET 'http://localhost/api/_ping?token=1234'
  {"timestamp":[1400585768,265584]}
  ```

### Smrt
1. perform an initial `cif-smrt` test run  

  ```bash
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
1. start cif-smrt  

    ```bash
    $ sudo service cif-smrt start
    ```

## References
* http://www.spamhaus.org/zen
* http://www.spamhaus.org/dbl
* http://www.spamhaus.org/faq/answers.lasso?section=DNSBL%20Usage
* http://www.team-cymru.org/Services/ip-to-asn.html
* http://www.bind9.net/BIND-FAQ