# Simple passive dns integration
## Ubuntu
1. install the gamelinux passive dns sensor  

 ```bash
 $ sudo apt-get git build-essential libldns-dev libpcap-dev
 $ git clone https://github.com/gamelinux/passivedns
 $ cd passivedns/src && make
 $ sudo make install
 $ sudo passivedns -i eth0
 ```
1. test with the following CIF config  

 ```
 confidence = 95
 tlp = green
 tags = 'passive'

 # https://github.com/gamelinux/passivedns
 [gamelinux]
 provider = localhost
 remote = /var/log/passive.log
 parser = delim
 pattern = '^(\d+\.\d+)\|\|[\w\.]+\|\|[\w\.]+\|\|[\w\.]+\|\|([\w\.]+)\.\|\|[A-Z]\|\|([\w\.]+)\|\|'
 values = 'firsttime,rdata,observable'
 lasttime = <firsttime>
 ```

# TODO
1. https://github.com/JustinAzoff/passive-dns