# IP LAB ASSIGNMENT 2


***


## 1. Understand PING and document it, then answer the following question:
### a. Use ping on google.com and document your results on the output you received. [Find the IP address, Time to live value, and round-trip time value from the results you got].

>ping www.google.com

      
![pinggoogle](https://github.com/gobi098/IPLabAssignment/assets/43345588/0c7c3411-0b9a-4cf8-aaa1-9b2753e61b07)


### b.By default, ping will send 4 packets to check the details, here you must send 8 packets to check the output over google.com. Explain the purpose of doing it.

The purpose of doing ping -n 8 www.google.com is to analyze more about the network performance and network latency and by sending  more number of data packets  we able to analyze about the data packets loss.

>ping -n 8 www.google.com

![pinggoogle8](https://github.com/gobi098/IPLabAssignment/assets/43345588/852d7ee7-5dcc-4fa9-8e68-8ef463f64ec6)


### c. Ping your local host. Explain the purpose of doing it.

The main purpose is to check whether the TCP/IP Stack is performing well or not. It is Basic network troubleshooting command to check connectivity issues like TCP/IP Performing properly or not , whether there is a problem in network software.

>ping localhost


![pinglocalhost](https://github.com/gobi098/IPLabAssignment/assets/43345588/0d3b14db-b619-4792-8657-afbf5ce021da)


***

## 2. Read the Unix manual page for traceroute OR help for tracert. Experiment with the various options. Describe the three things that you found most useful in the result.

### a. Try tracert over google.com

>tracert www.google.com

![tracertgoogle1](https://github.com/gobi098/IPLabAssignment/assets/43345588/11f69ba8-7cce-48a2-a561-5f3b03b6697f)


### b. Type tracert -d google.com

### 1. How many hops is your machine away from google.com? (Attach the output in the lab report)

>tracert -d www.google.com

![tracertdgoogle](https://github.com/gobi098/IPLabAssignment/assets/43345588/c47b2cdc-28a7-4b35-9a79-60040e7201a3)


### 2. Wait for a while and execute the same command again. Is the output the same as the first time? Observe and compare the difference and explain the reason.

>tracert -d www.google.com

![tracertgoogle2](https://github.com/gobi098/IPLabAssignment/assets/43345588/e28b4120-df67-4455-8672-08b8c29828ad)


The Number of hops is different compare to the first one, this is because there may be an network latency or hardware issues in the path, so number the hops differ on time to time due to any interferences in the path.


***


## 3. You have to read about NETSTAT from the manual page or help, before answering the below questions:

### a . Use netstat to display information about the routing table.

>netstat -r

![netstatr](https://github.com/gobi098/IPLabAssignment/assets/43345588/67b835e0-a71d-425a-9a24-9af4c8cb9d7a)

### b. Use netstat to display about ethernet statistics.

>netstat -e

![netstate](https://github.com/gobi098/IPLabAssignment/assets/43345588/0cd0ab3f-9855-4a8a-b44d-c040ea0f204a)


***

## 4. What is the purpose of NSLOOKUP? Answer the following questions below:

The purpose of nslookup (Name Server Lookup) is to query the Domain Name System (DNS) to obtain information about domain names and their corresponding IP addresses or other DNS-related information.

### a. Use nslookup to find out the internet address of the domain amrita.edu.

>nslookup www.amrita.edu

![nslookupamrita](https://github.com/gobi098/IPLabAssignment/assets/43345588/0f8834fb-977a-4cab-ae14-a5f4c8ce10f1)

### b. What is the mail exchanger for the domain google.com.

>nslookup -type=MX www.google.com

![nslookupMX](https://github.com/gobi098/IPLabAssignment/assets/43345588/493ef9fa-174b-497c-a74a-5ab6469916f8)


### c. What is the name server for amrita.edu.

>nslookup -type=NS amrita.edu


![nslookupamritans](https://github.com/gobi098/IPLabAssignment/assets/43345588/55380656-bad8-451f-b5f2-21c3c1b0c096)


***

## 5. What is ARP and RARP? Answer the following questions below:

ARP(Address Resolution Protocal) is a protocol used to dynamically discover the MAC address of a device (such as a computer or a router) on a local network when its IP address is known.
RARP(Reverse Address Resolution Protocal) is an protocol that performs the reverse of ARP. It is used to determine the IP address of a device when its MAC address is known. 

### a. Use arp command to find the gateway address and host systems hardware address.


>arp -a

![arp-a](https://github.com/gobi098/IPLabAssignment/assets/43345588/80d329ec-4d56-4f86-a19c-2a932bd15ab9)


### b. How do you find the arp entries for a particular interface?

To find a particular interface : arp -a interface-name

>arp -a 224.0.2

![apr-a224 0 2](https://github.com/gobi098/IPLabAssignment/assets/43345588/f4f02a58-017b-4950-ad7b-21a67047c619)


### c. How do delete an arp entry?

To delete a entry: arp -d interface-name

>arp -d 224.0.0.251


![delete](https://github.com/gobi098/IPLabAssignment/assets/43345588/20aab738-218a-40d9-acb6-0cd1edf0b4a8)


### d. How do you add and arp entry in arpcache?

To add an entry: arp -s ip-address mac-address

>arp -s 224.0.0.252 01-00-5e-00-00-fc


![addarpcache](https://github.com/gobi098/IPLabAssignment/assets/43345588/fc892c37-c87c-4b40-a6ca-ad112563da81)


***

## 6. Read about TCPDUMP tool [use manual page]. Answer the questions below: 

### a. Using tcpdump, get the information about the general incoming network traffic with domain names.

TCPDUMP is use to capture and analyze the network trafficee in realtime.

>sudo tcpdump host www.twitter.com

![Screenshot 2023-08-05 201726](https://github.com/gobi098/IPLabAssignment/assets/43345588/85eb8f87-d6ed-4477-aa0a-b409ee108cd7)


### b. Using tcpdump, get the information about the general incoming network traffic with ip address on specific interface.

>sudo tcpdump -v -i eth0 "net 10.0.2.15"


![Screenshot 2023-08-05 201656](https://github.com/gobi098/IPLabAssignment/assets/43345588/9d4ad0fc-c550-4786-ae62-ea89d5a947d4)


![Screenshot 2023-08-05 201744](https://github.com/gobi098/IPLabAssignment/assets/43345588/8a5facf8-9992-4adf-ada6-c407814fe01f)



***


## 7. Use Wireshark (Latest version) to solve the below scenarios:

### Use Evidence.pcapng as evidence file to answer the below questions.

## 1. You, as a SOC analyst noted that someone tried to send information (PING) to unknown IP address, and you are suspecting some malicious information might transferred in it. Analyze the traffic file.

### a. Find the data transferred.

The Data transfered is pass!@#$.

![datatransfer](https://github.com/gobi098/IPLabAssignment/assets/43345588/10d907ae-b94c-441c-830b-8874cea7d1db)


### b. Find the source and destination IP of that log.

![sourcedestination](https://github.com/gobi098/IPLabAssignment/assets/43345588/fa2a30d8-18cb-45d2-af75-5467504f407b)

### c. Find the Data length (Bytes) and verify the checksum status on destination.

By default the checksum is disabled and we should change it in edit>preferences>advanced>(search for checksum) and then we can enable.

![bytes](https://github.com/gobi098/IPLabAssignment/assets/43345588/98a3d72a-e82e-4cea-acda-8daabc2ac65e)


## 2. Now you have found that some kind of file has been downloaded by insider in unencrypted web traffic. Your task is to

### a. Find the name and type of file.

![nameandtype](https://github.com/gobi098/IPLabAssignment/assets/43345588/ede37393-4e17-4f52-a877-4e38e880ca41)


### b. Export that file from that web traffic, then analyze the file for any secret information.

The secret information is anthem.

![1](https://github.com/gobi098/IPLabAssignment/assets/43345588/11152d30-7c75-4a42-b45d-8246b7823ecb)

### c. Find the hostname in which the file is stored.


![hostname](https://github.com/gobi098/IPLabAssignment/assets/43345588/bad068b5-6dd7-4c9e-85da-7f34fc713314)


## 3. Based upon their activities, auditing team has started investigation against them and found that the insider passed some sensitive information via call to someone. The traffic has been captured.

### a. Analyze the traffic and find those conversations and extract the sensitive information in it.

The sensitive information is password (limbo).


![call](https://github.com/gobi098/IPLabAssignment/assets/43345588/2e672e87-68e5-4ef5-b665-4e0fa5ea56b5)

### b. Find the call-ID when the status of the call is ringing.


![ringing](https://github.com/gobi098/IPLabAssignment/assets/43345588/7156a735-ebb5-44e8-86f4-c39305dd5b6c)


## 4. On further investigation, you have a suspect on some wireless device communications. List out the Bluetooth devices communications from this traffic and find the details about native Bluetooth adapter.

### a. Analyze the captured WPA handshake from this traffic and report in detail about it to your administrator.

![bluetooth](https://github.com/gobi098/IPLabAssignment/assets/43345588/b557cda2-9022-460b-b66a-ea9a81b2c7b9)

### b. Geo locate all the endpoint of wireless devices.

![geomap](https://github.com/gobi098/IPLabAssignment/assets/43345588/23bcb0d5-da3c-403c-baa4-03e471be5787)

### c. Analyze the protocol level information transfer between wireless devices.

![flowgraph](https://github.com/gobi098/IPLabAssignment/assets/43345588/5e050dd8-dc1f-4507-aaf7-8c413eb8a29f)



***














