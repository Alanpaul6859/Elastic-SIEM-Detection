# SOC Runbook - Elastic SIEM Detection Alerts

**Author:** Alan Paul (Cybersecurity Intern Candidate)  
**Use Cases:** Credential Stuffing, DNS Tunneling, PowerShell Exploitation  

---

## 1. General Triage Steps

1. **Validate the alert**  
   - Confirm the detection rule that fired.  
   - Check the time window, affected hosts, users, and IPs.  

2. **Check for duplicates / noise**  
   - Have similar alerts fired recently for the same entity?  
   - Is this a known benign pattern (e.g., vulnerability scanner, SSO misconfig)?  

3. **Create or update an incident ticket**  
   - Include rule name, timestamp, host/user/IP, and initial observations.  

---

## 2. Credential Stuffing Alert Handling

**Alert Names:**  
- `Credential Stuffing - High Failed Logins from Single IP`  
- `Credential Stuffing - Multiple Failures Followed by Success`  

### 2.1 Immediate Actions

1. Identify the **source IP** and geolocation if available.  
2. List all **user accounts** targeted from that IP.  
3. Check for users that show a **final successful login** event.

### 2.2 Containment

- If login success is observed:
  - Temporarily **lock the affected account**.  
  - Force a **password reset**.  
  - Invalidate active sessions / tokens.  

- If only failures are observed:
  - Consider **blocking the source IP** at WAF / firewall if clearly malicious.  

### 2.3 Follow-Up

- Inform impacted users (if success occurred).  
- Review MFA status for affected accounts.  
- Improve rate limiting / CAPTCHA on login endpoints if required.

---

## 3. DNS Tunneling Alert Handling

**Alert Names:**  
- `DNS Tunneling - High Query Volume to Single Domain`  
- `DNS Tunneling - Many Unique Subdomains`  

### 3.1 Immediate Actions

1. Identify the **host** generating the suspicious DNS traffic.  
2. Identify the **registered domain** and perform a quick reputation check.  
3. Check if this host has other suspicious events (PowerShell, AV alerts, etc.).  

### 3.2 Containment

- Block the suspicious domain at the DNS server or firewall.  
- Isolate the affected endpoint from the network if compromise is suspected.  

### 3.3 Follow-Up

- Acquire endpoint forensic data (process list, connections, persistence mechanisms).  
- Determine if data exfiltration occurred.  
- Hunt for similar DNS patterns on other hosts.

---

## 4. PowerShell Exploitation Alert Handling

**Alert Names:**  
- `PowerShell - Suspicious Command Line Flags`  
- `PowerShell - Suspicious Execution Followed by Outbound Network`  

### 4.1 Immediate Actions

1. Identify the **user account** and **host** running PowerShell.  
2. Review the **full command line** and script content if available.  
3. Check outbound network connections from that host around the alert time.

### 4.2 Containment

- If clearly malicious:
  - Isolate the endpoint from the network.  
  - Kill the PowerShell process via EDR if available.  

- If uncertain:
  - Contact the system owner / admin to verify if they ran a script.  

### 4.3 Follow-Up

- Run an antivirus / EDR scan on the host.  
- Look for persistence (scheduled tasks, services, registry keys).  
- Hunt for similar PowerShell command lines across the environment.

---

## 5. Documentation and Closure

1. Document all actions in the incident ticket.  
2. Capture screenshots from Elastic SIEM (alerts, timelines) for reporting.  
3. When resolved, close the ticket with:  
   - Root cause.  
   - Impact assessment.  
   - Preventive measures and detection improvements.

This runbook is intentionally concise so that a junior SOC analyst can follow it step-by-step.
