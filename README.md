# Voltmart Office Network Task 3
![Task 3 Packet Tracer Topology](task3-topology.png)


# Voltmart Office Network Task 2

![Task 2 Packet Tracer Topology](task2-topology.png)

# VoltMart Office Network - Task 1

##Subnetting Table

| Department | VLAN | Network ID | Subnet Mask | Usable Range | Broadcast |

| Guest Wi-Fi | 30 | 192.168.10.0 | 255.255.255.192 (/26) | 192.168.10.1 - 192.168.10.62 | 192.168.10.63 |
| Sales | 10 | 192.168.10.64 | 255.255.255.224 (/27) | 192.168.10.65 - 192.168.10.94 | 192.168.10.95 |
| IT | 20 | 192.168.10.96 | 255.255.255.240 (/28) | 192.168.10.97 - 192.168.10.110 | 192.168.10.111 |

##Text Topology Diagram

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

## Test Results of ping from PC1 to PC2 and PC3:
C:\>ping 192.168.10.2

Pinging 192.168.10.2 with 32 bytes of data:

Request timed out.
Reply from 192.168.10.2: bytes=32 time=13ms TTL=127
Reply from 192.168.10.2: bytes=32 time=11ms TTL=127
Reply from 192.168.10.2: bytes=32 time=17ms TTL=127

Ping statistics for 192.168.10.2:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 11ms, Maximum = 17ms, Average = 13ms

C:\>ping 192.168.10.98

Pinging 192.168.10.98 with 32 bytes of data:

Reply from 192.168.10.98: bytes=32 time<1ms TTL=127
Reply from 192.168.10.98: bytes=32 time=27ms TTL=127
Reply from 192.168.10.98: bytes=32 time=13ms TTL=127
Reply from 192.168.10.98: bytes=32 time=13ms TTL=127

Ping statistics for 192.168.10.98:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:


## Summary:
All Devices can successfully communicate with each other over different Vlans using Router-on-a-stick method
    Minimum = 0ms, Maximum = 27ms, Average = 13ms
      
