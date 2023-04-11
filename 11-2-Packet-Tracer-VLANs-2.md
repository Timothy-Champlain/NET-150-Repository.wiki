## Configuration
Cisco packet tracer

## Summary


## Commands


## Problems and Troubleshooting
Remember to set up the VLAN database in the router, as well as the RIP v2 stuff

Even after following lab instructions, I wasn't able to ping between networks, or even ping the router

There was a native at the end of encapsulation dot1Q native, fix is as follows: 
config t
interface FastEthernet0/0.10
no encapsulation dot1Q 10 native
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0