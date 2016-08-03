SecGen uses Puppet to provision its modules to the generated virtual machine. This guide will detail the development process and provisioning of the [Python puppet module found on the Puppet Forge](https://forge.puppet.com/zleslie/python)

Although this tutorial uses the linux terminal, other ways exists of doing the same steps. Allowing for terminal commands however, removes software and gui requirements for users. 

### Download Puppet Module
Puppet modules can be found on the [Puppet Forge](https://forge.puppet.com/) - The example used in this tutorial is zlieslie/python.

First, download the puppet module to your development machine

    wget https://forge.puppet.com/v3/files/zleslie-python-2.2.1.tar.gz

Next, create a directory in the correct directory path for your selected module, in this case we will be installing a secure utility, so it will be under the /utility directory.

This utility can be stored in the languages subdirectory

    mkdir SecGen/modules/services/unix/languages

However, if no existing subdirectory exists for the utility type, the subdirectory can be generatred with this command

    mkdir SecGen/modules/services/unix/{new_utility_type}

Next, unzip the contents of the puppet module downloaded earlier, into the newly created directory

    tar -xvf zleslie-python-2.2.1.tar.gz -C ~/{path_to_SecGen}/SecGen/modules/utilities/unix/languages/

Finally, rename the extracted file into a simpler name

    mv zleslie-python-2.2.1 python

Now your services directory structure should look something like this

```
/SecGen
  /modules
    /utilities
      /unix
        /languages
          /python
            /lib
            /spec
            /manifests
            /templates
            /tests
```

### Manifest file
In order to execute the module, a manifest file will need to be created, this manifest should have the same name as the module.

The puppet manifest should call the class for the module, this will differ between puppet modules and is usually included in the module documentation, for this example, we are going to install apache with the default configuration

    class { 'python': }

### SecGen_Metadata.xml
The SecGen metadata is used to store information about the puppet module that is used in the SecGen module selection process, see the current [XML Schema](https://github.com/cliffe/SecGen/wiki/SecGen-schemas#utilities) for an up-to-date representation as to what this should look like.

### Testing the module
The module can be tested by strictly specifying that this module be included in the scenario.xml

    <utility type="languages" name="python"></utility>

or

    <utility module_path="modules/utilities/unix/languages/python"></utility>

When SecGen is run, there should be some verbose output from vagrant specifying that python has been installed.