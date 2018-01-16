# CIFv2 is Entering End of Life
CIFv2 was developed around Ubuntu14, CIFv3 has been developed against Ubuntu16. If you're just starting out, you should be test driving CIFv3:

https://github.com/csirtgadgets/bearded-avenger-deploymentkit

## Table of Contents
Also see our [FAQ-History](https://github.com/csirtgadgets/massive-octo-spice/issues?labels=faq)  

* [Troubleshooting CIF](#troubleshotting-cif) 
* [Asking for help](#asking-for-help)  
* [Elasticsearch Troubleshooting](#elasticsearch)
* [DNS Warnings](#dns-warnings)  
* [Where's the CIF Client?](#cif-client)
* [Upgrade from v1](#upgrade-from-v1)
* [Can I add custom otypes?](#custom-otypes)
* [Purge the ElasticSearch database](#purge-database)


## Troubleshooting CIF

See the wiki page [Troubleshooting CIF](https://github.com/csirtgadgets/massive-octo-spice/wiki/Troubleshooting-CIF). 

## Asking for help
if what you're looking for doesn't appear in the FAQ, here's what info we'll probably need when you [log an issue](https://github.com/csirtgadgets/massive-octo-spice/issues/new) or [ask the list](https://groups.google.com/forum/?fromgroups#!forum/ci-framework), be sure to post the relevant information:

 * [SEARCH THE MAILING LIST] (https://groups.google.com/forum/?fromgroups#!forum/ci-framework), there's a lot of good info in there.
 * steps to reproduce the problem
 * release version of your OS, and of CIF
 * your *obfuscated* config
 * recent apache logs as a result of the problem
 * a list of running processes that might be useful:  

    ```bash
    $ sudo ps aux | grep cif
    ```
 * use something like [Github Gists](https://gist.github.com/) to paste the relevant information
 * *BE SURE TO OBFUSCATE SENSITIVE DATA*

## Upgrade from v1
You cannot upgrade a v1 instance to a v2 instance but you can [migrate your data from v1 to v2](https://github.com/csirtgadgets/massive-octo-spice/wiki/Migration)

## Custom otypes

See cif-users thread titled [CIF custom data types](https://groups.google.com/forum/#!topic/ci-framework/trpPVxcRqbM)

## DNS Warnings
* this can be an EC2-like instance, but be ware of the network activity coming from the box, it could be flagged as malicious, check with your provider's policies
* with post processing, these boxes make a lot of threaded DNS resolution requests, make sure you understand your operating environment and work with your network team to address high volume dns queries

### DNS References
* http://www.spamhaus.org/zen
* http://www.spamhaus.org/dbl
* http://www.spamhaus.org/faq/answers.lasso?section=DNSBL%20Usage
* http://www.team-cymru.org/Services/ip-to-asn.html
* http://www.bind9.net/BIND-FAQ

## CIF Client
The 'CIF Client' `bin/cif` is now provided by [an SDK](SDK) of your choice!

## Purge Database

How can I delete all the data in the ElasticSearch database but preserve my API keys?

1. Find the massive-octo-spice git repo on your CIF server
1. ```$ cd massive-octo-spice/elasticsearch```
1. ```$ make reload-data```

## Elasticsearch
Elasticsearch has a lot of moving parts- generally troubleshooting starts with checking the cluster health, and figuring out that you probably need to add more memory (up to ~32GB), or past that, new nodes:

1. https://www.google.com/search?q=check+cluster+health
2. https://discuss.elastic.co/t/how-to-fix-cluster-health-yellow-with-elastic-search/23484
3. https://www.google.com/search?q=elasticsearch+add+node+to+cluster

Generally- a single node install should have the correct configuration to add new nodes, but in certain instances you may need to rebuild your cluster from scratch.