Multipath Network Reliability and Failover Management System

A redundant four-router network, designed and simulated in Cisco Packet Tracer, that keeps a client connected to a server when links on the preferred route fail.

Computer Networks course project, Software Engineering, University of Engineering and Technology (UET), Lahore.

Network topology

Features
Three paths between the client LAN and the server LAN
OSPF dynamic routing with interface costs to set path preference
Floating static routes (AD 200) over a serial link as a last-resort backup
Failover and recovery tests verified with ping, show ip route and OSPF logs
Path Design
Priority	Path	Route	Mechanism
1	A	R1 → R2 → R4	OSPF (preferred, cost 21)
2	B	R1 → R3 → R4	OSPF (alternate, cost 41)
3	C	R1 → R4 (serial)	Floating static route

Costs are from R1 to the server LAN. Path A's cost is calculated from the configured costs; Path B's was observed in the routing table.

Physical Connections
From	To	Purpose
PC-0 Fa0	R1 Gi0/0	Client LAN
R1 Gi0/1	R2 Gi0/0	Path A
R2 Gi0/1	R4 Gi0/1	Path A
R1 Gi0/2	R3 Gi0/0	Path B
R3 Gi0/1	R4 Gi0/2	Path B
R1 S0/0/0	R4 S0/0/0	Path C (HWIC-2T modules)
R4 Gi0/0	Server-0 Fa0	Server LAN
IP Addressing
Device	Interface	IP address	Default gateway
PC-0	Fa0	192.168.10.10/24	192.168.10.1
R1	Gi0/0	192.168.10.1/24	-
R1	Gi0/1	10.0.12.1/30	-
R1	Gi0/2	10.0.13.1/30	-
R1	S0/0/0	10.0.14.1/30	-
R2	Gi0/0	10.0.12.2/30	-
R2	Gi0/1	10.0.24.1/30	-
R3	Gi0/0	10.0.13.2/30	-
R3	Gi0/1	10.0.34.1/30	-
R4	Gi0/0	192.168.20.1/24	-
R4	Gi0/1	10.0.24.2/30	-
R4	Gi0/2	10.0.34.2/30	-
R4	S0/0/0	10.0.14.2/30	-
Server-0	Fa0	192.168.20.10/24	192.168.20.1
Routing Configuration
OSPF interface costs
Router	Interface(s)	Cost
R1	Gi0/1 / Gi0/2	10 / 20
R2	Gi0/0, Gi0/1	10
R3	Gi0/0, Gi0/1	20
R4	Gi0/1 / Gi0/2	10 / 20
Floating static routes
! R1
ip route 192.168.20.0 255.255.255.0 10.0.14.2 200

! R4
ip route 192.168.10.0 255.255.255.0 10.0.14.1 200
Serial link (R1 is the DCE end)
interface Serial0/0/0
 clock rate 64000
Testing the Failover
From PC-0, run ping 192.168.20.10 to confirm baseline connectivity.
On R1, shut down Path A, then ping again and check show ip route:
interface GigabitEthernet0/1
 shutdown
Also shut down GigabitEthernet0/2. The static route via 10.0.14.2 should appear.
Run no shutdown on both interfaces and confirm OSPF neighbors return to FULL.

Useful commands: show ip interface brief, show ip route, show ip protocols, show ip ospf neighbor, show running-config

Results
Scenario	Route used by R1	AD/cost	Ping
All links up	OSPF via R2	110/21*	4/4, 0% loss
Gi0/1 down	OSPF via R3	110/41	Successful
Gi0/1 and Gi0/2 down	Static via serial	200/0	Successful
Restored	OSPF via R2*	110/21*	4/4, 0% loss

* Calculated or inferred from the configured costs, not visible in the screenshots.

Limitations and Future Work
Simulation only; not tested on physical equipment.
Convergence time and packet loss during failover were not measured.
Future work: continuous-ping measurements, more failure scenarios and hardware deployment.
Paper

The full write-up, with screenshots, is in Multipath_Network_Reliability_Final_Paper.docx.

Authors
Anas Rehman
M. Abubaker
