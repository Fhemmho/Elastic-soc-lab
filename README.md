# Elastic-soc-lab
# SECURITY INCIDENT REPORT (NIST SP 800-61)

## 1. Executive Summary
- **Incident ID:** INC-2026-1206-003
- **Date / Time Detected:** Dec 6, 2026 @ 17:44 UTC
- **Alert Name:** Potential External Linux SSH Brute Force Detected (Custom Tuned Rule)
- **Severity / Risk Score:** Low (21) — Escalated for Tier-2 Rule Tuning & Investigation
- **MITRE ATT&CK® Mapping:** Credential Access (TA0006) — Brute Force (`T1110`)
- **Status / Verdict:** Closed — True Positive (Authorized Security Simulation)
- **Summary:** Elastic Security detected a high-frequency burst of failed SSH password authentication attempts (`sshd`) targeting non-existent user `attacker_test` from source IP `127.0.0.1` on Linux host `fhemmho-vmware-virtual-platform`. During investigation, telemetry gaps (`rsyslog` disabled by default on Ubuntu 24.04) and rule threshold exclusions (`with runs = 60` and loopback CIDR exclusions) were remediated to establish reliable SSH brute-force detection.

---

## 2. Phase 1: Preparation & Telemetry Engineering
- **Log Pipeline Configuration:** Installed and enabled `rsyslog` alongside `openssh-server` on Ubuntu Linux endpoint `fhemmho-vmware-virtual-platform` so `sshd` authentication events populate `/var/log/auth.log` for Elastic Agent (`System` v3.5.0 integration -> `logs-system.auth-*`).
- **Detection Engineering & Tuning:** Duplicated Elastic's prebuilt `Potential External Linux SSH Brute Force Detected` EQL sequence rule, removed internal loopback CIDR exclusions (`127.0.0.0/8`) for lab validation, lowered the sequence threshold from `runs = 60` to `runs = 5` within `maxspan = 30s`, and reduced the rule execution interval to `1 minute`.

---

## 3. Phase 2: Detection & Analysis (5 Ws)
- **WHO:** Source IP `127.0.0.1` attempting authentication against invalid target username `attacker_test` (initiated from local analyst shell session `fhemmho`).
- **WHAT:** Automated rapid-fire failed SSH password authentication burst (`15–25` consecutive `Failed password for invalid user attacker_test` events via `sshd`), triggering the tuned `Potential External Linux SSH Brute Force Detected` EQL sequence rule.
- **WHEN:** Dec 6, 2026 between `17:04 UTC` and `17:44 UTC`.
- **WHERE:**
  - **Target Host:** `fhemmho-vmware-virtual-platform` (Ubuntu Linux, SSH Port `22/tcp`)
  - **Telemetry Source:** `/var/log/auth.log` -> `logs-system.auth-*`
- **WHY (Root Cause & Impact):** Controlled Tier-2 SOC lab simulation validating `MITRE ATT&CK T1110` SSH brute-force telemetry ingestion and EQL sequence alerting. Zero authentication attempts succeeded (`event.outcome: failure`), resulting in no unauthorized access or lateral movement.

---

## 4. Phase 3: Containment, Eradication & Recovery
- **Containment:** Source IP blocking and host isolation were not required as all authentication attempts originated from an authorized local simulation and failed (`0` successful logins). *(In a production external intrusion: block offending source IP at perimeter firewall/security group and verify `event.outcome: success` logs for any compromised accounts.)*
- **Eradication:** Terminated the temporary simulation loop and confirmed no unauthorized SSH keys (`~/.ssh/authorized_keys`) or user accounts were created.
- **Recovery:** Verified continuous `logs-system.auth-*` ingestion and active `1-minute` EQL alerting in Elastic Security.

---

## 5. Phase 4: Post-Incident Activity & Hardening Recommendations
- **Alert Disposition:** Verified alert accuracy, documented engineering changes, and marked the incident as `Closed`.
- **Production Hardening Recommendations:**
  1. **Disable SSH Password Authentication:** Enforce key-based authentication (`PasswordAuthentication no` in `/etc/ssh/sshd_config`) to neutralize credential brute-force attacks.
  2. **Deploy Automated Intrusion Prevention:** Configure `fail2ban` or host firewall rate-limiting on `22/tcp` to automatically ban repeat offenders after 5 failed attempts.
  3. **Maintain Explicit Log Forwarding:** Ensure `rsyslog` or `journald` collection is enforced across all Ubuntu 24.04+ endpoints in Fleet Agent policies.
