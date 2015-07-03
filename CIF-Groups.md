CIF supports the creation of groups (buckets) to segment observable's, by default CIF ships with the default users in the _everyone_ group and all the default OSINT is also placed in the _everyone_ group. 

Example of default users and their group membership:

```
$ /opt/cif/bin/cif-tokens 
username       description groups   admin read write acl expires revoked token                                                           
root@localhost             everyone       yes  yes                       058f...
cif-smrt                   everyone            yes                       c2fa...
cif-worker                 everyone       yes  yes                       08b3...
```

