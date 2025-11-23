# Elastic SIEM Detection Engineering Project

**Title:** Detection of Credential Stuffing, DNS Tunneling, and PowerShell Exploitation in Elastic SIEM  
**Author:** Alan Paul (Cybersecurity Intern Candidate)  
**Date:** 2025-11-23  

---

## 1. Project Overview

This repository contains a realistic, internship-ready security monitoring project built on **Elastic SIEM (ELK Stack)**.

The goal of this project is to detect three common attack techniques:

1. **Credential Stuffing** (web application / SSO login abuse)  
2. **DNS Tunneling** (data exfiltration / C2 over DNS)  
3. **PowerShell Exploitation** (fileless attacks and in-memory payloads)

The project shows how a junior **Cybersecurity Analyst** can design, implement, validate, and document detections in a SIEM environment.

---

## 2. Repository Structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── detections
│   ├── credential_stuffing_threshold.ndjson
│   ├── credential_stuffing_sequence.eql.ndjson
│   ├── dns_tunneling_volume_threshold.ndjson
│   ├── dns_tunneling_subdomain_cardinality.ndjson
│   ├── powershell_suspicious_args.ndjson
│   └── powershell_network_correlation.eql.ndjson
├── sample-data
│   ├── web-auth-logs-sample.json
│   ├── dns-logs-sample.json
│   └── powershell-logs-sample.json
└── docs
    ├── project_report.md
    ├── soc_runbook.md
    └── architecture.md
```

- **detections/** – Elastic Security detection rules (KQL and EQL) ready to import via the Detection Engine.  
- **sample-data/** – Synthetic but realistic logs showing attack scenarios.  
- **docs/** – Detailed project documentation, including report, architecture and SOC runbook.

---

## 3. Use Cases Covered

### 3.1 Credential Stuffing

Detects:
- High volume of failed logins from a single IP against many accounts.
- Sequences of multiple failures followed by a success from the same IP and username.

### 3.2 DNS Tunneling

Detects:
- Extremely high volume of DNS queries from a host to a single registered domain.
- Very high number of **unique subdomains** under the same domain from a single host (common in tunneling tools).

### 3.3 PowerShell Exploitation

Detects:
- Suspicious PowerShell command-line flags (e.g. `-EncodedCommand`, `-nop`, `-w hidden`, `-ExecutionPolicy Bypass`).
- Correlation between suspicious PowerShell and outbound network connections to public IPs.

---

## 4. How to Use This Repository

### 4.1 Import Detection Rules into Elastic

1. Open **Kibana → Security → Detect → Rules**.  
2. Click **Import rules**.  
3. Select `.ndjson` files from the `detections/` folder.  
4. Review and enable the rules.

You can import rules one-by-one or zip them yourself and import as a bundle.

> Note: The rules use generic index patterns like `logs-*`, `filebeat-*`, `packetbeat-*`, `winlogbeat-*`. Adjust them to match your environment if required.

### 4.2 Load Sample Data

The `sample-data/` folder contains JSON-formatted logs you can index into Elasticsearch for demo / testing.

Example (using `curl` and a local cluster):

```bash
# Web authentication logs
curl -H "Content-Type: application/x-ndjson" -XPOST "http://localhost:9200/logs-web-auth/_bulk" --data-binary "@sample-data/web-auth-logs-sample.json"

# DNS logs
curl -H "Content-Type: application/x-ndjson" -XPOST "http://localhost:9200/logs-dns/_bulk" --data-binary "@sample-data/dns-logs-sample.json"

# PowerShell / process logs
curl -H "Content-Type: application/x-ndjson" -XPOST "http://localhost:9200/logs-powershell/_bulk" --data-binary "@sample-data/powershell-logs-sample.json"
```

Then adjust the rule index patterns to match:
- `logs-web-auth` for web authentication
- `logs-dns` for DNS
- `logs-powershell` or `winlogbeat-*` for PowerShell

### 4.3 Demonstration / Interview Walkthrough

During an interview, you can walk through:

1. The **threat scenario** (attacker behaviour).  
2. The **log sources** and fields used.  
3. The **KQL/EQL logic** of each rule.  
4. How the **sample data** triggers the alerts.  
5. The **SOC runbook** steps from `docs/soc_runbook.md`.  

This shows strong practical understanding of detection engineering and SOC workflows.

---

## 5. Skills Demonstrated

- SIEM content development (Elastic SIEM).  
- Threat detection logic design (KQL/EQL).  
- Mapping to attacker techniques (MITRE ATT&CK T1110, T1071.004, T1059.001, etc.).  
- Documentation: project report, architecture, SOC procedures.  
- Incident analysis & response planning.

---

## 6. About the Author

**Name:** Alan Paul  
**Role:** Cybersecurity Intern Candidate  

This project was created as part of a cybersecurity internship application to demonstrate practical blue-team and detection engineering skills using Elastic SIEM.
