## Table of Contents
[Asking for help](#asking-for-help)  
[Upgrade from v1](#upgrade-from-v1)  
[Pre-Releases](#pre-releases)  
[DNS Warnings](#dns-warnings)  
[Working with Perl](#working-with-perl)  
[Too many open files](#too-many-open-files)

## Asking for help
if what you're looking for doesn't appear in the FAQ, here's what info we'll probably need when you ask the list, be sure to post the relevant information:

 * [SEARCH THE MAILING LIST] (https://groups.google.com/forum/?fromgroups#!forum/ci-framework), there's a lot of good info in there.
 * steps to reproduce the problem
 * release version of your OS, and of CIF
 * your *obfuscated* config
 * recent apache logs as a result of the problem
 * a list of running processes that might be useful:  

    ```bash
    $ sudo ps aux | grep cif
    ```
 * use something like pastebin to paste the relevant information
 * *BE SURE TO OBFUSCATE SENSITIVE DATA*

## Upgrade from v1
There is currently no upgrade path from v1 to v2.

## Pre-Releases

**Alpha / Beta releases should be considered HIGHLY UNSTABLE and not to be used in production environments. It's very likely you'll get little / no support if something breaks. USE AT YOUR OWN RISK!**  

## DNS Warnings
* this can be an EC2-like instance, but be ware of the network activity coming from the box, it could be flagged as malicious, check with your provider's policies
* with post processing, these boxes make a lot of threaded DNS resoultion requests, make sure you understand your operating environment and work with your network team to address high volume dns queries

## Working with Perl
* see the [perl brew guide](PerlBrew) to leverage newer versions of perl

## Too many open files
Edit /etc/security/limits.conf (or similar) and add:
 * soft nofile 20000
 * hard nofile 30000

reference: https://groups.google.com/d/topic/ci-framework/LDNSJnf6BZg/discussion