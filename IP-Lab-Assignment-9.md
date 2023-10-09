# Analyzing Decentralized Protocol

## 1.Download the BitTorrent software from the given link https://www.bittorrent.com/.
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/8cca1a84-6043-4318-8bfc-5d3613cfcf21)

## 2.Then download any one Torrent file and then save it onyour device.
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/37d38f18-d306-4cc9-8094-7bb8132cbd1b)

## 3.Open Wireshark in the background by choosing the appropriate interface.
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/977709d6-c4b0-4684-acfb-5c5e624d760f)

## 4.Then open your torrent file and start the download at least 20%. Stop the captureand document the answers to the following questions:

### Give a detailed study about the working of BitTorrent in your downloading scenario.
1.Loading a torrent file into the BitTorrent client, a computer joins a BitTorrent network.

2.A tracker specified in the torrent file is contacted by the BitTorrent network, which contains a special server keeping track of all connected computers.

3.The bits of files in the torrent are then downloaded by the BitTorrent client.

4.That data is then uploaded to other BitTorrents by the BitTorrent clients.

5.This process creates a huge swarm of BitTorrents, all downloading and uploading the same torrent.

### Protocol Level Analysis
The BitTorrent peer-to-peer protocol is a communication method used by BitTorrent clients to efficiently distribute and share files among a large number of peers. It operates on a decentralized network, where each participating peer can simultaneously act as both a downloader and an uploader.

### Tracker’s status.
![Screenshot 2023-10-08 180206](https://github.com/gobi098/IPLabAssignment/assets/43345588/56846982-fb78-40b1-ae16-6e54cff71496)

The purpose of the tracker status and trackers column in BitTorrent is to provide real-time information about the availability and connectivity of peers in the network, allowing users to track and manage the progress of their downloads and uploads.

### DHT status
![Screenshot 2023-10-08 ](https://github.com/gobi098/IPLabAssignment/assets/43345588/9954cb48-7c66-4ae1-8cb1-35257f282fda)

The DHT (Distributed Hash Table) status in BitTorrent refers to the functionality that allows peers to connect anddiscover other peers directly without relying on a central tracker, enhancing decentralization and improving theoverall efficiency of the peer-to-peer network.

### Identify other peers involved in the communication
![Screenshot 2023-10-08 180148](https://github.com/gobi098/IPLabAssignment/assets/43345588/eba581b2-f939-454f-94fe-4b0e3291e942)

Other Peers can be found from the Peers Column

### Try to identify the name of the file downloaded.
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/5c7d8479-1e15-41d8-882b-1cd8fd78f4da)

In the filter, we can filter out 200-OK responses and see the data of the website.

We can also see metadata of the file being transferred in the form of hash in the UDP filter

![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/b2f0af54-92ad-4ff4-9164-604fba94d21d)

## Try to export the 20% of data you have captured as traffic in Wireshark while downloading filesin Torrent.
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/72cf35e7-25a0-4dbe-81b5-244c165d0355)

## After the Download completes and when it starts seeding, open the Wireshark andanalyze the information being transferred in that traffic. Document the difference inNetwork traffic.
Seeders mainly upload pieces of the file to other peers, and the uploading traffic is usually more consistent

![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/a0a08d9e-fe7b-484f-afbc-d0149b80730a)



