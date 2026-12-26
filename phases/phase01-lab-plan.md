# Phase 1 Report: Lab Plan
## Goal
Plan the lab on paper before building anything. This phase settles the domain, the network, where each server sits and which ports need to be open. Nothing has been built yet.

## Domain
- **Domain name:** `braavos.soc.homelab`
- **Structure:** single forest, single domain, one domain controller
- **Departments:** Cyber, Accounting, IT

Each department gets its own OU with Users and Workstations under it, plus its own security group. More OUs can be added as the project grows.

## Network
- **Subnet:** `10.0.100.0/24`
- **VMware network:** VMnet8 (NAT)
- **Addressing:** static on every machine, with VMware DHCP turned off

Address plan

- `10.0.100.1` VMware host adapter
- `10.0.100.2` VMware NAT gateway
- `10.0.100.10` Domain controller
- `10.0.100.11` Monitoring server (Splunk and Wazuh manager)
- Windows 11 client, assigned in Phase 4
- Attacker VM, assigned in Phase 13

The first draft used `20.0.100.0/24`. That range is public address space, not private. Splunk could have treated my own machines as external hosts, which would break any detection that depends on internal versus external traffic. I moved to `10.0.100.0/24`, which falls inside the private ranges defined in RFC 1918.

The Windows 11 client will use the domain controller for DNS. A public resolver like 8.8.8.8 has no record of `braavos.soc.homelab`, so the client would never find the domain controller and the join would fail.

## Architecture

```mermaid
flowchart LR
    ATT[Attacker VM] -. attacks .-> DC
    ATT -. attacks .-> WIN
    subgraph AD[braavos.soc.homelab]
        DC[Domain controller<br/>.10]
        WIN[Windows 11 client]
    end
    subgraph MON[Monitoring server .11]
        WAZ[Wazuh manager] -- alerts.json --> SPL[Splunk]
    end
    DC -- agent, 1514 --> WAZ
    WIN -- agent, 1514 --> WAZ
```

## Key decisions
**Splunk and the Wazuh manager share one server.** Wazuh collects from the endpoints and raises alerts. Splunk reads those alerts from disk, then searches and correlates across hosts. I combined them to save host resources in a small lab.

In a real deployment they should be separated. On a shared server, one crash or compromise takes out collection and search together, and the two tools compete for the same CPU, memory and disk.

**The monitoring server doesn't join the domain.** If an attacker takes over the domain controller, they shouldn't get the monitoring server with it.

**Only the Wazuh manager gets installed.** Wazuh also ships with an indexer and a dashboard for storing and viewing alerts. Splunk already does both jobs here, so running them would use memory for no gain. The tradeoff is that I can't check alerts in a Wazuh dashboard. I'll confirm them on the manager itself before looking in Splunk.

**The attacker VM sits on the lab network.** Its attacks will show up in the logs under its own address instead of a translated one.

## Ports
All of these are on the monitoring server.

**Wazuh manager**
- `1514/tcp` for agent events, allowed from the domain controller and the Windows 11 client
- `1515/tcp` for agent enrollment, allowed from the same two machines

**Splunk**
- `8000/tcp` for Splunk Web, allowed from the management machine only
- `8089/tcp` for Splunk management, closed until needed

Rules will be limited by source address, so an open port isn't open to the whole subnet.

## Still open
- Which machine will manage the monitoring server
- How the full Windows Security and Sysmon logs reach Splunk, since `alerts.json` only holds events that matched a Wazuh rule
- File shares and the groups that control them, decided in Phase 3
- Confirm VMware DHCP is off on VMnet8
