# Architecture

![Logical topology](../assets/topology/logical-architecture.svg)

[Original GNS3 topology screenshot](../assets/topology/gns3-topology.png). The original image has an incorrect Servers VLAN gateway label; the router reference configuration specifies 10.10.60.1. VLAN 20 is a logical authorization outcome, not an extra physical endpoint.

## Component roles

| Component | Role |
|---|---|
| Cisco switch | Access ports, VLANs and wired 802.1X authenticator |
| Cisco router | Router-on-a-stick inter-VLAN routing and DHCP relay |
| Windows Server | AD DS, DNS, DHCP, AD CS and NPS |
| Windows client | Domain member and 802.1X supplicant |
| FortiGate | Edge firewall, outbound policy and NAT |
| FortiManager | Centralized FortiGate management over FGFM |
| Management network | Management connectivity separate from the client path |

## Wired authentication flow

```mermaid
sequenceDiagram
    participant C as Windows supplicant
    participant S as Cisco authenticator
    participant N as Windows NPS
    participant A as Active Directory
    C->>S: EAPOL authentication exchange
    S->>N: RADIUS Access-Request (EAP)
    N-->>S: RADIUS Access-Challenge (as needed)
    S-->>C: EAP challenge (as needed)
    Note over C,N: PEAP tunnel and inner MSCHAPv2 exchange
    N->>A: Validate identity and group membership
    A-->>N: Identity and membership result
    alt Policy permits access
        N-->>S: Access-Accept and optional VLAN attributes
        S-->>C: EAP success and authorized port/session
    else Policy denies access
        N-->>S: Access-Reject
        S-->>C: EAP failure / restricted access
    end
```

This simplified flow describes the mechanism, not a literal packet capture. PEAP uses a server certificate to protect the inner authentication exchange. AD CS supplies the certificate infrastructure; it is not the RADIUS authenticator. FortiGate and FortiManager are not in the EAPOL exchange.

## Segmentation

The documented baseline used routed corporate and server segments and a separate management network. The later notes record VLAN 10 (Corporate), VLAN 20 (Temporary) and VLAN 60 (Servers). The temporary-user test records authorization in VLAN 20 with a corresponding client address. See [dynamic VLAN assignment](dynamic-vlan.md). PacketFence was prepared in October but subsequently removed due to insufficient host resources. It is not part of the current architecture.

Sources: private NACLAB technical report v0.5.0 and later October lab notes; baseline chapters 1–2, 5–7.
