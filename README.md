# Cisco Meraki Client VPN

**Field notes · Remote access · Network troubleshooting**

I configured and tested Cisco Meraki Client VPN during an IT infrastructure internship. While investigating a connectivity issue, I used Telnet to check whether a TCP connection could be established. The key question was how much that single test could tell me about the VPN.

[Diagnostic checklist](verification.md) · [Evidence limits](#what-the-test-established)

## Where a connection can fail

This diagram separates the stages of a remote access session. It illustrates the troubleshooting process and omits the original network layout.

```mermaid
flowchart TD
    A[Remote client] --> B{VPN session established?}
    B -->|No| C[Compare client errors and gateway events]
    B -->|Yes| D{Approved service reachable by IP?}
    D -->|No| E[Check route, access policy and service]
    D -->|Yes| F{Also reachable by name?}
    F -->|No| G[Check DNS response and resolver]
    F -->|Yes| H[Verify application sign-in]
```

## What the test established

| Question | Evidence and limits |
|---|---|
| What did I do? | Configured the client VPN, tested connectivity and used Telnet as a TCP diagnostic. |
| Could the access provider be filtering traffic? | I considered this possibility. The available evidence does not establish where traffic was dropped. |
| Did the TCP check verify the VPN? | A TCP connection tests one destination and port. It cannot confirm UDP delivery, VPN negotiation, authentication or access to an internal service. |
| What would narrow the diagnosis? | Compare the same client on two approved networks and correlate each attempt with gateway events. |

## How I would verify recovery

I would first confirm a fresh VPN session, then open an approved application through the tunnel. I would repeat the test by name to catch DNS problems and confirm that the client can only reach resources within its assigned access policy.

The [verification worksheet](verification.md) separates proposed checks from the work recorded above. No production configuration, screenshots, credentials or identifying network details are included.
