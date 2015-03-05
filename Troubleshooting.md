## Table of Contents

[Hello World!](#hello-world!)

## Hello World!

## How do I start, stop, and restart CIFv2?

CIFv2 ships with several init scripts in /etc/init.d/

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

