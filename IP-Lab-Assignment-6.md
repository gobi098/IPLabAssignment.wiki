# IP Lab Assignment 6

## Use the provided pcap file (Arp) to answer the following questions.

***

## 1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.


***

### a. What is the 48-bit Ethernet address of your computer?

![1a](https://github.com/gobi098/IPLabAssignment/assets/43345588/0a6a6a65-d4d9-4363-b89a-84d8b71d2d44)

### b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernetaddress of gaia.cs.umass.edu? What device has this as its Ethernet address?

![1b](https://github.com/gobi098/IPLabAssignment/assets/43345588/7705dc16-0cd0-4fa2-ba0a-21310d8fa3fe)

### c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![1c](https://github.com/gobi098/IPLabAssignment/assets/43345588/a100e8f8-6df2-4bd8-a1f5-1ab95775ddf1)
 

***


## 2. Answer the following questions based on the contents of the Ethernet frame containing the first byte of the HTTP response message.

### a. What is the value of the Ethernet source address?

![2a](https://github.com/gobi098/IPLabAssignment/assets/43345588/18234061-2be2-42e8-9376-dfe44376eb29)

### b. What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?

![2b](https://github.com/gobi098/IPLabAssignment/assets/43345588/bd9a73cc-4ac9-4274-9557-36f0b604dce6)

### c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![2c](https://github.com/gobi098/IPLabAssignment/assets/43345588/e19367cf-9c73-40ce-8dae-4f777a470bef)


## 3. Answer the following questions based on the contents of the ARP Request packets.

### a. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?

![3a](https://github.com/gobi098/IPLabAssignment/assets/43345588/16edae11-3a63-48d6-bed2-3554ae7e6cc0)


### b. Give the hexadecimal value for the two-byte Ethernet Frame type field.

![3b](https://github.com/gobi098/IPLabAssignment/assets/43345588/de54d94a-45d2-4ffe-9ff8-e3fb19310821)


### c. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![3c](https://github.com/gobi098/IPLabAssignment/assets/43345588/0832208b-16fc-4afa-bcb2-b030a3da7cc5)

### d. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?

![3d](https://github.com/gobi098/IPLabAssignment/assets/43345588/f2761ab1-b67d-4fe1-ae9f-0e2dc56b4502)

### e. Does the ARP message contain the IP address of the sender?

![3e](https://github.com/gobi098/IPLabAssignment/assets/43345588/acb39d78-3242-474a-98d4-501ead773828)

### f. Where in the ARP request does the “question” appear – the Ethernet address of the machine whose corresponding IP address is being queried?

![3f](https://github.com/gobi098/IPLabAssignment/assets/43345588/2875cd2e-497d-4b9d-8212-7848ef0d0265)


## 4. Answer the following questions based on the contents of the ARP Reply packets.

### a. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![4a](https://github.com/gobi098/IPLabAssignment/assets/43345588/5a92d7f1-2f11-4cad-bed9-68e89c916736)

### b. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?

![4b](https://github.com/gobi098/IPLabAssignment/assets/43345588/c0a7d843-7b2a-43c7-a32a-7fef4b93f15e)

### c. Where in the ARP message does the “answer” to the earlier ARP request appear – the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?

![4c](https://github.com/gobi098/IPLabAssignment/assets/43345588/ed4ea01e-df58-4c79-9f35-6eb24f033f25)

### d. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?

![4d](https://github.com/gobi098/IPLabAssignment/assets/43345588/afe05603-023b-4596-93a3-90e34bfb68c7)

### e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?

![4e](https://github.com/gobi098/IPLabAssignment/assets/43345588/84853897-cb5f-47b5-9eb8-3d4222cb4cce)

