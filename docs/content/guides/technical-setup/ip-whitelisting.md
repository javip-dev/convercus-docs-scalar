# IP Whitelisting via DNS

Convercus does not rely on fixed outbound IP addresses. To keep webhook delivery working across infrastructure changes, whitelist the DNS entries that resolve to the active NAT gateway instead of pinning static IPs.

## DNS Entries

Use these DNS names in your firewall configuration:

- `ip.staging.convercus.io`
- `ip.production.convercus.io`

## How It Works

When Convercus changes the active NAT gateway, the corresponding DNS record is updated.

Typical flow:

1. A new staging cluster is prepared and `ip.staging.convercus.io` is updated.
2. Your systems re-resolve the DNS entry and refresh the effective firewall target.
3. Production is migrated and `ip.production.convercus.io` is updated.

This avoids manual firewall maintenance tied to individual public IP changes.
