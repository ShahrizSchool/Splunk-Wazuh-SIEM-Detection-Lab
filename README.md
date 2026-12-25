# SIEM / Detection Lab

**Status:** Phase 1

## Overview

This is a Splunk and Wazuh detection pipeline built around an Active Directory domain I set up from scratch. The domain is the environment being watched, with a domain controller, a joined Windows 11 client, departments, security groups and file shares. Wazuh and Splunk are the monitoring layer on top of it.

Wazuh handles endpoint collection, file integrity monitoring and host-level alerts. Splunk is where the data gets parsed, normalized, enriched, searched and correlated across hosts. Once the pipeline is built, I run real attack techniques against the domain and prove each detection against what I actually did.

The pipeline follows one path from start to finish.

**Collect → Parse → Normalize → Enrich → Index → Detect → Triage → Respond**

## Phase 0 — SOC Fundamentals (done)

- Splunk "Intro to Splunk" course
- Splunk "Using Fields" course
- TryHackMe "Splunk: The Basics"
- TryHackMe "Splunk: Exploring SPL"
- TryHackMe "Investigating with Splunk"
- Setting up a SOC Lab as practice

## Phase 1 — Lab Plan

Plan it on paper before building anything.

- Pick a domain name for the new forest
- Pick a subnet and VMware virtual network that won't collide with the home network or the old AD lab
- Static IP plan (.1 and .2 reserved for VMware NAT)
  - .10 Domain Controller
  - .11 Splunk server
  - .12 Wazuh manager
  - Windows 11 client address
- Turn off VMware DHCP so the DC owns addressing
- Design the OUs, departments and security groups
- Decide which file shares exist and which group controls each one
- Check host resources: CPU, RAM and disk with every VM running at once

## Phase 2 — Domain Controller

- Build a Windows Server 2025 VM
- Set its static IP and point its DNS at itself
- Install the Active Directory Domain Services role
- Promote it to a new forest with DNS
- Verify with `nltest`, `nslookup` and `systeminfo`
- Snapshot the clean DC

## Phase 3 — Directory Structure

- Build the OU tree: top-level OU, department OUs, Users and Workstations under each
- Create security groups per department
- Provision users from a CSV with PowerShell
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

## Phase 6 — Wazuh Manager

- Build an Ubuntu Server VM in VMware Workstation for Wazuh
- Install the Wazuh manager, indexer and dashboard
- Set its static IP and DNS to match the plan
- Change every default credential
- Confirm the Wazuh dashboard is reachable from the client
- Lock down the firewall to only the ports Wazuh needs

## Phase 7 — Wazuh Agents and Sysmon

- Install the Wazuh agent on the DC
- Install the Wazuh agent on the Windows 11 client
- Install Sysmon on both with a known community config
- Confirm both agents are enrolled and reporting
- Confirm Sysmon events show up in Wazuh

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

## Phase 9 — Splunk Server

- Build an Ubuntu Server VM on the lab network
- Install Splunk Enterprise running as a non-root `splunk` user
- Static IP, DNS record and UFW rules for 8000 and 8089
- Create dedicated indexes per source instead of using `main`
- Confirm Splunk Web is reachable from the client

## Phase 10 — Wazuh to Splunk Integration

- Install a Splunk Universal Forwarder on the Wazuh manager
- Forward Wazuh alerts into Splunk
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