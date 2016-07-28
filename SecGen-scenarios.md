# SecGen scenarios
## Overview
Scenarios can be created to generate any number of virtual machines, from servers to desktops

## Types of scenarios
There are two types of scenario:
* The default scenario
* Custom scenarios

### The default scenario
The default scenario is a fall-back scenario that should not be changed. If a command line argument fails or is not completed properly SecGen may fall-back to using the default scenario.
This scenario will generate a virtual machine with a randomised selection of installed services, vulnerabilities and distros.

### Custom scenarios
Custom scenarios can be created to give more personalised virtual machines.
However, if immediate virtual machine generation is needed, SecGen contains pre-built custom scenarios that can be used.

This is the default scenario that can be used as a template for building custom scenarios.
```xml
<?xml version="1.0"?>
<scenario xmlns="http://www.github/cliffe/SecGen/scenario"
	   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	   xsi:schemaLocation="http://www.github/cliffe/SecGen/scenario">
	<!-- an example remote storage system, with a remotely exploitable vulnerability that can then be escalated to root -->
	<system>
		<system_name>storage_server</system_name>
		<base platform="linux"/>
		<!--<service type="httpd"/>-->
		<vulnerability privilege="user" access="remote" />
		<vulnerability privilege="root" access="local" />
		<service/>

		<network type="private_network" range="dhcp"/>
	</system>
</scenario>
```