# Address Resolution Protocol(ARP)
      ARP protocol is use by Internet Protocol(IP) to maps every-changing IP address to fixed MAC address(machine physical Address).That is it finds the hardware address of host from known IP address.The mapping procedure is important as length of both addresses differs and a translation is required so that systems recognise one another.Ip address is 32 bit long and Mac address is 48 bits long.ARP translates the 32-bit address to 48 and vice versa.
      Packets of data arrives at gateway, destined for particular host machine.The gateway or piece of hardware allows data flow through networks asks arp to find Mac address that matched the IP address.The ARP cache keeps list of each IP address and matching MAC address.


1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.

a. What is the 48-bit Ethernet address of your computer?

         The Ethernet address is the Ethernet Card's Unique Identity.An ethernet card transmits its address with each packet of data  so that  it acts as  signature or fingerprint of computer.It is a 6-byte hexadecimal number represented by 12 digits so 48 bits in total.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/3a9819b2-1d44-4f91-a583-191d04c082b7)

b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet
address of gaia.cs.umass.edu? What device has this as its Ethernet address?

      The 48-bit destination address in the Ethernet frame is 00:06:25:da:af:73. This is not the Ethernet address of gaia.cs.umass.edu. It is the mac address for my router or internet gateway address.It is the address of my router, which is the link used to get oﬀ the subnet.

 ![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/ab7d976d-5480-45c4-b540-f6276fc4f0fc)

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer
protocol does this correspond to?

The hex value for the Frame type ﬁeld is 0x0800. This corresponds to the IP protocol (the frame type ﬁled indicates that the nest layer above IP – the layer to which the payload of this Ethernet frame will be passed – is IP.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/aa32eca0-b106-4543-8385-a3d5f70ea3e1)


***


2. Answer the following questions based on the contents of the Ethernet frame containing the
first byte of the HTTP response message.
a. What is the value of the Ethernet source address?

Source: LinksysG_da:af:73 (00:06:25:da:af:73)

Ethernet source addresses is 6 byte patterns uniquely allocated to each hardware node.This is an important number as it is the only way hardware connected to a network can recognise other devices.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/7365e527-0cd8-41ac-bdcb-181d1c3529bb)

b. What is the destination address in the Ethernet frame? Is this the Ethernet address
of your computer?


Destination: AmbitMic_a9:3d:68 (00:d0:59:a9:3d:68), Yes this is the Ethernet address of my computer.



![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/93f12aad-cd7c-41c0-ae52-d47ba0295908)


c. Give the hexadecimal value for the two-byte Frame type field. What upper layer
protocol does this correspond to?

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/692f9b03-2622-4523-b06a-5813a4748028)

 it is used to indicate which [protocol](https://en.wikipedia.org/wiki/Communications_protocol) is [encapsulated] in the payload of the frame and is used at the receiving end by the [data link layer] to determine how the payload is processed. The same field is also used to indicate the size of some Ethernet frames.

***

3. Answer the following questions based on the contents of the ARP Request packets.

a. What are the hexadecimal values for the source and destination addresses in the
 Ethernet frame containing the ARP request message?


The hex value for the source address is 00:d0:59:a9:3d:68. The hex value for the destination address is ff:ff:ff:ff:ff:ff, the broadcast address 
![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/3f86313d-dae9-4d1b-ab1e-272b383bc1c9)

The source physical address is the sender's Ethernet address, and the destination physical address is the broadcast address (FF:FF:FF:FF:FF:FF), which means that the frame will be sent to all devices on the network.


b. Give the hexadecimal value for the two-byte Ethernet Frame type field.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/97e0a195-af25-4d64-9efb-57323f1d3c10)

Length is a 2-Byte field, which indicates the length of the entire Ethernet frame. This value corresponds to the IP protocol.This 16-bit field can hold a length value between 0 to 65534.

c. How many bytes from the very beginning of the Ethernet frame does the ARP
opcode field begin?

      It begins 20 bytes from the beginning of the Ethernet frame


d. What is the value of the opcode field within the ARP-payload part of the Ethernet
frame in which an ARP request is made?
   
![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/5a42088a-9a6d-491f-b0d9-b9a5a8894fd8)


![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/5eda272b-e99b-438e-a72a-67afe8c03a17)

The Ethernet payload varies based on the type of data it is carrying. It is a combination of either TCP, UDP, or RTP header combined with an IPv4 or IPv6 header, and most importantly the actual payload which contains the data that is being sent.

e. Does the ARP message contain the IP address of the sender?

Yes, it contains the IP address of the sender.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/3e347737-f2fe-4618-ba60-de8d7dc94c21)


f. Where in the ARP request does the “question” appear – the Ethernet address of the
machine whose corresponding IP address is being queried?

The field “Target MAC address” is set to 00:00:00:00:00:00 to question the machine whose corresponding IP address (192.168.1.1) is being queried.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/1bf3cebc-0eb1-40ac-8d45-8a8d82945172)


4. Answer
a. How many bytes from the very beginning of the Ethernet frame does the ARP
the following questions based on the contents of the ARP Reply packets.
opcode field begin?

The ARP opcode field begins 20 bytes from the very beginning of the Ethernet frame.

b. What is the value of the opcode field within the ARP-payload part of the Ethernet
frame in which an ARP response is made?
 
![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/0febf054-3572-467a-841c-e8337aa54161)


c. Where in the ARP message does the “answer” to the earlier ARP request appear –
the IP address of the machine having the Ethernet address whose corresponding IP
address is being queried?

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/03ec0d6a-bc67-42e9-ac6f-7e92cf70be84)

d. What are the hexadecimal values for the source and destination addresses in the
Ethernet frame containing the ARP reply message?

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/067866ef-49ea-4b23-92ef-5bbd4fdaf0bc)

e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?

There is no reply in this trace, because we are not at the machine that sent the request. The ARP request is broadcast, but the ARP reply is sent back directly to the sender’s Ethernet address
