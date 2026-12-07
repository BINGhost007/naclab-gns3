# Configuration references

These five references are **partial, reconstructed historical lab configurations**, derived from documented commands, not device exports or executable deployment scripts. They reflect the earlier baseline, not the complete configuration as of 30 October 2026. No commands were re-executed for publication.

| Reference | Scope | Evidence boundary |
|---|---|---|
| [Cisco access switch](sw1-nac-reference-config.txt) | VLANs, trunks, AAA, RADIUS, wired 802.1X | Earlier static VLAN 10 pilot |
| [Cisco router](r1-lab-reference-config.txt) | Router-on-a-stick, DHCP relay, transit and default route | Earlier VLAN 10/60 baseline |
| [FortiGate](fgt-lab-reference-config.conf) | Interfaces, routes, address objects, firewall/NAT and central management | Historical partial policies; not production hardening |
| [FortiManager](fmg-lab-reference-config.conf) | Management interface and route | No complete trust or installation procedure |
| [FGFM certificate experiments](fgfm-certificates-reference-config.txt) | Historical EC/Ed25519 and RSA command sequences | No private keys, real device ID or successful final certificate deployment claimed |

## Later implementation

The [dynamic VLAN case study](../docs/dynamic-vlan.md) documents the subsequent VLAN 10 to VLAN 20 authorization change, Windows GPO settings and verification commands. The complete later running configurations and NPS policy export were not supplied; they are intentionally not reconstructed from incomplete evidence. FortiManager final policy installation remains unresolved.

## Safety and reproduction

- `<LAB_PASSWORD>` and `<RADIUS_SHARED_SECRET>` are placeholders, not valid credentials.
- Private lab subnets are retained to match the architecture and validation evidence.
- Appliance certificate subject identifiers and local paths are generalized.
- Broad firewall permissions and management interface exposure are historical lab settings, not production recommendations. Review access controls and platform syntax before using any fragment in an isolated environment.
- No appliance images, key files or full backups are included.
