This tutorial will show you how to use OS X + Vagrant + Virtualbox + Git to easily spin up and tear down CIFv2 virtual machines for development.

1. Ensure you have all the Vagrant [prerequisites installed and configured](https://github.com/csirtgadgets/massive-octo-spice/wiki/Vagrant-prerequisites). 
1. Clone the CIFv2 report to your OS X machine
 1. Open the Terminal
 1. (optional) Create a folder named Development
 
    ```bash
    mkdir Development && cd Development
    ````

 1. Clone CIFv2 (a fork??) using Git and `cd` into it's directory
    
    ```bash
    git clone https://github.com/csirtgadgets/massive-octo-spice.git && cd massive-octo-spice/
    ```
1. Initialize a new vagrant environment

    ```bash
    vagrant init ubuntu/trusty64
    ```

1. Start a Vagrant virtual machine

    ```bash
    vagrant up
    ```

1. SSH into the Vagrant virtual machine

     ```bash
     vagrant ssh
     ```

1. Within the virtual machine `cd` into /vagrant. This is a shared folder to your host machine (e.g. `~/Development/massive-octo-spice`)

    ```bash
    cd /vagrant
    ```

1. Install CIFv2

   ```bash
   sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get install -y htop build-essential automake autoconf git
   bash autogen.sh
   sudo bash ./hacking/platforms/easybutton.sh
   sudo chown `whoami`:`whoami` ~/.cif.yml
   ```

Once you are finished with your development, you can stop, delete etc using the these [common Vagrant commands](https://github.com/csirtgadgets/massive-octo-spice/wiki/Vagrant-prerequisites#common-vagrant-commands). 
