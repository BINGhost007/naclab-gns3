# NACLAB — Enterprise Network Security & Identity-Based Access Control

An independent GNS3 laboratory integrating Cisco networking, Fortinet firewalls, Active Directory, PKI and wired IEEE 802.1X to control network access according to endpoint and user identity.

**Author:** Yahya DKIOUAK · Engineering student, ENSA Tétouan  
**Status:** Evolving laboratory · Latest recorded test: 30 October 2026

## Project overview

NACLAB extends a FortiNAC deployment-readiness study conducted during my PFA internship into an independent hands-on lab. I built the network and identity infrastructure, integrated the security components, and tested the access decisions at the switch, authentication server and Windows endpoint.

The lab is separate from the internship company's infrastructure. It demonstrates foundational NAC mechanisms using Windows NPS, not a deployed FortiNAC appliance.

### Key achievements

- Segmented and routed enterprise network with Cisco IOS and centralized Windows infrastructure services.
- FortiGate firewall policies and NAT, with FortiManager integration over FGFM.
- Certificate infrastructure using AD CS and wired 802.1X authentication using PEAP/EAP-MSCHAPv2.
- User and computer authentication, group-based authorization, denial and restored access.
- Identity-based dynamic VLAN assignment from the corporate network to a temporary-user network, validated with switch, endpoint and NPS evidence on 30 October 2026.


## Architecture

![NACLAB logical architecture](assets/topology/logical-architecture.svg)

The working NPS-based design uses Corporate VLAN 10, Temporary VLAN 20, Servers VLAN 60 and a dedicated management subnet. The same Windows client can be authorized into either user-access VLAN.

<details>
<summary>Original GNS3 topology screenshot</summary>

![GNS3 topology](assets/topology/gns3-topology.png)

The original screenshot is retained as supplied: it omits the temporary VLAN annotation and incorrectly labels the Servers VLAN gateway as 10.10.10.1. The documented router configuration specifies 10.10.60.1. The screenshot shows topology, not live device or link status.

</details>

See [architecture and authentication flow](docs/architecture.md).

## Technical stack

| Domain | Technologies |
|---|---|
| Network infrastructure | GNS3, Cisco IOS, VLAN, 802.1Q, inter-VLAN routing, DHCP relay |
| Firewall and management | FortiGate, NAT, firewall policies, FortiManager, FGFM |
| Identity and access | Active Directory, GPO, AAA, NPS/RADIUS, IEEE 802.1X |
| Certificate infrastructure | AD CS, certificate enrollment, CRL, PEAP/EAP-MSCHAPv2 |

## Identity-based access control

The Cisco switch acts as the authenticator. Windows NPS checks the identity against Active Directory and returns the authorization result. Windows wired Group Policy coordinates machine and user authentication.

```mermaid
flowchart TD
    C["Windows endpoint"] -->|EAPOL| S["Cisco authenticator"]
    S -->|RADIUS| N["Windows NPS"]
    N <-->|Identity and groups| A["Active Directory"]
    N -->|Access-Accept and VLAN attributes| S
    S --> V10["VLAN 10 — Corporate"]
    S --> V20["VLAN 20 — Temporary"]
```

The diagram illustrates policy outcomes, not simultaneous VLAN membership of one endpoint.

## Validation highlights

| Test | Recorded result |
|---|---|
| Wired user and machine authentication | Successful in the v0.5.0 baseline |
| Group-based denial and restoration | Successful for documented scenarios |
| Temporary-user authorization | NPS event 6272, matching temporary-user policy |
| Dynamic VLAN transition | Switch authorization in VLAN 20; client address in 10.10.20.0/24 (30 October) |
| FortiManager | Registration and import working; final installation unresolved |

The October 30 results are supported by selected original lab screenshots and later lab notes. The same switch interface reports an authorized session in VLAN 10 and then VLAN 20, with matching session identifiers and increasing uptime in the original captures. Automatic DHCP reconfiguration without manual intervention and broader isolation tests remain to be demonstrated independently. See the [validation register](docs/validation.md) and [dynamic VLAN case study](docs/dynamic-vlan.md).

### Selected validation evidence

![Switch authorization in VLAN 20](assets/screenshots/oct30/05-dynamic-vlan20-authorization.png)

*Cisco switch: authorized session, dot1x success and server-assigned VLAN 20.*

![Windows temporary-user IP configuration](assets/screenshots/oct30/04-temporary-user-ip-config.png)

*Windows endpoint: temporary-user identity, IPv4 address and gateway in VLAN 20.*

See the [full evidence sequence](docs/dynamic-vlan.md) and [screenshot register](assets/screenshots/oct30/README.md).

## Engineering challenges

- Recovered FortiManager synchronization through retrieval; later installation work exposed an unresolved CA certificate issue.
- Diagnosed a certificate enrollment failure associated with CRL availability and recovered enrollment.
- Used NPS events, switch session state and endpoint addressing to verify access decisions rather than relying on authentication success alone.
- Adjusted the wired GPO to coordinate machine and user VLANs, with network SSO after user logon.

See [troubleshooting](docs/troubleshooting.md) for outcomes and limits.

## Documentation

| Document | Contents |
|---|---|
| [Architecture](docs/architecture.md) | Component roles, authentication flow and segmentation |
| [Implementation](docs/implementation.md) | Build sequence and verification methods |
| [Dynamic VLAN case study](docs/dynamic-vlan.md) | October 30 configuration and results |
| [Validation](docs/validation.md) | Test register and evidence boundaries |
| [Troubleshooting](docs/troubleshooting.md) | FortiManager, PKI and wired authorization |
| [PacketFence evaluation](docs/packetfence-preparation.md) | Historical preparation; discontinued due to resource constraints |
| [Roadmap](docs/roadmap.md) | Technical and publication priorities |
| [Configuration references](configs/README.md) | Sanitized historical Cisco and Fortinet fragments |

## Reproducing the lab and scope

This is a documentation-first portfolio, not a turnkey appliance bundle. Reproduction requires a compatible GNS3 environment, authorized Cisco and Fortinet images and licensed Windows media. Selected October 30 screenshots and partial historical configuration references are included with redactions. The configuration references are not complete current device exports; earlier screenshot evidence and the full report have not been published. Do not deploy lab policies unchanged in production.

Key lessons: build reliable network and identity foundations first, validate certificate trust, and correlate authorization decisions across RADIUS, the switch and the endpoint. Authentication success does not establish that every segmentation or firewall policy is correct.
