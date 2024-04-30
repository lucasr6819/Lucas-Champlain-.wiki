# Packet Tracer Class Lab - Understanding RIP

## Objective:
To gain a better understanding of how to configure and troubleshoot RIP version 2 (RIPv2) in a network topology using Packet Tracer.

## Learning Objectives:

Review basic router and switch configuration.
Enable RIPv2 on a router.
Advertise networks using RIPv2.
Observe and inspect RIPv2 packets.
Background:
RIP is a distance-vector routing protocol that uses hop count as its metric. RIPv2 is an enhancement of RIP that supports Classless Inter-Domain Routing (CIDR) and includes additional features. RIP sends its full routing table to all connected routers every 30 seconds and employs a maximum hop count of 15.

## LAB:

Configure RIP on the routers (R1, R2, R3) by enabling it and declaring directly connected networks to be advertised.
Example configuration for R2:
Copy code
router rip
version 2
network 192.168.30.0
network 10.10.20.0
Ensure all PCs can ping each other.
Check routing tables on R1, R2, and R3 using "show ip route" command. Post screenshots.
Inspect RIP activity in Packet Tracer simulation mode.
Show all RIP events and capture RIP packets.
Analyze RIP packet details for communication between R1 and R2, and between R3 and R1. Post screenshots and describe packet details.
SUBMISSION Summary:

Screenshots from R1, R2, and R3 (2 points each)
Screenshot from R1 to R2 RIP packet info (1 point)
Screenshot from R3 to R1 RIP packet info (1 point)
Description of R1 to R2 RIP Packet Details (1 point)
Description of R3 to R1 RIP Packet Details (1 point)
# Tech Journal Entry:

### Configuring RIPv2 on Cisco routers.
Troubleshooting steps undertaken, if any.
Rubric:

Successful configuration of RIP on routers.
Proper documentation of RIP packet details and analysis.
Submission of screenshots and description as per the specified requirements.