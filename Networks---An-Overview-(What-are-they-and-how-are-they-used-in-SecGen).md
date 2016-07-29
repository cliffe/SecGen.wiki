## What are network modules
Network modules are modules that control the interaction between different virtual machines and their network interfaces.

## How are network modules used in SecGen
Network modules are used to specify thing like network range

## Why are network modules useful
Network modules control most networking, so if you want to have a dhcp interface, use the network module for it; want to connect two machines together, use the same network range module for it.  
This should show the usefulness and versatility of network modules.

A more complex example where network modules can be used would be where direct attack is not possible so pivoting is needed, the diagram below aims to explain this principle:
```
                           IP addresses
/vpn client desktop        192.168.1.14     <- we have access here

/vpn server                192.168.1.29     <- vpn server needs to be compromised in order to jump
                           192.168.5.12     <- to the internal network the back-end servers are on

/back-end servers          192.168.5.50     <- we want to get here
```

**_TODO: NEEDS TO BE FINISHED_**