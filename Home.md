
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