# SIEM / Detection Lab

**Status:** Phase 1

## Overview

This is a Splunk and Wazuh detection pipeline built on top of my [Active Directory Home Lab](https://github.com/ShahrizSchool/Active-Directory-Home-Lab). The domain is already running, with a domain controller, a joined Windows 11 client, IT and Finance departments, security groups and mapped file shares. This project adds the monitoring layer that watches it.

Wazuh handles endpoint collection, file integrity monitoring and host-level alerts. Splunk is where the data gets parsed, normalized, enriched, searched and correlated across hosts. Once the pipeline is built, I run real attack techniques against the domain and prove each detection against what I actually did.

The pipeline follows one path from start to finish.

**Collect → Parse → Normalize → Enrich → Index → Detect → Triage → Respond**

## Phase 0 — SOC Fundamentals (done)

- Splunk "Intro to Splunk" course
- Splunk "Using Fields" course
- TryHackMe "Splunk: The Basics"
- TryHackMe "Splunk: Exploring SPL"
- TryHackMe "Investigating with Splunk"
- "Setting up a SOC Lab" equivalent done hands-on instead of through the paywalled room
  - Splunk Enterprise installed on a test VM, running as a non-root `splunk` user
  - Splunk Web reachable from the host through port forwarding (8000, 8089)
  - `/var/log/auth.log` ingested and confirmed searchable

## Phase 1 — Lab Plan

Plan it on paper before building, same as the AD lab.

- Assign static IPs on 10.0.100.0/24 for the Splunk server and Wazuh manager (avoid .1 and .2, VMware NAT; .10 is the DC)
- Add DNS records for both servers on the DC
- Check host resources: CPU, RAM and disk with every VM running at once
- Decide which hosts get a Wazuh agent (DC and Windows 11 client to start)
- Time sync: every host follows the DC, so timestamps line up across sources
- Snapshot the AD lab as a clean baseline before adding anything
- Draw the architecture diagram

## Phase 2 — Wazuh Manager

- Import the Wazuh OVA into VMware Workstation
- Set its static IP and DNS to match the plan
- Change every default credential
- Confirm the Wazuh dashboard is reachable from the IT client
- Lock down the firewall to only the ports Wazuh needs

## Phase 3 — Wazuh Agents and Sysmon

- Install the Wazuh agent on the DC
- Install the Wazuh agent on the Windows 11 client
- Install Sysmon on both with a known community config
- Confirm both agents are enrolled and reporting
- Confirm Sysmon events show up in Wazuh

## Phase 4 — Windows Auditing

Windows doesn't log much by default. This phase turns on the logs the detections will need.

- Build an Advanced Audit Policy GPO
  - Logon and logoff
  - Account management and security group changes
  - Process creation with command line
  - File share and file system object access
- Link it to the Domain Controllers OU and the Workstations OUs
- Add SACLs on the IT and Finance shares so file access gets logged
- Turn on Wazuh FIM with who-data for the share folders, so changes show the username
- Verify each event ID actually appears with `gpresult` and Event Viewer before moving on

## Phase 5 — Splunk Server

- Build an Ubuntu Server VM on the lab network
- Install Splunk Enterprise running as a non-root `splunk` user
- Static IP, DNS record and UFW rules for 8000 and 8089
- Create dedicated indexes per source instead of using `main`
- Confirm Splunk Web is reachable from the IT client

## Phase 6 — Wazuh to Splunk Integration

- Install a Splunk Universal Forwarder on the Wazuh manager
- Forward Wazuh alerts into Splunk
- Forward Windows Security and Sysmon logs into Splunk
- Install the matching Splunk add-ons
- Confirm events from every host are searchable in Splunk

## Phase 7 — Parse, Normalize, Enrich

- Verify sourcetypes and field extractions on real events
- Normalize field names to the Splunk Common Information Model (CIM)
- Enrich with a user and asset lookup (department, group, workstation), built from the AD lab's provisioning CSV
- Confirm retention and index sizes fit the lab disk

## Phase 8 — Baseline and Validation

- Run normal activity: logons, drive access, file edits by IT and Finance users
- Document what normal looks like in each source
- Confirm nothing is missing end to end, from the event on the host to the search in Splunk
- Snapshot every VM as the "ready for testing" baseline

## Phase 9 — Detection Testing

- Run attack techniques against the domain with Atomic Red Team and real tools
- Log each test with technique, command, host and timestamp
- Map each test to a MITRE ATT&CK technique ID
- Write SPL detections and validate them against the test log
- Tune false positives against the Phase 8 baseline
- Triage dashboard and a short runbook per alert

## Phase 10 — Documentation and Portfolio

- Final architecture diagram
- Writeup for each phase with screenshots and the troubleshooting written down
- Lessons learned
- Move Splunk from coursework to the resume Skills line once this is done