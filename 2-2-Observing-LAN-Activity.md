## Configuration
I used Kali Linux and Wireshark

## Summary
In this lab, I used Wireshark to capture packets as I pinged the default gateway, as well as a website outside the LAN

## Commands 
-ip route show (Linux) and ip config /all (Windows)

## Problems and troubleshooting
-I found that when trying to ping something from outside our LAN, first the site couldn't be found for the ping. I removed the https:// part from the link and tried again. This time I was able to ping, but when looking for the MAC Address, I realized that it was the same MAC Address as the ping of the default gateway