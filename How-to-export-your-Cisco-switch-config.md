
The program is not meant for advanced Cisco configs and would not give accurate feedback if the Task.txt file hasn't been configured properly. If you have a simply Cisco switch config, the program will work fine. It can also read Cisco AP configs and other devices that use the same type of config layout.

### From Packet Tracer

To export your config from Packet Tracer, click on the switch and then export either the `running-config` or the `startup-config`

**NOTE:** If you are exporting the startup-config, make sure to save the config by running `wr mem`. 

![](https://i.imgur.com/y3wAelW.png)

### From physical switch

1. Set the IP of your computer and switch to be on the same subnet
2. Host a TFTP server on your computer using a server like TFTPD32.
3. Connect the computer to the switch via an ethernet cable.
4. Copy the `running-config` or `startup-config` using these commands:
```
Switch> enable
Switch#copy startup-config tftp:
Address or name of remote host []? (ip of tftp server)
Destination filename [Switch-confg]? switch-config
```
