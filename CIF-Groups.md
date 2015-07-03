CIF supports the creation of groups (buckets) to segment observable's, by default CIF ships with the default users in the _everyone_ group and all the default OSINT is also placed in the _everyone_ group. 

### Default users and groups

Example of default users and their group membership:

```
$ /opt/cif/bin/cif-tokens 
username       description groups   admin read write acl expires revoked token                                                           
root@localhost             everyone       yes  yes                       058f...
cif-smrt                   everyone            yes                       c2fa...
cif-worker                 everyone       yes  yes                       08b3...
```

Example of OSINT and it's group membership:

```
$ cif --otype ipv4 --provider spamhaus.org --limit 1
tlp  |group   |reporttime          |observable    |cc|asn   |confidence|tags   |description                                                        |rdata         |provider    |altid_tlp|altid                                             
amber|everyone|2015-07-03T18:51:05Z|185.25.150.210|PL|198414|95        |exploit|CBL + customised NJABL. 3rd party exploits (proxies, trojans, etc.)|185.25.150.210|spamhaus.org|green    |http://www.spamhaus.org/query/bl?ip=185.25.150.210
```
