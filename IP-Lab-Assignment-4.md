# IP LAB EXPERIMENT – 4 [CYS 2023 - 2025]

## 1. Open the pcap file “tcp” in Wireshark to answer the following questions.

### a. What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?

>IP Address:192.168.1.102

>Port Number:1161

![1a](https://github.com/gobi098/IPLabAssignment/assets/43345588/2a249e23-a008-4d70-abcf-505c090611d8)

### b. What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?

>IP Address:128.119.245.12

>Port Number:80

![1b](https://github.com/gobi098/IPLabAssignment/assets/43345588/7256d35b-3df0-434d-b9e4-29cb9d284b6f)

### c. What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment?

![1c](https://github.com/gobi098/IPLabAssignment/assets/43345588/be37b97e-e2d2-45b6-bad2-89b76a95ce77)

The sequence number of the TCP SYN segment is 0 since it is used to initate the TCP connection between the client computer and gaia.cs.umass.edu. According to above figure, in the Flags section, the Syn flag is set to 1 which indicates that thissegment is a SYN segment.

### d. What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?

![1d](https://github.com/gobi098/IPLabAssignment/assets/43345588/8ee45b48-5e71-46b9-b34c-124fb1f2295b)

From the above figure, the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN is 0.
The value of the acknowledgement field in the SYNACK segment is 1. The value of the Acknowledgement field in the SYNACK segment is determined by the server gaia.cs.umass.edu. The server adds 1 to the initial sequence number of SYN segment form the client computer. For this case, the initial sequence number of SYN segment from the client computer is 0, thus the value of the ACKnowledgement field in the SYNACK segment is 1. A segment will be identified as a SYNACK segment if both SYN flag and Acknowledgement in the segment are set to 1.

### e. What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.

![1e](https://github.com/gobi098/IPLabAssignment/assets/43345588/cf104b5b-8d3b-401c-a8ef-b7fedfd315d3)

From the above figure, the segment No.4 contains the HTTP POST command, the sequence number of this segment is 1.

### f. Plot the RTT graph using Wireshark.

![1f](https://github.com/gobi098/IPLabAssignment/assets/43345588/4afebcd9-6a7e-45ac-ac39-e85be16fb0d7)

### g. What is the length of each of the first six TCP segments (HTTP POST)?

![1g](https://github.com/gobi098/IPLabAssignment/assets/43345588/78f06593-deff-4265-b7cc-a82341b169f2)

The length of the first TCP segment is 565 bytes. The length of each of the following five TCP segments is 1460 bytes.

### h. Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question?

![1h](https://github.com/gobi098/IPLabAssignment/assets/43345588/84e1dd71-612b-4186-ae16-0d903ca73adf)

There is no retransmitted segments in the trace file since in the time sequence graph (stevens), all sequence numbers are increasing.

### i. What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value.

The total amount data transmitted can be computed by the difference between the sequence number of the first TCP segment (i.e. 1 byte for No. 4 segment) and the acknowledged sequence number of the last ACK (164091 bytes for No. 202 segment). Therefore, the total data are 164091 - 1 = 164090 bytes. The whole transmission time is the difference of the time instant of the first TCP segment (i.e., 0.026477 second for No.4 segment) and the time instant of the last ACK (i.e., 5.455830 second for No. 202 segment). Therefore, the total transmission time is 5.455830 - 0.026477 = 5.4294 seconds. Hence, the throughput for the TCP connection is computed as 164090/5.4294 = 30222 Bytes/sec.


***


## 2. Open the pcap file “udp” in Wireshark to answer the following questions

### j. Select one UDP packet from your trace. From this packet, determine how many fields the are in the UDP header. Name these fields.

![1j](https://github.com/gobi098/IPLabAssignment/assets/43345588/55c91522-2b9c-4718-b1a0-40472cb9a718)

>1.Source Port

>2.Destination Port

>3.Length

>4.Checksum

### k. By consulting the displayed information in Wireshark’s packet content field for this packet, determine the length (in bytes) of each of the UDP header fields.

The UDP header has a fixed length of 8 bytes.Each of the header fields(4) is 2 bytes.

### l. The value in the Length field is the length of what? Verify your claim with your captured UDP packet.

![1l](https://github.com/gobi098/IPLabAssignment/assets/43345588/4c11bdc3-ec01-43d4-8d4e-80f11bafceef)

THe length field specifies the number of bytes in the UDP segment(including header fields).From the above image , the actual length is 59 bytes,and the UDP payload for seleceted packet is 51.This is because 59 bytes - 8 bytes = 51 byes.

### m. What is the protocol number for UDP? Give your answer in both hexadecimal and decimal notation.

![1m](https://github.com/gobi098/IPLabAssignment/assets/43345588/3bdb8f06-e276-4265-9ed7-99f4b97f2548)

>Hex value: 0x11

>Decimal value: 17


### n.Examine a pair of UDP packets in which your host sends the first UDP packet and the second UDP packet is a reply to this first UDP packet. (Hint: for a second packet to be sent in response to a first packet, the sender of the first packet should be the destination of the second packet). Describe the relationship between the port numbers in the two packets.

![Screenshot (106)](https://github.com/gobi098/IPLabAssignment/assets/43345588/c6b0f23c-2e16-4cfd-9236-27249269224f)

![Screenshot (107)](https://github.com/gobi098/IPLabAssignment/assets/43345588/cf91d006-9559-4568-9cc4-3bf24fbfb469)

The Source Port of the UDP packet sent by the host is same as the destination port of the reply packet, and the destination port of the UDP sent by the host is same as the source port of the reply packet.


***
















