# # Phishing Analysis Case #3 – TryHackMe Lab

**Scenario:** A Sales Executive at Greenholt PLC received an email that he didn't expect to receive from a customer. He claims that the customer never uses generic greetings such as "Good day" and didn't expect any amount of money to be transferred to his account. The email also contains an attachment that he never requested. He forwarded the email to the SOC (Security Operations Center) department for further investigation. 

**NOTE:** 
- TryHackMe uses **Thunderbird** as the email client to view and analyze the suspicious message.
- All URLs and IP addresses in this report are shown in defanged format to prevent accidental access.
<br>

We have ... <br>
1. **Transfer Reference Number:** 09674321
2. **Email from:** Mr. James Jackson his **email:** is info@mutawamarine.com
3. **Email address will receive a reply to this email:** info.mutawamarine@mail.com

<img src="screenshots/lab3_1.png" alt="Network Example" style="max-width:100%; height:auto;"><br>

**Originating IP:** 192[.]119[.]71[.]157

<img src="screenshots/lab3_2.png" alt="Network Example" style="max-width:100%; height:auto;"><br>

**owner of the Originating IP:** Hostwinds LLC

<img src="screenshots/lab3_3.png" alt="Network Example" style="max-width:100%; height:auto;"><br>

The attachment was downloaded in a virtual machine (VM) to safely obtain its hash for analysis.
```shell
 sha256sum "SWT_#09674321____PDF__.CAB" 
```
<img src="screenshots/lab3_4.png" alt="Network Example" style="max-width:100%; height:auto;"><br>

VirusTotal flagged 47/67 engines, labeling it as Trojan.Msil/Loki. The file has appeared under multiple names and formats including CAB, RAR, TXT, and PDF, and is associated with Trojan and ransomware families.

<img src="screenshots/lab3_5.png" alt="Network Example" style="max-width:100%; height:auto;"><br>
<img src="screenshots/lab3_6.png" alt="Network Example" style="max-width:100%; height:auto;"><br>



### Report

1. Block all malicious URLs, IPs, and any suspicious connections.
2. Alert users about phishing emails and malicious attachments.
3. Investigate the attachment more.
4. Enforce SPF, DKIM, and DMARC for email authentication.
5. Update email filters and security rules to detect similar threats.



  
> — **moh4med404**
