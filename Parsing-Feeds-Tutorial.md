*TODO*

https://code.google.com/p/collective-intelligence-framework/wiki/AddingFeeds_v1

# Introduction

This is a walk-through of adding new feeds. It explains the commonly used configuration values and how they affect feed generation, etc. If you are already familiar with feed configuration and just need details about all of the configuration parameters, see the [parsing feeds](https://github.com/csirtgadgets/massive-octo-spice/wiki/ParsingFeeds) page.

In this example, the following malware sources will be added:

* http://isc.sans.edu/tools/suspicious_domains.html - Flags suspicious domains and has a low false positive category.
* http://urlblacklist.com/?sec=download - General URL categorization. Contains a malware category.

# Details

## Config Files

CIF feed configuration files can be found in _/etc/cif/rules_:

* default - feeds shipped with a standard CIF installation
* disabled - feeds that have been found to have issues
* example - feed configurations files to be used as example configurations

Note: To browse /etc/cif/rules you'll need to be the 'cif' user (e.g. sudo su - cif).

All of the feed configuration files are loaded from the

## Global Variables

## Feed Variables

## Final Configuration

## Testing a Feed

```
/opt/cif/bin/cif-smrt --testmode -c -d -r /etc/cif/rules/default/malwaredomains.yml -f <name>
```