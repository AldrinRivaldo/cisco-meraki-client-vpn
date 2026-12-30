# Cisco Meraki Client VPN

[**Meraki 02 · Group Policy & Traffic Shaping →**](https://github.com/AldrinRivaldo/cisco-meraki-group-policy-traffic-shaping)

**Remote access · Windows built-in VPN · L2TP/IPsec**

During an IT infrastructure internship, I configured Cisco Meraki Client VPN and tested the connection from Windows. The Windows client showed **Connected** after **6 minutes 36 seconds** of session time and recorded traffic in both directions.

[Session evidence](#session-evidence) · [Configuration](#configuration) · [Verification worksheet](verification.md)

## Session evidence

[![Windows VPN status showing the connected test profile, duration and traffic counters](evidence/03-session.png)](evidence/03-session.png)

| Profile | Session duration | Bytes sent | Bytes received |
|---|---:|---:|---:|
| `test` | 00:06:36 | 3,042,117 | 22,788,161 |

The duration measures time connected. It does not measure how long the VPN took to establish. The counters show session activity, but they do not identify which internal services responded.

## Configuration

| 01 · Meraki Dashboard | 02 · Windows VPN |
|---|---|
| [![Client VPN enabled in L2TP mode with Meraki Cloud Authentication](evidence/01-gateway.png)](evidence/01-gateway.png) | [![Windows test profile using L2TP/IPsec with a pre-shared key](evidence/02-client.png)](evidence/02-client.png) |
| I enabled the Client VPN server in L2TP mode and selected Meraki Cloud Authentication for user sign-in. | I configured the built-in Windows client for L2TP/IPsec with a pre-shared key. The profile name matches the connected session above. |

All three screenshots are cropped from the original deployment record. Opaque blocks cover the gateway address, client subnet and shared secret. Site and account identifiers are omitted.

## Troubleshooting notes

While investigating connectivity, I used Telnet to check a TCP endpoint. That check could only tell me about a single TCP connection. It could not establish whether VPN negotiation succeeded or whether a provider filtered traffic.

For a repeat test, I would correlate the Windows connection attempt with gateway events, then check the route to an approved application and test its DNS name. The [verification worksheet](verification.md) lists these follow-up checks separately from the captured results.
