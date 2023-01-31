In this lab, I 

ip route show (linux) and ip config /all (windows)

I found that when trying to ping something from outside our LAN, first the site couldn't be found for the ping. I removed the https:// part from the link and tried again. This time I was able to ping, but when looking for the MAC Address, I realized that it was the same MAC Address as the ping of the default gateway