This page will help you understand where the important files are for your CIF installation. 

#### Find the CIF binaries on the system

```
$ ls -l /usr/local/bin/ | grep cif
-r-xr-xr-x 1 root root  6672 Nov 29 16:14 cif
-r-xr-xr-x 1 root root  5587 Nov 29 16:14 cif-feed
```

```
$ ls -l /opt/cif/bin/
-r-xr-xr-x 1 root root 1090 Nov 29 16:17 cif.psgi
-r-xr-xr-x 1 root root 4762 Nov 29 16:17 cif-router
-r-xr-xr-x 1 root root 9478 Nov 29 16:17 cif-smrt
-r-xr-xr-x 1 root root 5396 Nov 29 16:17 cif-tokens
-r-xr-xr-x 1 root root 6770 Nov 29 16:17 cif-worker
```

#### Find the CIF configuration files on the system

```
$ ls -l /etc/cif/
-rw-rw---- 1 cif cif  118 Nov 29 16:19 cif-smrt.yml
-rw-rw---- 1 cif cif  117 Nov 29 16:19 cif-worker.yml
drwxrwx--- 4 cif cif 4096 Nov 29 16:19 rules
```

```
$ cat /etc/cif/cif-smrt.yml 
---
client:
  remote: http://localhost:5000
  token: <value>
```

```
$ cat /etc/cif/cif-worker.yml 
---
client:
  remote: tcp://localhost:4961
  token: <value>

```

```
$ ls -al /home/<user>/ | grep cif
-rw-rw---- 1 <user> <user>  133 Nov 29 16:19 .cif.yml
```

```
cat /home/<user>/.cif.yml 
---
client:
  no_verify_ssl: 1
  remote: https://localhost
  token: <value>
```