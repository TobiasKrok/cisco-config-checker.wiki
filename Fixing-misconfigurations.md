When you click "Compare Config", the program will provide you with a list of misconfigurations in the config, if any. You can click on the errors on the left box to show the more detailed versions of the errors. Below you will find a list of the high-level error messages, the details of those high-level error messages, and how to solve them.

## Vlans have not been configured properly
### Vlan is offline
This means that the vlan has the `shutdown` keyword in its config. 
```
Switch>enable
Switch#conf t
Switch(config)#int vlan <vlan id>
Switch(config-if)#no shut
```
### IP has not been set
This means that vlan 1 does not have an IP adress.
```
Switch>enable
Switch#conf t
Switch(config)#int vlan 1
Switch(config-if)#ip address <ip address> <netmask> 
```
## Config is missing vlans


### Vlan is missing from the config file.
This means that the vlan could not be found in the config file.
```
Switch>enable
Switch#conf t
Switch(config)#int vlan <id>
```
## Config is missing trunked Vlans
### Vlan has not been trunked
```
Switch>enable
Switch#conf t
Switch(config)#int fa0/<port id>
Switch(config-if)#switchport mode trunk
Switch(config-if)#switchport trunk allowed vlan <id>
```