# Validation register

The baseline below is drawn from the October 2026 report. It has not been re-executed for this repository.

| Test | Observation | Status |
|---|---|---|
| Network foundation | Gateway/server reachability and routed VLAN baseline | Documented |
| FortiManager recovery | Retrieval restores reported synchronization | Documented; not proof of safe full policy installation |
| Wired user authentication (4 October) | NPS 6272 grant, switch dot1x success, gateway/server reachability | Validated for pilot |
| Computer authentication (5–8 October increment) | Separate computer-account grant | Validated for documented client |
| Second-user access | Named corporate policy granted access | Validated for scenario |
| Nonmember and restored access | Specific blocked state, then corporate-access restoration | Validated for scenario; exact denial reason unresolved |
| RADIUS VLAN attributes | Corporate policy returns VLAN attributes matching static access VLAN | Documented; does not prove dynamic transition |
| Dynamic VLAN transition | Later successful milestone reported by author | Updated evidence pending publication |
| EAP-TLS, outage/fallback and invalid credentials | No completed validation in baseline | Not demonstrated |

## Evidence to add for dynamic VLAN assignment

Record the actual pre-authentication/static VLAN, returned RADIUS tunnel attributes, operational session VLAN after authentication, DHCP lease or addressing and expected allowed/blocked reachability. Correlate the user/group and timestamps. Include an alternate VLAN or other test that distinguishes server-driven assignment from static fallback.

## Evidence to publish

Use sanitized screenshots or text exports of NPS events, switch authentication session details, GPO application and relevant connectivity tests. Do not invent test output or replace an actual capture with a mock image.

Source: private NACLAB technical report v0.5.0, executive summary, chapters 7–8 and validation register.
