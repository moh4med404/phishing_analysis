# # Phishing Analysis Case #2 – TryHackMe Lab

**Scenario:** Several suspicious emails have been forwarded to you from other coworkers. You must obtain details from each email for your team to implement the appropriate rules to prevent colleagues from receiving additional spam/phishing emails. 

**NOTE:** 
- A malicious attachment from a phishing email was uploaded to Any.run for analysis.
- All IP addresses in this report are shown in defanged format.
<br>



<img src="screenshots/lab2_1.png" alt="Network Example" style="max-width:100%; height:auto;"><br>

- **AnyRun classify this email as:** Suspicious activity
- **we have pdf file attachment:** Payment-updateid.pdf
- **MD5 hash:** 4a2775eae2ebef41901a3f08d3b857c8
- **Start time:** 22.07.2021, 05:45
<br>

When the hash was submitted to VirusTotal, 14 out of 63 engines flagged it as a **Trojan**.
The reported threat categories include **Trojan** and **Phishing**.<br>

<img src="screenshots/lab2_2.png" alt="Network Example" style="max-width:100%; height:auto;"><br>


**Threat Details Observations**
- The **Suricata IDS triggered** an alert: ET INFO TLS Handshake Failure, indicating potentially suspicious network activity.
- The process responsible was **svchost.exe (PID: 1776)**, classified as Potentially Bad Traffic.
- Connection details:
    - **Source IP:** 2[.]16[.]107[.]83
    - **Source Port:** 443
    - **Destination IP:** 192[.]168[.]100[.]108
    - **Destination Port:** 49935

<img src="screenshots/lab2_3.png" alt="Network Example" style="max-width:100%; height:auto;"><bri>
<img src="screenshots/lab2_4.png" alt="Network Example" style="max-width:100%; height:auto;"><bri>


### Report

1. Block all malicious URLs, IPs, and any suspicious connections.
2. Alert users about phishing emails and malicious attachments.
3. Investigate suspicious processes like **svchost.exe (PID 1776)** for system interaction and network activity.
4. Enforce SPF, DKIM, and DMARC for email authentication.
5. Update email filters and security rules to detect similar threats.



  
> — **moh4med404**
