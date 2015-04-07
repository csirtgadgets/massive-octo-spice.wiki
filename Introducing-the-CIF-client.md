The primary way you will interact with your CIF installation is CIF CLI client installed at ```/usr/local/bin/cif```.

_Note: an [SSH server](https://help.ubuntu.com/14.04/serverguide/openssh-server.html) is not installed by default by the CIF installer. You may want install an SSH server to allow you to interact with your CIF server remotely._

This first thing you'll want to do is get familiar with the CIF client by reading the help:

```
$ /usr/local/bin/cif -h
...
```

### Examples

Here are many examples of how to use the CIF client:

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
1. sub-domain query:

  ```cif -q plus.google.com```

### URL

1. url query:

  ```cif -q 'http://www.google.com'```

### Hash

1. uuid query:

  ```cif -q de305d54-75b4-431b-adb2-eb6b9e546013```
1. md5 query:

  ```cif -q 3b6a927c890f067ad524baac9d751480```
1. sha1 query:

  ```cif -q 57c64d62e79a5b9829e5a902e4a3fb22ff618d89```
1. sha256 query:

   ```cif -q b712dfc617a327ce948e3341fa4d3f759988c299fcdbc80630f8b3c2c5408be2```
1. sha512 query:

  ```cif -q <SHA512 checksum>```

#### Observable Type

#### Tags

#### Country Code

#### ASN

#### Provider

#### Confidence

#### Application

#### Related data

#### Group

#### Format

The CIF client can supports several different output formats.

1. Table

  ```cif -q google.com -f table```
1. CSV

  ```cif -q google.com -f csv```
1. JSON

  ```cif -q google.com -f json```
1. Snort

  ```cif -q google.com -f snort```
1. Bro

  ```cif -q google.com -f bro```

#### Limit

#### Time