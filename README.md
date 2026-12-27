[<Back to Portfolio](https://github.com/RLineham/RLineham)
# Responding to an Incident
Responding to a ticket.

Ticket Details:
| Ticket ID | Alert Message | Severity | Details | Ticket status |
| --- | --- | --- | --- | --- |
| A-2703 | SERVER-MAIL Phishing attempt possible download of malware | Medium | The user may have opened a malicious email and opened attachments or clicked links. | Escalated |

| Ticket comments: |
| --- |
| Alert severity high: the attached file is a known malicious file (verified checking the hash in VirusTotal) and may have been downloaded to a device on the network. The sender details and grammatical errors in the main body of the email also indicate this has been sent by a malicious actor. I escalated the ticket and notified a level-two SOC analyst of the ticket escalation. |

## Additional information:

### Known malicious file hash: 
54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b

-------------------------------------------------

### Email:
From: Def Communications <76tguyhh6tgftrt7tg.su>  <114.114.114.114>
Sent: Wednesday, July 20, 2022 09:30:14 AM
To: <hr@inergy.com> <176.157.125.93> Subject: Re: Infrastructure Egnieer role

Dear HR at Ingergy, 		
I am writing for to express my interest in the engineer role posted from the website. 
There is attached my resume and cover letter. For privacy, the file is password protected. Use the password paradise10789 to open.  		
Thank you, 
Clyde West
Attachment: filename="bfsvc.exe"

-----------------------------------------------

# Incident Handler's Journal

| Date: 29/11/2026 | Entry: #3 (Ticket ID: A-2703) |
| --- | --- |
| Description | Use a playbook to respond to a phishing incident |
| Tool(s) used | SIEM Alerts. Ticketing. Playbooks. |
| The 5 W's | Capture the 5 W's of an incident:<br>- Who: External Malicious actor<br>- What: SERVER-MAIL Phishing attempt possible download of malware, The user may have opened a malicious email and opened attachments or clicked links.<br>- When: July 20, 2022 09:30:14 AM<br>- Where: malicious email received into one inbox <hr@inergy.com> <176.157.125.93>. Malicious email opened and file possibly downloaded on one device.<br>- Why: malicious email containing attachment reached receivers inbox because mail filtering rules either were not in use or did not detect the malicious email, possibly due to a misconfiguration. |
| Additional notes | 1. Alert severity<br>- High: Requires immediate escalation to the appropriate security personnel<br>2. Receiver details<br>- hr@inergy.com<br>- 176.157.125.93<br>3. Sender details: Suspicious sender details<br>- 76tguyhh6tgftrt7tg.su<br>- 114.114.114.114<br>4. Subject line<br>- "Re: Infrastructure Egnieer role"<br>5. Message body: Grammatical and spelling errors<br>6. Attachments or links.<br>- Attachment: filename="bfsvc.exe"<br>- Known malicious file hash: (Confirmed malware) 54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b<br><br>Findings:<br>Due to the nature of the incident and that the attachment is confirmed malicious software, this ticket must be escalated. I escalated the ticket and notified a level-two SOC analyst of the ticket escalation. |