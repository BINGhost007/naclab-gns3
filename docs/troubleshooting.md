# Troubleshooting cases

## FortiManager synchronization and partial policy installation

**Observation:** The report records a partial installation with install OK / verify FAIL. The intended management-network change reached FortiGate, but post-install verification failed.

**Outcome:** A subsequent retrieval recovered reported synchronization.

**Limitation:** The precise cause and database/live cipher representation difference remained unresolved. Synchronization recovery is not proof of a safe full-policy install.

### Later FortiManager checkpoint (19 October notes)

The notes record successful connection, configuration import, the temporary-network object, three policies in the package and the VLAN 20 return route in the device database. Installation validation passed; the preview reported a remaining CA certificate change (`root_CA3`). The notes also report an installation failure associated with rejection of that certificate. The final installation action in the displayed wizard was not executed. These are distinct observations; the exact failure sequence and final post-install synchronization are not established. Full deployment remains unresolved.

## Certificate enrollment and CRL availability

**Observation:** An NPS certificate request failed with `CRYPT_E_REVOCATION_OFFLINE`.

**Outcome:** The report records a recovered CRL publication state and successful subsequent NPS certificate enrollment.

**Lesson:** Verify certificate trust and revocation availability before debugging the entire 802.1X exchange. Do not disable certificate validation merely to bypass a failure.

## Wired access authorization

**Observation:** A nonmember test resulted in blocked server connectivity; the corporate-access state was later restored.

**Method:** Correlate NPS grant/deny events (6272/6273), switch authentication state, identity/group policy and endpoint connectivity.

**Limitation:** The exact denial reason and missing-session initiation behavior were not conclusively resolved in the baseline.

Sources: private NACLAB technical report v0.5.0 and later October lab notes; baseline chapters 5–8.
