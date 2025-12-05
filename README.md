# SSH Log Analysis & Threat Detection with Splunk

## Executive Summary
In this project, I deployed **Splunk Enterprise** to analyze server logs and investigate a potential security breach. I successfully identified a **Brute Force attack** originating from IP `10.0.0.10` which resulted in a confirmed server compromise.

**Tools Used:** Splunk Enterprise 10.0.2, SPL (Search Processing Language), JSON Log Analysis.

---

## Project Highlights

### 1. The Attack Detection (Brute Force)
I used SPL to filter for repeated authentication failures, identifying **303 failed login attempts** targeting the server.
* **Attacker IP:** `10.0.0.10`
* **Query:** `index="ssh_logs" event_type="Multiple Failed Authentication Attempts" | stats count by id.orig_h`


### 2. Visualizing the Threat
I created dashboards to visualize the attack spike and isolate the rogue actor from normal traffic.
* **Query:** `splunk
index="ssh_logs" event_type="Connection without authentication" 
| timechart count by id.orig_h`


### 3. Incident Escalation (Confirmed Breach)
Further analysis revealed the attacker eventually succeeded. I found **2 successful logins** from the attacker's IP, confirming the server was compromised.
* **Query:** `index="ssh_logs" event_type="Successful SSH Login" id.orig_h="10.0.0.10"`


### 4. Defense & Alerting
To prevent future breaches, I designed a detection rule to trigger whenever an IP attempts **>5 logins in 10 minutes**.
* **Query:** `index="ssh_logs" event_type="Multiple Failed Authentication Attempts" 
| stats count by id.orig_h, id.resp_h`

### Alert Configuration

- **Trigger Condition:** If an IP address generates more than 5 failed login attempts.
- **Time Window:** Within a 10 minute sliding window.
- **Response Action:** Log anomaly and flag IP for blocking.


---

## Conclusion
This project demonstrates end-to-end SOC skills: **Ingesting logs, detecting anomalies with SPL, visualizing threats, and confirming a breach.**
