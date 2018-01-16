# CIFv2 is Entering End of Life
CIFv2 was developed around Ubuntu14, CIFv3 has been developed against Ubuntu16 and RH73+. If you're just starting out, you should be test driving CIFv3:

https://github.com/csirtgadgets/bearded-avenger-deploymentkit


# Getting Started
Ubuntu LTS is the operating system in which CIF is developed against and is the most commonly used. RHEL and CentOS is the second most common platform used by the community, but lags in community support. If you run into a problem, be sure to first checkout:

 * [Known Issues](https://github.com/csirtgadgets/massive-octo-spice/issues?labels=bug&state=open)  
 * [FAQ](FAQ)
 * [Getting Help](https://csirtg.io/support)

and as always, contributions [welcome!](https://github.com/csirtgadgets/massive-octo-spice/issues/new).

# Installation Guides
 * (stable) [Ubuntu 14 LTS](PlatformUbuntu)
 * (stable) [AWS Guide](AWS Guide)

# Hardware
## Small Instance
* an x86-64bit platform
* at-least 16GB ram
* at-least 8 cores
* at-least 250GB of free (after OS install) disk space

## Large Instance
* an x86-64bit platform
* at-least 32GB ram
* at-least 16 cores
* at-least 500GB of free (after OS install) disk space
* RAID + LVM knowledge

## xLarge Instance
* an x86-64bit platform
* at-least 64GB ram
* at-least 32 cores
* at-least 500GB of free (after OS install) disk space
* RAID + LVM knowledge

# What's new in v2?
* Made the install process significantly easier ([two lines](https://github.com/csirtgadgets/massive-octo-spice/wiki/PlatformUbuntu))
* Data is stored as JSON, IODEF and Protocol buffers have been removed
* The datastore is [ElasticSearch](http://www.elasticsearch.org/overview/elasticsearch), you can access your data with [Kibana](http://www.elasticsearch.org/overview/kibana/)
* Added support for Tags
 * see [Spamhaus config](https://github.com/csirtgadgets/massive-octo-spice/blob/master/src/rules/default/spamhaus.yml) as an example
* [Perl, Python and Ruby SDKs](https://github.com/csirtgadgets/massive-octo-spice/wiki/SDK)

[Full change log](https://github.com/csirtgadgets/massive-octo-spice/releases)

##### Fine Print
_bleeding-edge style distro's (eg: release cycles less than 18-24months, Fedora, non-LTS-release ubuntu, etc...) are highly discouraged and are generally not supported_