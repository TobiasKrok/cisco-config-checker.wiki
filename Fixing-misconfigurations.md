When you click "Compare Config", the program will provide you with a list of misconfigurations in the config, if any. You can click on the errors on the left box to show the more detailed versions of the errors. Below you will find a list of the high-level error messages, the details of those high-level error messages, and how to solve them.

## Vlans have not been configured properly
### Vlan is offline
This means that the Vlan has the `shutdown` keyword in its config. 
```
Switch>enable
Switch#conf t
Switch(config)#int vlan <vlan id>
Switch(config-if)#no shut
```
### IP has not been set
This means that Vlan 1 does not have an IP adress.
```
Switch>enable
Switch#conf t
Switch(config)#int vlan 1
Switch(config-if)#ip address <ip address> <netmask> 
```
## Config is missing vlans


### Vlan is missing from the config file.
This means that the Vlan could not be found in the config file.
```
Switch>enable
Switch#conf t
Switch(config)#int vlan <id>
```
## Config is missing trunked Vlans
### Vlan has not been trunked
This means that at least one port has not been configured to trunk this Vlan
```
Switch>enable
Switch#conf t
Switch(config)#int fa0/<port id>
Switch(config-if)#switchport mode trunk
Switch(config-if)#switchport trunk allowed vlan <id>
```
## Config is missing untagged Vlans
### Vlan has not been untagged
This means that at least one port has not been configured as an access port for this Vlan
```
Switch>enable
Switch#conf t
Switch(config)#int fa0/<port id>
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan <id>
```
## Config is missing commands
### Command is missing from the config file
There is no exact solution to this, as the command could be anything. The program will search for the command keyword, i.e `hostname` and check if its present. Now, `hostname` isn't a full command, `hostname Tobias` is a full one. However, the program will only check for `hostname`. 

So, if you get this error, check the Cisco documentation and find the command you are looking for, and how to add it to the config.