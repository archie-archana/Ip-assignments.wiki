##  1.Download the BitTorrent software 

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/8dbe9c23-8ee6-4507-a288-3182c9affebe)


***

## 2  Then download any one Torrent file and then save it on your device

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/e74ffd00-21e6-4607-ad7c-e3ed814f757f)

***


## 3  Open Wireshark in the background by choosing the appropriate interface.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/e2ed1706-5a19-4cb7-b04c-3297ea33a03f)

***


## 4.Then open your torrent file and start the download at least 20%. Stop the capture and document the answers to the following questions:

### a.Give a detailed study about the working of BitTorrent in your downloading scenario.
  
    * The user's BitTorrent client contacts the tracker server and registers itself as a peer wanting to download/upload the file. The tracker server responds with a list of peers and seeds who are currently sharing the file or downloading it. 
    * The downloading peer selects a few peers from the list and establishes connections with them. The downloading peer requests specific pieces of the file from the connected peers. 
    *Peers respond by sending the requested pieces to the downloading peer. While downloading, the peer also starts uploading the pieces it has to other peers.
    *If the swarm contains only the initial seeder, the client connects directly to it, and begins to request pieces

### b. Working of BitTorrent
 
 *BitTorrent is a communication protocol for peer-to-peer which is used for distributing data or file over the internet in decentralized manner. To send or receive data user uses a BiTorrent client, BiTorrent client is a software that uses BitTorrent protocol to split up data or files in several pcs or smaller network rather than one larger server(central server).
 *when a  torrent file is downloaded from webpage, that .torrent file contains a tracker. The BitTorrent client contacts a “tracker”. The tracker is a special server that keeps track of the connected computers with torrent clients. The tracker shares their IP addresses with other BitTorrent clients in the swarm, allowing them to connect to each other having same file which user wants to download.
* Once connected, a BitTorrent client downloads bits of the files in the torrent in small pieces, downloading all the data it can get. Once the BitTorrent client has some data, it can then begin to upload that data to other BitTorrent clients in the swarm. 
* everyone who is  downloading  torrent is also uploading the same torrent. This speeds up everyone’s download speed. 
* If lots of people are downloading the same file, it doesn’t put a lot of stress on a central server. Instead, each downloader contributes upload bandwidth to other downloaders, ensuring the torrent stays fast.
 
Leachers/ Peers : Users downloading from a BitTorrent swarm are commonly referred to as "leechers" or "peers". They are not having the full data and also who are sharing their bandwidth with others to upload the data for others.


Seeders : These are the users who has a complete copy of all the files in the torrent and uploading the files for others to download. Seeders must initially join the swarm so other users can download the data. If a torrent has no seeders, it won’t be possible to download. It means no connected user has the complete file.


Swarm : a group of computers downloading and uploading the same torrent.
   
### c Protocol Level Analysis

Handshake: Initiating communication, peers exchange handshake messages containing protocol identifiers, info_hash, and peer_id.

Keep-Alive: Empty message sent to maintain the connection.

Choke/Unchoke: Used for flow control. Peers can stop sending or resume sending to specific peers. Interested/Not Interested: Indicate whether a peer is interested in the pieces another peer has.

Have: Sent when a peer has downloaded a specific piece.

Bitfield: Indicates which pieces a peer has.

Request: Sent to request a specific piece from another peer.

Piece: Contains a piece of the file requested by another peer.

Cancel: Sent to cancel a request previously made. Port: Sent by a peer to inform about its listening port for incoming connections


### d  Tracker’s status
 
Tracker is type of server,The "tracker" server keeps track of where file copies reside on peer machines, which ones are available at time of the client request, and helps coordinate efficient transmission and reassembly of the copied file. 

The tracker keeps track of which peers have which parts of the file, so that your computer knows where to get the different pieces from.The tracker status shows the peer machines is on working mode or disconnected.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/dad88582-72db-4c71-b104-d81400c91836)

e DHT status

* DHT stands for Distributed Hash Table. It is a node-based system that allows all participants in a network to collectively store the peer list for torrent being shared.
* When a new node (your torrent client) starts up, it joins the DHT network.This how other nodes are first notified of your existence, and your client can start building its hash table.
* Once you join the network, you will be allocated a share of the hash table. When other nodes request peers for a hash in your table, those requests will be routed to you, and your client will send back a response with a list of peer IP addresses.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/382135e1-53e3-4efd-9ea0-f5cecbe17083)

### f Identify other peers involved in the communication

  * Peer is one instance of a BitTorrent client running on a computer on the Internet to which other clients connect and transfer data.
  * peer can refer either to any client in the swarm or more specifically to a downloader, a client that has only parts of the file

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/e9d031c0-2bb7-4f47-90a2-55af0257bf45)


### g Try to identify the name of the file downloaded.

file name:Ragna Crimson

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/78d28ba5-3f0a-441a-b6db-15236a560b67)


***


## 5.Try to export the 20% of data you have captured as traffic in Wireshark while downloading files in Torrent.

We can type " bittorrent " in the Display Filter, Select All the packets, and click on the Export button

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/e2ed1706-5a19-4cb7-b04c-3297ea33a03f)


***


## 6.After the Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic. 

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/851e15a3-42fc-4724-b752-0e93e84e2069)