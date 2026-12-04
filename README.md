# Voltmart Office Network Task 3
![Task 3 Packet Tracer Topology](task3-topology.png)

## IP Addressing Table

| Department / Role | VLAN ID | Interface / Port | Network ID | Subnet Mask | CIDR | Default Gateway / Assigned IP | Usable Host Range | Broadcast Address |
| :--- | :---: | :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| Guest Wi-Fi Subnet | 30 | `Gig0/0.30` (Router) | `192.168.10.0` | `255.255.255.192` | `/26` | `192.168.10.1` | `192.168.10.2` - `192.168.10.62` | `192.168.10.63` |
| Guest Test Host | 30 | `Fa0/11` (Switch Access) | `192.168.10.0` | `255.255.255.192` | `/26` | `192.168.10.2` (GW: `.1`) | `192.168.10.2` - `192.168.10.62` | `192.168.10.63` |
| Sales Subnet | 10 | `Gig0/0.10` (Router) | `192.168.10.64` | `255.255.255.224` | `/27` | `192.168.10.65` | `192.168.10.66` - `192.168.10.94` | `192.168.10.95` |
| Sales Test Host | 10 | `Fa0/1` (Switch Access) | `192.168.10.64` | `255.255.255.224` | `/27` | `192.168.10.66` (GW: `.65`) | `192.168.10.66` - `192.168.10.94` | `192.168.10.95` |
| IT Subnet | 20 | `Gig0/0.20` (Router) | `192.168.10.96` | `255.255.255.240` | `/28` | `192.168.10.97` | `192.168.10.98` - `192.168.10.110` | `192.168.10.111` |
| IT Test Host | 20 | `Fa0/6` (Switch Access) | `192.168.10.96` | `255.255.255.240` | `/28` | `192.168.10.98` (GW: `.97`) | `192.168.10.98` - `192.168.10.110` | `192.168.10.111` |
| Trunk Link | 10, 20, 30 | `SW1 Gig0/1` <-> `R1 Gig0/0` | N/A (802.1Q Trunk) | N/A | N/A | No IP on parent `Gig0/0` | N/A | N/A |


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


    Ping pass

C:\>ping 192.168.10.98

Pinging 192.168.10.98 with 32 bytes of data:

Reply from 192.168.10.98: bytes=32 time<1ms TTL=127
Reply from 192.168.10.98: bytes=32 time=27ms TTL=127
Reply from 192.168.10.98: bytes=32 time=13ms TTL=127
Reply from 192.168.10.98: bytes=32 time=13ms TTL=127

Ping statistics for 192.168.10.98:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:

ping pass

## Test Summary:

No security tests were configured in this build.

| Test Type | Target / Check | Result / Notes | Pass / Fail |
| :--- | :--- | :--- | :---: |
| Ping | 192.168.10.2 (Guest Wi-Fi, VLAN 30) | 3/4 received (25% loss, first packet timed out due to ARP), avg 13ms | Pass |
| Ping | 192.168.10.98 (IT, VLAN 20) | 4/4 received (0% loss), min 0ms, max 27ms, avg 13ms | Pass |
| Ping | 192.168.10.66 (Sales, VLAN 10) | Reachable across VLANs via Router-on-a-Stick | Pass |
| Security Test | ACL / Port Security / VLAN Filtering | No security tests were configured in this build | N/A |


ping 192.168.10.66    Successfull
ping 192.168.10.2     Successfull
ping 192.168.10.98     Successfull
All Devices can successfully communicate with each other over different Vlans using Router-on-a-stick method
    Minimum = 0ms, Maximum = 27ms, Average = 13ms
      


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
      
