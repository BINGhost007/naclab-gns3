# NACLAB — Enterprise Network Security & Access Control

An independent GNS3 laboratory exploring the network, identity and authentication mechanisms that underpin Network Access Control (NAC).

**Author:** Yahya DKIOUAK · Engineering student, ENSA Tétouan  
**Status:** Evolving laboratory · October 2026 documented baseline (v0.5.0)

## Project context

Following a FortiNAC deployment-readiness study during my PFA internship, I built this independent lab to put network security and identity-based access control concepts into practice. The lab is separate from the company's production infrastructure and does not contain or represent its configurations.

## Objectives

- Establish a segmented and routed enterprise network with Cisco IOS.
- Integrate Active Directory, DNS, DHCP and Group Policy.
- Implement firewall filtering and NAT with FortiGate and explore centralized management with FortiManager.
- Establish PKI and RADIUS dependencies using AD CS and Windows NPS.
- Implement wired IEEE 802.1X with user and computer authentication, group-based authorization and VLAN assignment.
- Validate behavior using switch state, Windows events and connectivity tests.

## Architecture

```mermaid
flowchart LR
    PC[Windows domain client] --- SW[Cisco access switch]
    SRV[Windows Server<br/>AD DS · DNS · DHCP · AD CS · NPS] --- SW
    SW --- R[Cisco router]
    R --- FG[FortiGate]
    FG --- NAT[GNS3 NAT]
    FG --- MGMT[Management switch]
    FM[FortiManager] --- MGMT
    CLOUD[GNS3 management cloud] --- MGMT
```

Logical view of the documented lab; physical ports and addresses are omitted. See [architecture](docs/architecture.md) for roles and authentication flow.

## Technologies

| Domain | Technologies |
|---|---|
| Network infrastructure | GNS3, Cisco IOS, VLAN, 802.1Q, inter-VLAN routing, DHCP relay |
| Network security | FortiGate, firewall policies, NAT, FortiManager, FGFM |
| Identity and access | Active Directory, Group Policy, AAA, IEEE 802.1X, NPS/RADIUS |
| PKI | AD CS, certificate enrollment, CRL, PEAP/EAP-MSCHAPv2 |
| Validation | Switch authentication state, NPS event logs, connectivity tests |

## Implementation and validation

| Milestone | Status |
|---|---|
| Segmented network and Windows infrastructure | Documented |
| FortiGate integration and FortiManager retrieval synchronization | Documented; installation verification issue remains |
| AD CS and NPS/RADIUS | Documented |
| Wired user and computer authentication | Validated in October report |
| AD group-based allow, block and restored access | Validated for documented scenarios |
| Dynamic VLAN transition | Later milestone reported by author; updated evidence pending publication |
| EAP-TLS and FortiNAC integration | Not demonstrated |

The October report records successful authentication on a static access VLAN; it does not independently prove a change to another VLAN. See [validation](docs/validation.md) for the evidence boundaries.

## Selected troubleshooting

- Recovered FortiManager synchronization through retrieval; distinguished this from successful policy installation verification.
- Investigated certificate enrollment failure related to CRL availability and documented recovery.
- Correlated NPS grant/deny events with switch authentication state and endpoint connectivity.

## Engineering documentation

- [Architecture and authentication flow](docs/architecture.md)
- [Implementation stages](docs/implementation.md)
- [Validation and evidence register](docs/validation.md)
- [Troubleshooting cases](docs/troubleshooting.md)
- [Roadmap and limitations](docs/roadmap.md)

## Reproducing the lab

This repository is currently a documentation-first portfolio, not a turnkey GNS3 appliance bundle. A compatible GNS3 environment, authorized Cisco and Fortinet images, and licensed Windows Server/client media are required. Sanitized configuration references and supporting screenshots will be added after review. Do not deploy lab policies unchanged in production.

## Lessons learned

Reliable NAC validation requires a working network and identity foundation, certificate trust, correct authentication policy and independent verification of the resulting access. A successful authentication event alone is not proof of every authorization or segmentation behavior.

## Scope and privacy

No production infrastructure information, proprietary images, credentials or private keys are included. The lab demonstrates foundational NAC mechanisms, not a deployed FortiNAC appliance or a production-ready NAC solution.
