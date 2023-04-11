## Configuration
Cisco packet tracer

## Summary
Using the preexisting lab 11.1, I added a router on a stick, configured the VLAN database, RIP v2, and pinged between VLANs

## Commands


## Problems and Troubleshooting
Remember to set up the VLAN database in the router, as well as the RIP v2 stuff

Even after following lab instructions, I wasn't able to ping between networks, or even ping the router

There was a native at the end of encapsulation dot1Q native, fix is as follows: 

config t [enter] interface FastEthernet0/0.10 [enter] no encapsulation dot1Q 10 native [enter] encapsulation dot1Q 10 [enter] ip address 192.168.10.1 255.255.255.0 [enter] ctl+z
