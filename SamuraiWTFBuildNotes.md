This page covers steps, caveats, hacks, etc... to get from a canned Vagrant build to a fully running SamuraiWTF environment that can be distributed in class. This guide assumes the target environment is a Virtual Box VM, but an export from Virtual Box should work for other virtual providers such as VMWare.

# Step 1: vagrant up
First you will need Vagrant and Virtual Box installed (unless you have a different supported Vagrant provider already working).  The clone this repo, navigate into the project's base folder where the _Vagrantfile_ exists, and run `vagrant up`