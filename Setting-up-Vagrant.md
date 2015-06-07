Steps:
* Download the Vagrant package from their website (do not use package managers)
* Unzip/Install it using the default settings
* Navigate to the location you cloned GatorCore
* Install the vagrant-vbguest plugin (manages VirtualBox guest additions software)
    vagrant plugin install vagrant-vbguest
* Now use _vagrant up_ to start the VM
* To enter the machine use _vagrant ssh_
* Run the post_activate script to set up any remaining settings (default admin password is empty)

NOTE: there is no GUI installed by default, if you need one:
* Uncomment the line in bootstrap that installs Xubuntu
* Uncomment the lines in the Vagrantfile that enable a GUI