## Table of Contents

[Hello World!](#hello-world!)

## Hello World!

## How do I start, stop, and restart CIF?

CIF ships with several init scripts in /etc/init.d/

You can restart the individual services with the following commands:

```
sudo /etc/init.d/cif-router restart
sudo /etc/init.d/cif-smrt restart
sudo /etc/init.d/cif-starman restart
sudo /etc/init.d/cif-worker restart
```

You can restart all the services with this command:

```
sudo /etc/init.d/cif-services restart
```

## How can I enable debug logging on across all CIF services?

1. Add 'DEBUG' to ```CIF_DEBUGGING``` in ```/etc/default/cif```
1. Restart all CIF services

  ```sudo /etc/init.d/cif-services restart```
