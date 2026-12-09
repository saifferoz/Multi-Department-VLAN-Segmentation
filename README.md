# Multi-Department VLAN Segmentation & Layer 3 Switching

A Cisco Packet Tracer networking project demonstrating department-based VLAN segmentation, inter-VLAN routing, centralized DHCP, and Layer 2 broadcast-domain separation.

## Topology

- Core: Catalyst 3560 Layer 3 switch (`SW1-Core`)
- Access: Catalyst 2960 switch (`SW2-Access`)
- Departments: HR, Engineering, Guest, Server Farm
- Endpoints: 4 HR PCs, 4 Engineering PCs, 3 Guest PCs, 2 Server Farm PCs, 1 DHCP server
- Uplink: SW1 `Fa0/1` ↔ SW2 `Fa0/15` (802.1Q trunk)

## VLAN and IP addressing

| Department | VLAN | Network | Default gateway |
|---|---:|---|---|
| HR | 10 | `192.168.10.64/28` | `192.168.10.65` |
| Engineering | 20 | `192.168.10.0/27` | `192.168.10.1` |
| Guest | 30 | `192.168.10.32/27` | `192.168.10.33` |
| Server Farm | 40 | `192.168.10.80/28` | `192.168.10.81` |

DHCP server static IP: `192.168.10.82/28`, gateway `192.168.10.81`.

## Repository contents

- `docs/Network-Configuration-Guide.docx` — complete editable configuration and verification guide
- `configs/` — switch CLI configurations and DHCP server setup
- `addressing/` — VLAN and IP addressing table
- `evidence/` — folder for topology and test screenshots

## Verification commands

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show running-config
ping 192.168.10.82
```

## Concepts demonstrated

- VLAN creation and access-port assignment
- FastEthernet 802.1Q trunking
- Switched Virtual Interfaces (SVIs)
- Inter-VLAN routing
- DHCP relay with `ip helper-address`
- Multiple DHCP pools
- PortFast and BPDU Guard on end-device ports
- ARP broadcast-domain isolation in Packet Tracer Simulation Mode

**Design note:** VLANs separate Layer 2 broadcast domains. Since inter-VLAN routing is enabled, IP traffic can pass between VLANs unless ACLs or firewall policies restrict it.