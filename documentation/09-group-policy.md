## DNS

The Domain Name System (DNS) is responsible for resolving domain names and hostnames into IP addresses. It also supports reverse DNS lookups, which allow IP addresses to be resolved into hostnames when the appropriate records are configured.

Understanding how DNS works is important in system administration, especially in an Active Directory environment, where DNS is used to locate Domain Controllers and other network services.

![DNS Tool](../images/dns.png)

## Reverse Lookup Zone

For this activity, I created a Reverse Lookup Zone to enable reverse DNS resolution, allowing IP addresses to be mapped back to their corresponding hostnames.

To create a Reverse Lookup Zone, I right-clicked Reverse Lookup Zones in DNS Manager and selected New Zone. This opened the New Zone Wizard.

![New Zone Wizard](../images/new-zone-wizard.png)

After clicking Next and proceeding with the appropriate default settings, I entered the Network ID for my network. Since my network uses a /24 subnet, the Network ID consists of the first three octets of my IPv4 address, which is 192.168.254.

This creates a reverse lookup zone for the 192.168.254.0/24 network.

![Network ID](../images/network-id.png)

## Update Pointer Record

After creating the Reverse Lookup Zone, I returned to the Forward Lookup Zone (lab.local) and opened the properties of the Host (A) record for LI-DC02-2025.

I then checked the Update associated pointer (PTR) record option to create or update the corresponding reverse DNS record.

A PTR record maps an IP address to a hostname, allowing DNS clients to perform reverse lookups.

![Li-Dc02-2025 PTR](../images/dc02-ptr.png)

After updating the record, I navigated to the Reverse Lookup Zone and verified that the PTR record for LI-DC02-2025 was successfully created.

![Reverse Lookup Zone for Li-Dc02-2025](../images/reverse-lookup-dc02.png)

One of the benefits of configuring a Reverse Lookup Zone is the ability to identify the hostname associated with an IP address. This is useful for network troubleshooting, server identification, and DNS verification.

## New Group Policy Management

On the DNS tab from Tools, I created a new GPO by right clicking the domain and selecting Create a new GPO. For this one, I will name it "Background" because it will be used for enforcing a background on machines.

![New GPO](../images/new-gpo.png)

## Editing the GPO

To edit the GPO, I right clicked Background, clicked on Edit > Policies > Administrative Template > Desktop > Desktop > Desktop Wallpaper

![Desktop Background](../images/desktop-background.png)

To modify the background, click on enable and paste the image path on the wallpaper name. I saved mine on the shared folder.

## Link a Group Policy

To link the group policy, I right clicked on the folder I want to link it to and selected Link a group policy. In this case, I chose the HR folder. After which I selected the GPO I wish to link (Background).

![Link a GPO](../images/link-gpo.png)

