# Phishing Analysis Tools

### Email Analysis Checklist for Suspicious/Malicious Messages

#### Header Information to Collect:

- Sender email address
- Sender IP address
- Reverse DNS lookup of sender IP
- Email subject line
- Recipient email address (including CC/BCC)
- Reply-to address (if different from sender)
- Date and time of email

#### Body and Attachment Artifacts to Collect:

- URLs contained in the email (resolve shortened links to actual URLs)
- Attachment filename(s)
- Attachment hash values (preferably SHA256; MD5 optional)


## Email header analysis

Some information from emails can be obtained directly from the client (e.g., Gmail, Yahoo), while other details such as sender IP or reply to address require examining the full email header. Tools to simplify header analysis include:

> **Usage:** Copy and paste the entire email header and run the analysis tool. 

1. **Google Admin Toolbox (Messageheader):** Analyzes SMTP headers to identify delivery issues and misconfigurations (link: https://toolbox.googleapps.com/apps/messageheader/analyzeheader) 
2. **Message Header Analyzer:** https://mha.azurewebsites.net/
3. **Sender IP Analysis Tools:** The following tools can help you analyze information about the sender's IP address:
   - **IPinfo.io:** Provides geolocation and contextual information about IP addresse: https://ipinfo.io/ 
   - **Talos Reputation Center:** Provides threat intelligence and IP/domain reputation: https://talosintelligence.com/reputation 
   - **URLScan.io:** Scans and analyzes URLs, capturing page behavior, network requests, and screenshots to identify malicious activity: https://urlscan.io/ You can use other tools that provide the same functionality and more, such as: https://www.url2png.com/ and https://www.wannabrowser.net/ 


## Email body analysis

When analyzing a suspicious email, the body may contain the malicious payload either as URLs or attachments. Links can be extracted manually, either directly from an HTML formatted email or by sifting through the raw email header. URLs can be retrieved manually or with tools:

1. **Manual Method:** Right-click on links in the email (HTML format) and choose **Copy Link Location.**
2. **URL Extractor:** Paste raw email content to extract URLs: https://www.convertcsv.com/url-extractor.htm
3. **CyberChef:** Use the Extract URLs recipe to parse URLs from email content: https://gchq.github.io/CyberChef/

> **Important:** Always identify the root domain of extracted URLs and Check the reputation of both the URLs and their root domains using tools like IPinfo, URLScan.io, or Talos Reputation Center.

### Attachment Handling

If the email contains an attachment:

1. Safely download the attachment (e.g., using the Save button in Thunderbird). Thunderbird is an open-source email client commonly used in analysis environments. It allows analysts to safely download attachments without automatically executing them.

<img src="screenshots/save-attachment.png" alt="Network Example" style="max-width:100%; height:auto;">

2. After you have obtained the attachment, you can then get its hash. You can check the file's reputation with the hash to see if it's a known malicious document. 
```shell
sha256sum "Double Jackpot Slots Las Vegas.dot"
c650f397a9193db6a2e1a273577d8d84c5668d03c06ba99b17e4f6617af4ee83  Double Jackpot Slots Las Vegas.dot
```
3. File Reputation Tools: 
   - **Talos File Reputation:** Lookup file hashes to check known malicious files: https://talosintelligence.com/talos_file_reputation 

   <img src="screenshots/talos-file-rep-2.png" alt="Network Example" style="max-width:100%; height:auto;">
   
   - **VirusTotal:** Analyze files and URLs for malware and share results with the community: https://www.virustotal.com/gui/home/upload 

   <img src="screenshots/virustotal-2.png" alt="Network Example" style="max-width:100%; height:auto;">


### Malware Sandbox Analysis

A malware sandbox allows analysts to safely observe and analyze suspicious attachments from phishing emails. It reveals the file’s behavior, network activity, and Indicators of Compromise (IOCs) without risking production systems.

1. **Any.Run:**  Interactive cloud-based sandbox allowing live behavioral analysis. Supports network, file, process, and registry monitoring directly from a browser interface: https://app.any.run/ 
2. **Hybrid Analysis:** Community driven malware analysis platform using hybrid (static + dynamic) analysis techniques to detect and classify threats: https://hybrid-analysis.com/
3. **Joe Sandbox:**  JJoe Sandbox provides analysts with a wide range of malware analysis capabilities, including live interaction, URL and phishing analysis, AI-based malware detection, rule-based threat detection (YARA/Sigma), MITRE ATT&CK mapping, dynamic script instrumentation, threat intelligence, and automated behavior monitoring in a secure environment: https://www.joesecurity.org/ 


### PhishTool

[PhishTool](https://www.phishtool.com/) is a comprehensive phishing analysis platform designed for SOC analysts, threat intelligence teams, and security researchers. It integrates threat intelligence, OSINT, email metadata, and automated analysis workflows to streamline phishing investigations. A free community edition is available, supporting API integrations such as VirusTotal.

   <img src="screenshots/PhishTool1.png" alt="Network Example" style="max-width:100%; height:auto;">

   <img src="screenshots/PhishTool2.png" alt="Network Example" style="max-width:100%; height:auto;">

   <img src="screenshots/PhishTool3.png" alt="Network Example" style="max-width:100%; height:auto;">

   <img src="screenshots/PhishTool4.png" alt="Network Example" style="max-width:100%; height:auto;">

   <img src="screenshots/PhishTool5.png" alt="Network Example" style="max-width:100%; height:auto;">

   <img src="screenshots/PhishTool6.png" alt="Network Example" style="max-width:100%; height:auto;">
  
 <br>

 # Phishing Prevention

 Phishing mitigation strategies can be mapped to the **MITRE ATT&CK** framework under **M1054**  Software Configuration.

This mitigation focuses on hardening systems and email infrastructure to reduce phishing impact, including:

- Enforcing secure email gateway filtering
- Blocking malicious domains and attachments
- Disabling macros by default
- Restricting execution of untrusted files
- Applying least-privilege access controls

 https://attack.mitre.org/mitigations/M1054/

   <img src="screenshots/prevention.png" alt="Network Example" style="max-width:100%; height:auto;">

### Sender Policy Framework (SPF)
SPF is an email authentication method that helps verify whether a mail server is authorized to send emails on behalf of a domain.

It works by using a DNS TXT record that lists approved sending sources (IP addresses or domains). When an email is received, the recipient’s mail server checks the sender’s domain SPF record to confirm whether the sending server is allowed to send emails for that domain.

If the sending server is authorized, the email is processed normally. If not, it may be flagged or rejected depending on the SPF result.

   <img src="screenshots/prevention1.png" alt="Network Example" style="max-width:100%; height:auto;">

#### SPF Verification Results
- **Pass / Neutral / None** → Email is accepted
- SoftFail / PermError → Email is flagged as suspicious but still delivered
- Fail / TempError → Email is rejected

#### Tools Used
- SPF Surveyor (dmarcian): https://dmarcian.com/spf-survey/
- Google Admin Toolbox (Messageheader): https://toolbox.googleapps.com/apps/messageheader/

#### Example of an SPF Record

```
v=spf1 ip4:127.0.0.1 include:_spf.google.com -all
```
- **v=spf1** → SPF version identifier
- **ip4:127.0.0.1** → Authorized IPv4 address
- **include:_spf.google.com** → Allows Google’s mail servers
- **-all** → Reject all other unauthorized senders

<img src="screenshots/prevention2.png" alt="Network Example" style="max-width:100%; height:auto;">

### DomainKeys Identified Mail (DKIM)

Unlike SPF, which checks the sending server’s IP address, DKIM uses cryptographic signatures. This makes it more reliable, especially when emails are forwarded, because the signature stays with the message.

<img src="screenshots/prevention3.png" alt="Network Example" style="max-width:100%; height:auto;">

#### How DKIM Works

1. The sending mail server signs the email using a private key.
2. This signature is attached to the email header.
3. The receiving mail server looks up the domain’s public key in DNS (DKIM record).
4. The server verifies the signature using the public key.
5. If the keys match, the email is considered authentic. If not, it may be flagged or rejected.

> This ensures:The email was sent by an authorized domain and The content was not altered during transmission.

#### Example DKIM Record

```
v=DKIM1; k=rsa; p=<public_key>
```
- **v=DKIM1** → DKIM version
- **k=rsa** → Encryption algorithm used (RSA is standard)
- **p=** → Public key used to verify the digital signature

The image below is a snippet of an email header that was marked as spam with a DKIM result of permerror, indicating a permanent failure in DKIM verification. This could be the result of an invalid signature, a missing or incorrect DNS record, a forwarding server making a modification, or a misconfiguration in DKIM setup.

<img src="screenshots/prevention4.png" alt="Network Example" style="max-width:100%; height:auto;">

-  DKIM Record Checker: https://dmarcian.com/dkim-inspector/
-  Validator: https://dmarcian.com/dkim-validator/


### Domain-Based Message Authentication, Reporting & Conformance (DMARC)

DMARC is an email authentication standard that builds on SPF and DKIM. It connects the results of both mechanisms and ensures that the sender’s domain matches (alignment) what SPF and DKIM verify.

- Did SPF pass?
- Did DKIM pass?
- Do the verified domains match the “From” address? 

If alignment fails, DMARC tells the receiving server what to do with the email based on the policy defined in the domain’s DNS record.

#### How DMARC Works

- An email is received.
- SPF and DKIM checks are performed.
- DMARC verifies domain alignment.
- The DMARC policy determines whether the email is:
   - Delivered
   - Sent to spam
   - Rejected

#### Example DMARC Record

```
v=DMARC1; p=quarantine; rua=mailto:postmaster@website.com
```
- **v=DMARC1** → DMARC version (required)
- **p=quarantine** → Policy (send failing emails to spam)
- **rua=mailto:postmaster@website[.]com** → Email address to receive aggregate reports

#### Policy Options: 
- **p=none** → Monitor only (no enforcement)
- **p=quarantine** → Send to spam
- **p=reject** → Reject the message completely

<img src="screenshots/prevention5.png" alt="Network Example" style="max-width:100%; height:auto;">

- used Domain Checker https://dmarcian.com/domain-checker/ on microsoft.com 




> — **moh4med404**

