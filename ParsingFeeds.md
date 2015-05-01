*This page is Under Construction*

Reference:
* https://code.google.com/p/collective-intelligence-framework/wiki/FeedConfig_v1

## Introduction

CIF ships with many [Open-source Intelligence (OSINT) feeds preconfigured](with many Open-source Intelligence (OSINT) feeds preconfigured.). It is expected that additional feeds will be added to the pre-configured OSINT feeds. A tutorial on how to create a new feed config file can be found [here](https://github.com/csirtgadgets/massive-octo-spice/wiki/Parsing-Feeds-Tutorial).

### File Syntax

[YAML](http://en.wikipedia.org/wiki/YAML) is the syntax used to generate CIF feed configuration files.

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
### Common Parameters

| Parameter Name | Values | Description | Queryable | Required|
|---|---|---|---|---|
| ? | ? | ? | ? | ? |

### Delimited Text Files

### Non-Delimited Text Files

### XML Files

### JSON Files

### More examples

Additional example feed configuration files can be found [here](https://github.com/csirtgadgets/massive-octo-spice/tree/develop/src/rules/example).

### All Parameters
| Parameter Name | Values | Description | Queryable | Required|
|---|---|---|---|---|
| address | ? | ? | ? | ? |
| altid | \<string\> | usually a url pointing to the original data point (as a reference id) | ? | no |
| altid_tlp | \<string\> | white, green, amber, red | ? | no |
| asn | \<string\> | ? | yes | ? |
| asn_desc | \<string\> | ? | ? | ? |
| application | \<string\> | ? | yes | no |
| cc | ? | ? | yes | ? |
| citycode | ? | ? | ? | ? |
| confidence | \<int\> | See [Confidence](https://github.com/csirtgadgets/massive-octo-spice/wiki/Confidence) | yes | ? |
| content | ? | ? | ? | no |
| description | \<string\>| ? | ? | no |
| disabled | ? | ? | ? | ? |
| end | \<int\> | ? | ? | no |
| firsttime | ? | ? | yes | ? |
| group | ? | ? | yes | ? |
| header | ? | ? | ? | no |
| ignore | ? | ? | ? | ? |
| lasttime | ? | ? | yes | ? |
| latitude | ? | ? | ? | ? |
| longitude | ? | ? | ? | ? |
| limit | ? | ? | ? | ? |
| map | ? | ? | ? | ? |
| mask | ? | ? | ? | ? |
| metrocode | ? | ? | ? | ? |
| node | ? | ? | ? | ? |
| null | ? | ? | ? | ? |
| observable | ? | ? | yes | ? |
| otype | \<string\> | url, binary | yes | ? |
| parser | \<string\> | default (?), csv, html, pipe, rss, delim, json, rss, text | ? | ? |
| password | ? | ? | ? | ? |
| pattern | \<string\> | Perl regex with capturing | ? | no |
| peers | ? | ? | ? | ? |
| period | ? | ? | ? | ? |
| portlist | \<int\> | 22 or 80,443 or 6660-7000  | yes | no |
| prefix | ? | ? | ? | ? |
| protocol | \<int\> \<string\> | 1,6,17 or icmp, tcp, udp | ? | no |
| provider | \<string\> | Friendly name of entity providing the feed | yes | yes |
| rank | ? | ? | ? | ? |
| rdata | ? | ? | yes | ? |
| reference | ? | ? | ? | ? |
| related | ? | ? | ? | ? |
| remote | \<string\> | http(s) URL of feed | ? | yes? |
| reporttime | ? | ? | yes | ?
| rir | ? | ? | ? | ? |
| skip | ? | ? | ? | ? |
| start | \<int\> | ? | ? | no |
| store_content | \<int\>  | ? | ? | ? |
| subdivision | ? | ? | ? | ? |
| tags | \<string\> | See [Tags](https://github.com/csirtgadgets/massive-octo-spice/wiki/Tags) | yes | yes |
| timezone | ? | ? | ? | ? |
| title | ? | ? | ? | ? |
| tlp | \<string\> | white, green, amber, red | ? | no |
| username | ? | ? | ? | ? |
| values | \<string\> | Used with pattern, map; <words here> | ? | no |
| ? | ? | ? | ? | ? |