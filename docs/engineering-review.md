# IP-005 · Handoff and evidence review

## Provider change

```mermaid
flowchart TB
  A[Previous provider] --> B[Two bonded Ethernet ports]
  B --> C[Tagged VLAN handoff]
  D[New provider] --> E[Two bonded Ethernet ports]
  E --> F[Untagged access handoff]
  F --> G[Isolated test with a static default route]
  G --> H[Traffic did not pass as expected]
  H --> I[Enabled Suppress HW Offload on the route]
  I --> J[Connectivity reported restored]
```

The two paths illustrate successive provider arrangements. The diagram is a conceptual reconstruction, with no production addressing or device identifiers.

## Evidence and interpretation

| Evidence | Supported conclusion |
|---|---|
| Engineer’s account of independent ISP work | Prior MikroTik upstream load balancing, static routing, PPPoE access for fiber subscribers and continued support |
| Historical migration handover | Temporary policy-routing isolation, addressing change, static default route and recovery after suppressing hardware offload on that route |
| WinBox screenshot described in the handover | The handover reports the route setting as enabled. The original image was unavailable for independent inspection. |

Enabling **Suppress HW Offload** requested suppression of offloading for the route. No forwarding counters establish the actual processing path. The record does not establish why the earlier path failed.

## Unverified details

- Exact router model, RouterOS version and underlying fault mechanism.
- Restoration of the original policy-routing and load-balancing configuration.
- Achieved throughput against the approximately 2 Gbps service expectation, single-flow or multi-flow performance, and CPU utilization.
- Duration of any interruption and the scope of post-change service tests.

[Back to README](../README.md)
