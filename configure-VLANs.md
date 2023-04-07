To make a VLAN: configure terminal (then) vlan 10 (then) name ENG

To delete a VLAN: no vlan 10

VLAN access: interface FastEthernet0/1 (then) switchport mode access (then) switchport access vlan 10

VLAN trunk: switchport mode trunk (then to exclude a VLAN) switchport allowed vlan remove 10 (then to add a VLAN) switchport allowed vlan add 10
