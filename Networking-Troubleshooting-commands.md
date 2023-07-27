Network troubleshooting is one the most common and frequent task one need to perform as a Network Administrator. To diagnose, monitor and repair network connection an administrator should have a basic knowledge of knowledge on various windows commands give below.

To get an idea about the difference among the output of commands, lets "**Disable**" Network Adapter in **"Network and sharing centre."**

![Screenshot (7)](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/b661fd2a-65b3-45d5-9839-1941da8dea5d)

**One** of the ethernet is Disabled.

![Screenshot (5)](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/3edd7079-a0e2-4c2e-b723-0dfb5e72b41b)

Let's open the Command Prompt/Terminal in **Administrator mode**.

![Screenshot (9)](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/c0786a51-ec39-4f50-90cc-e0f58dfbea6f)

# 1.ipconfig 
**ipconfig** stands for Internet protocol configuration. It shows all TCP/IP network configurations, Ip addresses, subnet mask and default gateway for all available adapters.

![ipconfig](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/6a8028d3-7bc1-4fba-90cc-e62360d2e51d)

In the above image you can find configurations such as IP addresses, subnet mask for ethernet 2 as we have disabled only one of the ethernet at first place.

**ipconfig/all** 
Displays complete details of TCP/IP configurations for all available adapters.

![ipconfigall -1](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/a4f3993e-78fc-401c-9a78-b911fca85c23)

**ipconfig /renew**
renews DHCP configuration and provide new IP address for the network adapter.

![renew](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/db405de3-44f9-4847-8d0e-d2d775adecd6)

As the Adapters are disabled there is no evident output for the command.

**ipconfig /release** 
This releases the IP address to the network adapter given by the DHCP server.

![Screenshot (17)](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/b3059747-1e18-47d2-8804-3d5574f4e645)

As we are working with **wifi network adapter**, IP address assigned to that particular network adaptor is not shown.

**ipconfig /displaydns**
This command let us to view the DNS resolver cache.

![Screenshot (18)](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/b652c0d2-6700-47ab-8173-2821f21820c2)

**ipconfig /flushdns**
This command is used to flush and reset the DNS revolver cache which helps us to get rid of defective DNS records. However, the cache will be repopulated once we browse through internet during normal system activity.

![Screenshot (19)](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/1e554254-53e2-4f5f-9bb0-eb3e4e641615)

**ipconfig /registerdns**
This command is used to refresh or register the DNS names of the network adapter. This also helps with the connection between network adapter and internet provider.

![Screenshot (20)](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/78ceecbd-9955-4844-ae1d-d6d0a286ad51)

**ipconfig /showclassid adapter**
This command shows the class id of each IP address assigned to our network adapter.

![showclassid adapters](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/7cc8a992-c71a-4f29-84f0-db63d9ff1100)

**ipconfig /setclassid adapter**
This command set the class id of each IP address assigned to our network adapter.

![setclassid](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/5acebdfb-62cb-4204-8ae1-3147392fab43)

# ping

Now, to explore the usage of **"ping"** command let's turn on the network adapter.
Generally ping command is used to test and diagnose the connectivity related issue on network.

![Screenshot (21)](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/a187d283-bdc6-497f-915c-0a445557ca5f)

**ping ip-address**
It sends data packet to the target host over the network switch and router. It works similar to sonar technology, receiving the data packet  back confirms the network connectivity.

![ping success](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/8de18fa7-744a-498d-97d9-e18246abae6a)

**ping ipaddress -l count**
Generally ping command send the data packet of size 32 bytes. By using this command we can sent the data packet of any size as per user's requirement.

![ping size](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/9003e814-16bb-4f30-8109-ce27e3923801)

# tracert
**tracert ip-address**
The usage of this command is to know the number of hops between the source and destination node in the network.

![tracert success](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/a0a50275-0e8c-4b77-8499-ddfa91385be3)

# nslookup
This stand for **"name server lookup"**.This command used to obtain dns server name and ip address.

**nslookup domain name**

![nslookup server](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/bf5d4e4c-70fa-4720-b973-a8de08ec8a5e)

**nslookup type parameter with domain name**
This command let us to get non-authoritative name server information as shown below.

![nslookup server type=a](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/8a4119eb-a9e1-4a43-9cf2-2a7b3aea814a)

**nslookup type parameter(soa) with domain name**
This command let's us to get authoritative name server and information as shown below.

![nslookup server typ=soa](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/df48bb41-2f6e-4dfc-88a1-b205d7a79b69)

# netstat
netstat stands for network statistics, which displays active TCP connections, ports on which computer is listening and so on.

**netstat**

![netstat](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/9370523a-deb7-4ee8-8836-4672e6f00867)

**netstat -a**
This command TCP connections and TCP,UDP ports on which the computer is listening.

![netstat -a1](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/9b9e8be7-f71b-47d0-b3da-d1eadf405a04)

**netstat -e**
This command displays ethernet statistics such as number of bytes and packets sent and recieved.

![netstat -e](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/9a861bd5-fe63-44b4-a663-2292be599e6c)

**netstat -n**
This command displays TCP connections. However, address and port numbers are represented numerically and no attempted are made to retrieve names.

![netstat -n](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/f358021c-e763-4be9-bea7-79ec214f9dbb)

**netstat -r**
This command displays content of ip routing table, similar to **route print** command.

![netstat -r1](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/d828652c-d1ec-4e39-b3dc-70ba45472140)

**netstat -p**
This command displays connection for any of the protocols suchh TCP,IPv6,IPv4,UDP,TCPV6,UDPV6 etc..

![netstat -p](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/4b0b569c-b61a-4635-b4db-2349a19acad5)

# arp
**arp -a**
This command displays arp cache. This cache has mapping of Ip address with respect to their MAC addresses.

![arp -a](https://github.com/aakashraajkumar/Internet-Protocol-task1/assets/73184652/239f28d0-dccb-4bc3-8632-9b0716ae386b)

