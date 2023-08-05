# Internet Protocal lab Assignment 1

***

## Basic Commands of Internet Protocals

***

>ipconfig

This command is use to display the IP configuration of the System.

![ipconfig](https://github.com/gobi098/IPLabAssignment/assets/43345588/77cefc2e-59e5-4823-9659-b39ff642078f)


***



>ipconfig/all


This command is use to display System IP configuration,hostname,ethernet adapter installed and its MAC address of it and further details.

![ipconfigall](https://github.com/gobi098/IPLabAssignment/assets/43345588/c9a1e4c9-1aa8-457c-9401-d49cc53e2dd6)



***


>ipconfig/renew

This command is use to renew Dynamic Host Configuration Protocal (DHCP) configuration for all adapters.

![renew](https://github.com/gobi098/IPLabAssignment/assets/43345588/326a43a9-9bbb-4a13-9531-d1f8a4041069)



***


>ipconfig/release

This command is use to sends a DHCP release message to the DHCP server  to release the current DHCP configuration and discard the IP address configuration for other all adapters.

![release](https://github.com/gobi098/IPLabAssignment/assets/43345588/1a380a5d-80d1-4238-b31b-7565846c2ca2)



***
 
>ipconfig/flushdns

This command is use to flushes and resets the contents of DNS client resolver cache.

![flushdns](https://github.com/gobi098/IPLabAssignment/assets/43345588/3d0b5d02-f2fa-4e91-9dd6-ec3059d06ffc)



***


>ipconfig/displaydns

This command is use to display the contents of the DNS client resolver cache.

![displaydns](https://github.com/gobi098/IPLabAssignment/assets/43345588/733e144b-ddf5-4c1b-88d5-62b4d594ad9b)



***

## PING 

PING is use to ensure the connectivity of one host to the other host by sending Internet Control Message Protocal (ICMP) packet.


![ping](https://github.com/gobi098/IPLabAssignment/assets/43345588/51ce9127-4e8b-410d-83ea-11a5c89d2154)


***

>ping -n 5 www.twitter.com

This command is use to ensure the connectivity of the twitter website and adding a flag of -n 5 specifies the count of ICMP Packet need to be sent.

![pingn5](https://github.com/gobi098/IPLabAssignment/assets/43345588/e0cbeb3e-5c79-4d6e-93ae-a12a1f11d16a)



***

>ping -w 3000

This command is use to adjust the timeout(milliseconds).The default timeout is 1000 milliseconds.

![pingw3000](https://github.com/gobi098/IPLabAssignment/assets/43345588/c4da15c7-dbf4-4210-a01a-6162fbb80e9b)



***


>ping -l 16

This command is use to adjust the size of the packets.The default size is 32 bytes.

![ping-l16](https://github.com/gobi098/IPLabAssignment/assets/43345588/3d606725-029c-4683-8411-91148e64de8a)



***


>ping -f

This command is use to set DO NOT FRAGMENT bit on the packet.By default the ping packet allows feragmentation.

![pingf](https://github.com/gobi098/IPLabAssignment/assets/43345588/36a385ff-b5c2-4e5d-968a-3436dc10a4c5)


***

## TRACERT

>tracert www.twitter.com

This command is use to know the number hops that the packet has taken from source to destination node in network.

![tracert](https://github.com/gobi098/IPLabAssignment/assets/43345588/b80e086c-b1c3-4dee-b148-05a182e0a724)



***


## NSLOOKUP

NSLOOKUP Stands for Name Server Lookup.It is used to retrive the domain name and associated IP address from DNS server.

>nslookup www.twitter.com

![nslookup](https://github.com/gobi098/IPLabAssignment/assets/43345588/b066eddd-bee7-46e7-bb5b-7196f741c012)



***

>nslookup  -type=soa www.twitter.com


This command is use to display the authoriative NS information.


![nslookuptype](https://github.com/gobi098/IPLabAssignment/assets/43345588/eac2f385-f5d7-4d42-85ee-2a24139dabf5)



***


## NETSTAT


NETSTAT stands for Network Statistics, it is used to display all active TCP Connection, Ports on which computer is listening, Ethernet Statistics, IPv4 Statistics, IPv6 Statistics. Without providing any flags netstat command will print all the TCP Connection.

>netstat

![netstat](https://github.com/gobi098/IPLabAssignment/assets/43345588/2a0b341f-aee6-415e-9c39-f35e0d5a12a2)



***


>netstat -a

This command is use to display all the active TCP connections and the TCP and the UDP ports on which the computer is listening.


![netstata](https://github.com/gobi098/IPLabAssignment/assets/43345588/447d8c97-e13e-409f-833f-0dcf78508a2c)



***


>netstat -e

This command is use to display ethernet statistics(number of packets sent and received).


![netstate](https://github.com/gobi098/IPLabAssignment/assets/43345588/90026cec-9f2d-4ec3-a25c-5bb74cdc7dde)



***


>netstat -n

This command is use to display active TCP connections and addresses,port number are expressed numerically where as no attempt made to determine their names.


![netstatn](https://github.com/gobi098/IPLabAssignment/assets/43345588/30a04e7b-9e7b-4717-b909-b8fdc6c5188e)



***


>netstat -o

This command is use to display active TCP connections along with process ID(PID) for each connection.


![netstato](https://github.com/gobi098/IPLabAssignment/assets/43345588/a9ba7390-cc8e-416a-9ad3-b5d6c9f291e3)



***


>netstat -p

This commannd is use to display connections for the specified Protocal(TCP,UDP,ICMP,IPv4,IPv6).


![netstatp](https://github.com/gobi098/IPLabAssignment/assets/43345588/6fd8c65b-de4d-4b2e-b23d-f682e15a0bce)



***


>netstat -s

This command is use to display statistics by protocal,by default the statistics are shown fro TCP,UDP,ICMP.


![netstats](https://github.com/gobi098/IPLabAssignment/assets/43345588/5ca6d413-2bc5-4547-952d-1a38eb72b854)


***


>netstat -r

This command is use to display the content of IP routing table.


![netstatr](https://github.com/gobi098/IPLabAssignment/assets/43345588/1c7f07b6-bea4-4518-859d-6c8c2f411159)


***

>netstat/?


This command is use to display help at the command prompt.


![netstat@](https://github.com/gobi098/IPLabAssignment/assets/43345588/538ebb4b-bbb5-456d-813c-080cb8e22e69)


***

## ARP

ARP Stands for Address Resolution Protocol, it is used to map the IP Address with its respective MAC Address.

![arp](https://github.com/gobi098/IPLabAssignment/assets/43345588/bcd23d42-00d0-44f8-a2ce-064d71680297)


***













