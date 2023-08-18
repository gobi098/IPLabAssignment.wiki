# IP LAB EXPERIMENT – 5 [CYS 2023 - 2025]
## 1. Perform the following steps to capture the DHCP traffic.

![1](https://github.com/gobi098/IPLabAssignment/assets/43345588/641492a9-4b45-4630-9330-5ba029b13e1f)


![1i](https://github.com/gobi098/IPLabAssignment/assets/43345588/660c54b0-e8fd-4d3d-b49b-b0b9640d7fcc)


***


## 2. Open the captured traffic file and given pcap file “dhcp” in Wireshark to answer the following questions.

### a) Are DHCP messages sent over UDP or TCP?

![a](https://github.com/gobi098/IPLabAssignment/assets/43345588/96efe035-d1fb-4dcb-a90c-f802781d07a4)

### b) Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. For each packet, indicated the source and destination port numbers.

![b](https://github.com/gobi098/IPLabAssignment/assets/43345588/8b661ef2-e08b-413f-b4e1-d76244277546)

### c) What is the link-layer (e.g., Ethernet) address of your host?

![c](https://github.com/gobi098/IPLabAssignment/assets/43345588/e7f98fe1-9a4f-48c4-8926-9a17412e5dc7)

### d) What values in the DHCP discover message differentiate this message from the DHCP request message?

![d](https://github.com/gobi098/IPLabAssignment/assets/43345588/1da96170-59f3-41a3-9220-f56c06c3403e)

![d1](https://github.com/gobi098/IPLabAssignment/assets/43345588/b32ededf-cdd0-4b9c-aa96-c508a85f8c76)

### e) What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?

![e](https://github.com/gobi098/IPLabAssignment/assets/43345588/cbe28caf-6a03-4404-a51c-e2689cfb47f8)

### f) A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.

![f](https://github.com/gobi098/IPLabAssignment/assets/43345588/0907368b-5060-4a98-96ed-0f0ebabf52ec)

![f1](https://github.com/gobi098/IPLabAssignment/assets/43345588/efa27435-c349-4fc9-bfdf-a1b4c0eafb5c)

![f2](https://github.com/gobi098/IPLabAssignment/assets/43345588/a23657c4-a4b0-4f47-96c7-c8c2e5b96126)

![f3](https://github.com/gobi098/IPLabAssignment/assets/43345588/69b56060-3bc5-4a15-8944-ea6bd91e61ea)

### g) What is the IP address of your DHCP server?

![g](https://github.com/gobi098/IPLabAssignment/assets/43345588/108ba0a5-620a-4447-ba16-edc30333eb54)

### h) What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.

![h](https://github.com/gobi098/IPLabAssignment/assets/43345588/8a5c4afa-efe7-41e9-9d82-9214888ddcbd)

### i) In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?

![i](https://github.com/gobi098/IPLabAssignment/assets/43345588/b54a1cc8-7bcd-4350-afa7-8e3698300c44)

### j) Explain the purpose of the router and subnet mask lines in the DHCP offer message.
![j](https://github.com/gobi098/IPLabAssignment/assets/43345588/2fcd4fc3-7211-4518-8192-91f41373b57e)

### k) In the DHCP trace file, the DHCP server offers a specific IP address to the client. In the client’s response to the first server OFFER message, 
does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?

![k](https://github.com/gobi098/IPLabAssignment/assets/43345588/7e620b1c-75c1-4a91-aa03-42c7a7ed8e8e)

### l) Explain the purpose of the lease time. How long is the lease time in your experiment?

![l](https://github.com/gobi098/IPLabAssignment/assets/43345588/9dde92f9-cdb8-4d21-b0dc-b9c7364a340e)

### m) What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would happen if the client’s DHCP release message is lost?

The DHCP release message ends the users lease. Yes it does issue an achknowledgment of receipt and if its lost it will just continue to run until the lease expires.

### n) Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets.

![n](https://github.com/gobi098/IPLabAssignment/assets/43345588/d14db9d9-af01-4c27-89a7-47349e4dffd2)

The ARP packets that show up are there in order to help sort out the MAC and IP addresses.


***
