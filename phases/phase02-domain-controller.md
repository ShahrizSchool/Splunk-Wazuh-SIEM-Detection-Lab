# Phase 2 Report: Domain Controller
## Goal
Build the domain controller and create the `braavos.soc.homelab` domain. 

## Server
- **Operating system:** Windows Server 2025 Standard Evaluation (Desktop Experience)
- **Computer name:** `DC-SOC`
- **Platform:** VMware Workstation Pro
- **Network:** VMnet8 (NAT)

I chose Desktop Experience so I could manage Active Directory with the graphical tools. Server Core would leave less to attack and patch, which makes it the stronger choice for a real domain controller.

I renamed the server before promoting it, since renaming a domain controller later is more work. The name will also show up in every log this server sends to the SIEM.

## Network settings
- **IP address:** `10.0.100.10`
- **Subnet mask:** `255.255.255.0`
- **Default gateway:** `10.0.100.2`
- **Preferred DNS:** `10.0.100.10`

The gateway is VMware's NAT device, which passes traffic out to the internet. DNS points back to the server itself because it becomes the DNS server for the domain.

The address had to be static before the promotion. Clients will use it to find the domain, so if it changed they would lose DNS and logons.

I confirmed the settings with `ipconfig /all`, then pinged the gateway and `8.8.8.8`. Both replied.

## Promotion
1. Installed the Active Directory Domain Services role
2. Promoted the server and chose to add a new forest
3. Set the root domain to `braavos.soc.homelab`
4. Installed DNS as part of the promotion

I chose a new forest because this lab is separate from my older AD lab. The other options need an existing domain controller to connect to.

## Verification
**DNS resolves the domain**
```
> nslookup braavos.soc.homelab
Name:    braavos.soc.homelab
Address:  10.0.100.10
```

**Windows can locate the domain controller**
```
> nltest /dsgetdc:braavos.soc.homelab
           DC: \\DC-SOC.braavos.soc.homelab
      Address: \\10.0.100.10
     Dom Name: braavos.soc.homelab
  Forest Name: braavos.soc.homelab
The command completed successfully
```

**The server belongs to the domain**
```
> systeminfo | findstr /B /C:"Domain"
Domain:                    braavos.soc.homelab
```

## Result
The domain is running with one domain controller that also handles DNS. I took a snapshot of the clean domain controller so I can return to this point if a later phase breaks something.