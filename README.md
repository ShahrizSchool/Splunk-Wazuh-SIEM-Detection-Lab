# SIEM / Detection Lab
## Overview
This is a Splunk and Wazuh detection pipeline built around an Active Directory domain I set up from scratch. The domain is the environment being watched, with a domain controller, a joined Windows 11 client, departments, security groups and file shares. Wazuh and Splunk are the monitoring layer on top of it.

Wazuh handles endpoint collection, file integrity monitoring and host-level alerts. Splunk is where the data gets parsed, normalized, enriched, searched and correlated across hosts. Once the pipeline is built, I run real attack techniques against the domain and prove each detection against what I actually did.

Splunk and the Wazuh manager share one server to save host resources. In a real deployment they should be separated, so one crash or compromise doesn't take out collection and search together.

The pipeline follows one path from start to finish.

**Collect → Parse → Normalize → Enrich → Index → Detect → Triage → Respond**

## Phase 0 — SOC Fundamentals
- Splunk "Intro to Splunk" course
- Splunk "Using Fields" course
- TryHackMe "Splunk: The Basics"
- TryHackMe "Splunk: Exploring SPL"
- TryHackMe "Investigating with Splunk"
- Setting up a SOC Lab as practice

## Phase 1 — Lab Plan
Plan it on paper before building anything.

- Domain is `braavos.soc.homelab`, a single forest with one domain controller
- Subnet is `10.0.100.0/24` on VMnet8
- Confirm the home network doesn't overlap with that subnet
- Static IP plan (.1 and .2 reserved for VMware NAT)
  - .10 Domain Controller
  - .11 Monitoring server (Splunk and Wazuh manager)
  - Windows 11 client, assigned in Phase 4
  - Attacker VM, assigned in Phase 13
- Turn off VMware DHCP so it can't hand out addresses, since every machine is static
- Three departments (Cyber, Accounting and IT), each with its own OU and security group

[Phase 1 report](phases/phase01-lab-plan.md)

## Phase 2 — Domain Controller
I built the domain controller and created the domain.
 
- Installed Windows Server 2025 on a VM named `DC-SOC`
- Set its static IP to `10.0.100.10` and pointed its DNS at itself
- Promoted it to a new forest, `braavos.soc.homelab`, with DNS
- Verified the domain with `nltest`, `nslookup` and `systeminfo`
- Took a snapshot of the clean domain controller
 
[Phase 2 report](phases/phase02-domain-controller.md)

## Phase 3 — Directory Structure
- Build the OU tree: top-level OU, department OUs, Users and Workstations under each
- Create security groups per department
- Provision users from a CSV with PowerShell
- Decide which file shares exist and which group controls each one
- Create the department file shares on the DC
- Control access with security groups at both the share and NTFS layers

## Phase 4 — Windows Client
- Build a Windows 11 Pro VM
- Set its static IP and point its DNS at the DC
- Verify reachability with `ping` and `nslookup` before joining
- Join the domain and move the computer object into the right Workstations OU
- Log in as a domain user to prove the whole chain works

## Phase 5 — Group Policy
- Password policy at the domain level
- Account lockout policy
- Drive mapping GPOs, one per department, linked to that department's Users OU
- Verify each one on the client with `gpresult`
- Snapshot the finished domain as the baseline before adding monitoring

## Phase 6 — Monitoring Server and Wazuh Manager
- Build one Ubuntu Server VM in VMware Workstation for both Wazuh and Splunk
- Set its static IP and DNS to match the plan
- Keep it off the domain, so a compromised DC doesn't hand over the monitoring server
- Install the Wazuh manager only, since Splunk covers what the indexer and dashboard do
- Change every default credential
- Confirm the manager service is running
- Open 1514 and 1515 in UFW, only to the DC and the Windows 11 client

## Phase 7 — Wazuh Agents and Sysmon
- Install the Wazuh agent on the DC
- Install the Wazuh agent on the Windows 11 client
- Install Sysmon on both with a known community config
- Confirm on the manager that both agents are enrolled and reporting
- Confirm on the manager that Sysmon events are arriving

## Phase 8 — Windows Auditing
Windows doesn't log much by default. This phase turns on the logs the detections will need.

- Build an Advanced Audit Policy GPO
  - Logon and logoff
  - Account management and security group changes
  - Process creation with command line
  - File share and file system object access
- Link it to the Domain Controllers OU and the Workstations OUs
- Add SACLs on the department shares so file access gets logged
- Turn on Wazuh FIM with who-data for the share folders, so changes show the username
- Verify each event ID actually appears in Event Viewer before moving on

## Phase 9 — Splunk
- Install Splunk Enterprise on the monitoring server, running as a non-root `splunk` user
- Add a DNS record for the server
- Open 8000 in UFW only to the management machine, and keep 8089 closed until something needs it
- Create dedicated indexes per source instead of using `main`
- Confirm Splunk Web is reachable from the management machine and blocked from the client

## Phase 10 — Wazuh to Splunk Integration
- Give the `splunk` user read access to Wazuh's `alerts.json`
- Have Splunk read `alerts.json` straight from disk, with no forwarder needed on a shared server
- Forward Windows Security and Sysmon logs into Splunk
- Install the matching Splunk add-ons
- Confirm events from every host are searchable in Splunk

## Phase 11 — Parse, Normalize, Enrich
- Verify sourcetypes and field extractions on real events
- Normalize field names to the Splunk Common Information Model (CIM)
- Enrich with a user and asset lookup (department, group, workstation), built from the provisioning CSV
- Confirm retention and index sizes fit the lab disk

## Phase 12 — Baseline and Validation
- Run normal activity: logons, drive access, file edits by users in each department
- Document what normal looks like in each source
- Confirm nothing is missing end to end, from the event on the host to the search in Splunk
- Snapshot every VM as the "ready for testing" baseline

## Phase 13 — Detection Testing
- Build an attacker VM on the lab network, so attacks show up under its own address
- Run attack techniques against the domain with Atomic Red Team and real tools
- Log each test with technique, command, host and timestamp
- Map each test to a MITRE ATT&CK technique ID
- Write SPL detections and validate them against the test log
- Tune false positives against the Phase 12 baseline
- Triage dashboard and a short runbook per alert

## Phase 14 — Documentation and Portfolio
- Final architecture diagram
- Writeup for each phase with screenshots and the troubleshooting written down
- Lessons learned