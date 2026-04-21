# IP whitelisting via DNS

## Overview

**Convercus does not use fixed outbound IPs.** Public IPs may change during infrastructure updates.

To keep webhook delivery uninterrupted, Convercus offers DNS-based IP whitelisting. Instead of static IPs, whitelist DNS entries that always resolve to the active NAT Gateway.

This approach ensures firewall rules remain valid even when infrastructure changes, as Convercus updates DNS records whenever NAT Gateway IPs change.

### Summary

You’ll understand how to whitelist Convercus outbound traffic using DNS entries and why this prevents service disruptions when IPs change.

DNS-based whitelisting eliminates manual firewall updates and ensures compatibility with future infrastructure changes.

## DNS entries

Use the following DNS entries in your firewall configuration:

* **ip.staging.convercus.io**
* **ip.production.convercus.io**

Each entry resolves to the public IP address of the active Convercus NAT Gateway.



## How the process works with infrastructure changes

When Convercus changes the active NAT Gateway, the corresponding DNS entry is updated.

Typical flow:

1. A new **staging** cluster is prepared and **ip.staging.convercus.io** is updated.
2. Your systems regularly re-resolve the DNS entry and update firewall rules.
3. After a transition period, **production** is migrated and **ip.convercus.io** is updated.

Because the new IP is already whitelisted from staging, production migration happens without service interruption.
