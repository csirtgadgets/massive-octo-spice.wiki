Tokens are used for authorization. Tokens are managed by the ```/opt/cif/bin/cif-tokens``` tool. 

### List tokens

Run the cif-tokens tool with no command line switches

```
$ /opt/cif/bin/cif-tokens
username       groups   admin read write acl expires revoked token                                                           
cif-smrt       everyone            yes                       cbe063846786db05ebe494475f65efde533749ba516206c17c65580218b96a7b
cif-worker     everyone       yes  yes                       7d9a03a682f76e6bc486d0aacc230370a4fe362dc9417bd5f48ffbe9c0f09209
root@localhost everyone       yes  yes                       ab284e119df6e40f55681d854a76dc4dc1c09b65ea8689d02d993e939c408460
```