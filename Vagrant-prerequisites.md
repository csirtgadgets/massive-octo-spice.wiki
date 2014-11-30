### Why Vagrant?

* [Vagrant](https://docs.vagrantup.com/v2/) allows you to programmatically spin up a Virtual Machine from a template VM (think .iso) to a configured VM (think post OS installer). Post install being all the things you would have to configure during a distribution setup (networking, users, etc)
* You can easily share these Vagrant configurations amongst your team
* You can configure Vagrant to bring up more than one machine in a single "vagrant up" command
* You can script post install actions (e.g. apt-get install apache2)

### Common Vagrant commands

* vagrant up - starts and provisions the vagrant environment
* vagrant halt - stops the vagrant machine
* vagrant status - outputs status of the vagrant machine
* vagrant global-status - outputs status Vagrant environments for this user
* vagrant destroy - stops and deletes all traces of the vagrant machine
* vagrant -h - help

