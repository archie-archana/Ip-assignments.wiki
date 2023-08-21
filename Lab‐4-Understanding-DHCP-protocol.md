1. Perform the following steps to capture the DHCP traffic.
a) Begin by opening the Windows Command Prompt application. Type “ipconfig /release”.
![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/4aa7c42c-8ea7-4ff8-9913-866568ca34f6)

b) Start up the Wireshark packet sniffer.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/2239678b-1eae-4793-84bc-5ea160ea2846)

c) Now go back to the Windows Command Prompt and enter “ipconfig /renew”.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/cdd74fa6-7635-4110-8a98-9ac54fb91623)

d) Wait until the “ipconfig /renew” has terminated. Then enter the same
command “ipconfig /renew” again.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/92493a72-cc00-4515-af58-fbe9265b36d5)

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/579d8522-cb55-4af7-b718-8b6d90e25f4c)

e) When the second “ipconfig /renew” terminates, enter the command
“ipconfig/release” to release the previously-allocated IP address to your
computer.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/b37e2baf-9f1e-45bd-b360-8e2a6cc2c34b)


f) Finally, enter “ipconfig /renew” to again be allocated an IP address for your
computer.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/97b714db-fdd3-4634-8700-f0c936cabd54)

g) Stop Wireshark packet capture.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/fa9a1293-d856-4b2c-b73b-7812baefa4e4)


***

***


2. Open the captured traffic file and given pcap file “dhcp” in Wireshark to answer
the following questions.
a) Are DHCP messages sent over UDP or TCP?

  -DHCP messages are sent over UDP 

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/ab0cc2c1-990c-43ad-b9c5-70b4b686eb37)

b) Draw a timing datagram illustrating the sequence of the first four-packet
Discover/Offer/Request/ACK DHCP exchange between the client and server.
For each packet, indicated the source and destination port numbers.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/60578eb6-bc43-48f0-b25d-245fd7bb6c63)

Src – 68, Dst – 67
Dst – 67, Src – 68
Src – 68, Dst – 67
Dst – 67, Src – 68



c) What is the link-layer (e.g., Ethernet) address of your host?

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/909912fd-09ab-491c-ab86-baf4deb2f3a4)

d) What values in the DHCP discover message differentiate this message from
the DHCP request message?

The message type value differentiates from the discover and request message.1 is for discover and 3 for request.

e) What is the value of the Transaction-ID in each of the first four
(Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/8e8c75cd-e736-4300-a364-d05cd76572b3)


The purpose of transaction-ID field is to differentiate between the groups of messages.

f) A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/9254971e-a7f4-44de-a032-6be43f2150a1)


Discover Src – 0.0.0.0, Dst – 255.255.255.255 
Offer Src – 192.168.1.1, Dst – 255.255.255.255 
Request Src – 0.0.0.0, Dst – 55.255.255.255 
DHCP – 192.168.1.1, Dst – 255.255.255.255

g) What is the IP address of your DHCP server?

IP address of DHCP server :192.168.1.101

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/ddcc1bb3-54b8-49f5-ae6c-a90d5f4ed7d8)

h) What IP address is the DHCP server offering to your host in the DHCP Offer
message? Indicate which DHCP message contains the offered DHCP address.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/94266baa-c17c-4c84-8a04-5013fb432ad0)

i) In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP
address of the agent?

Since the IP is 0.0.0.0 it is telling us that there is no relay agent. If there were an IP there then we could give values in the trace.

j) Explain the purpose of the router and subnet mask lines in the DHCP offer
message.

The subnet mask line tells the client which subnet mask to use. The router line indicates where the client should send messages by default gateway.

k) In the DHCP trace file, the DHCP server offers a specific IP address to the
client. In the client’s response to the first server OFFER message, does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/cff2ee61-f7c9-450b-8d4d-ed36523d8f35)


l) Explain the purpose of the lease time. How long is the lease time in your experiment?

The purpose of the release message is to release the IP address back to the server. There is no veriﬁcation that the release message has been received by the server. If the message is lost, the client releases the IP address, but the server will not reassign that address until the clients lease on the address expires.

m) What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would happen if the client’s DHCP release message is lost?

The DHCP release message ends the users lease. Yes it does issue an achknowledgment of receipt and if its lost it will just continue to run until the lease expires.

n) Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets.


Yes, they appear to be broadcasts sent out by the network to build up the known IP addresses by the clients network.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/bec227b7-8e5f-4f1d-9520-0b7a093cd9bf)



