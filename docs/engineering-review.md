# IP-005 · Engineering review

## Logical service path

```mermaid
flowchart LR
  A[Fiber subscriber access] --> B[PPPoE]
  B --> C[MikroTik routing]
  C --> D[Upstream links]
```

This diagram shows functions only. It leaves device count, offload location and the load-balancing algorithm unspecified.

## Evidence needed to close the migration record

| Question | Useful evidence | Interpretation |
|---|---|---|
| What changed? | Brief before-and-after description of the uplink path | Identifies the actual migration and personal contribution |
| Which path carried traffic? | Sanitized observation of subscriber traffic on the intended uplink | A route entry alone cannot demonstrate traffic distribution |
| Was forwarding accelerated? | Device model, offload mode and relevant status or counters during the test | An enabled feature alone cannot establish acceleration of a particular flow |

These are review criteria. No tests or results are implied. The most useful missing detail is one observed before-and-after forwarding example.

[Back to README](../README.md)
