### Why do I need to import my own basebox?
Baseboxes include all Operating system and Distro information, therefore acting as a base to the whole generated system.

### Where will we be importing the basebox from?  
Baseboxes can be imported from many sites, the site used in this tutorial is [Atlas by Hashicorp](https://atlas.hashicorp.com).

### Why not create my own basebox?
Baseboxes can be simple to make, but complex to optimise, therefore it is recommended to use pre-made baseboxes for secgen. However, as some baseboxes may be hard to find or may not exist, [creating baseboxes](https://github.com/cliffe/SecGen/wiki/Baseboxes---How-to-create-custom-baseboxes-for-SecGen) for Operating Systems like windows may be neccesary.

### Steps to importing a basebox
First log onto [Atlas](https://atlas.hashicorp.com) and find a sufficient basebox, we will be using [ubuntu-16.04-32-puppet](https://atlas.hashicorp.com/puppetlabs/boxes/ubuntu-16.04-32-puppet).

First, create a new directory inside the bases directory  

    mkdir ~/{path_to_SecGen}/SecGen/modules/bases/ubuntu_puppet_32

Next, change to the newly created directory  

    cd ~/{path_to_SecGen/SecGen/modules/bases/ubuntu_puppet_32

Then, create the [secgen_metadata.xml](https://github.com/cliffe/SecGen/wiki/SecGen-schemas#bases) file for the basebox.