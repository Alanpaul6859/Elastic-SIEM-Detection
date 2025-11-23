# Elastic SIEM Architecture Overview for This Project

**Author:** Alan Paul (Cybersecurity Intern Candidate)  

---

## 1. High-Level Design

The architecture assumed for this project is a typical Elastic SIEM deployment:

- **Elastic Agents / Beats** collect logs from endpoints, servers, and network devices.  
- Data is sent to **Elasticsearch** for storage and search.  
- **Kibana** provides visualizations and hosts the **Elastic Security** app.  
- The **Detection Engine** runs rules (KQL/EQL/threshold) to generate alerts.  

---

## 2. Data Flow

1. **Web Authentication Logs**  
   - Collected from web servers or identity providers.  
   - Indexed into indices like `logs-web-auth*`.  
   - Used by credential stuffing rules.

2. **DNS Logs**  
   - Collected from DNS servers or Packetbeat.  
   - Indexed into `logs-dns*` or `packetbeat-*`.  
   - Used by DNS tunneling rules.

3. **Endpoint / PowerShell Logs**  
   - Collected from Windows Event Logs (Winlogbeat / Elastic Agent) and endpoint security tools.  
   - Indexed into `logs-powershell*`, `winlogbeat-*`, or `logs-endpoint.events*`.  
   - Used by PowerShell and correlation rules.

---

## 3. Detection Engine

- The rules in `detections/` are imported into the **Elastic Security Detection Engine**.  
- Rules are scheduled (e.g., run every 5 minutes) over a look-back window (e.g., last 10 minutes).  
- When rule conditions are met, alerts are stored as documents and displayed in the **Alerts** UI.

---

## 4. Analyst Workflow

1. An alert is generated (e.g., credential stuffing).  
2. Analyst opens the alert in Elastic Security and reviews the context (source IP, affected user, host).  
3. Analyst follows the **SOC Runbook** from `docs/soc_runbook.md`.  
4. If required, incident escalates to senior analysts or incident response.  

This architecture mirrors real-world SOC environments and shows how a cybersecurity analyst would interact with the SIEM and detection content.
