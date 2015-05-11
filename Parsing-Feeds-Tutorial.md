*TODO*

https://code.google.com/p/collective-intelligence-framework/wiki/AddingFeeds_v1

# Introduction

This is a walk-through of adding new feeds. It explains the commonly used configuration values and how they affect feed generation, etc. If you are already familiar with feed configuration and just need details about all of the configuration parameters, see the [parsing feeds](https://github.com/csirtgadgets/massive-octo-spice/wiki/ParsingFeeds) page.

In this example, the following malware sources will be added:

* http://isc.sans.edu/tools/suspicious_domains.html - Flags suspicious domains and has a low false positive category.
* http://urlblacklist.com/?sec=download - General URL categorization. Contains a malware category.

# Details

## Config Files

### File Syntax

[YAML](http://en.wikipedia.org/wiki/YAML) is the [syntax](http://www.yaml.org/refcard.html) used to generate CIF feed configuration files.

### File Format

All parameters can be a Global parameter or a Feed parameter. If the parameter is specified twice, the Feed parameter will supersede the Global parameter. 

```
defaults:
  <parameter>: <value>
  <parameter>: <value>
  <parameter>:
    - <value>
    - <value>
feeds:
  <parameter>: <value>
    <parameter>: <value>
  <parameter>: <value>
    <parameter>: <value>
```

### File location

CIF feed configuration files can be found in _/etc/cif/rules_:

* default - feeds shipped with a standard CIF installation
* disabled - feeds that have been found to have issues
* example - feed configurations files to be used as example configurations

Note: To browse /etc/cif/rules you'll need to be the 'cif' user (e.g. sudo su - cif).

CIF will load all feed configuration files found in _/etc/cif/rules/default_ with the file extension _.yml_. Any files without the extension of _.yml_ are ignored. 

Configuration files can contain multiple feeds, which provides a way to group related feeds and make use of global values. However, it's better to create a new config for custom feeds to avoid the process of merging configs when existing feed configuration files are updated. 



## Global Variables



## Feed Variables

## Final Configuration

## Testing a Feed

```
/opt/cif/bin/cif-smrt --testmode -c -d -r /etc/cif/rules/default/malwaredomains.yml -f <name>
```