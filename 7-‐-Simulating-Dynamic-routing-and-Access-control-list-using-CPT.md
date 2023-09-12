NETWORK

Connections:
3 routers
3 switches
2 end devices per network

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/6f499153-ded9-4f56-8e66-234fc4411b3a)

Concepts: 
1.Use RIP protocol to enable the communications between all the systems


Router - 0 (Connection from Router-0 to Router-1, Router-2 (all other Routers))

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/511c8452-5c6b-479d-8f90-2c49e3a4dd73)


Router - 1 (Connection from Router-1 to Router-0, Router-2 (all other Routers))

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/ca0407e4-c7ee-4289-aad3-dc3b51c74b12)

Router - 2 (Connection from Router-2 to Router-0, Router-1 (all other Routers))

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/cf19d813-9c90-40ae-8253-cc17e80924bb)

stimulation pc2 to pc4

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/d2251bcc-8e59-4e79-803a-4776c7334453)



2.Use ACL to Block the traffic from one whole network (A) to an individual host (B1) in the other network(B). Except for the individual host(B1), other hosts (B2) from that network(B) should receive the traffic from the same source network(A). 

Network(A) --------/(packet should not communicate)--------> Network(B)[B1]

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/5e8017cb-dc58-4deb-8c06-c3d98345dbe0)


The Packets of Network(A) (192.168.1.3) should be Blocked which are going to get received by Host (B1) (192.168.2.2) :


![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/87955065-3843-4bb6-a9db-f53ff8acf6e4)

But, the Host (B2) should receive Packets from the Network(A).

Have to Permit access from Network(A) to Host (B2).

access-list 1 permit ip any  (permitting/allowing access for IP traffic from both the Source and the Destination)

interface fastethernet 0/1/0 ( for entering into the configuration mode for a specific serial interface)

ip access-group 1 out 

Now, we can observe that the IP Traffic CANNOT TRAVEL to Network(B) at Host (B1) from Network(A):

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/315125da-a4c6-41c9-8d57-6ace6fd89028)


3.Configure telnet connection on any one of the routers. After this configuration, all systems should be able to take telnet of that router. 

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/17081898-2116-4419-b2f0-b9fdafcf1f79)


4.Create an ACL rule to block any one network from accessing only the telnet protocol of that router. But all other devices from other networks should be able to take telnet after this rule. 

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/21c298af-2830-42f8-bbb1-14256db72728)


