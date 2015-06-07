Steps:
* Download the Vagrant package from their website (do not use package managers)
* Unzip/Install it using the default settings
* Navigate to the location you cloned GatorCore
* Install the vagrant-vbguest plugin (manages VirtualBox guest additions software)
    vagrant plugin install vagrant-vbguest
* Now use vagrant up to start the VM

NOTE: there is no GUI installed by default, if you need one:
* Uncomment the line in bootstrap that installs Xubuntu
* Uncomment the lines in the Vagrantfile that enable a GUI