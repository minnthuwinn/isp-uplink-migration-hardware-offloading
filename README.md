# IP-005 — ISP Uplink Migration & Hardware Offloading

**Production infrastructure case study · MikroTik · Static routing · Upstream load balancing**

During an ISP provider change, traffic initially failed to pass as expected over the new uplink. Connectivity returned after I enabled **Suppress HW Offload** on the new static default route. The historical handover records that sequence. The underlying cause remains unresolved.

## What changed

I independently supported a fiber ISP as a freelance engineer. I had implemented MikroTik upstream load balancing in an environment using PPPoE for fiber subscribers. I continued supporting the network after the migration.

| Handoff | Previous provider | New provider |
|---|---|---|
| Physical connection | Two bonded Ethernet ports | Two bonded Ethernet ports |
| Provider-facing traffic | Tagged VLAN | Untagged access handoff |

The new service was expected to provide approximately 2 Gbps. No measured throughput is available.

## How I isolated the uplink

1. I temporarily disabled the existing policy-routing configuration to test the new upstream independently of the load-balancing policies.
2. I configured the new addressing and a static default route. Traffic did not pass as expected.
3. I enabled **Suppress HW Offload** on that route. The handover records that connectivity returned.

## Engineering takeaway

The provider handoff, routing policy and route-level forwarding setting were separate variables. Testing the uplink independently narrowed the investigation. The observed recovery supports documenting a route-level workaround. It cannot establish a RouterOS bug, a hardware defect or the performance of the new service.

[Handoff diagram and evidence limits](docs/engineering-review.md)
