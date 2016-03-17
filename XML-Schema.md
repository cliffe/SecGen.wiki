# XML schema description


notable files:

config/scenario.xml

modules/.../secgen_metadata.xml

xml/bases.xml

xml/networks.xml

xml/services.xml


## Scenario.xml

### Description
Main configuration file for SecGen. Here is where the user specifiees which _systems_ they want to generate, what _vulnerabilities_ each system has, any secure _services_ running and any _network_ declarations.

### Schema example

	<systems>
		<system>
			<vulnerabilities>
				<vulnerability></vulnerability>
				<vulnerability></vulnerability>
				...
			</vulnerabilities>
			<services>
				<service></service>
				...
			</services>
			<networks>
				<network></network>
				...
			</networks>
		</system>
	</systems>


the `<system>` tag has the following attributes:
    <system
	    id = ""  		// user-defined name for the system
   	    os = "" 		// operating system
	    basebox = "">	// the bases.xml entry to base the box e.g. 'puppettest'


the `<vulnerability>` tag has the following attributes:

    <vulnerability
	    privilege = ""      // user access privelege level e.g. user, root
	    access = "" 	// access type e.g. remote
	    type = ""		// type of vulnerability e.g. ftp, nfs
 	    cve = ""		// associated cve number
            difficulty = ""     // easy, medium or hard
            cvss_score = "">    // cvss score, filter by none, low, medium, high or critical

cvss score brackets are based on:
None	    0.0
Low	    0.1 - 3.9
Medium	    4.0 - 6.9
High	    7.0 - 8.9
Critical    9.0 - 10.0

the `<service>` tag has the following attributes:
    <service
	    type = ""> 	// e.g. ftp, www, smb

the `<network>` tag has the following attributes

    <network
        name = ""           // network name, based on those defined in networks.xml
        range = "">        // ip range (e.g. range="172.16.0.0")


## secgen_metadata.xml

### Description

Vulnerabilities and Services each have their own secgen_metadata.xml files, which contain metadata information about the vulnerability/service puppet modules, files and scripts associated with the module.

### Schema Example

    <vulnerability
        type="misc"           // type of vulnerability, should correspond to the directory (e.g. ftp in  modules/vulnerabilities/unix/ftp)
        cve=""                
        privilege=""          // privilege level e.g. user, root
        access="remote"       // access type e.g. remote
        details=""            // Contains misc detail information about the vulnerability
        platform=""           // operating system e.g. unix
        name=""               // should correspond to the name of the vulnerability + path (e.g. distcc_exec)
        msf_module=""         // associated metasploit framework module path
        difficulty=""         // difficulty of exploitation; easy, medium or hard
        cvss_score=""         // common vulnerability scoring system score  
        vector_string=""      // vector string which the cvss score is based upon

[common vulnerability scoring system](https://nvd.nist.gov/cvss.cfm)

[vector string](https://nvd.nist.gov/CVSS/Vector-v2.aspx)

## xml/

### Description

The xml definitions for base boxes, network configurations, services and vulnerabilities are found here.

	### Bases.xml

	<bases>
		<base name = ""
		      os = ""
		      distro = ""
		      url = ""
		      vagrantbase = "">
	</bases>

	### Networks.xml

	<networks>
		<network name = ""
		         range = "">
	</networks>