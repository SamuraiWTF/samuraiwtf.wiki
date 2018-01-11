This page covers steps, caveats, hacks, etc... to get from a canned Vagrant build to a fully running SamuraiWTF environment that can be distributed in class. This guide assumes the target environment is a Virtual Box VM, but an export from Virtual Box should work for other virtual providers such as VMWare.

# Step 1: vagrant up
First you will need Vagrant and Virtual Box (unless you have a different supported Vagrant provider already working) installed. This should work fine on Windows, OSX, and most common flavors of Linux. Then:
* clone this repo
* navigate into the project's base folder where the _Vagrantfile_ exists
* run `vagrant up`
* wait... really. Be patient. Don't try to interact with the VM window that pops up until the Vagrant script is 100% done or you might break things.