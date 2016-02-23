# Overview
These integrations assume you have the [python SDK](https://github.com/csirtgadgets/py-cifsdk) or [perl SDK](https://github.com/csirtgadgets/p5-cif-sdk) or  successfully installed and a valid ~/.cif.yml config. Installing the python client is as easy as:

  ```bash
$ pip install https://github.com/csirtgadgets/py-cifsdk/archive/2.0.0a1.tar.gz
  ```

While CSIRT Gadgets **DOES NOT ENDORSE ANY of these projects or services**, we do our best to help bootstrap community integration. Please feel free to contribute integrations to the wiki!

# Basic Output Formats
## Table
```bash
$ cif --otype ipv4 --limit 5 --format table
```
## CSV
```bash
$ cif --otype ipv4 --limit 5 --format csv
$ cif --otype ipv4 --limit 5 --format csv --fields tlp,group,reporttime,observable
```
## JSON
```bash
$ cif --otype ipv4 --limit 5 --format csv
```
## STIX
```bash
$ cif --otype ipv4 --limit 5 --format stix
```
# Open Source Integrations
## [Bro](Bro)
While focusing on network security monitoring, Bro provides a comprehensive platform for more general network traffic analysis as well. Well grounded in more than 15 years of research, Bro has successfully bridged the traditional gap between academia and operations since its inception. Today, it is relied upon operationally in particular by many scientific environments for securing their cyberinfrastructure. Bro's user community includes major universities, research labs, supercomputing centers, and open-science communities.

see more at [bro.org](http://bro.org)

```bash
$ cif --otype ipv4 --feed --confidence 85 --format bro
```
## [Snort](Snort)
Snort is an open source network intrusion prevention system, capable of performing real-time traffic analysis and packet logging on IP networks. It can perform protocol analysis, content searching/matching, and can be used to detect a variety of attacks and probes, such as buffer overflows, stealth port scans, CGI attacks, SMB probes, OS fingerprinting attempts, and much more.

see more at [snort.org](http://snort.org)

```bash
$ cif --otype ipv4 --feed --confidence 85 --format snort
```

## [Bind](Bind)
BIND is open source software that implements the Domain Name System (DNS) protocols for the Internet. It is a reference implementation of those protocols, but it is also production-grade software, suitable for use in high-volume and high-reliability applications.  The name BIND stands for “Berkeley Internet Name Domain”, because the software originated in the early 1980s at the University of California at Berkeley.

BIND is by far the most widely used DNS software on the Internet, providing a robust and stable platform on top of which organizations can build distributed computing systems with the knowledge that those systems are fully compliant with published DNS standards.

see more at [isc.org](http://www.isc.org/downloads/bind)

```bash
$ cif --otype ipv4 --feed --confidence 85 --format bind
```

## [JusinAzoff - Ninfo](ninfo)
QUERY ALL-THE-THINGS!!!!
nInfo is a library, CLI tool, and web interface (and lots of plugins) for gathering information on any of the following:

* IP Address (v4 or v6)
* CIDR Block (v4 or v6)
* MAC Address
* Hostname
* Username
* Hashes (as in md5/sha1 etc)

It consists of multiple plugin classes that implement a get_info function. The classes contain metadata for the type of arguments they accept, and if they are relevant for internal and or external hosts.

see more at [github.com/JustinAzoff/ninfo](https://github.com/JustinAzoff/ninfo)

for the CIF plugin, see: https://github.com/JustinAzoff/ninfo-plugin-cif

## [Kibana](KibanaGuide)
Kibana is an open source (Apache Licensed), browser based analytics and search interface to Logstash and other timestamped data sets stored in ElasticSearch. With those in place Kibana is a snap to setup and start using (seriously). Kibana strives to be easy to get started with, while also being flexible and powerful

# Commercial Integrations
## [PaloAlto](paloalto)
```bash
$ cif --otype ipv4 --feed --confidence 85 --format csv --fields observable
```
see more at [Paloalto Networks(https://www.paloaltonetworks.com/products/secure-the-network/next-generation-firewall)