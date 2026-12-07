# Dynamic VLAN assignment — 30 October 2026

## Objective

Extend the static corporate-access pilot so network authorization can select a different VLAN when a temporary user authenticates. The design uses VLAN 10 for the machine/corporate state and VLAN 20 for the temporary-user state. The Windows client is domain joined and uses wired PEAP/EAP-MSCHAPv2 through Cisco SW1 and Windows NPS.

## Wired Group Policy

The existing wired pilot GPO was updated to use the following settings:

| Setting | Value |
|---|---|
| IEEE 802.1X | Enabled |
| EAP method | PEAP |
| Authentication mode | User or computer authentication |
| Network Single Sign-On | Enabled |
| SSO timing | Immediately after user logon |
| Maximum connectivity delay | 10 seconds |
| Different VLAN for machine and user credentials | Enabled |

An earlier screenshot had selected pre-logon SSO; the notes record a correction to post-logon SSO on 30 October. The intended design retains machine access to domain services before temporary-user authorization.

## Test procedure

1. Apply the updated computer GPO with `gpupdate /target:computer /force` and restart the Windows client.
2. Capture switch session state at the Windows sign-in screen.
3. Sign in with the lab temporary-user account. The procedure calls for waiting without manually reconnecting or renewing DHCP.
4. Record `whoami` and `ipconfig`, then capture switch session details again.
5. Correlate the result with the NPS Security log (event 6272).

Switch verification:

```text
show authentication sessions interface GigabitEthernet0/3 details
```

NPS verification:

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 6272 } -MaxEvents 1 | Format-List TimeCreated,Message
```

## Recorded outcomes

| Observation | Result |
|---|---|
| Pre-logon switch state (30 October capture; identity inferred from test procedure) | Successful authentication in VLAN 10; 10.10.10.100 |
| 30 October NPS event | 6272 — access granted, 17:19:02 (as recorded) |
| RADIUS client | SW1-NAC |
| Matching policy | WIRED-8021X-NAC-CORP TEMPORARY |
| Authentication | PEAP / EAP-MSCHAPv2 |
| Authorized switch session | VLAN 20 |
| Windows endpoint | 10.10.20.100/24 |
| Default gateway | 10.10.20.1 |

## Evidence boundaries

The results above are supported by original 30 October screenshots and lab notes; tests were not re-executed for this repository. Both switch captures report the same interface, original MAC and Common Session ID (identifiers redacted for publication), with session uptime increasing from 348 to 783 seconds. The pre-logon capture does not show a complete computer-account name; the pre-logon context comes from the test notes. The later NPS event identifies the temporary user and policy. The screenshots do not independently establish whether a manual DHCP renewal or reconnect occurred. Full cross-VLAN isolation and repeatability need separate tests.

## Screenshot evidence

### 1. Wired GPO and post-logon SSO

![Wired GPO and post-logon SSO](../assets/screenshots/oct30/01-wired-8021x-gpo.png)

### 2. Computer Group Policy refresh

![Computer Group Policy refresh](../assets/screenshots/oct30/02-group-policy-update.png)

### 3. Authorized switch session in VLAN 10

![Authorized switch session in VLAN 10](../assets/screenshots/oct30/03-pre-logon-vlan10.png)

### 4. Temporary user and VLAN 20 IPv4 configuration

![Temporary user and VLAN 20 IPv4 configuration](../assets/screenshots/oct30/04-temporary-user-ip-config.png)

### 5. Authorized switch session in VLAN 20

![Authorized switch session in VLAN 20](../assets/screenshots/oct30/05-dynamic-vlan20-authorization.png)

### 6. NPS event 6272 and matching policy

![NPS event 6272 and matching policy](../assets/screenshots/oct30/06-nps-authentication-success.png)
