While this is part of the DHCP packets, I noticed that there is no source IP when its looking for, request and being sent and only after it sent its awk request that it then had an source IP. This is probably able to happen because when I released the ip address and reknewed it, 2 different arp requests got sent. One looking for the IP address 10.0.5.101 and 10.0.5.2 \


Another thing is within the DHCP server logs is  that yes it does communicate first with Mac address. And also when I think the request gets sent, the host name as well is sent as well which allows association.