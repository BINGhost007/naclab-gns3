# PacketFence evaluation — historical checkpoint

## Goal

Extend the working NPS-based lab with a dedicated NAC platform. PacketFence was selected for a trial on 30 October 2026. The author subsequently removed the node due to insufficient host resources. The existing NPS configuration remains the working baseline.

## Preparation recorded in the lab notes

| Component | Configuration / outcome |
|---|---|
| PacketFence ISO | 15.2.0 CD ISO downloaded; MD5 matched the published checksum according to notes |
| QEMU template | PacketFence-15.2-LAB |
| CPU and RAM | 4 vCPUs, 8192 MB RAM |
| Storage | QCOW2, VirtIO, preallocation disabled; requested capacity 200 GiB, final capacity unconfirmed |
| Network adapters | Two VirtIO adapters |
| Boot order | CD/DVD-ROM |
| Execution environment | GNS3 VM |
| First interface | Connected to SW1 access port in VLAN 60 (Servers) |
| Second interface | Unconnected at this checkpoint |

Host RAM and physical SSD availability were checked. The virtual disk capacity does not represent free physical storage; monitor actual host space during installation. The notes record a constrained host trial, not a production sizing recommendation.

## Work not performed (trial discontinued)

- Confirm virtual disk capacity and available physical storage.
- Boot the installer and install PacketFence.
- Configure addressing, routing and connectivity.
- Test AD integration and authentication in an isolated environment.
- Validate policy decisions and compare them against the existing NPS baseline.

**Status: discontinued after preparation.** Installation, runtime stability, Internet connectivity and NAC integration are not demonstrated. No ISO, VM disk or proprietary appliance is included in this repository.

## Selected evidence

![QEMU template parameters](../assets/screenshots/oct30/07-packetfence-qemu-template.png)

![VLAN 60 access port](../assets/screenshots/oct30/08-packetfence-server-vlan60.png)

Source: author's 30 October lab notes and original screenshots. The captures show preparation, not successful installation.
