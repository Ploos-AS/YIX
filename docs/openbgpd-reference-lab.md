# µIX OpenBGPD reference lab v0.1

SPDX-License-Identifier: CC-BY-4.0

Status: proposed, informative, not deployed or conformance-tested. Complements the existing virtual lab and [reference architecture](../architecture/reference-v0.1.md). OpenBGPD is an optional implementation, not a normative dependency.

## Topology

Three independent OpenBSD guest routers on an isolated virtual Ethernet switch; a fourth guest is reserved for a later route-server experiment. No physical uplink, NAT, public bridge, production VPN or default route on the peering fabric. Use hypervisor console access. Any temporary package-fetch network must be disconnected before starting the experiment.

| Node | Private ASN | Peering IPv4 | Peering IPv6 | Synthetic originated prefixes |
|---|---:|---|---|---|
| A | 64512 | 192.0.2.11/24 | 2001:db8:0:1::11/64 | 198.51.100.0/25, 2001:db8:100::/48 |
| B | 64513 | 192.0.2.12/24 | 2001:db8:0:1::12/64 | 198.51.100.128/25, 2001:db8:200::/48 |
| C | 64514 | 192.0.2.13/24 | 2001:db8:0:1::13/64 | 203.0.113.0/24, 2001:db8:300::/48 |
| RS (later) | 64515 | 192.0.2.254/24 | 2001:db8:0:1::fe/64 | None |

All addresses are documentation resources and ASNs are private. Never announce them outside the lab. Prefix lengths are synthetic test fixtures, not production policy.

```mermaid
flowchart TB
 A[Router A] --- F[Isolated Ethernet fabric]
 B[Router B] --- F
 C[Router C] --- F
 RS[Optional future route server] -. later .- F
```

## Isolation gate

Before enabling bgpd, verify switch attachment, guest interface addresses, routes, forwarding settings and firewall. Permit BGP TCP/179 only between explicit lab neighbors on the isolated interface. Do not enable public BGP listeners or redistribute connected/default routes. No connection to real participant networks. Use disposable guest images with no production credentials. A public VPS is not itself an isolated peering fabric. Aegir has limited resources and unresolved installation provenance; use verified local guests or another approved isolated host if nested virtualization or capacity is unavailable. No production VPN enrollment is needed.

## Staged experiments

1. Establish dual-stack bilateral A–B sessions, with explicit default-deny import/export policy and exact authorized prefix/origin checks.
2. Add C and test that bilateral policy does not unintentionally provide transit. Configure synthetic originated routes explicitly.
3. Test rejection of unauthorized prefix, wrong first AS/origin, default route and excessive prefixes. Use only synthetic routes; observe rejection or session protection according to configured policy.
4. Add optional route server; test next-hop and AS-path transparency, participant-specific export and no forwarding by the route server. Do not treat one route server as Micro-profile redundancy.
5. Add isolated RPKI fixtures and test Valid, Invalid, NotFound and unavailable/stale validation behavior. No production trust anchors or live routing dependencies required for the initial fixture tests.
6. Collect local session/prefix metrics and map results to applicable conformance requirements.

## Evidence and acceptance

Record OpenBSD/OpenBGPD versions, topology, configuration hashes, bgpd syntax checks, bgpctl session and RIB observations, expected versus actual accepted prefixes, isolation checks and cleanup. A successful session alone is not conformance. Record failures and untested cases explicitly. Stop bgpd and remove disposable networks after the experiment. No production readiness or physical redundancy is claimed.

## Next deliverable

Version-specific OpenBGPD configurations and a repeatable test procedure for bilateral A–B peering. Validate syntax on the target release before use. Keep this topology optional and reconcile any differences with existing lab fixtures before integrating automated conformance tests.
