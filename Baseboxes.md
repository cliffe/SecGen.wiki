## What are baseboxes?
Baseboxes are copies of an operating system with all the prerequisite software installed in order for SecGen to function properly.

## How do I use baseboxes in SecGen?  
SecGen uses base modules to spawn baseboxes and to install them on virtual machines.  
Base modules contain all necessary information on the selected baseboxes operating system, distro/version, author, licence and where to download the basebox from (usually an online repository).  

## Where are base modules stored?  
Base modules are stored in the bases directory, a simplified SecGen file structure to the bases directory is below:
```
/SecGen
  /modules
    /bases
```

## Where can I get new base modules from?
Baseboxes are usually downloaded from a remote repository, an example repository that some of the SecGen baseboxes use is <https://atlas.hashicorp.com/boxes/search>.  
Atlas contains a large selection of baseboxes, however most are biased towards linux.
The most probable scenario for gaining more windows baseboxes is by creating them yourself, this can also help with licensing, as you can use your own windows licenses or free trials.  
_Please note: Like all code in SecGen, we do not want non foss (free open source software) licences in SecGen's core code repositories, this is because SecGen will not be able to group the entire code base under a foss license. This doesn't however mean that you can't use other licenses in your local copies, just that we don't want these licenses to touch the main SecGen repositories._

## What do base modules actually contain?
Base modules contain all information necessary to spawn the selected basebox into a virtual machine in vagrant.  
A variation on the [default module structure](https://github.com/cliffe/SecGen/wiki/Module-development-overview#so-what-structure-do-modules-take) is used for base modules.  
The module structure for base modules is:  
```
\bases
  \{module_#1_name}
    \secgen_metadata.xml
  \{module_#2_name}
    \secgen_metadata.xml
```
For in depth detail on what secgen_metadata.xml contains, visit [here](https://github.com/cliffe/SecGen/wiki/SecGen-schemas#bases).

## Where can I get more information on creating base modules?
More detailed information about the general structure of modules can be found in: [Module development overview](https://github.com/cliffe/SecGen/wiki/Module-development-overview#so-what-structure-do-modules-take).  
A detailed analysis of all the different tags and types allowed in the secgen_metadata.xml and scenario files is in: [SecGen schemas](https://github.com/cliffe/SecGen/wiki/SecGen-schemas#bases).  
A guide to importing your first baseboxes can be found at: [Importing your first basebox](https://github.com/cliffe/SecGen/wiki/Baseboxes---Importing-your-first-basebox).  
A guide to creating your own baseboxes can be found at: [How to create custom baseboxes for SecGen](https://github.com/cliffe/SecGen/wiki/Baseboxes---How-to-create-custom-baseboxes-for-SecGen)