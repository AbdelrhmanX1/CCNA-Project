Enterprise Network Lab (CCNA) - Cisco Packet Tracer

A CCNA-level network built in Cisco Packet Tracer. It combines Layer 2 switching (VLANs, EtherChannel, spanning tree, port security) with Layer 3 routing and services (inter-VLAN routing, DHCP, OSPF, HSRP, NAT with PAT and access lists).

Topology

Skills covered
VLANs and 802.1Q trunking
LACP EtherChannel
Rapid PVST and root bridge placement
Port security, PortFast and BPDU guard
Router on a stick (inter-VLAN routing)
DHCP on routers
HSRP (first hop redundancy)
OSPF, single area
NAT with PAT (overload)
Extended access lists
Topology
R0 is the core router. It connects to the other four routers and to the outside network, where the server 209.165.200.100 sits.
R3 and R4 each serve a group of three switches linked in a triangle by LACP EtherChannels. Each group carries VLANs 10, 20 and 30.
R1 and R2 share the LAN 192.168.1.0/24 and provide a redundant gateway with HSRP.
Addressing
Link / network	Addresses
R0 - R4	1.1.1.0/30 (R0 .1, R4 .2)
R0 - R3	2.2.2.0/30 (R0 .1, R3 .2)
R0 - R1	3.3.3.0/30 (R0 .1, R1 .2)
R0 - R2	4.4.4.0/30 (R0 .1, R2 .2)
R0 - outside server	209.165.200.0/24 (R0 .1, server .100)
VLANs 10 / 20 / 30 behind R3	172.16.10.0/24, 172.16.20.0/24, 172.16.30.0/24 (gateway .1)
VLANs 10 / 20 / 30 behind R4	192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24 (gateway .1)
HSRP LAN	192.168.1.0/24 (R1 .1, R2 .3, virtual IP .254)
What was configured
Feature	Details
VLANs	VLAN 10 (it), VLAN 20 (sales), VLAN 30 (HR). Access ports f0/20, f0/21 and f0/22
Trunks	802.1Q trunk to the router on g0/1, allowing VLANs 10, 20 and 30 only
EtherChannel	Three LACP channels (mode active) between the switches: Po1 f0/1-2, Po2 f0/3-4, Po3 f0/5-6
Spanning tree	Rapid PVST. Root bridge set with priority 4096 for VLANs 1, 10, 20 and 30
Port security	Sticky MAC, maximum 1 address, violation mode restrict, PortFast and BPDU guard on the access ports
Inter-VLAN routing	Router on a stick with encapsulation dot1q subinterfaces on R3 and R4
DHCP	Pools with excluded addresses (.1 to .5) on R3 and R4 for every VLAN, and for the HSRP LAN on R1 and R2
HSRP	Version 2, virtual IP 192.168.1.254. R1 is active (priority 255 with preempt), R2 is the standby
OSPF	Process 10, area 0 on all five routers. R0 originates the default route
NAT with PAT	overload on R0's outside interface for 192.168.0.0/16 and 172.16.0.0/16
ACL	Extended ACL 100 on R4's VLAN subinterfaces, limiting what each VLAN can reach on 209.165.200.100
Access list rules (toward 209.165.200.100)
VLAN	HTTP / HTTPS	FTP	ICMP
10	Denied	Permitted	Permitted
20	Permitted	Denied	Denied
30	Denied	Denied	Permitted

The list ends with permit ip any any. Without it the implicit deny would also block other traffic, such as DHCP.

Example configuration
! Router on a stick (R3)
interface g0/0/0.10
 encapsulation dot1q 10
 ip address 172.16.10.1 255.255.255.0

! DHCP (R3)
ip dhcp excluded-address 172.16.10.1 172.16.10.5
ip dhcp pool LAN10
 network 172.16.10.0 255.255.255.0
 default-router 172.16.10.1
 dns-server 8.8.8.8

! HSRP (R1 is active)
interface g0/0/0
 standby version 2
 standby 1 ip 192.168.1.254
 standby 1 priority 255
 standby 1 preempt

! OSPF (R0)
router ospf 10
 network 1.1.1.0 0.0.0.3 area 0
 default-information originate

! NAT with PAT (R0)
access-list 1 permit 192.168.0.0 0.0.255.255
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface g0/0/0 overload

The complete list of commands for every device is in configs/network-commands.txt.

Verification commands
Check	Command
VLANs and ports	show vlan brief
Trunks	show interfaces trunk
EtherChannel	show etherchannel summary
Spanning tree	show spanning-tree
Port security	show port-security interface f0/20
DHCP leases	show ip dhcp binding
HSRP	show standby brief
OSPF neighbors	show ip ospf neighbor
Routing table	show ip route
NAT	show ip nat translations
ACL hits	show access-lists
Tests to run
A PC in each VLAN gets an address from DHCP.
A PC pings its gateway, then a PC in another VLAN.
A PC reaches the outside server (NAT with PAT; check show ip nat translations).
Shut down R1. The PCs on the HSRP LAN keep their connection through R2.
From each VLAN, test HTTP, FTP and ping to 209.165.200.100 and compare with the ACL table.
Repository contents
.
|-- README.md
|-- packet-tracer/
|   `-- Final Project.pkt          The topology (open with Cisco Packet Tracer)
|-- configs/
|   `-- network-commands.txt       Switch and router commands
`-- images/
    `-- topology.png               Screenshot of the topology
How to use
Open packet-tracer/Final Project.pkt in Cisco Packet Tracer.
To rebuild it from scratch, paste the commands from configs/network-commands.txt into each device in this order: switching, router interfaces, DHCP, HSRP, OSPF, NAT, ACL.
Author

Abdelrhman yasser mohamed
