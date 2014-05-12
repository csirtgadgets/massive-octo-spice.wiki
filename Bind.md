# Bind Forwarding
1. modify /etc/bind/named.conf.options to point at public-dns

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

# Forwarder Whitelisting
1. verify /etc/bind/named.conf.local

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

# Bind Testing
1. reload bind
1. verify bind is working properly

    ```bash
    $ dig ns1.google.com
    ```

References
==
* http://www.spamhaus.org/zen/
* http://www.spamhaus.org/dbl/
* http://www.spamhaus.org/faq/answers.lasso?section=DNSBL%20Usage
* http://www.team-cymru.org/Services/ip-to-asn.html
* http://www.bind9.net/BIND-FAQ