* From the initial boot of a router you can press enable to change the ">" to a "#". From there you can enter "config t" to enter terminal configuration mode. This will add "(config)" to your prompt. From here you can choose an interface with "interface x", x being the interface you would like to configure. This will bring you to "(config-if)". At this point you can type exit in to navigate back down through the levels we just went up.

* To create VLANs on a switch all you have to do is go to the VLAN database tab which is found in the config tab of the switch. From there you enter in the information you would like your VLAN to have and then click add.

* When setting access and trunk ports on a switch you want to use the command "switchport x vlan y" where x is access or trunk and y is the vlan you want associated with that port.

* To configure interfaces in "ranges" you want to use the command "interface range FastEthernet 0/x-y" where x is the lowest port and y is the highest.