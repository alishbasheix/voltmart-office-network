 VoltMart Office Network - VLSM Subnetting

Base Network: 192.168.10.0/24

VLSM Math (Ordered Largest to Smallest)

1. Guest Wi-Fi (VLAN 30) - 30 hosts (+1 gateway = 31 IPs):
   - Host bits: 2^6 - 2 = 62 usable hosts (6 host bits; 2^5 - 2 = 30 leaves no gateway room)
   - Prefix: 32 - 6 = /26
   - Mask: 11111111.11111111.11111111.11000000 (255.255.255.192)
   - Block size: 256 - 192 = 64
   - Network ID: 192.168.10.0 | Gateway: 192.168.10.1 | Usable hosts: 192.168.10.2 - 192.168.10.62 | Broadcast: 192.168.10.63

2. Sales (VLAN 10) - 20 hosts (+1 gateway = 21 IPs):
   - Host bits: 2^5 - 2 = 30 usable hosts (5 host bits; 2^4 - 2 = 14 is too small)
   - Prefix: 32 - 5 = /27
   - Mask: 11111111.11111111.11111111.11100000 (255.255.255.224)
   - Block size: 256 - 224 = 32
   - Network ID: 192.168.10.64 | Gateway: 192.168.10.65 | Usable hosts: 192.168.10.66 - 192.168.10.94 | Broadcast: 192.168.10.95

3. IT (VLAN 20) - 10 hosts (+1 gateway = 11 IPs):
   - Host bits: 2^4 - 2 = 14 usable hosts (4 host bits; 2^3 - 2 = 6 is too small)
   - Prefix: 32 - 4 = /28
   - Mask: 11111111.11111111.11111111.11110000 (255.255.255.240)
   - Block size: 256 - 240 = 16
   - Network ID: 192.168.10.96 | Gateway: 192.168.10.97 | Usable hosts: 192.168.10.98 - 192.168.10.110 | Broadcast: 192.168.10.111
