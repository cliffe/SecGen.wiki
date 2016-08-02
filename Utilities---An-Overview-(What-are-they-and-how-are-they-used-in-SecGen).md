## What are utilities?
Utilities, in relation to SecGen, are secure programs that are not linked to a network service socket.  
Utilities refer to programs that add extra depth to the generated image, for example Java or Wireshark.

## What are utility modules?
Utility modules are SecGen modules that install and configure secure utilities on the generated virtual machine.  
Unlike services, utilities are not installed on network service sockets, thus can only be accessed from within the generated machine itself.  
Utility modules are created to add more depth and complexity to generated machines, as well as ensuring the installed utilities do not inherently create more vulnerabilities. 

## Where are utility modules stored?
Utility modules are stored in the utilities directory, a simplified SecGen file structure to the utilities directory is below:
```
/SecGen
  /modules
    /utilities
```

## Where can I get new utility modules from?
New utility modules can be created via importing puppet modules from places like [puppetforge](https://forge.puppet.com/), and then modifying them into [SecGen's module structure](https://github.com/cliffe/SecGen/wiki/Module-development-overview#so-what-structure-do-modules-take).

## What do utility modules actually contain?
The utilities folder is structured as shown below:
```
/utilities
  /unix
    /{utility_type}
      /{utility_name_#1}
      /{utility_name_#2}
  /windows
    /{utility_type}
      /{utility_name_#1}
      /{utility_name_#2}

Where:
{utility_type} represents a respective utility type, e.g. languages or firewall
{utility_name} represents a respective utility module root directory, e.g. java or iptables
```

A full overview of SecGen's module structure can be found [here](https://github.com/cliffe/SecGen/wiki/Module-development-overview).  
A template structure of the utility modules secgen_metadata.xml can be found [here](https://github.com/cliffe/SecGen/wiki/SecGen-schemas#utilities). 

**_TODO FINISH OFF?_**

## Where can I get more information on creating service modules?
A detailed guide to creating your own service modules can be found at [Services - Create your first custom service for SecGen](https://github.com/cliffe/SecGen/wiki/Services---Create-your-first-custom-service-for-SecGen)  

**_TODO FINISH OFF?_**