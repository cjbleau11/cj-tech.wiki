
***
<h2>CJ's Tech Journal</h2>


<h3>Lab 1-1 Network Connectivity Test </h3>
Test simple network connectivity using common command-line tools like ping, tracert, and nslookup.  Introduce concepts of IP addresses and hostnames.<br>
Open Command Prompt with cmd.<br> 
**Ipconfig/Ipconfig /all** gives relevant information on the local machines connection including ipv4/ipv6/subnet mask/default gateway<br>
**Ping** sends a ping to the given connection and checks for a relevant response time<br>
**Tracert** similar to ping but shows all of the pings and steps the package takes when trying to reach the goal. works similar to suicide runs where it 
pings each location one at a time going once further the next time. <br>
**Nslookup** queries the DNS to respond with a domain name and list of relevant ip addresses mapped to that domain. <br> <br <br>
<h3>Lab 3-1 ARP Observation </h3>
Admin Command Prompt: Windows Key, "cmd" , Right Click, Run as Admin<br>
Clear Arp Cache:netsh interface ip delete arpcache <br>
Looking at your correct address, put arp in the wireshark filters to capture arp packets <br>
Make Sure it is on your correct network before proceeding<br><br <br>
<h3>Lab 3-2 ARP Packet Tracer Lab </h3>
Set Ip Address: Select the computer, then Config tab, then FastEthernet0, put in IP address and default<br>
Enter Admin mode on CLI: Switch>,  then type enable or Switch (config)#  type exit  <br>
Mac Address Table from CLI: show mac-address-table <br><br <br>
<h3>Lab 4-1 Simple Routing Lab </h3>
Set Gateway Address: Select the computer, then Config, settings, make sure its on static then enter the gateway in the IPV4 field.<br>
Set IP/Subnet Mask: open the switch interface, and click config. Then click on the FastEthernet you want to work with, then fill out the IP configuration field <br>
Enter Simulation: Click Simulation on the bottom right. It is important to remember to set this mode to only show ICMP by click show all then edit filters. <br>
<br><br <br>
<h3>Lab 5-1 Simple Routing Lab </h3>
Basic decimal to binary conversion tests and converting subnets to slash notations
Convert decimal to binary: each 0/1 is a power of two, add the highest power of two less than the number repeatedly till it is equivelant.<br>
Network Id/Host ID:The first portion of an ip address is the network id and the unique identifier is the host id. <br>
Subnet Id's: The subnet id is based on the relevant amount of bits needed for a subnet, the amount of 1's in the subnet is represented in slash notation.<br>

<h3>Lab 5-2  Subnetting Charts </h3>
Creating 6 subnets from a given starting address. 
steps: First, figure out the slash notation, then lay out the subnet addresses, and the rest line up easy <br>
how to find broadcast address:The last address of a subnet is the broadcast address. <br>
The range of useable addresses, is the subnet address to the broadcast address. All ips inbetween are usable.<br>

<h3>Lab 6-1 Simple Subnet Design  </h3>
another subnetting practice <br>
If you must support X equal-sized subnets, how many bits do you need in your subnet ID? round x up to the next highest power of two, and thats how far you move on the vlsm chart. <br>

<h3>Lab 6-2 Subnetting in Packet Tracer  </h3>
Using the subnets we made in the previous assignment, apply them to a functional network on packet tracer and show that they can ping each other across a router. <br><br><br>

<h3>Lab 7-1 Tracing Routes  </h3>
The point of this lab was to show how packets route through networks that are on different continents and over a longer distance.<br><br><br>

<h3>Lab 9-1 Tracing Routes  </h3>
The point of this lab was to connect pcs on 3 network segments by using static networking.<br>
to turn on config mode on a router use "enable" <br>
then "config terminal"<br>
Router(config)# ip route destination_network_# [subnet_mask] IP_address_of_next_hop_neighbor <br><br>


<h3>Lab 10-1 Tracing Routes  </h3>
Enable RIPv2 - 1.) router rip 2.) version 2.<br>
Any of the networks that want to be shown on the routing table.<br>
to advertise a network write "network *ip*"<br>
After capturing find a packet, click the info box and then click inbound pdu to get the deatails table<br><br>

<h3>Lab 10-2 RIP Routing</h3>
to show routes in a routers routing table type: show ip route<br>
<br><br>

<h3>Lab 11-1  VLANs in Packet Tracer Part 1  </h3>
To add a vlan, go to config/vlan database, enter a name and number and hit add <br>
For access port, go to a FastEthernet0/x and change it to the wanted VLAN<br>
To configure a trunk port on a switch, add the vlans you want under a GigabitEthernet, then connect them to the other switches.<br><br>

<h3>Lab 11-2  VLANs in Packet Tracer Part 2  </h3>
For devices on different VLANs to connect to each other they need to be connected to a router, and set to nonegotiate and add a native trunk port<br><br>