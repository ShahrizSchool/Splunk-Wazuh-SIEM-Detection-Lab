# SIEM / Detection Lab
## Overview
This is a Splunk and Wazuh detection pipeline built in a home lab around one intrusion story that I run myself. Because I execute every step of the attack, I know exactly what happened and when.

Wazuh handles endpoint collection and host-based alerting. Splunk is where the data gets parsed, normalized, enriched, searched and turned into detections. MITRE ATT&CK ties it together, so every detection maps back to a technique in the attack chain.

The pipeline follows one path from start to finish.

**Collect → Parse → Normalize → Enrich → Index → Detect → Triage → Respond**

## Phase 0 — SOC Fundamentals
- Splunk "Intro to Splunk" course
- Splunk "Using Fields" course
- TryHackMe "Splunk: The Basics"
- TryHackMe "Splunk: Exploring SPL"
- TryHackMe "Investigating with Splunk"
- "Setting up a SOC Lab" equivalent done hands-on instead of through the paywalled room

## Phase 1 — Problem Statement and Intrusion Story
- Write the problem statement: what this lab detects, for whom, and why
- Define the simulated small company: users, hosts, services, what's worth stealing
- Write the attack chain from initial access to objective
- Map every step to a MITRE ATT&CK technique ID
- For each step, list the log source expected to see it
- Decide the role of each tool: what Wazuh owns, what Splunk owns, and why both
- Draw the architecture diagram

## Phase 2 — Lab Environment
- Plan the network: isolated internal network for victims and attacker, nothing bridged to the LAN
- Linux victim server
- Windows victim endpoint
- Attacker VM (Kali or similar)
- Time sync (NTP) across every host so timestamps line up
- Clean snapshots of every VM before any attack runs
- Resource check on the host machine (RAM and CPU for all VMs at once)

## Phase 3 — Collect (Wazuh Deployment)
- Stand up the Wazuh manager 
- Change default credentials and lock down the dashboard
- Install Wazuh agents on the Linux and Windows victims
- Install Sysmon on Windows with a known config
- Confirm agents report in and alerts fire on a harmless test
- Forward Wazuh alerts into Splunk
- Dedicated Splunk indexes per source instead of dumping everything into `main`

## Phase 4 — Parse, Normalize, Enrich, Index
- Set sourcetypes correctly for every data source
- Install the matching Splunk add-ons (Sysmon, Linux, Wazuh)
- Verify field extractions on real events
- Normalize field names to the Splunk Common Information Model (CIM)
- Enrich with an asset lookup (hostname, owner, criticality)
- Enrich with GeoIP or a small threat intel list
- Confirm retention and index sizes fit the lab disk

## Phase 5 — Execute the Intrusion Story
- Run the attack chain step by step from the attacker VM
- Use Atomic Red Team for techniques that fit it
- Use real attacker tooling (Hydra and similar) for the rest
- Log a ground truth timeline: technique, command, host, exact timestamp
- Confirm each step shows up in the raw logs before writing any detection
- Revert snapshots and rerun to make sure results repeat

## Phase 6 — Detect
- One SPL detection per ATT&CK technique in the story
- Save each as a scheduled search or alert
- Validate every detection against the ground truth timeline
- Test against a second tool or variation to catch overfitting
- Measure and tune false positives with normal activity running
- Store detections as code in the repo with notes on logic and known gaps
- ATT&CK coverage map showing what's detected and what isn't

## Phase 7 — Triage and Respond
- Triage dashboard in Splunk for the alerts from Phase 6
- A short runbook per alert: what it means, what to check, when to escalate
- Walk the full incident from first alert to scope
- Try Wazuh active response on one safe technique (e.g. blocking a brute-force IP)
- Write the incident report as if handing it to a manager

## Phase 8 — Expand Log Sources
- Add Aldebaran as a log source through a Splunk Universal Forwarder
- Keep the SIEM and the monitored hosts on separate machines
- Write at least one detection that uses Aldebaran's logs

## Phase 9 — Documentation and Portfolio
- Final architecture diagram
- Writeup for each phase with screenshots and what went wrong
- Lessons learned
- Clean, readable repo structure
- Move Splunk from coursework to the resume Skills line once this is done