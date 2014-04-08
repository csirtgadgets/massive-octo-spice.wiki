***
1. modify the bind config file (/etc/named.conf.options or similar)  
```
options {
    ...
    forward only;
    forwarders {
        8.8.8.8;
        8.8.4.4;
    };

    auth-nxdomain no;    # conform to RFC1035
    // listen-on-v6 { any; };
    listen-on { 127.0.0.1; };
};
```
1. reload bind
1. verify bind is working properly
```
$ dig ns1.google.com
```

References
==
* http://www.spamhaus.org/zen/
* http://www.spamhaus.org/dbl/
* http://www.spamhaus.org/faq/answers.lasso?section=DNSBL%20Usage
* http://www.team-cymru.org/Services/ip-to-asn.html
* http://www.bind9.net/BIND-FAQ