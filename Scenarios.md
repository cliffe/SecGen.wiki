Table of Contents
[Overview](#overview)
[The default scenario](#the-default-scenario)
[](#)
[](#)

## Overview
Scenarios are an XML representation of a configuration of machine(s) for SecGen to generate. This is where the user specifies which base boxes, networks, services, utilities and vulnerabilities they would like to use. There are many [example scenarios](https://github.com/cliffe/SecGen/tree/master/scenarios/simple_examples) availible for use.

### The default scenario
The [default scenario](https://github.com/cliffe/SecGen/tree/master/scenarios/default_scenario.xml) is run when no other scenario is specified. If a command line argument fails or is not completed properly SecGen will fall-back to using the default scenario.

This scenario creates a system called 'storage_server' which uses a linux base with two vulnerabilities, one service and a network.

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

