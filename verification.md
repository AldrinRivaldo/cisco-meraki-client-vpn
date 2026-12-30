# Remote access verification worksheet

[Back to the case study](README.md)

Use this as a repeatable test plan in an authorized environment. The rows below are proposed checks. No live results are represented.

| Step | Check | What to record privately |
|---|---|---|
| 01 · Baseline | Confirm ordinary connectivity before starting the VPN. Identify the configured VPN mode. | Whether basic connectivity works and which transport the client actually needs |
| 02 · Establishment | Start a fresh session and compare the client message with the gateway event at the same time. | Session established, rejected or no matching event found |
| 03 · Comparison | With permission, repeat from a second network using the same client, profile and account. | Whether the failure follows the network or persists across both |
| 04 · Forwarding | Inspect the selected route for an approved internal destination. | Whether the destination uses the intended tunnel path |
| 05 · Service | Compare an approved service by address and by name. Account for TLS hostname requirements. | Separate transport, name resolution and application results |
| 06 · Policy | Check an allowed resource and a designated negative test target in a lab. | Whether each outcome matches the intended access policy |
| 07 · Recovery | Disconnect and reconnect. Repeat the application test. | Whether access is repeatable and the session closes normally |

## Reading the results

- A difference between access networks narrows the investigation to path-dependent factors. Local firewall rules, NAT behavior and upstream filtering can produce similar symptoms.
- A missing gateway event alone cannot locate a failure. Check log coverage and clock alignment first.
- A successful tunnel with a failing application warrants separate checks of routing, policy, DNS and the application itself.
- A Telnet connection attempt only checks TCP. Never enter credentials into a Telnet test.

Keep raw timestamps, hostnames, accounts, endpoint addresses and logs in the organization's approved private records. Share only a generalized outcome.
