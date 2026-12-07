# October 30, 2026 — Evidence register

Original lab screenshots, selected for portfolio use. Black rectangles obscure unnecessary identifiers; the PacketFence template and switch configuration images are cropped to the relevant content. Lab-only IPv4 ranges, VLAN IDs and the temporary test account are retained to explain the tests. No result fields have been altered.

| File | Original capture timestamp | Evidence |
|---|---|---|
| [01-wired-8021x-gpo.png](01-wired-8021x-gpo.png) | 2026-10-30 17:07:35 | PEAP, user/computer authentication and post-logon SSO |
| [02-group-policy-update.png](02-group-policy-update.png) | 2026-10-30 17:12:21 | Successful computer GPO refresh |
| [03-pre-logon-vlan10.png](03-pre-logon-vlan10.png) | 2026-10-30 17:14:38 | Authorized dot1x session in VLAN 10 |
| [04-temporary-user-ip-config.png](04-temporary-user-ip-config.png) | 2026-10-30 17:22:05 | Temporary-user identity and address in VLAN 20 |
| [05-dynamic-vlan20-authorization.png](05-dynamic-vlan20-authorization.png) | 2026-10-30 17:22:42 | Authorized dot1x session in VLAN 20 |
| [06-nps-authentication-success.png](06-nps-authentication-success.png) | 2026-10-30 17:38:52 | NPS access grant and temporary-user policy |
| [07-packetfence-qemu-template.png](07-packetfence-qemu-template.png) | 2026-10-30 20:39:11 | Prepared PacketFence QEMU template |
| [08-packetfence-server-vlan60.png](08-packetfence-server-vlan60.png) | 2026-10-30 20:40:29 | VLAN 60 access port configuration |

The original switch captures have a matching Common Session ID and MAC address; these are redacted in the published copies. The GNS3 server-login screenshot, redundant GPO navigation, disk options and boot-order screenshots are omitted. The evidence does not establish complete isolation, absence of manual renewal, or PacketFence operation.
