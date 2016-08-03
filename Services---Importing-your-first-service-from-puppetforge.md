SecGen uses Puppet to provision its modules to the generated virtual machine. This guide will detail the development process and provisioning of the [Apache puppet module found on the Puppet Forge](https://forge.puppet.com/example42/apache)

Although this tutorial uses the linux terminal, other ways exists of doing the same steps. Using terminal commands removes software and gui requirements for users.

### Download Puppet Module

Puppet modules can be found on the [Puppet Forge](https://forge.puppet.com/) - The example used in this tutorial is example42/apache.

First, download the puppet module to your development machine

    wget https://forgeapi.puppetlabs.com/v3/files/example42-apache-2.1.12.tar.gz

Next, create a directory in the correct directory path for your selected module, in this case we will be installing a secure services, so it will be under the /services directory.

This utility can be stored in the http subdirectory

    mkdir SecGen/modules/services/unix/http

However, if no existing subdirectory exists for the serice type, the subdirectory can be generated with this command

    mkdir SecGen/modules/services/unix/{new_service_type}

Next, unzip the contents of the puppet module downloaded earlier, into the newly created directory

    tar -xvf example42-apache-2.1.12.tar.gz -C ~/{path_to_SecGen}/SecGen/modules/services/unix/http/

Finally, rename the extracted file into a simpler name

    mv example42-apache-2.1.12.tar.gz apache

Now your services directory structure should look something like this
```
/SecGen
  /modules
    /services
      /unix
        /http
          /apache
            /lib
            /spec
            /manifests
            /templates
            /tests
```
### Manifest file

In order to execute the module, a manifest file will need to be created, this manifest should have the same name as the module.

The puppet manifest should call the class for the module, this will differ between puppet modules and is usually included in the module documentation, for this example, we are going to install apache with the default configuration

    class { "apache": }


### SecGen_Metadata.xml

The SecGen metadata is used to store information about the puppet module that is used in the SecGen module selection process, see the current [XML Schema](https://github.com/cliffe/SecGen/wiki/SecGen-schemas#services) for an up-to-date representation as to what this should look like.

### Testing the module

The module can be tested by strictly specifying that this module be included in the scenario.xml

    <utility type="http" name="apache"></utility>

or

    <utility module_path="modules/services/unix/http/apache"></utility>


When SecGen is run, there should be some verbose output from vagrant specifying that the apache server has been installed and started.