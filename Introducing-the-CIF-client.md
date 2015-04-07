The primary way you will interact with your CIF installation is CIF CLI client installed at ```/usr/local/bin/cif```.

_Note: an [SSH server](https://help.ubuntu.com/14.04/serverguide/openssh-server.html) is not installed by default by the CIF installer. You may want install an SSH server to allow you to interact with your CIF server remotely._

This first thing you'll want to do is get familiar with the CIF client by reading the help:

```
$ /usr/local/bin/cif -h
...
```

### Examples

Here are many examples on how one might use the CIF client:

#### Infrastructure

1. ipv4 query:

  ```cif -q 130.201.0.2```
1. ipv4 prefix query:

  ```cif -q 130.201.0.0/16```
1. ipv6 query:

  ```cif -q 2001:4860:4860::8888```

#### FQDN

1. top level domain query:

  ```cif -q google.com```

