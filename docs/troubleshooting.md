# Troubleshooting cases

## FortiManager synchronization and partial policy installation

**Observation:** The report records a partial installation with install OK / verify FAIL. The intended management-network change reached FortiGate, but post-install verification failed.

**Outcome:** A subsequent retrieval recovered reported synchronization.

**Limitation:** The precise cause and database/live cipher representation difference remained unresolved. Synchronization recovery is not proof of a safe full-policy install.

## Certificate enrollment and CRL availability

**Observation:** An NPS certificate request failed with `CRYPT_E_REVOCATION_OFFLINE`.

**Outcome:** The report records a recovered CRL publication state and successful subsequent NPS certificate enrollment.

**Lesson:** Verify certificate trust and revocation availability before debugging the entire 802.1X exchange. Do not disable certificate validation merely to bypass a failure.

## Wired access authorization

**Observation:** A nonmember test resulted in blocked server connectivity; the corporate-access state was later restored.

**Method:** Correlate NPS grant/deny events (6272/6273), switch authentication state, identity/group policy and endpoint connectivity.

**Limitation:** The exact denial reason and missing-session initiation behavior were not conclusively resolved in the baseline.

Source: private NACLAB technical report v0.5.0, chapters 5–8.
