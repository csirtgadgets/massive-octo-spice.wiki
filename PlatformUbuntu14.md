# Overview
This contrib script will work instead of a traditional PPA (which is currently a [todo](https://github.com/csirtgadgets/massive-octo-spice/issues/24)), it sets up:  
 * apt-get repo's
 * elasticsearch
 * zeromq
 * most of the bind configuration
 * user/group: `cif` and it's corresponding `~/.profile`

# Setting up the Environment
1. configure the environment

    ```bash
    $ cd contrib/platforms/debian
    $ sudo ./debian.sh
    ```
1. finish [configuring the bind forwarders](Bind#bind-forwarding)
1. test [cif-router](TestRouter)
1. test [cif-smrt](TestSmrt)
1. start cif-router with ``sudo service cif-router start``
1. start cif-smrt with ``sudo service cif-smrt start``