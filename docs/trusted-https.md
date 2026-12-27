# Trusted HTTPS for Proxmox

Status: working — the Proxmox web interface is served over HTTPS with a Let's Encrypt certificate, and the browser warning is gone when I open it by name.

## What this is

Proxmox VE's web interface listens on port 8006 over HTTPS. Out of the box it uses a self-signed certificate, so browsers warn and software like n8n refuses to connect (`unable to verify the first certificate`). This is how I gave the homelab host a certificate that browsers and tools already trust.

## Architecture

```text
                  https://pve.example.com:8006
                              │
          ┌───────────────────┴───────────────────┐
          │                                       │
   Browser on the home LAN                 n8n on the Debian VM
   or a phone over Tailscale                (Proxmox API calls)
          │                                       │
          └───────────────────┬───────────────────┘
                              │
             DNS: pve.example.com  A → private LAN address
                              │
                              ▼
        Proxmox VE host — Dell OptiPlex 3060 Micro
        certificate: Let's Encrypt, issued with the Cloudflare DNS-01 challenge
```

- **Hostname:** `pve.<domain>`, written as `pve.example.com` in this document.
- **DNS:** the A record points at the host's **private LAN address**, so the name only resolves where the LAN is reachable — at home, or through Tailscale/VPN. No port is opened to the internet.
- **Certificate:** Let's Encrypt, issued with the **Cloudflare DNS-01** challenge. No inbound HTTP port is needed for validation.
- **Host:** Dell OptiPlex 3060 Micro (Intel Core i5-8500T, 8 GB RAM), Proxmox VE 7.0.2-6-pve, web UI on port 8006.

## Prerequisites

- A Proxmox VE host reachable on port 8006.
- A domain whose DNS is hosted at Cloudflare.
- A Cloudflare API token that can edit DNS records for that zone only (in Cloudflare: **Zone → DNS → Edit** for the one zone). Keep the token out of git.
- A static private LAN address for the host, so the A record does not go stale.

## How it is configured

What is verified and recorded here:

- The certificate is issued by Let's Encrypt using the Cloudflare DNS-01 challenge.
- During validation, Proxmox adds a temporary TXT record in Cloudflare and waits about 30 seconds for it to propagate before Let's Encrypt checks it.
- The `pve` A record points at the private LAN address, so the hostname is only reachable on the home network or through the VPN.

Still to write down (not recorded yet):

- the exact steps used to create the Let's Encrypt (ACME) account and the Cloudflare DNS plugin/token in Proxmox
- how renewal is scheduled, and how I confirm it renewed
- whether the Cloudflare token is scoped to the one zone

## Certificate and trust considerations

- **Use the hostname, not the IP.** The certificate only matches the name. After the certificate was issued I still had a browser warning because I was opening Proxmox by its LAN IP; switching to `https://pve.example.com:8006` fixed it.
- **DNS-01 proves control of the domain, not of the host.** That is why the certificate works even though the name points at a private address and the host is not reachable from the internet.
- **Let's Encrypt staging first.** Staging has no production rate limits, so it is the safe place to test. I ordered against production straight away and it worked first time, but staging is the better habit.
- **Trust chain.** Clients need to trust Let's Encrypt's roots, which browsers and most systems already do. For n8n this removed the need to turn on "Ignore SSL Issues" — verification stays on.
- **Expiry.** Let's Encrypt certificates last 90 days. Let's Encrypt recommends renewing when 30 days remain.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Browser still warns after the certificate was issued | Opened by IP address | Open `https://pve.example.com:8006` instead |
| n8n: `unable to verify the first certificate` | Client does not trust the certificate (self-signed, or wrong name) | Use the trusted certificate and the matching hostname; do not disable TLS verification |
| Name does not resolve away from home | The A record is a private LAN address | Use it at home or over Tailscale/VPN |
| DNS challenge fails | Token cannot edit DNS, wrong zone, or the TXT record has not propagated | Check the Cloudflare token permission (**Zone → DNS → Edit**), the zone name, and wait ~30 s |
| `Permission check failed (..., Sys.Audit)` | API token authorisation, not TLS | Give the token a read-only role such as `PVEAuditor` — see the [additional case studies](https://github.com/raafae-sj/proxmox-web-interface-troubleshooting/blob/main/case-studies/additional-case-studies.md) |

## Security considerations

- The DNS record points at a **private address**; do not change it to a public IP. That is what keeps the hostname from being a public route into the homelab.
- **DNS-01 needs no inbound port**, so nothing on 80/443 has to be exposed for the certificate.
- Keep the **Cloudflare API token** scoped to DNS edits for the zone and stored only in the ACME configuration on the host. Never commit it.
- Certificate Transparency publishes every certificate's hostname, so **the hostname is not a secret**. The protection is the private address plus the VPN, and least-privilege ACLs on the tailnet.
- Keep the Proxmox host updated.

## Related

- [proxmox-web-interface-troubleshooting](https://github.com/raafae-sj/proxmox-web-interface-troubleshooting): the TLS and API permission errors from the same homelab
- [tailscale](https://github.com/raafae-sj/tailscale): the tailnet policy that limits who can reach port 8006
