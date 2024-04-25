# Simple 2 Network

## 

This lab simulates two separate networks connected by a rouuter. The objective is to leard the role of the router 
and how it connects different networks. 

* **Network Configuration:**
Two networks are created: Foster (192.168.3.0/24) and Skiff (192.168.1.0/24).
Devices are connected as follows: laptop/server to switches, switches to router (using FastEthernet ports).
* **Router Configuration:**
Router interfaces are initially OFF and need to be turned ON.
Assign IP addresses and subnet masks to router interfaces:
Foster Network: IP 192.168.3.1, Subnet Mask 255.255.255.0
Skiff Network: IP 192.168.1.1, Subnet Mask 255.255.255.0
* **Client Configuration:**
Configure IP addresses, subnet masks, and default gateways on the laptop and server:
Laptop: IP 192.168.3.20, Mask 255.255.255.0, Gateway 192.168.3.1
Server: IP 192.168.1.40, Mask 255.255.255.0, Gateway 192.168.1.1
* **Ping Test:**
Verify connectivity by pinging the server from the laptop.
Successful ping demonstrates network communication.
* **Traffic Analysis:**
Enter "Simulation Mode" to analyze traffic flow.
Open web browser on the laptop and access the server's IP address.
Use Capture/Forward to observe packet transmission hop-by-hop.
Analyze packet details, focusing on HTTP packets.
* **Saving Router Configuration:**
Exit Simulation Mode and return to Real-Time mode.
Save router configuration to NVRAM.
Power off and on the router to simulate a reboot.
Verify interface IP addresses are retained.