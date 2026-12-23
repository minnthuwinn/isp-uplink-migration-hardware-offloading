# Engineering review — IP-005

## Evidence status

| Item | Status |
| --- | --- |
| ISP uplink migration and hardware offloading case | Identified in the historical portfolio inventory |
| Original technical records | Not recovered |
| Personal vs team responsibilities | Not yet established |
| Applied configuration and results | Not documented in available evidence |

## Decisions to reconstruct

- What triggered the uplink change: capacity, hardware lifecycle, routing design or operational constraints?
- Which components terminated the eBGP sessions before and after? Which forwarding functions were eligible for hardware acceleration?
- What traffic and route policy needed to remain consistent, and what conditions would have required rollback?
- Which changes did I perform, and which were handled by colleagues or the upstream provider?

An established BGP session confirms a control-plane relationship, not successful delivery for every prefix. Hardware offloading also depends on the platform and features in use; a configured feature alone does not demonstrate that traffic traverses the accelerated path.

## Suggested evidence to recover (not completed checks)

| Area | Useful sanitized evidence |
| --- | --- |
| Routing | Neighbor state, expected route availability and route selection before/after |
| Forwarding | Representative reachable destinations and return-path behavior |
| Offloading | Platform-specific hardware forwarding state/counters and CPU observations |
| Change safety | Cutover sequence, rollback criteria and any observed service interruption |

A short original handover answering these items is sufficient; raw configuration, identifiers and real addresses are unnecessary. No topology diagram is included until the actual before/after relationship is known.
