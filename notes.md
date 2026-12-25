


## Phase 1 — Problem Statement and Intrusion Story
- Write the problem statement: what this lab detects, for whom, and why
- Define the simulated small company: users, hosts, services, what's worth stealing
- Write the attack chain from initial access to objective
- Map every step to a MITRE ATT&CK technique ID
- For each step, list the log source expected to see it
- Decide the role of each tool: what Wazuh owns, what Splunk owns, and why both
- Draw the architecture diagram

Small accounting firm, This lab end point traffic protecting the accontant, its detecting file integrity monitoring (FIM), vulnerability detection, and active response because there could be internal or external treats trying to hurt the firm. 

2-3 Users all with endpoint detection (only one or two will have the Wazuh for this project though), 
1 Wazuh manager 
1 SIEM 
1 of the accountants will be invloved in (Account manipulation) 
T1098 — Account Manipulation (modifying accounts, credentials, or permissions)

Now I don't know if we can use the below but a suggestion: 
On VM vare, I have a few workstations set up from the Active Directory Lab we did, there a few workstations 
on the active directory. 
