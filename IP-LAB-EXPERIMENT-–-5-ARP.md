# Address Resolution Protocol(ARP)
      ARP protocol is use by Internet Protocol(IP) to maps every-changing IP address to fixed MAC address(machine physical Address).That is it finds the hardware address of host from known IP address.The mapping procedure is important as length of both addresses differs and a translation is required so that systems recognise one another.Ip address is 32 bit long and Mac address is 48 bits long.ARP translates the 32-bit address to 48 and vice versa.
      Packets of data arrives at gateway, destined for particular host machine.The gateway or piece of hardware allows data flow through networks asks arp to find Mac address that matched the IP address.The ARP cache keeps list of each IP address and matching MAC address.


1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.

a. What is the 48-bit Ethernet address of your computer?

         The Ethernet address is the Ethernet Card's Unique Identity.An ethernet card transmits its address with each packet of data  so that  it acts as  signature or fingerprint of computer.It is a 6-byte hexadecimal number represented by 12 digits so 48 bits in total.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/3a9819b2-1d44-4f91-a583-191d04c082b7)

b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet
address of gaia.cs.umass.edu? What device has this as its Ethernet address?

      The 48-bit destination address in the Ethernet frame is 00:06:25:da:af:73. This is not the Ethernet address of gaia.cs.umass.edu. It is the mac address for my router or internet gateway address.It is the address of my router, which is the link used to get oﬀ the subnet

 ![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/ab7d976d-5480-45c4-b540-f6276fc4f0fc)

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer
protocol does this correspond to?
he hex value for the Frame type ﬁeld is 0x0800. This corresponds to the IP protocol (the frame type ﬁled indicates that the nest layer above IP – the layer to which the payload of this Ethernet frame will be passed – is IP


