## Table of Contents
Also see our [FAQ-History](https://github.com/csirtgadgets/massive-octo-spice/issues?labels=faq)  

* [Asking for help](#asking-for-help)  
* [Upgrade from v1](#upgrade-from-v1)  
* [Pre-Releases](#pre-releases)  
* [DNS Warnings](#dns-warnings)  
* [Where's the CIF Client?](#cif-client)
* [Delete the ElasticSearch database](#how-can-i-delete-all-the-data-in-the-elasticsearch-database-but-preserve-my-api-keys)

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
There is currently no upgrade path from v1 to v2.

## Pre-Releases

**Alpha / Beta releases should be considered UNSTABLE and not to be used in production environments. It's very likely you'll get little / no support if something breaks. USE AT YOUR OWN RISK!**  

## DNS Warnings
* this can be an EC2-like instance, but be ware of the network activity coming from the box, it could be flagged as malicious, check with your provider's policies
* with post processing, these boxes make a lot of threaded DNS resoultion requests, make sure you understand your operating environment and work with your network team to address high volume dns queries

### DNS References
* http://www.spamhaus.org/zen
* http://www.spamhaus.org/dbl
* http://www.spamhaus.org/faq/answers.lasso?section=DNSBL%20Usage
* http://www.team-cymru.org/Services/ip-to-asn.html
* http://www.bind9.net/BIND-FAQ

## CIF Client
The 'CIF Client' `bin/cif` is now provided by [an SDK](SDK) of your choice!

## How can I delete all the data in the ElasticSearch database but preserve my API keys?

1. Find the massive-octo-spice git repo on your CIF server
1. ```$ cd massive-octo-spice/elasticsearch```
1. ```$ make reload-data```