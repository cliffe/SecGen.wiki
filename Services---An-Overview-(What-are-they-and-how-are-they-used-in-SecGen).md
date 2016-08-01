## What are services?
Services, in relation to SecGen, are secure programs that are linked to a network service socket.  
However, services can include secure programs that will add more depth to the generated image.  
_^^^^^ Take out if adding a utilities folder ^^^^^_.

## What are service modules?
Service modules are SecGen modules that install and configure secure services on the generated virtual machine.  
Services are usually installed to a network service socket.  
Installing services on network service sockets allows scanning tools to detect both secure and non-secure services, ensuring differentiation will need to occur to allow exploitation of the machine.

## Where do secure non network socket services go?
Non networked services currently reside in the services directory, _we know we just told you not to do this_, however there will most likely be another type of module introduced into SecGen soon, whether this is for all non network socket programs or whether it will be more separated still has to be decided.

## Where are service modules stored?
Service modules are stored in the services directory, a simplified SecGen file structure to the services directory is below:
```
/SecGen
  /modules
    /services
```

## Where can I get new service modules from?
New service modules can be created via importing puppet modules from places like [puppetforge](https://forge.puppet.com/) and modifying them into [SecGen's module structure](https://github.com/cliffe/SecGen/wiki/Module-development-overview#so-what-structure-do-modules-take).

## What do service modules actually contain?
The services folder is structured as shown below:
```
/services
  /unix
    /{service_type}
      /{service_name_#1}
      /{service_name_#2}
  /windows
    /{service_type}
      /{service_name_#1}
      /{service_name_#2}
```

A full overview of SecGen's module structure can be found [here](https://github.com/cliffe/SecGen/wiki/Module-development-overview).  
The structure of the service modules secgen_metadata.xml can be found [here](https://github.com/cliffe/SecGen/wiki/SecGen-schemas#services). 

**_TODO FINISH OFF_**

## Where can I get more information on creating service modules?
A detailed guide to creating your own service modules can be found at [Services - Create your first custom service for SecGen](https://github.com/cliffe/SecGen/wiki/Services---Create-your-first-custom-service-for-SecGen)  
**_TODO FINISH OFF_**