## Configuration
I used my Linux VM in standard configuration

## Summary


## Commands
-sudo arp -d [hostname] to clear arp cache

## Problems and Troubleshooting
-arp -d spat back "arp: need hostname"
-Adding an IP to arp -d spat back "SIOCDARP(dontpub): Operation not permitted"
-netsh interface ip delete arpcache spat back "netsh: command not found"

-arp -d [hostname] required a sudo prefix