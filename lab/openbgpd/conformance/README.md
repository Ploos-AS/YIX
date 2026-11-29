# OpenBGPD conformance evidence suite v0.1

SPDX-License-Identifier: CC-BY-4.0

Informative implementation-specific crosswalk to [specification](../../../specification/v0.1.md), [profiles](../../../profiles/README.md) and [conformance framework](../../../conformance/README.md). Normative source documents prevail. This is not a new standard or certification. All 31 requirement rows begin NOT_TESTED. A lab test passing never automatically passes a requirement.

## Source suites

- [BIL](../bilateral-tests.md): bilateral sessions, routing and recovery.
- [FLT](../filtering/README.md): bilateral filtering and negative updates.
- [RS-LAB](../route-server/README.md): route-server transparency and policy.
- [ROV](../rpki/README.md): static synthetic VRP tests.
- [Monitoring acceptance](../monitoring/README.md): proposed monitoring checks, not an implemented collector.

## Crosswalk

| Requirement | Candidate partial evidence | Additional evidence / review required |
|---|---|---|
| ARCH-01 | BIL-01, RS-LAB-01 | Physical Ethernet and management access isolation test |
| ARCH-02 | BIL-03–06, RS-LAB-02–03 | Document MTU, addresses and ports; verify actual MTU |
| ARCH-03 | BIL-01, RS-LAB-01 | Dependency audit and independent operation demonstration |
| ARCH-04 | — | Inter-site responsibility and failure domains if offered |
| ARCH-05 | — | Single-switch disclosure if applicable |
| PEER-01 | — | Actual participant and resource authorization records |
| PEER-02 | BIL-03–10, RS-LAB-08 | Optional participation policy and bilateral independence |
| PEER-03 | — | Published criteria and equivalent treatment records |
| PEER-04 | BIL-01 | Actual port protection, ARP/ND, DHCP and gateway isolation |
| PEER-05 | BIL-07, FLT-01–05 | Actual participant authorization and sampled announcements |
| RS-01 | RS-LAB-03, RS-LAB-06 | Full RFC 7947 behavior review and forwarding evidence |
| RS-02 | RS-LAB-04; FLT-06–07 (bilateral precursor) | Actual RS first-AS and per-participant prefix-limit tests |
| RS-03 | ROV-01–07 | Cryptographic validation, live freshness and failure harness |
| RS-04 | RS-LAB-04, ROV-04 | Verified routing data provenance and automation or justification |
| RS-05 | RS-LAB-05 | Document communities and participant controls; test supported controls |
| RS-06 | RS-LAB-07 | Independent failure domains or justified SHOULD deviation and disclosure |
| OPS-01 | — | Contacts, incident and rollback records |
| OPS-02 | Monitoring acceptance | Exporter, live validator, fabric telemetry and alert delivery |
| OPS-03 | BIL-01, RS-LAB-01 | Authentication, audit, access and MFA or justification |
| OPS-04 | BIL-09, FLT-09 | Protected backup and actual restore test |
| OPS-05 | — | Published claims matched to actual evidence |
| NANO-01 | — | Single-switch disclosure if used |
| NANO-02 | BIL-03–10 | Record optional RS decision and apply all RS requirements if offered |
| NANO-03 | Monitoring acceptance | Recovery and all applicable OPS evidence |
| MICRO-01 | RS-LAB-08 | Two independently hosted route servers; optional participation |
| MICRO-02 | — | Fabric redundancy or justified deviation and disclosure |
| MICRO-03 | RS-LAB-07, Monitoring acceptance | Independent monitoring and actual two-server failover |
| REG-01 | — | Redundant switching paths, failure domains and attachment disclosure |
| REG-02 | — | Two independently hosted route servers |
| REG-03 | RS-LAB-07 | Switch and RS failure with degraded capacity evidence |
| REG-04 | Monitoring acceptance | Management and alert availability during fabric failure or justification |

## Execution gates

1. Record exact source revision, profile target, guest provenance, software versions, topology and fixture hashes. Use verified disposable guests and disconnected fabric; no public uplink or production VPN.
2. Complete isolation and syntax checks before activating each fixture. Stop on failure; preserve evidence and clean up. Run BIL, FLT, RS-LAB, ROV and monitoring acceptance in that order with baseline restoration between suites. A blocked test is NOT_TESTED, not PASS.
3. Record per-case actual observations, family, direction, deadlines and evidence references. Negative cases require proof of received update. Record unsupported capabilities and deviations. Separate tabletop, synthetic metrics and runtime evidence.
4. Assess every normative clause against source, including unnumbered conformance and profile-transition obligations. Apply baseline and chosen profile together. Explain NOT_APPLICABLE; do not exclude RS requirements for Micro or Regional. A single RS cannot satisfy their mandatory redundancy. Record SHOULD deviations with justification, not as waiver of MUST.
5. Physical readiness and cross-vendor interoperability require separate evidence. Do not publish secrets or participant data. No automated certification or aggregate pass calculation is provided.

Copy assessment-template.json per run. It is a lab evidence supplement, not a replacement for the generic conformance assessment. Populate evidence and actual observations before changing statuses. Missing evidence blocks claims. Current fixtures have not been syntax-tested or executed; live RPKI, monitoring collector, physical port protections and redundant failure domains remain outstanding. No conformance claim.
