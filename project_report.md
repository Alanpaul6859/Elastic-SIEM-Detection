# Detection Engineering Project Report

**Title:** Detection of Credential Stuffing, DNS Tunneling and PowerShell Exploitation in Elastic SIEM  
**Author:** Alan Paul (Cybersecurity Intern Candidate)  
**Date:** 2025-11-23  

---

## 1. Executive Summary

This project demonstrates how to design and implement practical detection logic in **Elastic SIEM** for three common attack techniques:

1. **Credential Stuffing** against web application login interfaces.  
2. **DNS Tunneling** used for covert command-and-control or data exfiltration.  
3. **PowerShell Exploitation** on Windows endpoints for fileless attacks.

The work includes detection rule design (KQL and EQL), realistic sample data, documentation, and a SOC runbook. The repository is structured as a small, real-world blue-team project suitable for a cybersecurity analyst internship submission.

---

## 2. Environment and Assumptions

- **SIEM Platform:** Elastic SIEM (ELK Stack).  
- **Data Sources:**  
  - Web authentication logs (`logs-web-auth*`).  
  - DNS logs from Packetbeat or DNS servers (`logs-dns*`).  
  - PowerShell / endpoint telemetry (`logs-powershell*`, `winlogbeat-*`).  

For simplicity, the sample data is small but demonstrates how the rules would fire in a real deployment.

---

## 3. Attack Techniques and Detection Strategy

### 3.1 Credential Stuffing

**Threat Description:**  
Attackers reuse large lists of leaked username/password pairs to try to log in to web applications. This produces many failed logins from the same IP across many user accounts.

**Detections Implemented:**  

1. **Threshold Rule:** `Credential Stuffing - High Failed Logins from Single IP`  
   - KQL filters on failed login events.  
   - Threshold on 30 failed logins from the same IP and at least 10 different usernames in 5 minutes.  

2. **EQL Sequence Rule:** `Credential Stuffing - Multiple Failures Followed by Success`  
   - Detects a sequence of failed logins followed by a success from the same IP and username.  

These patterns strongly indicate credential stuffing rather than normal user behaviour.

---

### 3.2 DNS Tunneling

**Threat Description:**  
DNS tunneling tools hide data inside DNS queries by sending many encoded subdomains to a controlled domain.

**Detections Implemented:**  

1. **Threshold Rule:** `DNS Tunneling - High Query Volume to Single Domain`  
   - Detects hosts making hundreds of DNS queries to the same registered domain in a short window.  

2. **Threshold Rule:** `DNS Tunneling - Many Unique Subdomains`  
   - Detects a high cardinality of subdomains under a single registered domain from the same host.  

On real data, thresholds would be tuned based on baseline DNS behaviour.

---

### 3.3 PowerShell Exploitation

**Threat Description:**  
PowerShell is frequently abused for executing obfuscated commands and downloading payloads in memory.

**Detections Implemented:**  

1. **KQL Query Rule:** `PowerShell - Suspicious Command Line Flags`  
   - Looks for `-EncodedCommand`, `-nop`, `-w hidden`, and `-ExecutionPolicy Bypass`.  

2. **EQL Correlation Rule:** `PowerShell - Suspicious Execution Followed by Outbound Network`  
   - Correlates suspicious PowerShell with an outbound network connection to a public IP on the same host within 5 minutes.  

Together, these rules detect both the suspicious process behaviour and its network impact.

---

## 4. Sample Data and Validation

The `sample-data/` folder contains small event sets:

- `web-auth-logs-sample.json` – a few failed logins from a single IP with a final success.  
- `dns-logs-sample.json` – multiple DNS queries from one client to the same domain.  
- `powershell-logs-sample.json` – a suspicious PowerShell command followed by an outbound connection.

These allow basic validation in a lab environment:

1. Index the data into Elasticsearch.  
2. Adjust the rule index patterns to target those indices.  
3. Run the detection rules and confirm that alerts are generated.  

---

## 5. MITRE ATT&CK Mapping

- **Credential Stuffing:**  
  - T1110 – Brute Force (Password Spraying / Credential Stuffing).  

- **DNS Tunneling:**  
  - T1071.004 – Application Layer Protocol: DNS.  

- **PowerShell Exploitation:**  
  - T1059.001 – Command and Scripting Interpreter: PowerShell.  
  - T1055 – Process Injection (when loading payloads in memory, depending on technique).  

---

## 6. Lessons Learned

- Thresholds must be tuned to each environment to minimize false positives.  
- Behaviour-based detections (like repeated failures, unusual subdomain counts) are powerful even without specific threat intel.  
- Correlation between different telemetry sources (process + network) provides stronger signals than single-source detections.  

---

## 7. Conclusion

This project shows practical, hands-on detection engineering skills suitable for a cybersecurity analyst internship. It demonstrates an understanding of attacker behaviour, SIEM content creation, documentation, and basic incident response planning.
