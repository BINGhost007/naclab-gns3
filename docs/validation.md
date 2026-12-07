# Validation register

The baseline below is drawn from the October 2026 report and supplemented by the author’s later October notes. Tests have not been re-executed for this repository.

| Test | Observation | Status |
|---|---|---|
| Network foundation | Gateway/server reachability and routed VLAN baseline | Documented |
| FortiManager recovery | Retrieval restores reported synchronization | Documented; not proof of safe full policy installation |
| Wired user authentication (4 October) | NPS 6272 grant, switch dot1x success, gateway/server reachability | Validated for pilot |
| Computer authentication (5–8 October increment) | Separate computer-account grant | Validated for documented client |
| Second-user access | Named corporate policy granted access | Validated for scenario |
| Nonmember and restored access | Specific blocked state, then corporate-access restoration | Validated for scenario; exact denial reason unresolved |
| RADIUS VLAN attributes | Corporate policy returns VLAN attributes matching static access VLAN | Documented; does not prove dynamic transition |
| Dynamic VLAN transition (30 October) | Temporary-user NPS 6272 grant, switch VLAN 20, client 10.10.20.100/24 and gateway 10.10.20.1 | Validated by original switch, endpoint and NPS screenshots |
| PacketFence preparation | ISO, QEMU template and VLAN 60 access port | Preparation only; later discontinued; no integration test |
| EAP-TLS, outage/fallback and invalid credentials | No completed validation in baseline | Not demonstrated |

## Dynamic VLAN evidence

See [the 30 October case study](dynamic-vlan.md). The six selected screenshots document the GPO settings and refresh, pre-logon switch state, temporary-user endpoint address, post-logon authorization and NPS grant. The original switch captures share the same session identifier and increasing uptime. The pre-logon account name is incomplete in the capture. Confirm whether manual reconnect or DHCP renewal was required, and test intended allowed/blocked reachability independently.

## Evidence to publish

Use sanitized screenshots or text exports of NPS events, switch authentication session details, GPO application and relevant connectivity tests. Do not invent test output or replace an actual capture with a mock image.

Sources: private NACLAB technical report v0.5.0 and later October lab notes; baseline executive summary, chapters 7–8 and validation register.
