# SIR1 physical reference architecture v0.1

SPDX-License-Identifier: CC-BY-4.0

Planning supplement to [local technical design](../../docs/yix-sir1.md), [implementation baseline](README.md) and [profiles](../../profiles/README.md). No site, equipment, carrier, allocation or participant commitment verified. Proposed operator Ploos AS; facility shared with Ploos Datacenter. Site-specific choices are not normative µIX requirements.

## Staged design

Stage A: isolated physical acceptance lab. Stage B: Nano bilateral-only launch candidate (route servers disabled until separately accepted). Stage C: optional dual route servers on independent physical hosts as already planned; all conditional RS requirements apply once offered. Stage D: Micro assessment after demand, independent monitoring, failover and all applicable requirements are evidenced. This stages the existing two-server plan rather than removing it. Single-switch limitation disclosed throughout until redundant fabric tested.

```mermaid
flowchart TB
 A[Participant A] --- P[Dedicated peering switch]
 B[Participant B] --- P
 C[Future participant ports] --- P
 P --- R1[Future RS1]
 P --- R2[Future RS2]
 M[Restricted management switch] -.-> P
 M -.-> R1
 M -.-> R2
 M -.-> O[Monitoring and validator]
```

No transit gateway on peering LAN. Participant traffic stays on fabric; route servers never forward it. Separate facility hosting, transit, storage and management networks. No public BGP from lab VPS or extension of peering LAN over production VPN. Management interfaces on dedicated ports/network, access via restricted administrative gateway and independent recovery path.

## Candidate equipment and capacity

| Component | Initial candidate | Expansion |
|---|---|---|
| Fabric | Managed 8–24 port 10GbE SFP+ switch; verify 1GbE compatibility | Second switch, 25/100GbE only with demand |
| Management | Separate managed switch, restricted admin gateway | Independent management and console paths |
| Routing | Bilateral first; reserve two independent 1U hosts or equivalent | OpenBSD/OpenBGPD candidate after lab validation |
| Validator/monitoring | Separate management-side service capacity | Independent failure domains and alerts |
| Physical | Patch panel, labelled compatible optics/DAC, cable management | Additional cross-connect capacity |
| Power | Metered PDU and facility UPS | Independent feeds where available and verified |

Require configurable MAC limits, broadcast/storm controls, explicit VLAN membership, management isolation, port counters, supported MTU and compatible ARP/ND. Verify DHCP/RA protections without blocking legitimate peer discovery. Avoid blanket port isolation that prevents direct peering. Evaluate firmware support, spare availability, licensing, noise, airflow and actual power before purchase. Used enterprise equipment is acceptable only after inspection and acceptance. No vendor selected.

## Illustrative shared-rack envelope

| Component | Rack units reserved | Planning load W |
|---|---:|---:|
| Peering switch | 1 | 60 |
| Management switch | 1 | 25 |
| Patch/cable management | 2 | 0 |
| Two future RS hosts | 2 | 100 |
| Management/validator capacity | 1 | 40 |
| Spare switch/expansion | 1 | 0 |
| Total reserved | 8 | 225 |

Illustrative steady load, not measured or maximum ratings. Reserve 300 W IT planning capacity initially (225 W plus headroom); facility UPS, cooling, PDU and external network gear excluded. At 225 W continuous, IT energy is 1,971 kWh/year and heat approximately 768 BTU/h; at 300 W, 2,628 kWh/year and 1,024 BTU/h. Actual facility energy includes overhead; size circuits/UPS/cooling from measured peak and manufacturer ratings with qualified facility design. Do not infer A/B power independence from two outlets. Reserve rack depth, weight, airflow, grounding, fire detection, access and fibre bend radius. Confirm site before procurement.

## Addressing and port plan

Maintain separate private inventory for participant identity, ASN, assigned addresses, port, optics, MAC policy, MTU, contacts and approval. Lab examples use documentation IPv4/IPv6 and private ASNs only. Production peering prefixes and route-server ASN remain unassigned. Verify current RIPE NCC eligibility, allocation process, fees, routing and registration obligations before applying. Participant networks must have legitimate resources and authorization. Do not assume Ploos hosting ASN or provider-assigned space is suitable for exchange use. Use a consistent documented MTU (1500-byte candidate initially), no DHCP/default gateway on fabric. Reserve ports for two RS, spare and future inter-switch links; never count reserved ports as available participant ports.

## Facility and commercial prerequisites

Survey candidate Sirdal site, fibre entrances, carrier offers, cross-connect pricing, lead times, access hours, power and cooling. Obtain written evidence of independent paths before advertising diversity. Seek at least two independent prospective networks and explicit participation consent. Publish neutral access criteria, fees, responsibilities, acceptable use, incident contacts and maintenance policy; no compulsory hosting or transit purchase. Evaluate applicable agreements, insurance and regulatory obligations with qualified advisers. PeeringDB listing only with accurate verified facility/service status.

## Acceptance sequence

1. Site and demand feasibility; budget and approval before procurement.
2. Verify isolated OpenBGPD lab using [conformance evidence suite](../../lab/openbgpd/conformance/README.md); fix syntax and runtime defects first.
3. Bench test actual switch ports, optics, MTU, ARP/ND, prohibited DHCP/RA, MAC limits, management isolation, monitoring and backup restore.
4. Verify legitimate production resources, participant authorization and agreements. Validate bilateral sessions and direct traffic under controlled activation; no public test-prefix leakage.
5. If offering RS, validate both independent hosts, transparent paths, prefix/origin filtering, first-AS, max-prefix, community policy, live RPKI freshness/failure gate and recovery. Verify independent alerts and failover before Micro claim.
6. Record all applicable baseline/profile evidence, deviations, rollback, operational contacts and actual public status. Stop activation on failed mandatory gate. No automatic conformance or SLA.

No physical tests performed. No procurement, ASN application, carrier order or deployment authorized.
