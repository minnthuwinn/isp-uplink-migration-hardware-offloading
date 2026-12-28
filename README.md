# IP-005 — ISP Uplink Migration & Hardware Offloading

**Private draft · Confirmed implementation scope, migration outcome pending**

## Engineering context

I independently supported an ISP using MikroTik equipment for upstream connectivity and PPPoE access for fiber subscribers. The ISP needed to distribute traffic across upstream links. I worked with static routing, upstream load balancing and hardware offloading. This deployment used static routes and did not involve a BGP rollout.

## Two separate engineering questions

- **Path selection.** How does subscriber traffic reach the intended upstream? The design used static routes and load balancing. The distribution method and failure behavior remain unconfirmed.
- **Forwarding.** Which traffic was eligible for hardware processing? Hardware offloading was part of the work. Confirming that a particular flow used it requires evidence from the device.

## Outcome boundary

The implementation scope is established. The exact migration sequence, platform-specific offload mode and post-change tests remain open. No measured CPU reduction, throughput gain or uninterrupted cutover is claimed.

[Engineering review](docs/engineering-review.md)
