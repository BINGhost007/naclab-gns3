# Implementation stages

The lab was built incrementally so failures could be isolated at each layer.

| Stage | Implementation | Verification approach |
|---|---|---|
| 1 — Network foundation | VLANs, trunks, router subinterfaces, addressing and relay | VLAN membership, interface state, gateway reachability |
| 2 — Identity infrastructure | AD DS, DNS, DHCP, domain join and GPO | Lease and DNS checks, domain and policy checks |
| 3 — Firewall and management | FortiGate policies/NAT, FGFM registration and policy import | Connectivity, task outcomes and synchronization status |
| 4 — PKI and AAA | AD CS, NPS certificate enrollment, RADIUS client and policies | Certificate trust, CRL availability, NPS policy settings |
| 5 — Wired pilot | Windows wired profile, Cisco authenticator, PEAP/EAP-MSCHAPv2 | NPS events, switch session state and connectivity |
| 6 — Authorization | AD group-based policy and returned VLAN attributes | Allowed, blocked and restored access; October 30 screenshots confirm VLAN 20 authorization |
| 7 — Dynamic segmentation | Wired GPO, network SSO and temporary-user authorization | NPS 6272, switch VLAN 20 and endpoint addressing |
| 8 — PacketFence preparation | ISO, QEMU template and VLAN 60 switch connection | Preparation recorded; trial later discontinued due to resource constraints |

See [dynamic VLAN assignment](dynamic-vlan.md) and [historical PacketFence evaluation](packetfence-preparation.md).

## Prerequisites

Use authorized virtual appliances, appropriate licensing, sufficient host resources, and an isolated GNS3 environment. Build the network baseline before introducing authentication; preserve administrative recovery access. Do not reuse production passwords or shared secrets.

The repository will add sanitized device configuration references after review. No configuration file is represented as a tested importable appliance at this stage.

Sources: private NACLAB technical report v0.5.0 and later October lab notes; baseline chapters 2–7.
