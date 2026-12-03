
# Voltmart Office Network Task 2

![Task 2 Packet Tracer Topology](task2-topology.png)

# VoltMart Office Network - Task 1

Subnetting Table

| Department | VLAN | Network ID | Subnet Mask | Usable Range | Broadcast |

| Guest Wi-Fi | 30 | 192.168.10.0 | 255.255.255.192 (/26) | 192.168.10.1 - 192.168.10.62 | 192.168.10.63 |
| Sales | 10 | 192.168.10.64 | 255.255.255.224 (/27) | 192.168.10.65 - 192.168.10.94 | 192.168.10.95 |
| IT | 20 | 192.168.10.96 | 255.255.255.240 (/28) | 192.168.10.97 - 192.168.10.110 | 192.168.10.111 |

Text Topology Diagram

text
             +------------------+
             |      Router      |
             +--------+---------+
                      | Trunk / Subinterfaces
             +--------+---------+
             |      Switch      |
             +--+------+------+---+
                |      |      |
          Fa0/18 |      | Fa0/1| Fa0/8
                v      v      v
            VLAN 30 VLAN 10 VLAN 20
             Guest   Sales    IT




      
