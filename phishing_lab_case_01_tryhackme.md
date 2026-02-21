# # Phishing Analysis Case #1 – TryHackMe Lab

**Scenario:** Several suspicious emails have been forwarded to you from other coworkers. You must obtain details from each email for your team to implement the appropriate rules to prevent colleagues from receiving additional spam/phishing emails. 

**NOTE:** 
- TryHackMe uses **Thunderbird** as the email client to view and analyze the suspicious message.
- All URLs and IP addresses in this report are shown in defanged format to prevent accidental access.
<br>


The email is impersonating **Netflix**, but the sender email is suspicious **JGQ47wazXe1xYVBrkeDg-JOg7ODDQwWdR@JOg7ODDQwWdR-yVkCaBkTNp[.]gogolecloud[.]com**.<br>

<img src="screenshots/lab1_1.png" alt="Network Example" style="max-width:100%; height:auto;"><br>


originating IP: 209[.]85[.]167[.]226 <br>

<img src="screenshots/lab1_2.png" alt="Network Example" style="max-width:100%; height:auto;"><br>


The email appears to come from **gogolecloud[.]com**, but the real sending domain is **etekno[.]xyz**. <br>

<img src="screenshots/lab1_3.png" alt="Network Example" style="max-width:100%; height:auto;"><br>


The email contains a clickable Netflix image that redirects to the shortened URL: hxxps[://]t[.]co/yuxfZm8KPg?amp=1.<br>

<img src="screenshots/lab1_4.png" alt="Network Example" style="max-width:100%; height:auto;"><br>



### Report

1. Block all malicious URLs and IPs at the email gateway and in outbound traffic controls.
2. Alert users about phishing attempts.
3. Enforce SPF, DKIM, and DMARC for email authentication.
4. Update email filters to prevent similar attacks.




  
> — **moh4med404**
